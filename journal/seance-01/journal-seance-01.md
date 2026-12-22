# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | **[À COMPLÉTER]** |
| **Nom et prénom** | **[À COMPLÉTER]** |
| **Date** | 22/12/2026 |
| **Durée réelle** | **[À COMPLÉTER à la fin]** |
| **Dépôt public** | https://github.com/MiojoroPro/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | **[À COMPLÉTER à la fin]** |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 07:33 | 1 | `liste.html` complété, 4 équipements dans le tableau | Balises de structure confondues : `tr`, `head` et `body` à la place de `nav`, `header` et `main` | Explications puis corrections de l'IA, reportées dans le fichier |
| 07:47 | 2 | `formulaire.html` : attributs `name` et `type` complétés, 4 options ajoutées | **[À COMPLÉTER]** | **[À COMPLÉTER]** |
| 07:51 | 3 | Bootstrap ajouté à `liste.html` : navigation, tableau, pastilles, boutons, pied de page | **[À COMPLÉTER]** | **[À COMPLÉTER]** |
| 07:58 | 4 | Test responsive à 360, 768 et 1280 px ; captures de la liste et du formulaire | À 360 px, le tableau est plus large que la zone visible | `.table-responsive` confine le défilement horizontal au tableau sans élargir la page |
| | 5 | | | |
| | 6 | | | |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : **[À COMPLÉTER avec vos mots : à quoi sert `meta viewport` ? Que contient `thead`, et que contient `tbody` ?]**

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : **[À COMPLÉTER avec vos mots : `id` est relié à quoi ? `name` est envoyé où ?]**

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : Elle est repliée sous 992 px et s'affiche à partir de 992 px. La classe `navbar-expand-lg` utilise le breakpoint `lg` de Bootstrap.

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : mise en place
- **Essai seul avant le prompt** (durée, résultat) : j'ai lancé `mkdir -p` avec deux dossiers dans PowerShell, la commande a échoué
- **Prompt envoyé** : le message d'erreur de `mkdir`, collé tel quel
- **Réponse retenue** (résumé) : dans PowerShell, séparer les dossiers par des virgules ; `ni` crée des fichiers vides. L'IA a aussi donné les commandes Git du premier envoi.
- **Réponse rejetée ou modifiée**, avec la raison : **[À COMPLÉTER]**
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : `tree /F` affiche la structure demandée, puis `git push` réussi
- **Apprentissage** (une phrase, avec vos mots) : **[À COMPLÉTER]**

### Échange n° 2

- **Partie / niveau** : partie 1, niveau 1
- **Essai seul avant le prompt** (durée, résultat) : **[À COMPLÉTER : durée réelle]**, j'avais mis `<tr>` autour du menu, puis `<head>` et `<body>` à la place de `<header>` et `<main>`
- **Prompt envoyé** : « je sais pas quoi mettre », « qu'est qui manque », « corrige toi même », puis « donne les equipement complète le fichier vous même », avec mon code
- **Réponse retenue** (résumé) : rôle des 4 balises de structure, puis correction de `header`, `nav`, `main` et du lien « Voir ». L'IA a aussi fourni les 3 lignes d'équipements.
- **Réponse rejetée ou modifiée**, avec la raison : **[À COMPLÉTER]**
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : **[À COMPLÉTER]**
- **Apprentissage** (une phrase, avec vos mots) : **[À COMPLÉTER]**

### Échange n° 3

- **Partie / niveau** : partie 2, niveau 1
- **Essai seul avant le prompt** (durée, résultat) : **[À COMPLÉTER]**
- **Prompt envoyé** : « est ce que tu peux le faire pour moi », puis « est ce ok pour la partie 2 », avec mon code
- **Réponse retenue** (résumé) : l'IA a refusé de faire le TP à ma place, mais a donné les valeurs des attributs `type` et la règle pour `name`. À la relecture, elle a signalé que le `<title>` était resté celui de la liste.
- **Réponse rejetée ou modifiée**, avec la raison : **[À COMPLÉTER]**
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : **[À COMPLÉTER]**
- **Apprentissage** (une phrase, avec vos mots) : **[À COMPLÉTER]**

### Échange n° 4

- **Partie / niveau** : partie 3, niveau 2
- **Essai seul avant le prompt** (durée, résultat) : **[À COMPLÉTER]**
- **Prompt envoyé** : demande de relecture de `liste.html` avec Bootstrap
- **Réponse retenue** (résumé) : l'IA avait donné la liste des classes par balise et le code d'une pastille. À la relecture, elle a conseillé de faire pointer la marque vers `index.html`.
- **Réponse rejetée ou modifiée**, avec la raison : **[À COMPLÉTER : origine de la navigation, de `scope`, de `align-middle` et des attributs `aria`]**
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : **[À COMPLÉTER]**
- **Apprentissage** (une phrase, avec vos mots) : **[À COMPLÉTER]**

### Échange n° 5

- **Partie / niveau** : journal
- **Essai seul avant le prompt** (durée, résultat) : aucun
- **Prompt envoyé** : « je sais pas comment mettre à jour le journal fait le pour moi », puis « donne en entier »
- **Réponse retenue** (résumé) : l'IA a rempli les faits tirés de nos échanges et laissé mes réponses personnelles à compléter
- **Réponse rejetée ou modifiée**, avec la raison : **[À COMPLÉTER]**
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : **[À COMPLÉTER : relecture de chaque ligne]**
- **Apprentissage** (une phrase, avec vos mots) : **[À COMPLÉTER]**

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| `mkdir : Impossible de trouver un paramètre positionnel` | PowerShell n'accepte pas plusieurs dossiers séparés par des espaces | Séparer les dossiers par des virgules | **[À COMPLÉTER]** |
| Titre et menu placés dans un second `<head>` | Confusion entre `<head>` et `<header>` | Remplacé par `<header>` | **[À COMPLÉTER]** |
| Validateur W3C : `503 Service Unavailable` | Serveur du validateur indisponible | **[À COMPLÉTER]** | **[À COMPLÉTER]** |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :
- **Démarche suivie** :
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> 

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> 

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> 

**4. Différence entre `container` et `container-fluid`**

> 

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> 

**6. Intérêt et coût d'un framework CSS**

> 

---

## 7. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur
- [ ] Numéro ETU renseigné en tête de journal
- [ ] Journal placé dans `journal/seance-01/` du dépôt public
- [x] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
