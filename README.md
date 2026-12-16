# 🌿 PlantDisease AI

Détection et classification des maladies des plantes à partir d'images de feuilles,
avec comparaison de trois CNN : **Custom CNN**, **MobileNetV2** et **EfficientNetB2**.

## 🎯 Objectif
Classer une image de feuille parmi **15 classes** (tomate, pomme de terre, poivron — saines ou malades).

## 🛠️ Outils
Python · TensorFlow/Keras · Google Colab · Kaggle (PlantVillage) · VS Code · Streamlit

## 📁 Structure
```
notebooks/   → notebooks Colab (une étape = un notebook)
models/      → modèles entraînés (.keras, non versionnés)
evaluation/  → métriques, matrices de confusion, courbes
reports/     → figures et rapport
app/         → application Streamlit
```

## 📈 Progression
- - [x] Étape 1 — Téléchargement et vérification du dataset
- [x] Étape 2 — Exploration des données (EDA)
- [ ] Étape 3 — Split train/validation/test et prétraitement
- [ ] Étape 5 — Custom CNN
- [ ] Étape 6 — MobileNetV2
- [ ] Étape 7 — EfficientNetB2
- [ ] Étape 8 — Évaluation et comparaison
- [ ] Étape 9 — Application Streamlit
- [ ] Étape 10 — Tests terrain et documentation

## 📊 Dataset
PlantVillage (sous-ensemble 15 classes) — Kaggle : `emmarex/plantdisease`.
Le dataset n'est pas inclus dans le dépôt (trop volumineux).