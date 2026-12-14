# TP4 — TD vs MC, puis Sarsa vs Q-learning
**Durée : 4h — Chapitres 5-6 (Sutton & Barto)**

Notebook associé : [`tp4_td_sarsa_qlearning.ipynb`](./tp4_td_sarsa_qlearning.ipynb)  
Les graphiques générés sont sauvegardés dans le dossier [`figures/`](./figures).

---

## 1. Objectif

Partie A : comparer **Monte Carlo** et **TD(0)** pour l'estimation de Vπ (sans modèle).
Partie B : comparer **Sarsa** (on-policy) et **Q-learning** (off-policy) sur un problème
de contrôle avec risque (Cliff Walking).

## 2. Lecture conseillée dans le livre

**Légende :** 🟢 à lire attentivement · 🟡 à survoler (lecture rapide, sans chercher à tout retenir) · ⚪ à ignorer pour ce TP

> Références : *Reinforcement Learning: An Introduction*, **2ᵉ édition (2018)** de Sutton & Barto
> (PDF gratuit sur le site de R. Sutton : `incompleteideas.net/book/the-book-2nd.html`).
> La numérotation des sections ci-dessous suit cette édition ; elle diffère de la 1ʳᵉ édition.

**Temps de lecture prévu : ≈ 4h (Chapitres 5 et 6)** — Chapitre 5 : ≈ 1h15 · Chapitre 6 : ≈ 2h45

### Chapitre 5 — Monte Carlo Methods (lecture ciblée)

| Section | Priorité | Pourquoi / lien avec le TP |
|---|---|---|
| 5.1 Monte Carlo Prediction | 🟢 | First-visit vs every-visit ; ton `update_Vπ_MC` est de type every-visit. L'exemple Blackjack est facultatif |
| 5.4 Monte Carlo Control without Exploring Starts | 🟡 | Explique les politiques ε-soft, utilisées dans `e_greedy` |
| 5.5 Off-policy Prediction via Importance Sampling | 🟡 | Lire **uniquement l'introduction** (définition on-policy / off-policy), utile pour les Questions 2 et 3 ; ignorer l'échantillonnage préférentiel |
| 5.6 Incremental Implementation | 🟡 | Mise à jour incrémentale, lien avec la moyenne incrémentale du TP1 |
| 5.2, 5.3 (MC pour les valeurs d'action, MC control) | 🟡 | Pas implémentés dans ce TP ; lecture rapide pour comparer avec le contrôle TD |
| 5.7 à 5.9 (off-policy MC control, importance sampling avancé) | ⚪ | Hors programme |
| 5.10 Summary | 🟡 | Récapitulatif |

### Chapitre 6 — Temporal-Difference Learning

| Section | Priorité | Pourquoi / lien avec le TP |
|---|---|---|
| 6.1 TD Prediction | 🟢 | Mise à jour TD(0) et notion de bootstrap → `update_Vπ_TD` ; Question 1 |
| 6.2 Advantages of TD Prediction Methods | 🟢 | Contient l'exemple **Random Walk** : c'est la Partie A du TP (courbes RMS MC vs TD) |
| 6.3 Optimality of TD(0) | 🟡 | Explique pourquoi TD converge plus vite ; aide pour la Question 1 |
| 6.4 Sarsa: On-policy TD Control | 🟢 | → `update_SARSA` ; Question 2 |
| 6.5 Q-learning: Off-policy TD Control | 🟢 | → `update_Q` ; contient l'exemple **Cliff Walking** : c'est la Partie B du TP ; Questions 2 et 3 |
| 6.6 Expected Sarsa | 🟡 | Extension naturelle de Sarsa/Q-learning ; bon sujet pour la semaine 5 (extension) |
| 6.7 Maximization Bias and Double Learning | ⚪ | Hors programme (à lire en semaine d'extension) |
| 6.8 Games, Afterstates, and Other Special Cases | ⚪ | Hors programme |
| 6.9 Summary | 🟡 | Récapitulatif |

---

## 3. Ce qu'il faut faire

### Partie A — Random Walk (1h30)
- 7 états en ligne, mouvement aléatoire, +1 si on atteint l'extrémité droite.
- Implémenter Monte Carlo et TD(0).
- 100 épisodes, α=0.1, 100 runs.
- Calculer la RMS error par rapport aux vraies valeurs.

### Partie B — Cliff Walking (2h)
- Grille 4×12 avec falaise (-100).
- Implémenter Sarsa et Q-learning.
- Mêmes hyperparamètres : α=0.5, γ=1.0, ε=0.1, 500 épisodes.

## 4. Fonctions à implémenter dans le notebook

**Partie A**

| Fonction | Rôle |
|---|---|
| `calcul_return(dict_result, γ)` | Retour Gₜ (même formule qu'au TP2) |
| `RMS(V_estimated_concerned, V_real_concerned)` | Erreur quadratique moyenne entre V estimé et V réel |
| `update_Vπ_MC(env, dict_result, α)` | Mise à jour Monte Carlo à α constant (every-visit) |
| `update_Vπ_TD(env, infos, γ, α)` | Mise à jour TD(0) : bootstrap sur l'estimation courante |

**Partie B**

| Fonction | Rôle |
|---|---|
| `e_greedy(env, policy, state, eps)` | Met à jour en place les probabilités ε-greedy d'un état, par rapport aux Q-valeurs courantes |
| `update_SARSA(env, agent, infos, policy, γ, α)` | Mise à jour on-policy (utilise l'action réellement choisie ensuite) |
| `update_Q(env, infos, γ, α)` | Mise à jour off-policy Q-learning (utilise le max sur les actions suivantes) |

⚠️ Point d'attention Cliff Walking : la récompense de -100 doit être lue **avant** de
renvoyer l'agent au point de départ, sinon la pénalité de la falaise n'est jamais reçue.

## 5. Livrable attendu

- Graphiques RMS error (MC vs TD, pour plusieurs α) — générés automatiquement.
- Graphique récompense par épisode (Sarsa vs Q-learning) — généré automatiquement.
- Les réponses aux questions ci-dessous.

---

## 6. Questions

### Question 1 — Pourquoi TD "bootstrap" fonctionne-t-il ?
Explique ce que signifie "bootstrap" pour TD(0), et pourquoi cela permet une convergence
plus rapide que Monte Carlo (observe le facteur observé sur tes courbes RMS).

> **Réponse :**
>
>
>
>

### Question 2 — Pourquoi Sarsa est-il plus prudent ?
En observant les courbes de récompense par épisode, explique pourquoi Sarsa apprend un
chemin plus "sûr" que Q-learning près de la falaise.

> **Réponse :**
>
>
>
>

### Question 3 — Pour un robot réel, lequel choisir ?
Un robot réel doit longer un couloir dangereux pendant qu'il apprend encore sa politique
(exploration active). Sarsa ou Q-learning ? Justifie.

> **Réponse :**
>
>
>
>

### Question 4 — Test final (à répondre sans notes)
1. Pourquoi greedy échoue-t-il sur les bandits (TP1) ?
2. Un robot avec une batterie de 200 pas : quel γ choisir (TP2) ?
3. Sarsa vs Q-learning pour un drone qui doit trouver le plus rapidement possible le
   chemin optimal : lequel choisir ?

> **Réponse 1 :**
>
>
> **Réponse 2 :**
>
>
> **Réponse 3 :**
>
>

---

## 7. Insight principal (3 lignes)

> **Réponse :**
>
>
>
