# claude-orchestration

File de tâches minimale, via git, pour faire tourner Claude Code sur plusieurs OS
sans intervention humaine :

- **mini jail PC** en multiboot : `windows`, `ubuntu cinnamon`, `debian gnome`, `fedora kde`
- **Mac mini** : `macos`

Chaque machine fait tourner un *worker* qui pull ce repo toutes les 10 minutes.
Le repo ne contient qu'un seul fichier actif : `instruction_for_worker.json`.
L'historique git sert de journal de bord.

---

## Le fichier `instruction_for_worker.json`

```json
{
  "switch_to_os": "fedora",
  "project": "gitpane",
  "prompt_for_claude": "/gsd-execute-phase 83",
  "attempts": 0
}
```

| Champ | Rôle |
|---|---|
| `switch_to_os` | OS qui doit exécuter la tâche : `windows`, `ubuntu`, `debian`, `fedora` ou `macos` |
| `project` | Nom du dossier du projet. Chaque worker le résout avec sa propre racine (voir Config) : pas de chemin absolu, ils diffèrent entre Windows, Linux et macOS |
| `prompt_for_claude` | Premier message envoyé à Claude, par exemple une commande GSD |
| `attempts` | Nombre de redémarrages déjà tentés vers cet OS. Mettre `0` en créant le fichier |

Absence du fichier = rien à faire.

---

## Algorithme du worker

```
toutes les 10 minutes :
  git pull
  si instruction_for_worker.json absent → fin

  cible = switch_to_os
  si cible n'est pas un nom connu → notifier, fin

  ── worker Mac ──
  si cible != "macos" → fin (ce n'est pas pour moi)

  ── worker PC ──
  si cible == "macos" → fin (c'est pour le Mac)
  si cible != OS courant :
      si un processus claude tourne → fin (ne jamais couper une session en cours)
      si attempts >= 2 → notifier "boot vers <cible> en échec", fin
      attempts += 1, commit, push
      switch-os <cible>   (redémarre)

  ── les deux, quand cible == moi ──
  si un processus claude tourne → fin
  supprimer le fichier, commit "pris par <os>", push
  si le push a échoué → fin (un autre worker l'a peut-être pris, on ne lance pas en double)
  lancer claude dans <racine>/<project> avec prompt_for_claude
```

Règles importantes :

- **Supprimer et pousser AVANT de lancer Claude.** Le push qui réussit sert de verrou.
- **Ne jamais redémarrer si `claude` tourne**, y compris une session lancée à la main.
- **Maximum 2 tentatives de redémarrage** vers une cible, puis on s'arrête et on notifie.

---

## Mode à blanc

Avec `DRY_RUN=1`, le worker écrit dans son log ce qu'il ferait
(« je redémarrerais vers fedora », « je lancerais claude dans … ») sans redémarrer
ni lancer Claude. **Valider un enchaînement complet en mode à blanc avant d'activer
les vrais redémarrages.**

---

## Installation sur chaque OS

### 1. Accès GitHub sans intervention humaine

Deploy keys (clés SSH attachées à un seul repo, sans expiration) :

- une clé pour `claude-orchestration`, avec accès en écriture
- une clé pour chaque projet (`gitpane`…), avec accès en écriture

Les mêmes clés sont copiées sur tous les OS. `~/.ssh/config` :

```
Host gh-orchestration
    HostName github.com
    User git
    IdentityFile ~/.ssh/deploy_orchestration
    IdentitiesOnly yes

Host gh-gitpane
    HostName github.com
    User git
    IdentityFile ~/.ssh/deploy_gitpane
    IdentitiesOnly yes
```

Remotes correspondants : `git@gh-orchestration:<user>/claude-orchestration.git`,
`git@gh-gitpane:<user>/gitpane.git`.

Accepter la clé d'hôte de GitHub une première fois à la main (`ssh -T gh-orchestration`),
sinon le worker restera bloqué sur la question.

### 2. Config locale du worker

Par OS, hors du repo (`~/.config/claude-worker/config.json`) :

```json
{
  "os_name": "fedora",
  "machine": "pc",
  "projects_root": "/home/alexis/dev",
  "claude_flags": "--dangerously-skip-permissions",
  "notify_url": "https://ntfy.sh/<topic>"
}
```

### 3. `switch-os` (PC uniquement)

Script qui connaît la correspondance entre nom d'OS et entrée de démarrage du firmware.

- Linux : `sudo efibootmgr --bootnext <num> && sudo reboot`
- Windows : `bcdedit /set {fwbootmgr} bootsequence {<guid>}` puis `shutdown /r /t 0`

Les numéros et GUID se lisent avec `efibootmgr -v` (Linux) et `bcdedit /enum firmware`
(Windows). Ils sont propres à la machine : ils vont dans le script, jamais dans le JSON.

Linux : autoriser sans mot de passe uniquement ce qu'il faut (`/etc/sudoers.d/claude-worker`) :

```
alexis ALL=(root) NOPASSWD: /usr/bin/efibootmgr, /usr/bin/systemctl reboot
```

### 4. Lancement périodique

Le worker doit tourner **dans la session graphique** (le robot UAT a besoin de l'affichage) :

- Linux : session ouverte automatiquement + entrée autostart qui lance la boucle du worker
- Windows : session ouverte automatiquement (Sysinternals Autologon) + tâche planifiée
  « à l'ouverture de session, répéter toutes les 10 minutes »
- macOS : LaunchAgent utilisateur avec `StartInterval` = 600

Claude est lancé dans un terminal visible (tmux sous Linux et macOS, Windows Terminal
sous Windows) pour pouvoir suivre la session au KVM.

### 5. Réglages PC multiboot

- Windows : démarrage rapide désactivé, horloge matérielle en UTC (`RealTimeIsUniversal`)
- Commandes `efibootmgr` de recréation des 4 entrées gardées dans `docs/boot-entries.md`
  (une mise à jour du BIOS peut les effacer)

---

## Côté projets : instructions pour Claude

À mettre dans le `CLAUDE.md` global de chaque OS (`~/.claude/CLAUDE.md`) :

```markdown
## Changement d'OS (claude-orchestration)

Quand la suite du travail doit se faire sur un autre OS :
1. Écris ton fichier de handoff dans le projet (état, ce qui reste), commit, push.
2. Écris `instruction_for_worker.json` dans le repo claude-orchestration
   (switch_to_os, project, prompt_for_claude, attempts: 0), commit, push.
3. Vérifie que les deux pushes ont réussi, puis arrête-toi.
   Ne redémarre pas toi-même : le worker s'en charge.

OS disponibles : windows, ubuntu, debian, fedora (mini jail PC), macos (Mac mini).
```

Pour les phases multi-OS, mettre aussi l'étape de handoff **explicitement dans le plan GSD** :
Claude suit plus fidèlement une étape du plan qu'une règle générale.

---

## Sécurité

- Ce repo est un canal de commande vers des Claude en `--dangerously-skip-permissions` :
  **repo privé**, accès en écriture limité aux deploy keys.
- Les deploy keys ne donnent accès qu'à leur repo, jamais au compte GitHub.
- Le Mac mini doit être sur le réseau isolé de la jail, comme le PC.
