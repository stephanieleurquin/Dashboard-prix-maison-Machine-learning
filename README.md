# Dashboard-prix-maison-Machine-learning

# 🏠 Prédiction du Prix des Maisons - Dashboard Machine Learning

Ce projet est une **application Streamlit** pour prédire le prix des maisons en utilisant **XGBoost**.  
L’application permet de saisir les caractéristiques de plusieurs maisons, de visualiser les prédictions, et de télécharger les résultats.

---

## 📂 Structure des fichiers
machinelearning/
│
├─ house.csv # Données des maisons (surface, chambres, âge, etc.)
├─ trainml.py # Script pour entraîner le modèle XGBoost
├─ model_xgb.pkl # Modèle entraîné (généré après trainml.py)
├─ app.py # Application Streamlit (interface utilisateur)
└─ README.md # Ce fichier


---

## ⚙️ Prérequis

- **Python ≥ 3.10**  
- Bibliothèques Python nécessaires :
bash
pip install pandas numpy scikit-learn xgboost joblib streamlit plotly
##Entraîner le modèle

Avant de lancer l’application, exécuter trainml.py pour créer le modèle model_xgb.pkl :

cd "C:\Users\leurq\Desktop\machinelearning"
python trainml.py

Message attendu :

✅ Modèle XGBoost entraîné et sauvegardé dans model_xgb.pkl
Message attendu :

Assurez-vous que house.csv est présent dans le dossier.

##Lancer l’application Streamlit
python -m streamlit run app.py
Votre navigateur s’ouvrira automatiquement avec le dashboard.
Vous pourrez saisir plusieurs maisons, comparer les prix et exporter les résultats.

##Fonctionnalités du dashboard
Prédiction multi-maisons
Comparer jusqu’à 5 maisons simultanément
Saisir toutes les caractéristiques : surface, chambres, âge, quartier, garage, jardin, étages
Interaction : surface × âge
Visualisation interactive
Graphiques Plotly pour comparer les prix des maisons
Affichage dynamique des valeurs au survol
Export des résultats
Télécharger un fichier CSV contenant toutes les prédictions
Feature Importance
Visualisation des caractéristiques les plus importantes selon le modèle XGBoost
##Exemples de capture d’écran

Les images ci-dessous sont illustratives :

Interface principale :

Graphiques des prix estimés :

Export CSV :

##Déploiement en ligne

Vous pouvez déployer votre application facilement avec Streamlit Cloud ou Heroku :

Streamlit Cloud
Créez un compte sur Streamlit Cloud
Connectez votre dépôt GitHub contenant le projet
Définissez le fichier principal : app.py
Lancez le déploiement → votre dashboard sera accessible en ligne
Heroku (optionnel)
Installez Heroku CLI
Créez un fichier requirements.txt :
pandas
numpy
scikit-learn
xgboost
joblib
streamlit
plotly
##Créez un Procfile :
web: streamlit run app.py --server.port $PORT
Poussez sur Heroku → votre dashboard sera en ligne
##Conseils d’utilisation
Exécuter trainml.py avant chaque mise à jour des données
Ajouter des colonnes ou interactions dans house.csv pour améliorer la précision
Tester différentes combinaisons dans le dashboard pour explorer l’impact des variables


Auteur

Vanschoor Stéphanie 


```bash
pip install pandas numpy scikit-learn xgboost joblib streamlit plotly
