# Passation : réorganisation de la bibliothèque de skills

État au 30 novembre 2026. Ce document résume le travail de rangement et d'enrichissement de la bibliothèque, pour qu'une autre personne ou un autre agent puisse reprendre sans relire l'historique.

## 1. Objectif

Transformer le dépôt en bibliothèque de skills **classée par thème**, utilisable par n'importe quel agent (Claude Code, Cursor, Codex, Grok Bot…), avec :

- les skills spécifiques à Experteam **mises de côté** dans un dossier à part ;
- les skills réellement utilisées au quotidien (Claude, autres agents, autres projets) **reprises dans le dépôt** ;
- une documentation qui explique comment en ajouter une.

Départ : 33 skills dans 6 catégories, dont `dev` (14) et `marketing` (10) qui mélangeaient plusieurs sujets. Arrivée : **73 skills dans 16 catégories**.

## 2. Décisions prises et pourquoi

| Décision | Pourquoi |
| --- | --- |
| **Deux niveaux seulement** : `skills/<catégorie>/<slug>/SKILL.md` | Le validateur, la CI et l'exemple d'installation du README reposent sur cette forme. Des sous-catégories auraient demandé de réécrire tout cela. |
| **Une catégorie par thème**, même avec une seule skill (`dev`, `projet`) | Un thème clair vaut mieux qu'un fourre-tout. Ajouter une catégorie ne coûte rien. |
| `dev` éclaté en `firebase/` (9), `ai/` (Genkit rejoint `llm-council`) et `dev/` (règles de code) | `dev` mélangeait trois sujets sans rapport. |
| `marketing` éclaté en `seo/`, `redaction/` et `marketing/` | SEO et rédaction sont des métiers distincts de la stratégie, de la mesure et de l'e-mailing. |
| **`experteam/`** contient `experteam-design` et `sx-note-de-frais-ligne` | `experteam-design` est la charte d'Experteam. `sx-note-de-frais-ligne` y est allée sur demande explicite. |
| `pptx-vers-presentation-interactive` **reste dans `design/`** | Sa méthode marche avec toute charte ; elle ne cite `experteam-design` que comme option de style. Un simple `git mv` suffit si l'avis change. |
| **Import limité aux licences ouvertes ou, à défaut, documentées** | On évite de redistribuer ce qui est explicitement réservé. Voir `NOTICE.md`. |
| Non reprises : `built-in-browser`, `chrome-browser`, `computer-use` | Licence « All rights reserved » Anthropic. |
| Non reprises : `docs`, `morning`, `import-memory` | Dépendent de fonctions de l'application Claude (`morning` est personnelle). |
| Skills sans licence identifiable **gardées**, signalées dans `NOTICE.md` | Même précédent que `substack-editor`. À retirer si l'éditeur l'exige : `figma-*`, `deep-research`, `google-workspace`, `supabase`, `wordpress-themes`, `linear`, `release-publisher`, `review`, `find-skills`. |
| Figma : seulement `skills/` du plugin 2.2.211 (17) + 2 skills synchronisées | `skills-figquery/` est une copie en double ; `workflow-skills/` n'est pas utilisé. |
| Skills de projets : **uniquement les génériques**, une seule version par skill | `git-commit`, `react-19` et `review` existaient en 7 à 16 copies. Les skills propres à un dépôt (`luci-all-in-saas`, `tournure`, `tm_designsystem`) n'ont pas été reprises. |
| `review` : frontmatter ajouté (`name`, `description`), corps inchangé | Le fichier source n'en avait pas, donc le validateur l'aurait refusé. |
| Instructions d'origine **conservées telles quelles** | Règle du README. Conséquence pour `linear`, voir plus bas. |
| Validateur : ignore les textes de licence (`LICENSE*`, `*-OFL.txt`) et les e-mails `@example.com/.org/.net` | Les polices de `canvas-design` portent les adresses publiques de leurs auteurs, et des exemples SQL de Supabase utilisent `user@example.com`. Ce ne sont pas des données personnelles. |

## 3. État actuel

