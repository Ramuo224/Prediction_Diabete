# 💉 Prédiction & Dépistage du Diabète (Machine Learning)

**Application interactive de Data Science et Machine Learning permettant d'évaluer le risque de diabète à partir de paramètres cliniques, développée dans le cadre du *UMEF AI Bootcamp* (GalsenAI Ambassador Program · Swiss UMEF University).**

👉 **[Tester l'application en ligne](https://predictiondiabete-fvnva6wsjtpydcgc7ujeww.streamlit.app/)** **

> ⚠️ **Avertissement :** Ce projet est un outil pédagogique de démonstration en intelligence artificielle. Il ne remplace en aucun cas un diagnostic ou un avis médical professionnel.

---

## 💡 Comment ça marche ?

L'application s'appuie sur un pipeline complet de Machine Learning entraîné sur 768 dossiers cliniques (*Pima Indians Diabetes*) pour aider au repérage précoce :

1. **Exploration visuelle des données :** Analyse interactive des facteurs déterminants (glycémie, IMC, âge, antécédents familiaux, insuline, tension artérielle) et des corrélations.
2. **Prédiction en direct :** L'utilisateur renseigne les mesures médicales via des curseurs simples et obtient instantanément une estimation de probabilité calculée par le modèle optimisé (`modele_diabete.joblib`).
3. **Gestion du seuil de décision :** Arbitrage pensé pour le dépistage médical afin de privilégier le **rappel (*recall*)** et limiter les faux négatifs (personnes à risque non détectées).

---

## 🔬 Démarche Data Science (`Diabete.ipynb`)

* **Nettoyage & Gestion des valeurs manquantes cachées :** Identification et remplacement des zéros physiologiquement impossibles (glycémie, tension, IMC, insuline) par `NaN`, suivis d'une imputation par la médiane intégrée au `Pipeline` Scikit-learn (sans fuite de données).
* **Gestion du déséquilibre de classes :** Utilisation de `class_weight="balanced"` et validation croisée stratifiée (`StratifiedKFold`, 5 plis) évaluée via le score **ROC-AUC**.
* **Comparaison de modèles :** Benchmark rigoureux entre un modèle de référence (`DummyClassifier`), une **Régression Logistique**, une **Forêt Aléatoire** (*Random Forest*) et un **Gradient Boosting**, complété par l'analyse d'importance des variables par permutation.

---

## 🛠️ Technologies utilisées

* **Langage & Interface Web :** Python, Streamlit
* **Machine Learning & Data :** Scikit-learn (`Pipeline`, `ColumnTransformer`), Pandas, NumPy, Joblib
* **Visualisation & Exploration :** Matplotlib, Seaborn, Jupyter Notebook

---

## 💻 Installer et lancer en local

```bash
# 1. Cloner le dépôt
git clone https://github.com
cd Prediction_Diabete

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Lancer l'application Streamlit
streamlit run app.py
```

---

## 🎓 Cadre du projet

* **Programme :** UMEF AI Bootcamp — GalsenAI Ambassador Program (Swiss UMEF University)
* **Auteur :** Oumar Keïta ([Ramuo224](https://github.com))

---

© 2026 Oumar Keïta — Tous droits réservés.

