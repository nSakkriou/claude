# Workflow Claude Code — Prompts Templatés
> Basé sur l'article de Boris Tane : [How I Use Claude Code](https://boristane.com/blog/how-i-use-claude-code/)

---

## Principe fondamental

> **Ne jamais laisser Claude écrire du code avant d'avoir relu et approuvé un plan écrit.**

La séparation *planification → exécution* est la règle d'or de ce workflow. Elle évite le gaspillage de tokens, maintient le contrôle architectural et produit des résultats bien supérieurs à l'approche classique « prompt → fix → repeat ».

```
Research → Plan → Annotate (×1-6) → Todo List → Implement → Feedback & Iterate
```

---

## Phase 1 — Recherche (`research.md`)

### Objectif
Faire lire le code en profondeur à Claude **avant** toute action. Le résultat est un fichier `research.md` persistant qui sert de surface de revue : si la recherche est mauvaise, le plan sera mauvais, l'implémentation sera mauvaise.

> ⚠️ **Mots-clés à inclure systématiquement** : *"deeply"*, *"in great details"*, *"intricacies"*, *"go through everything"*. Sans eux, Claude survole les fichiers au lieu de les lire vraiment.

### Prompts templatés

**Compréhension générale d'un dossier/module :**
```
Lis [DOSSIER/MODULE] en profondeur, comprends comment il fonctionne
en détail, ce qu'il fait et toutes ses spécificités. Une fois que
c'est fait, rédige un rapport détaillé de tes apprentissages et
découvertes dans research.md.
```

**Analyse d'un système spécifique :**
```
Étudie [NOM DU SYSTÈME] en détail, comprends ses subtilités et
rédige un document research.md complet avec tout ce qu'il y a
à savoir sur le fonctionnement de [NOM DU SYSTÈME].
```

**Recherche de bugs :**
```
Parcours le flux [FONCTIONNALITÉ/FLOW] en profondeur et cherche
les bugs potentiels. Il y a forcément des bugs dans le système
car il arrive parfois que [SYMPTÔME OBSERVÉ]. Continue à explorer
le flux jusqu'à avoir trouvé tous les bugs, ne t'arrête pas avant.
Une fois terminé, rédige un rapport détaillé de tes découvertes
dans research.md.
```

---

## Phase 2 — Planification (`plan.md`)

### Objectif
Obtenir un plan d'implémentation détaillé dans un fichier `plan.md`, après avoir relu le `research.md`. Le plan doit inclure : approche, extraits de code, chemins de fichiers modifiés, considérations et compromis.

> 💡 **Astuce** : si vous avez une implémentation de référence dans un repo open source, copiez le code pertinent et demandez à Claude de s'en inspirer. Claude travaille beaucoup mieux avec une référence concrète qu'en concevant de zéro.

### Prompts templatés

**Nouvelle fonctionnalité :**
```
Je veux construire [NOM ET DESCRIPTION DE LA FONCTIONNALITÉ] qui
étend le système pour réaliser [OBJECTIF MÉTIER]. Rédige un document
plan.md détaillé expliquant comment implémenter cela. Inclus des
extraits de code.
```

**Refactoring / changement technique :**
```
[COMPORTEMENT ACTUEL] devrait [COMPORTEMENT CIBLE] à la place.
Rédige un plan.md détaillé pour y parvenir. Lis les fichiers
sources avant de proposer des changements, base le plan sur
le code réel du projet.
```

**Avec une implémentation de référence :**
```
Voici comment [PROJET OPEN SOURCE] implémente [FONCTIONNALITÉ] :
[COLLER LE CODE].
Rédige un plan.md expliquant comment nous pouvons adopter une
approche similaire dans notre codebase.
```

---

## Le Cycle d'Annotation

### Objectif
C'est la partie la plus distinctive du workflow. Après que Claude a écrit `plan.md`, vous l'ouvrez dans votre éditeur et **ajoutez des notes inline directement dans le document**. Claude est ensuite renvoyé au document pour intégrer vos corrections.

```
Claude écrit plan.md → Vous annotez dans l'éditeur → Claude met à jour → Satisfait ? → Non : recommencez (1 à 6 fois) → Oui : Todo list
```

> 🔑 **La note inline peut être aussi courte que deux mots** (*"not optional"*) ou aussi longue qu'un paragraphe entier. L'essentiel est de pointer précisément l'endroit dans le document où se trouve le problème.

**Exemples de notes inline à intégrer dans le plan :**
- `utilise drizzle:generate pour les migrations, pas du SQL brut` — connaissance domaine
- `non — ça doit être un PATCH, pas un PUT` — correction d'hypothèse
- `supprime cette section entièrement, on n'a pas besoin de cache ici` — rejet d'approche
- `c'est faux, restructure la section schéma en conséquence` — redirection complète

### Prompt pour renvoyer Claude sur le document

```
J'ai ajouté quelques notes dans le document, traite toutes les
notes et mets à jour le document en conséquence. N'implémente
pas encore.
```

> ⚠️ **"Don't implement yet"** est un garde-fou essentiel. Sans lui, Claude sautera au code dès qu'il estimera le plan suffisant.

---

## La Todo List

