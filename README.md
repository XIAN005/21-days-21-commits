# 21 jours, 21 commits

**Un défi Git de trois semaines : 20 minutes par jour, un vrai commit poussé sur GitHub.**

Un guide interactif, pas un cours théorique : chaque jour débloque un concept, les commandes essentielles et un exercice à faire dans son propre dépôt. La progression est enregistrée localement, et le jour suivant ne s'ouvre qu'une fois le commit du jour confirmé.

**[▶ Ouvrir le challenge](https://xian005.github.io/21-days-21-commits/)**

---

## Le principe

| | |
|---|---|
| **Durée** | 21 jours |
| **Rythme** | 20 minutes par jour |
| **Objectif** | 1 commit poussé chaque jour |
| **Dépôt de travail** | Un dépôt séparé, `git-journal` |
| **Progression** | Sauvegardée dans le navigateur (`localStorage`) |

Le défi est progressif. Chaque journée se débloque quand la précédente est validée : une case à cocher confirme que le commit a bien été fait et poussé. Impossible de sauter une étape sans le reconnaître.

## Les trois semaines

### Semaine 1 — Les bases (jours 1 à 7)

`init`, `status`, `add`, `commit`, `log`, `diff`, messages de commit, `restore`, `reset`, `--amend`, `.gitignore`. La semaine se termine par un mini-projet construit en cinq commits.

### Semaine 2 — Branches et historique (jours 8 à 14)

`branch`, `switch`, fusion, résolution de conflits, `stash`, `rebase` vs `merge`, `revert`, `reflog`. À la fin, tu sais réparer une erreur sans paniquer.

### Semaine 3 — GitHub et collaboration (jours 15 à 21)

`remote`, `push`, `pull`, `clone`, clés SSH, première Pull Request, issues et labels. Le boss final est le cycle complet que font les équipes au quotidien : issue → branche → commits → PR → merge → rétrospective.

## Fonctionnalités

- **21 fiches quotidiennes** : concept, commandes prêtes à copier, exercice concret.
- **Déblocage progressif** : un jour à la fois, avec preuve de commit.
- **Tableau de bord** : série en cours, jours validés, pourcentage, grille de contributions.
- **Rappel quotidien** : génération d'un fichier `.ics` à importer dans ton agenda.
- **Partage de progression** : texte prêt à publier avec ta série et ton avancement.
- **Cheat sheet Git & GitHub** : fiche de référence téléchargeable à la fin du challenge.
- **Thème clair / sombre** et remise à zéro de la progression.
- **Aucun compte, aucun serveur** : tout reste dans le navigateur.

## Utilisation

1. **Ouvre le guide** : [xian005.github.io/21-days-21-commits](https://xian005.github.io/21-days-21-commits/) ou `index.html` en local.
2. **Prépare le terrain** (jour 0) : installe Git, configure `user.name` et `user.email`, crée un dépôt public `git-journal` avec un `journal.md`.
3. **Fais le commit du jour** dans `git-journal`, pousse-le, puis reviens cocher la preuve dans le guide.
4. **Répète pendant 21 jours.** Un jour difficile ? Un commit dans `journal.md` suffit à garder la série.

> Ce dépôt contient le **guide** du challenge, pas ton journal. C'est pour ça qu'il tient en un seul commit : le travail quotidien se fait dans ton propre dépôt `git-journal`.

## Règles d'or

- Jamais deux jours de suite sans rien faire.
- Tout au terminal, pas d'interface graphique.
- Un commit = une idée, avec un message qu'un inconnu comprendrait.
- Casse des choses exprès dans un dépôt de test : c'est comme ça qu'on apprend `restore`, `reset` et `reflog`.

## Technique

| | |
|---|---|
| **Front** | HTML, CSS, JavaScript vanilla |
| **Persistance** | `localStorage` |
| **Build** | Aucun |
| **Backend** | Aucun |
| **Structure** | Un seul fichier `index.html` |

## Structure

```
21-days-21-commits/
├── index.html   # guide interactif complet
└── README.md
```

---

Un défi conçu et développé par [Xian (NCT)](https://github.com/XIAN005).
