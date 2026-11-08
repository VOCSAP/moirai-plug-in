# CLAUDE.md

Ce fichier guide les agents qui travaillent dans ce dépôt.

## Ce que contient le dépôt

Une marketplace Claude Code nommée `moirai`, qui publie un seul plugin, `moira`.
Le plugin branche le CLI Windows `moira` (dépôt séparé `VOCSAP/moirai`) sur
Claude Code : il ne contient aucun code exécutable, seulement des manifestes
JSON et un skill Markdown. Sans le binaire `moira.exe` sur le `PATH`, le plugin
ne fait rien ; sans le plugin, le binaire n'observe rien.

- `.claude-plugin/marketplace.json` : catalogue de la marketplace, pointe vers
  `./plugins/moira`.
- `plugins/moira/.claude-plugin/plugin.json` : manifeste du plugin.
- `plugins/moira/hooks/hooks.json` : les dix hooks `moira hook <Event>`.
- `plugins/moira/skills/moira-cleanup/SKILL.md` : skill de nettoyage de fin de
  session, qui ne supprime que par `moira rm`.

## Vérifier

Pas de build ni de suite de tests. La validation passe par le CLI Claude Code :

```bash
claude plugin validate .               # marketplace.json
claude plugin validate plugins/moira   # plugin.json, hooks, skill
```

Le second signale `ICON_MISSING` en avertissement : sans effet sur la validation.

## Invariants à tenir à la main

- **Câblage des hooks** : dix événements (`PreToolUse`, `PostToolUse`,
  `PostToolUseFailure`, `PostToolBatch`, `Stop`, `SubagentStop`,
  `UserPromptSubmit`, `SessionEnd`, `SessionStart`, `SubagentStart`), en forme exec (`"command": "moira"`,
  `"args": ["hook", "<Event>"]`, `"timeout": 5`), sans shell. Les trois
  événements d'outil portent le matcher
  `Write|Edit|MultiEdit|NotebookEdit|Bash|PowerShell`, les sept autres un
  matcher vide. `SessionStart` et `SubagentStart` n'observent rien : moira y
  écrit sur stdout la consigne des dossiers temporaires des processus enfants. Ce câblage reproduit la section 4 du guide INSTALL de moirai :
  une modification d'un côté se reporte de l'autre.
- **Fail-closed** : seul `PreToolUse` porte `"onFailure": "block"` (Claude Code
  2.1.295 ou plus). Un binaire absent ou cassé bloque alors tout appel d'outil
  d'écriture ; les sept autres événements restent non bloquants.
- **Version** : `version` est déclarée dans `marketplace.json` et dans
  `plugin.json` ; les deux changent ensemble.
- **README** : la section « What the plugin does » décrit les hooks et le skill
  champ par champ. Toute modification de `hooks.json` ou du skill s'y reporte,
  dans les deux langues.
- **Skill `moira-cleanup`** : il ne lance jamais `moira grant`, `forget`,
  `config accept`, `db init`, `clock reset`, `trash restore` ni `trash adopt`,
  réservés à l'opérateur ; il ne supprime par aucune autre voie que `moira rm`.

## Agent skills
<!-- setup-matt-pocock-skills: 1.3.1 -->

### Issue tracker

Backlog privé de l'opérateur, hors GitHub. See `docs/agents/issue-tracker.md` (local au poste, non versionné).

### Triage labels

Les cinq rôles canoniques, chaque libellé égal à son nom. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context : `GLOSSARY.md` et `docs/adr/` à la racine, créés au besoin. See `docs/agents/domain.md`.

## Commits

Le hook pre-commit lance `gitleaks protect --staged` ; ne pas le contourner par
`--no-verify`.

<!-- project-bootstrap:traceability visibility=public -->
## Traçabilité (dépôt public)

Tout ce qui est commité, poussé, commenté ou documenté ici est lisible, indexé
et archivé par des tiers, y compris après suppression.

- **Anonymisation** : aucun nom de personne, pseudo, adresse mail, nom de
  machine, IP ou hôte interne, chemin absolu contenant un nom d'utilisateur, nom
  d'outil ou de service privé, identifiant de mémoire, de carte, de spec ou de
  session. La règle vaut pour le code, les commentaires, les messages de commit,
  les docs, les fixtures et les captures. Exemples génériques à la place :
  `example.com`, `/path/to/project`, `user@example.com`.
- **Messages de commit** : le changement et sa raison, en termes du projet.
  Une issue ou une PR publique de ce dépôt peut être citée ; une session, un
  agent, un outil interne ou un tracker privé, jamais.
- **Identité git** : les commits portent l'adresse noreply de l'hébergeur
  configurée dans le dépôt, jamais une adresse personnelle.
- **Artefacts de développement hors git** : plans, notes de session, specs de
  travail, brouillons, sorties de sous-agents, payloads JSON, journaux, captures,
  `.scratch/`. Les exclure par `.git/info/exclude`, qui reste local, plutôt que
  par `.gitignore`, qui publie la liste de l'outillage. Restent versionnés : le
  code, les tests, la doc utilisateur et les ADR rédigés sans référence interne.
- **Consignes propres au poste** : dans `CLAUDE.local.md`, non versionné. Ce
  fichier-ci est public et suit les règles ci-dessus.
- **Avant chaque push** : relire `git diff --cached` à la recherche de noms,
  chemins et hôtes ; `gitleaks` sur la plage poussée.
<!-- /project-bootstrap:traceability -->

<!-- project-bootstrap:doc-languages primary=en translations=fr -->
## Langues de la documentation

La documentation produit existe en plusieurs langues. L'**anglais** est la
langue de référence ; le **français** (`fr`) en est une traduction tenue à jour.

- **Périmètre** : `README.md` et les guides d'installation, d'usage et de
  configuration sous `docs/`. Un futur `CHANGELOG.md` reste en anglais
  seulement. Hors périmètre : ce fichier, `docs/agents/`, les ADR, le code, ses
  commentaires, le `SKILL.md` du plugin et les messages de commit.
- **Nommage** : la version de référence garde le nom sans suffixe
  (`README.md`) ; chaque traduction porte son code ISO 639-1 avant l'extension,
  dans le même répertoire (`README.fr.md`).
- **Sélecteur** : chaque version commence par une ligne de liens vers les
  autres, sa propre langue en gras sans lien :
  `**English** | [Français](README.fr.md)`.
- **Synchronisation** : toute modification d'un document produit, quelle que
  soit la langue modifiée, se reporte dans toutes ses versions dans le même
  commit. Un nouveau document produit se crée dans toutes les langues à la fois.
- **Fidélité** : mêmes sections, dans le même ordre. Commandes, chemins, noms
  d'options, valeurs et blocs de code restent identiques d'une version à
  l'autre ; seule la prose se traduit.
- **Divergence** : quand deux versions se contredisent, la référence fait foi
  et la traduction se corrige.
<!-- /project-bootstrap:doc-languages -->
