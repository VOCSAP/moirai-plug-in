# moirai-plug-in

[English](README.md) | **Français**

Une marketplace Claude Code nommée `moirai`. Elle publie un seul plugin, `moira`, qui branche [moira](https://github.com/VOCSAP/moirai) sur Claude Code. `moira` est un CLI Windows qui tient le registre des dossiers que les agents créent ou modifient, et n'autorise une suppression récursive (`moira rm`) que sur ces dossiers.

**Les deux vont ensemble.** Ce plugin ne fait rien sans le binaire `moira`, et le binaire n'observe rien sans ses hooks. Installez les deux : le binaire depuis le [dépôt moirai](https://github.com/VOCSAP/moirai), les hooks depuis ce plugin.

## Ce que fait le plugin

- **Hooks.** Il enregistre `moira hook <Event>` sur les dix événements que moira accepte : `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `Stop`, `SubagentStop`, `UserPromptSubmit`, `SessionEnd`, `SessionStart`, `SubagentStart`. Les trois événements d'outil ont le matcher `Write|Edit|MultiEdit|NotebookEdit|Bash|PowerShell` ; les sept autres ont un matcher vide. `SessionStart` et `SubagentStart` n'observent rien : chacun injecte une courte consigne qui demande au modèle de pointer `TEMP`, `TMP` et `TMPDIR` vers un dossier `moira mktemp` avant de lancer des outils qui créent des dossiers temporaires, car moira ne voit jamais un dossier créé par un processus enfant. Chaque entrée est en forme exec (`"command": "moira"`, `"args": ["hook", "<Event>"]`, `"timeout": 5`), sans shell. C'est le câblage décrit à la section 4 du guide INSTALL de moirai, sans modifier `settings.json`.
- **Skill `moira-cleanup`.** À la fin d'une tâche, ou avant un passage de relais, il liste les dossiers moira de la session (`moira ls`) et supprime ceux qui sont jetables (scratch, sorties de build, dossiers de sondes) avec `moira rm` uniquement. Un dossier qui porte l'unique copie d'un travail ou de résultats demandés est conservé, de même qu'un dossier que `moira rm` refuse ; les deux sont nommés dans le rapport.

## Prérequis

`moira.exe` doit être dans le `PATH`. Compilez-le ou téléchargez-le en suivant le [guide INSTALL de moirai](https://github.com/VOCSAP/moirai/blob/main/INSTALL.fr.md), puis vérifiez :

```bash
moira paths
```

La forme exec exige un vrai exécutable : `moira` doit se résoudre en `moira.exe`, pas en un shim `.cmd` ou `.bat`.

L'entrée `PreToolUse` porte `"onFailure": "block"` (Claude Code 2.1.295 ou plus récent) : un plugin installé sans binaire en état de marche est une erreur de configuration, donc il échoue fermé. Si `moira` manque dans le `PATH`, est cassé ou dépasse son délai de 5 s, tout appel Write, Edit, MultiEdit, NotebookEdit, Bash et PowerShell est refusé avec `PreToolUse:<Tool> hook error: [moira hook PreToolUse]: failed; blocking because onFailure is "block"`, jusqu'à ce que le binaire soit réparé. Réparez-le depuis votre propre terminal, puisque les appels d'outil de l'agent sont refusés ; ou désactivez le plugin avec `/plugin`. Les neuf autres événements restent non bloquants : s'ils échouent, seules quelques observations sont perdues. Quand moira fournira une commande `moira doctor`, servez-vous-en pour diagnostiquer l'installation.

## Installation

Dans Claude Code :

```text
/plugin marketplace add VOCSAP/moirai-plug-in
/plugin install moira@moirai
```

Redémarrez la session ou lancez `/reload-plugins` pour charger les hooks.

## Ce que le plugin ne peut pas porter

Un plugin ne peut livrer ni règles `permissions.deny` ni règles du mode auto (seules les clés de réglages `agent` et `subagentStatusLine` prennent effet). Ces éléments restent des étapes manuelles facultatives dans votre propre `settings.json` : les règles deny `Bash(rm -rf:*)` et l'exception `autoMode.soft_deny` qui nomme `moira rm` comme la voie des suppressions récursives. Voir les sections 5 et 6 du [guide INSTALL de moirai](https://github.com/VOCSAP/moirai/blob/main/INSTALL.fr.md) et le plan qu'il référence.

## Ne câblez pas moira deux fois

Un hook déclaré à la fois dans `settings.json` et dans un plugin s'exécute deux fois (mesuré sur Claude Code 2.1.318). Si vous avez déjà les entrées `moira hook` dans `settings.json`, retirez-les avant d'installer le plugin, et ne gardez qu'une seule source.

## Désinstallation

```text
/plugin uninstall moira@moirai
/plugin marketplace remove moirai
```

Pour revenir au câblage manuel, ajoutez ensuite les dix entrées du guide INSTALL à `settings.json`. Les dossiers de données de moira ne sont pas touchés.

## Licence

MIT OR Apache-2.0, comme moira : [LICENSE-MIT](LICENSE-MIT) et [LICENSE-APACHE](LICENSE-APACHE).
