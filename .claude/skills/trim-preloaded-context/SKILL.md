---
name: trim-preloaded-context
description: Réduit le contexte préchargé de Claude Code dans un repo (tools, connecteurs MCP, skills, CLAUDE.md, auto memory) pour économiser des tokens à chaque requête. À utiliser quand l'utilisateur tape /trim-preloaded-context, veut économiser des tokens, alléger le contexte de démarrage, trouve /context trop chargé ou demande ce qu'il peut désactiver dans un repo.
---

# Alléger le contexte préchargé

Le contexte préchargé (tools, MCP, skills, mémoire) est renvoyé à chaque requête. Chaque token qu'on y gagne est donc gagné des milliers de fois par jour.

## Pièges

- **Ne désactive rien de ce que l'historique montre utilisé**, même si c'est gros.
- **`skillOverrides` ne marche pas pour les skills de plugin** (`plugin:skill`). La doc ne prévoit que la désactivation du plugin entier (`enabledPlugins`). Propose-la seulement si aucun de ses skills n'apparaît dans l'historique.
- **`permissions.deny` sur un tool** ne retire sa définition du prompt que si la recherche de tools (tool search) est inactive. Pour Artifact et Workflow, utilise plutôt leurs réglages dédiés (tableau ci-dessous).
- **`/context` répartit mal les skills coupés** : leurs tokens passent de « Skills » à « System tools » et le total ne bouge pas. Seule la mesure de l'étape 1 donne le gain réel.
- **Un `false` en projet ne réactive pas** un réglage mis à `true` côté utilisateur : `disableClaudeAiConnectors` et `enableArtifact: false` gagnent quelle que soit leur source.
- **Ne mets pas `workflow-authoring` dans `skillOverrides`** : coupé seul, il fait monter le total d'environ 6k tokens. `disableWorkflows` le retire déjà.
- **Lance les mesures l'une après l'autre** : chaque `claude -p` est un processus complet, et une dizaine en parallèle peut saturer la mémoire.
- **`claude -p` ne charge pas tous les tools** (Artifact, AskUserQuestion, WebFetch…) : ne conclus pas qu'un tool absent de `/context` en `-p` est désactivé. Le gain mesuré en `-p` est un ordre de grandeur, un peu au-dessus du gain réel en session interactive.
- **Ajoute toujours `--no-session-persistence`** aux appels `claude -p` : sinon chaque mesure crée une session dans l'historique et fausse l'analyse suivante.

## Phase 1 : analyse (aucune modification)

Rien n'est écrit dans le repo ni dans la config pendant cette phase : on ne change la configuration de quelqu'un qu'après lui avoir montré quoi et pourquoi.

1. Mesure le point de départ, depuis la racine du repo :
   - total réel : `claude -p "ok" --output-format json --no-session-persistence`, puis additionne `input_tokens`, `cache_read_input_tokens` et `cache_creation_input_tokens` du champ `usage` ;
   - détail par tool et par skill : `claude -p "/context" --no-session-persistence`.
2. Cherche dans l'historique ce qui a servi. Les sessions du repo sont dans `projects/<chemin du repo, chaque caractère non alphanumérique remplacé par ->/` du dossier de config (`$CLAUDE_CONFIG_DIR`, sinon `~/.claude`), sous-agents compris dans les sous-dossiers. Avec Grep en mode comptage sur les `*.jsonl`, cherche chaque élément listé par `/context` :
   - tool : `"name":"NomDuTool","input"` ;
   - serveur MCP : `"name":"mcp__serveur__[^"]*","input"` ;
   - skill : `"name":"Skill","input":{"skill":"nom"` ;
   - commande `/nom` : `"(content|text)":"<command-name>/nom</command-name>`.
   Zéro occurrence : jamais servi dans ce repo. Garde ces motifs exacts : un motif plus court (`"name":"Workflow"`, `/nom`) compte aussi les définitions de tools et le texte des conversations, donc des éléments jamais utilisés.
3. Lis les réglages existants (`.claude/settings.json` et `.claude/settings.local.json` du repo, `settings.json` du dossier de config) et les `CLAUDE.md` chargés, pour ne pas proposer ce qui est déjà en place.
4. Retiens ce qui pèse dans `/context` et n'a jamais servi. Pour `CLAUDE.md`, repère ce que l'agent peut déduire seul, les répétitions, les emoji, et la longue doc à remplacer par un renvoi vers un fichier lu à la demande.
5. Mesure le gain de chaque groupe de réglages : écris-les dans un fichier JSON temporaire hors du repo et relance la mesure de l'étape 1 avec `--settings <fichier>`, puis tout ensemble. Un réglage qui ne fait rien baisser sort du rapport.

## Phase 2 : rapport et validation

6. Présente le rapport, en français :
   - un tableau « réglage · gain mesuré · utilisations dans l'historique », trié par gain, avec le total avant et après ;
   - pour chaque fichier qui serait modifié (settings, `CLAUDE.md`), son contenu **avant** et **après**, ou un diff ;
   - ce qui reste en place parce que c'est utilisé.
7. **Arrête-toi et demande** quelles lignes appliquer, et où : `.claude/settings.json` (partagé avec le repo) ou `.claude/settings.local.json` (perso). Sans réponse explicite, ne modifie rien.

## Phase 3 : application

8. Applique seulement ce qui a été validé, en fusionnant avec le JSON existant sans écraser les autres clés.
9. Refais la mesure sans `--settings` et donne le total avant et après.

## Réglages (settings.json)

| Cible | Réglage |
|---|---|
| Connecteurs claude.ai (Slack, Gmail, Drive…) | `"disableClaudeAiConnectors": true` |
| Un seul serveur MCP | `"deniedMcpServers"` |
| Artifact | `"enableArtifact": false` |
| Workflow | `"disableWorkflows": true` |
| Autre tool | `"permissions": { "deny": ["NomDuTool"] }` (nom seul, sans parenthèses) |
| Skill hors plugin | `"skillOverrides": { "nom": "off" }`, ou `"user-invocable-only"` pour le garder en `/nom` |
| Plugin entier | `"enabledPlugins": { "nom@marketplace": false }` |
| Tous les skills intégrés à Claude Code (`/simplify`, `/loop`, `/dataviz`, `/artifact-capabilities`…) | `"disableBundledSkills": true`, seulement si aucun n'apparaît dans l'historique ; sinon `skillOverrides` skill par skill |
| Skills synchronisés depuis claude.ai (source « claude.ai sync » dans `/context`) | un par un : `skillOverrides` avec le nom affiché par `/context` ; tous : `"syncClaudeAiSkills": false` (réglage utilisateur ou local) |
| Auto memory (MEMORY.md) | `"autoMemoryEnabled": false` |

Les skills du repo qui ne servent plus se suppriment plutôt que de rester désactivés : demande avant.
