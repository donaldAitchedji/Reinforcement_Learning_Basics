# TP3 — Policy Iteration vs Value Iteration
**Durée : 3h30 — Chapitre 4 (Sutton & Barto)**

Notebook associé : [`tp3_policy_value_iteration.ipynb`](./tp3_policy_value_iteration.ipynb)  
Les graphiques générés sont sauvegardés dans le dossier [`figures/`](./figures).

---

## 1. Objectif

Résoudre exactement le GridWorld du TP2 par programmation dynamique (modèle connu), avec
deux algorithmes : **Policy Iteration** (PI) et **Value Iteration** (VI), et comparer leur
comportement.

## 2. Lecture conseillée dans le livre

**Légende :** 🟢 à lire attentivement · 🟡 à survoler (lecture rapide, sans chercher à tout retenir) · ⚪ à ignorer pour ce TP

> Références : *Reinforcement Learning: An Introduction*, **2ᵉ édition (2018)** de Sutton & Barto
> (PDF gratuit sur le site de R. Sutton : `incompleteideas.net/book/the-book-2nd.html`).
> La numérotation des sections ci-dessous suit cette édition ; elle diffère de la 1ʳᵉ édition.

**Temps de lecture prévu : ≈ 2h (Chapitre 4)**

**Avant de commencer, relis rapidement** (chapitre 3) : l'équation de Bellman pour vπ (section 3.5) et
l'équation d'optimalité de Bellman pour v* (section 3.6). Les algorithmes du chapitre 4 ne sont que
ces équations transformées en règles de mise à jour.

| Section | Priorité | Pourquoi / lien avec le TP |
|---|---|---|
| 4.1 Policy Evaluation (Prediction) | 🟢 | Évaluation itérative → `policy_evaluation` ; regarde l'exemple de la grille et l'encadré de l'algorithme |
| 4.2 Policy Improvement | 🟢 | Théorème d'amélioration de politique → `greedy`, `policy_improvement` ; Question 1 |
| 4.3 Policy Iteration | 🟢 | Algorithme complet (encadré) ; l'exemple « Jack's Car Rental » est facultatif |
| 4.4 Value Iteration | 🟢 | → `VI` ; l'exemple « Gambler's Problem » est facultatif |
| 4.5 Asynchronous Dynamic Programming | ⚪ | Variante avancée |
| 4.6 Generalized Policy Iteration | 🟡 | Idée clé : PI et VI sont deux façons d'entrelacer évaluation et amélioration ; aide pour les Questions 1 et 2 |
| 4.7 Efficiency of Dynamic Programming | 🟡 | Aide pour la Question 3 (limites de la méthode) |
| 4.8 Summary | 🟡 | Récapitulatif |

---

## 3. Ce qu'il faut faire

- Implémenter `policy_evaluation` + `policy_improvement`.
- Boucler jusqu'à convergence (Policy Iteration complet).
- Tester γ = 0.5, 0.9, 0.99.
- Implémenter Value Iteration et comparer avec Policy Iteration.

## 4. Fonctions à implémenter dans le notebook

| Fonction | Rôle |
|---|---|
| `policy_evaluation(gamma, g, policy)` | Balayage synchrone : calcule Vπ exactement pour une politique donnée |
| `greedy(actions, g, state_agent)` | Renvoie la (les) action(s) optimale(s) selon V |
| `policy_improvement(g, policy)` | Rend la politique gloutonne par rapport à V ; indique si elle était déjà stable |
| `VI(gamma, g)` | Balayage direct par l'équation d'optimalité de Bellman (max sur les actions) |

⚠️ Points d'attention :
- Tester `delta > eps` (pas l'inverse !).
- Toujours repartir d'une **vraie copie** de V à chaque balayage (ne pas mélanger anciennes/nouvelles valeurs dans le même balayage).
- Pour `policy_improvement`, comparer l'**ensemble** des actions optimales à l'ancien pour juger la stabilité — pas un tirage aléatoire.

## 5. Livrable attendu

- 5 à 7 frames montrant la convergence de `policy_evaluation` (une politique aléatoire, γ=0.9) — générées automatiquement par le notebook.
- Un tableau comparatif PI vs VI (à compléter toi-même ci-dessous).
- Les réponses aux questions ci-dessous.

---

## 6. Questions

### Question 1 — Pourquoi PI converge-t-il ?
Explique, à l'aide du théorème d'amélioration de politique, pourquoi la suite de
politiques produite par Policy Iteration converge nécessairement vers la politique
optimale.

> **Réponse :**
>
>
>
>

### Question 2 — Quelle méthode fait moins de sweeps ?
D'après ton expérience (nombre d'itérations observé pour PI vs VI), quelle méthode
converge en moins de balayages complets de la grille ? Pourquoi ?

> **Réponse :**
>
>
>
>

### Question 3 — Limite de cette approche
Quelles sont les limites de la programmation dynamique (PI et VI) pour résoudre un
problème de RL en général ?

> **Réponse :**
>
>
>
>

### Question 4 — Tableau récapitulatif PI vs VI
Complète ce tableau à partir de tes observations.

| Caractéristique | Policy Iteration | Value Iteration |
|---|---|---|
| Politique de base à améliorer | | |
| Étape d'évaluation | | |
| Étape d'amélioration | | |
| Nombre de sweeps jusqu'à convergence | | |
| Politique finale | | |

---

## 7. Insight principal (3 lignes)

> **Réponse :**
>
>
>
