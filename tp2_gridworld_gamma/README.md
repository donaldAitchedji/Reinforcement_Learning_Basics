# TP2 — GridWorld et le facteur γ
**Durée : 3h — Chapitre 3 (Sutton & Barto)**

Notebook associé : [`tp2_gridworld_gamma.ipynb`](./tp2_gridworld_gamma.ipynb)  
Les graphiques générés sont sauvegardés dans le dossier [`figures/`](./figures).

---

## 1. Objectif

Comprendre le rôle du facteur d'actualisation **γ** dans le calcul du retour, à travers
une grille 5×5 avec un but (+10), un piège (-10), des murs, et un coût de -1 par pas.

## 2. Lecture conseillée dans le livre

**Légende :** 🟢 à lire attentivement · 🟡 à survoler (lecture rapide, sans chercher à tout retenir) · ⚪ à ignorer pour ce TP

> Références : *Reinforcement Learning: An Introduction*, **2ᵉ édition (2018)** de Sutton & Barto
> (PDF gratuit sur le site de R. Sutton : `incompleteideas.net/book/the-book-2nd.html`).
> La numérotation des sections ci-dessous suit cette édition ; elle diffère de la 1ʳᵉ édition.

**Temps de lecture prévu : ≈ 2h (Chapitre 3)**

| Section | Priorité | Pourquoi / lien avec le TP |
|---|---|---|
| 3.1 The Agent–Environment Interface | 🟢 | États, actions, récompenses, dynamique : le cadre MDP de la grille |
| 3.2 Goals and Rewards | 🟢 | Pourquoi une récompense de -1 par pas pousse l'agent à finir vite |
| 3.3 Returns and Episodes | 🟢 | **Cœur du TP** : définition du retour Gₜ et du rôle de γ → `calcul_return` ; Questions 1 à 4 |
| 3.4 Unified Notation for Episodic and Continuing Tasks | 🟡 | Comprendre l'état terminal (but/piège) ; lecture rapide |
| 3.5 Policies and Value Functions | 🟢 | Définition de Vπ(s) → `update_Vπ` ; l'exemple « Gridworld » de cette section ressemble à tes heatmaps |
| 3.6 Optimal Policies and Optimal Value Functions | 🟡 | Prépare le TP3 ; ne cherche pas à tout retenir maintenant |
| 3.7 Optimality and Approximation | ⚪ | Hors programme |
| 3.8 Summary | 🟡 | Récapitulatif des notations |

> **Note :** l'estimation par Monte Carlo utilisée dans ce TP n'est présentée formellement qu'au
> chapitre 5 (section 5.1). Pour ce TP, il suffit de retenir l'idée : *V(s) est la moyenne des retours
> observés à chaque visite de s*. Tu y reviendras en détail pour le TP4.

---

## 3. Ce qu'il faut faire

- Calculer à la main le retour G₀ pour γ = 0, 0.5, 0.9, 0.99, 1.0 (avant de coder — sur papier, pour une trajectoire simple de ton choix).
- Estimer V^π par Monte Carlo (politique aléatoire uniforme, 5000 épisodes) pour chaque γ.
- Visualiser les 5 cartes de valeurs (heatmaps).

## 4. Fonctions à implémenter dans le notebook

| Fonction | Rôle |
|---|---|
| `Grille.calcul_return(dict_result, γ)` | Calcule le retour Gₜ = Rₜ₊₁ + γ·Gₜ₊₁ de chaque pas de l'épisode |
| `Grille.update_Vπ(dict_result)` | Moyenne incrémentale des retours observés pour chaque état visité |

⚠️ Piège classique sur `calcul_return` : bien indexer le retour du pas *suivant*
(`return[-i+1]`), pas celui qu'on est en train de calculer (`return[-i]`) — sinon γ n'a
aucun effet sur le résultat.

## 5. Livrable attendu

- 5 heatmaps des cartes de valeurs V(s) (une par γ) — générées automatiquement par le notebook.
- Les réponses aux questions ci-dessous.

---

## 6. Questions

### Question 1 — Calcul à la main
Pour une trajectoire simple partant de [4,0] et atteignant le but en 5 pas, calcule G₀ à
la main pour chaque γ ∈ {0, 0.5, 0.9, 0.99, 1.0}. Compare avec les valeurs estimées par le
notebook.

> **Réponse :**
>
>
>
>

### Question 2 — Expliquer γ sans dire "discount"
En observant les 5 heatmaps, explique avec tes propres mots ce que représente γ — sans
utiliser le mot "discount" (ou "actualisation").

> **Réponse :**
>
>
>
>

### Question 3 — Un robot avec batterie 100 steps : quel γ ?
Si le robot a une autonomie de 100 pas avant panne, quel γ choisirais-tu ? Justifie en
t'appuyant sur la notion d'horizon effectif (1/(1-γ)).

> **Réponse :**
>
>
>
>

### Question 4 — Pourquoi γ=0.99 et γ=1 échouent-ils sur cette grille ?
Observe les heatmaps pour γ=0.99 et γ=1 : que se passe-t-il autour du piège et du but ?
Explique le phénomène observé.

> **Réponse :**
>
>
>
>

---

## 7. Insight principal (3 lignes)

> **Réponse :**
>
>
>
