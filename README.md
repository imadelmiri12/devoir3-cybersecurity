# 🔐 Devoir 3 : Implémentation et Comparaison des Architectures RAG
## Domaine : Cybersécurité — Détection d'Intrusions Réseau


---

## 📂 Structure du projet

```
devoir3 cybersecurity/
│
├── resultats/                        # Screenshots Gradio + graphiques
│   ├── comparison_chart.png          # Graphique comparatif ROUGE + Semantic Sim
│   ├── tsne_embeddings.png           # Visualisation t-SNE des embeddings
│   ├── baseline.png
│   ├── rag_classic.png
│   ├── rag_rerank.png
│   ├── rag_hybrid.png
│   ├── multi_hop.png
│   ├── graph_rag.png
│   ├── agentic_rag.png
│   └── metrics_table.png
│
├── cybersecurity_intrusion_data.csv  # Dataset Kaggle (9539 sessions réseau)
├── devoir3.ipynb                     # Notebook principal (30 cellules)
└── README.md                         # Ce fichier
```

---

## 📋 Description

Ce projet implémente et compare **7 architectures RAG** (Retrieval-Augmented Generation) appliquées à un dataset de cybersécurité réel. L'objectif est d'analyser les performances, limites et avantages de chaque architecture dans un contexte de détection d'intrusions réseau.

---

## 🤖 LLM utilisé

- **Modèle :** `TinyLlama/TinyLlama-1.1B-Chat-v1.0`
- **Via :** HuggingFace Transformers (100% local, sans API externe)
- **Raison :** Open-source, léger, compatible sans clé API

---

## 📊 Dataset

- **Source :** [Kaggle — Cybersecurity Intrusion Detection Dataset](https://www.kaggle.com)
- **Taille :** 9539 sessions réseau (200 utilisées pour le TP)
- **Features clés :** `protocol_type`, `failed_logins`, `encryption_used`, `ip_reputation_score`, `attack_detected`

---

## 🏗️ Architectures implémentées

| # | Architecture | Description |
|---|---|---|
| 1 | **Baseline (No RAG)** | LLM sans contexte |
| 2 | **RAG Classique** | FAISS + embeddings |
| 3 | **RAG Re-ranking** | Retrieval large + re-score |
| 4 | **RAG Hybride** | Dense (FAISS) + Sparse (TF-IDF) |
| 5 | **Multi-hop RAG** | 2 étapes de retrieval enchaînées |
| 6 | **Graph RAG** | Graphe d'entités cybersécurité |
| 7 | **Agentic RAG** | Agent autonome avec boucle de raisonnement |

---

## 📈 Résultats

| Architecture | ROUGE-1 | ROUGE-2 | ROUGE-L | Semantic Sim |
|---|---|---|---|---|
| baseline | 0.256 | 0.136 | 0.219 | 0.848 |
| **rag_classic** | **0.406** | **0.248** | **0.373** | **0.886** |
| rag_rerank | 0.386 | 0.225 | 0.337 | 0.798 |
| **rag_hybrid** | **0.406** | **0.248** | **0.373** | **0.886** |
| multi_hop | 0.296 | 0.162 | 0.255 | 0.666 |
| graph_rag | 0.406 | 0.227 | 0.366 | 0.871 |
| agentic_rag | 0.388 | 0.217 | 0.327 | 0.871 |

---

## 🏆 Analyse finale

- ✅ **Plus performante** : RAG Classic & RAG Hybrid — ROUGE-1 = 0.406
- ✅ **Plus robuste** : RAG Classic — stable sur toutes les questions
- ✅ **Plus adaptée au projet** : RAG Hybrid — TF-IDF capture les termes techniques (DES, TCP...) + FAISS capture la sémantique
- ⚠️ **Plus d'hallucinations** : Multi-hop RAG — Semantic Sim = 0.666

---

## 🚀 Installation & Utilisation

### 1. Cloner le repo
```bash
git clone https://github.com/[ton-username]/devoir3-cybersecurity.git
cd devoir3-cybersecurity
```

### 2. Installer les dépendances
```bash
pip install faiss-cpu sentence-transformers numpy scikit-learn gradio rouge-score nltk transformers torch
```

### 3. Lancer le notebook
```bash
jupyter notebook devoir3.ipynb
```

### 4. Interface Gradio
Exécuter toutes les cellules puis accéder à `http://127.0.0.1:7860`

---

## 🛠️ Technologies utilisées

- `faiss-cpu` — Index vectoriel pour retrieval dense
- `sentence-transformers` — Embeddings sémantiques (all-MiniLM-L6-v2)
- `scikit-learn` — TF-IDF pour retrieval sparse
- `transformers` — LLM local TinyLlama
- `gradio` — Interface interactive
- `rouge-score` — Métriques d'évaluation
- `matplotlib` + `sklearn` — Visualisation t-SNE

---

## 📌 Remarques

- ✅ Tout fonctionne **100% en local** sans connexion internet pendant l'inférence