### Objectif
Avant l'implémentation, obtenir un découpage granulaire des tâches dans `plan.md`. Ce checklist sert de tracker de progression : Claude coche les items au fur et à mesure, permettant de savoir en un coup d'œil où en est la session (particulièrement utile pour les sessions de plusieurs heures).

### Prompt templated

```
Ajoute une todo list détaillée au plan, avec toutes les phases
et les tâches individuelles nécessaires pour compléter le plan.
N'implémente pas encore.
```

---

## Phase 3 — Implémentation

### Objectif
Lancer l'exécution complète du plan. À ce stade, toutes les décisions ont été prises et validées. L'implémentation doit être **mécanique, pas créative** : le travail créatif s'est fait durant les cycles d'annotation.

> 💡 **Personnalisez les contraintes techniques** selon votre stack : remplacez `typecheck` par `lint`, `test`, etc. selon votre projet.

### Prompt templated

```
Implémente tout. Quand tu as terminé une tâche ou une phase,
marque-la comme complétée dans le document plan. Ne t'arrête
pas avant que toutes les tâches et phases soient terminées.
N'ajoute pas de commentaires inutiles ni de jsdocs, n'utilise
pas de types any ou unknown. Lance le typecheck en continu pour
t'assurer que tu n'introduis pas de nouveaux problèmes.
```

**Décodage des instructions clés :**
| Instruction | Pourquoi |
|---|---|
| `Implémente tout` | Exécuter tout le plan, sans cherry-pick |
| `marque-la comme complétée` | Le plan est la source de vérité pour la progression |
| `ne t'arrête pas avant que tout soit terminé` | Pas de pause pour confirmation en cours de route |
| `pas de commentaires inutiles` | Garder le code propre |
| `pas de types any ou unknown` | Maintenir le typage strict |
| `lance le typecheck en continu` | Attraper les problèmes tôt, pas à la fin |

---

## Feedback pendant l'implémentation

### Objectif
Une fois Claude en train d'exécuter, votre rôle passe d'architecte à superviseur. Les corrections deviennent courtes et directes — Claude a le contexte complet du plan et de la session.

### Prompts de correction (exemples courts)

**Correction fonctionnelle :**
```
Tu n'as pas implémenté la fonction [NOM DE LA FONCTION].
```

**Correction de localisation :**
```
Tu as construit [COMPOSANT] dans [MAUVAIS ENDROIT] alors qu'il
devrait être dans [BON ENDROIT], déplace-le.
```

**Correction visuelle (frontend) :**
```
plus large
```
```
toujours rogné
```
```
il y a un écart de 2px entre [ÉLÉMENT A] et [ÉLÉMENT B]
```

**Référence à un existant :**
```
Ce [TABLEAU/PAGE/COMPOSANT] doit ressembler exactement à
[RÉFÉRENCE EXISTANTE], même [en-tête / pagination / densité
des lignes / ...].
```

**Après un revert git :**
```
J'ai tout annulé. Maintenant je veux juste [UNE SEULE CHOSE
PRÉCISE — RIEN D'AUTRE].
```

> 💡 **En cas de mauvaise direction** : ne pas patcher — revenir en arrière (`git revert`) et réduire le scope. Cibler une seule chose produit presque toujours de meilleurs résultats que corriger incrémentalement une mauvaise approche.

---

## Garder le contrôle (Steering)

### Objectif
Même en déléguant l'exécution, vous gardez la main sur **ce qui est construit**. Claude peut proposer des solutions techniquement correctes mais inadaptées au projet (sur-ingénierie, breaking change, complexité inutile).

### Prompts de pilotage fin

**Cherry-picking sur plusieurs propositions :**
```
Pour le premier point, [DÉCISION]. Pour le troisième, [DÉCISION].
Ignore les quatrième et cinquième, ça ne vaut pas la complexité.
```

**Réduction de scope :**
```
Retire [FONCTIONNALITÉ] du plan, je ne veux pas l'implémenter maintenant.
```

**Protection d'interfaces existantes :**
```
Les signatures de [FONCTION A], [FONCTION B] et [FONCTION C] ne
doivent pas changer. C'est l'appelant qui doit s'adapter, pas la librairie.
```

**Override de choix technique :**
```
Utilise [LIBRAIRIE/MÉTHODE/MODÈLE] plutôt que [CE QUE CLAUDE A CHOISI].
```

---

## Sessions longues (Single Long Sessions)

### Conseils

- Lancer la recherche, la planification et l'implémentation dans **une seule et longue session** plutôt que de les couper en sessions séparées.
- La compaction automatique du contexte de Claude Code préserve suffisamment de contexte pour continuer.
- Le fichier `plan.md` **survit à la compaction** avec une fidélité totale : c'est votre artefact persistant, pointez-y Claude à tout moment.

```
Voici le plan sur lequel nous travaillions : [contenu ou référence
à plan.md]. Continue là où on s'est arrêtés, la prochaine tâche
à compléter est [TÂCHE].
```

---

## Résumé en une phrase

> **Lire en profondeur → écrire un plan → annoter le plan jusqu'à ce qu'il soit bon → laisser Claude exécuter tout sans s'arrêter, en vérifiant les types en continu.**

## References : 
https://boristane.com/blog/how-i-use-claude-code/