### Ce qui marche
- 73 skills rangées en 16 catégories : `agents` (3), `ai` (6), `design` (4), `dev` (4), `documents` (5), `experteam` (2), `figma` (19), `firebase` (9), `git` (2), `marketing` (5), `projet` (1), `redaction` (2), `seo` (3), `supabase` (2), `video` (4), `wordpress` (2).
- L'arborescence et l'index du README sont synchronisés avec les dossiers.
- `CONTRIBUTING.md` (tableau des catégories), `NOTICE.md` (provenance) et la section « Ajouter une skill pour tous les agents » du README sont à jour.
- Le validateur ne signale plus qu'**une** erreur (voir ci-dessous). Aucune donnée personnelle n'a été importée.

### Ce qui reste
- **CI en échec** : `firebase-basics` contient des placeholders sans section « À personnaliser ». Erreur présente avant ce travail, non corrigée car hors périmètre.
- **`linear` est écrite pour Codex** : l'étape 0 utilise `codex mcp add`, et les noms d'outils (`create_issue`…) ne sont plus ceux du MCP Linear actuel (`save_issue`…). Conservée verbatim.
- **Liens cassés hérités** : `emails`, `ai-seo` et `video` pointent vers `../../tools/...` (dossier du dépôt d'origine `marketingskills`, absent ici).
- **`skills-perso.zip`** à la racine, déposé via l'interface GitHub (commit « Add files via upload ») : il contient 4 skills non intégrées (`ux-ui-glossary`, `figma-draw`, `design-system-ops`, `xolo-facture-objet-et-message-d-envoi`).
- **Poids** : le dossier `skills/` fait environ 13 Mo (`canvas-design` : 5,5 Mo, surtout des polices).
- **Linear** : l'espace Linear n'a aucune « agent skill ». Les conventions Linear de l'équipe sont dans des projets précis (`pspo`, `analyse-refonte-web`) et n'ont pas été transformées en skill.

## 4. Fichiers clés

| Fichier | Rôle |
| --- | --- |
| `README.md` | Arborescence (à jour à la main ou par script), **index généré** entre `<!-- skills-index:start/end -->`, installation, ajout d'une skill, réglages personnels. |
| `CONTRIBUTING.md` | Tableau des catégories, procédure détaillée, règles sur les données personnelles. |
| `NOTICE.md` | Provenance et licence de chaque lot de skills. À mettre à jour à chaque import. |
| `scripts/validate_skills.py` | Contrôle frontmatter, e-mails, secrets, placeholders, concordance de l'index. `--write-index` réécrit l'index. |
| `.github/workflows/validate-skills.yml` | Lance le validateur à chaque push et pull request. |
| `templates/SKILL.template.md` | Point de départ d'une nouvelle skill. |
| `.gitignore` | Exclut les réglages locaux (`*.local.md`, `voyages/*` de `montage-vlog`). |
| `skills/experteam/` | Skills propres à Experteam, à part des autres. |

## 5. Prochaines étapes

1. **Corriger `firebase-basics`** (ajouter la section « À personnaliser » ou retirer les placeholders) pour remettre la CI au vert.
2. **Trier `skills-perso.zip`** : décompresser dans un dossier vide, vérifier l'absence de données personnelles, ranger `ux-ui-glossary` et `design-system-ops` dans `design/`, `figma-draw` dans `figma/`, la skill de facturation dans une catégorie adaptée (ou `experteam/` si elle l'est), puis supprimer le zip.
3. **Décider du sort des skills sans licence** (voir tableau ci-dessus) et mettre `NOTICE.md` à jour.
4. **Adapter `linear` à Claude** (étape 0 et noms d'outils), ou la garder telle quelle pour Codex.
5. **Réparer ou retirer les liens `../../tools/...`** dans `emails`, `ai-seo` et `video`.
6. Option : créer une skill générique « import et liaison Linear ↔ GitHub » à partir des conventions des projets `pspo` et `analyse-refonte-web`, sans identifiants ni noms d'équipe.
7. Option : alléger le dépôt si le poids gêne (polices de `canvas-design`).

### Commandes utiles

```bash
pip install pyyaml
python3 scripts/validate_skills.py --write-index   # régénère l'index (échoue tant qu'une erreur subsiste : voir note)
python3 scripts/validate_skills.py                 # contrôle complet
```

Note : `--write-index` s'arrête à la première erreur de validation et n'écrit alors pas l'index. Tant que `firebase-basics` n'est pas corrigée, l'index se régénère en appelant directement `render_index` et `check_index(..., write=True)` du module.
