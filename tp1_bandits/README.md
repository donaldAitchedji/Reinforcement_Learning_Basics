# TP1 — Bandits à n bras
**Durée : 3h — Chapitres 1-2 (Sutton & Barto, *Reinforcement Learning: An Introduction*)**

Notebook associé : [`tp1_bandits.ipynb`](./tp1_bandits.ipynb)  
Les graphiques générés sont sauvegardés dans le dossier [`figures/`](./figures).

---

## 1. Objectif

Comprendre le dilemme **exploration / exploitation** en implémentant et comparant
plusieurs stratégies de sélection d'action sur un bandit à 10 bras à récompenses
gaussiennes : **greedy**, **ε-greedy**, **UCB**, et le **gradient bandit**.

## 2. Lecture conseillée dans le livre

**Légende :** 🟢 à lire attentivement · 🟡 à survoler (lecture rapide, sans chercher à tout retenir) · ⚪ à ignorer pour ce TP

> Références : *Reinforcement Learning: An Introduction*, **2ᵉ édition (2018)** de Sutton & Barto
> (PDF gratuit sur le site de R. Sutton : `incompleteideas.net/book/the-book-2nd.html`).
> La numérotation des sections ci-dessous suit cette édition ; elle diffère de la 1ʳᵉ édition.

**Temps de lecture prévu : ≈ 3h (Chapitres 1 et 2)**

### Chapitre 1 — Introduction (≈ 45 min)

| Section | Priorité | Pourquoi / lien avec le TP |
|---|---|---|
| 1.1 Reinforcement Learning | 🟢 | Le vocabulaire de base : agent, environnement, récompense |
| 1.3 Elements of Reinforcement Learning | 🟢 | Politique, signal de récompense, fonction de valeur : les éléments que tu retrouveras dans les 4 TPs |
| 1.5 An Extended Example: Tic-Tac-Toe | 🟡 | Première intuition « valeur + exploration » ; à lire s'il reste du temps |
| 1.2 Examples, 1.4 Limitations and Scope, 1.6 Summary | 🟡 | Culture générale, lecture rapide |
| 1.7 Early History of RL | ⚪ | Historique, inutile pour le TP |

### Chapitre 2 — Multi-armed Bandits (≈ 2h15)

| Section | Priorité | Pourquoi / lien avec le TP |
|---|---|---|
| 2.1 A k-armed Bandit Problem | 🟢 | Définit le problème et la valeur réelle q*(a) |
| 2.2 Action-value Methods | 🟢 | Greedy et ε-greedy → `greedy`, `e_greedy` ; Question 1 |
| 2.3 The 10-armed Testbed | 🟢 | C'est **exactement** l'expérience du TP ; regarde la figure comparant greedy et ε-greedy |
| 2.4 Incremental Implementation | 🟢 | Formule de la moyenne incrémentale → `update_Qa` |
| 2.5 Tracking a Nonstationary Problem | 🟡 | Utile pour la Question 2 (rôle de la stationnarité) |
| 2.6 Optimistic Initial Values | 🟡 | Piste pour la Question 3 (horizon court) |
| 2.7 Upper-Confidence-Bound Action Selection | 🟢 | → `ucb` ; Question 2 |
| 2.8 Gradient Bandit Algorithms | 🟢 | Softmax, préférences H(a), baseline → `update_Ha`, `selection_gradient` ; Question 4 |
| 2.9 Associative Search (Contextual Bandits) | ⚪ | Hors programme du TP |
| 2.10 Summary | 🟡 | La figure de comparaison paramétrique de tous les algorithmes aide pour la Question 2 et l'insight final |

---

## 3. Ce qu'il faut faire

- Bandit à 10 bras, récompenses gaussiennes.
- Tester : greedy, ε-greedy (ε=0.01 et ε=0.1), UCB (c=2), gradient (avec/sans baseline, α=0.1/0.4).
- 2000 pas × 2000 runs indépendants (bandits).

## 4. Fonctions à implémenter dans le notebook

| Fonction | Rôle |
|---|---|
| `update_Qa(tab_Qa, act_chosen, R_act_chosen)` | Moyenne incrémentale de Q(a) |
| `greedy(tab_Qa)` | Sélection gloutonne |
| `e_greedy(tab_Qa, eps)` | Sélection ε-greedy |
| `ucb(tab_Qa, t, c)` | Sélection UCB |
| `update_Ha(tab_Ha, act_chosen, R_act_chosen, R_mean, alpha)` | Mise à jour des préférences (gradient bandit) |
| `selection_gradient(tab_Ha)` | Tirage d'une action selon la politique softmax |

## 5. Livrable attendu

- 2 graphiques (reward moyen, % action optimale) comparant greedy / ε-greedy / UCB — **déjà généré automatiquement par le notebook une fois les fonctions complétées**.
- 2 graphiques similaires pour les 4 variantes du gradient bandit — idem.
- Les réponses aux questions ci-dessous (dans les zones prévues).

---

## 6. Questions

### Question 1 — Pourquoi greedy échoue-t-il ?
Observe le graphique de comparaison des méthodes. Explique pourquoi la méthode greedy
converge vite mais vers une solution potentiellement mauvaise.

> **Réponse :**
>
>
>
>

### Question 2 — UCB vs ε-greedy : qui gagne quand ?
Compare les deux stratégies sur les graphiques. Dans quelles conditions (horizon, taille
de l'espace d'actions, stationnarité de l'environnement) chacune est-elle préférable ?

> **Réponse :**
>
>
>
>

### Question 3 — Avec seulement 100 pas, que faire ?
Si le budget total est de 100 pas au lieu de 2000, quelle stratégie / quel réglage
choisirais-tu ? Justifie.

> **Réponse :**
>
>
>
>

### Question 4 — Gradient bandit : rôle de la baseline
Compare les 4 courbes du gradient bandit (avec/sans baseline, α=0.1/0.4). Quel est le
rôle de la baseline $\\bar{R_t}$ dans la règle de mise à jour ? Que se passe-t-il sans elle ?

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
