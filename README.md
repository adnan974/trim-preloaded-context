# trim-preloaded-context

Un skill Claude Code qui allège le **contexte préchargé** de vos sessions : les tools, connecteurs MCP, skills et fichiers de mémoire envoyés au modèle avant chacun de vos messages.

Ce contexte est renvoyé à **chaque requête**, y compris celles que Claude Code fait tout seul (lire un fichier, lancer une commande…). Chaque token gagné ici est donc gagné des milliers de fois par jour.

---

## Ce que fait le skill

1. **Il mesure** le contexte préchargé de votre repo, au total et élément par élément.
2. **Il analyse votre historique** de conversations pour voir ce que vous utilisez vraiment.
3. **Il vous montre un rapport** : chaque réglage proposé, le gain en tokens mesuré, et le fichier avant / après.
4. **Il s'arrête et vous demande** quoi appliquer. Rien n'est modifié sans votre accord.
5. **Il applique** ce que vous avez validé, puis refait la mesure.

Il ne désactive jamais ce que votre historique montre comme utilisé.

---

## Installation (1 minute)

1. Téléchargez ce repo (bouton **Code → Download ZIP**, ou `git clone`).
2. Copiez le dossier `.claude/skills/trim-preloaded-context` dans le dossier `.claude/skills/` de **votre** projet (ou dans `~/.claude/skills/` pour l'avoir dans tous vos projets).
3. Ouvrez Claude Code dans votre projet et tapez :

```
/trim-preloaded-context
```

L'agent lance l'analyse et revient avec son rapport.

---

## Ce que le skill peut proposer

Tout passe par le `settings.json` de Claude Code :

- désactiver les connecteurs claude.ai (Slack, Gmail, Drive…) ou un serveur MCP précis ;
- retirer des tools que vous n'utilisez pas (Artifact, Workflow…) ;
- couper des skills jamais invoqués, ou les rendre invocables seulement par vous ;
- raccourcir votre `CLAUDE.md` et désactiver l'auto memory (`MEMORY.md`).

Vous choisissez où écrire les réglages : `.claude/settings.json` (partagé avec le repo) ou `.claude/settings.local.json` (perso).

---

## Licence

MIT.
