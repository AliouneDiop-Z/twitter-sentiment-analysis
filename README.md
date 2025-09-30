# twitter-sentiment-analysis
Classification automatique des tweets (positifs/négatifs) pour explorer la e-réputation et la satisfaction client.


# Analyse des sentiments sur Twitter – Projet DU Data Analytics (Paris 1 Panthéon-Sorbonne)

Ce projet a été réalisé dans le cadre du **Diplôme Universitaire Data Analytics** de l’Université Paris 1 Panthéon-Sorbonne.  
Il s’appuie sur le dataset **Sentiment140**, qui contient 1,6 million de tweets annotés automatiquement comme positifs ou négatifs.  

---

## 🎯 Sujet du projet

L’objectif de ce travail est de mettre en place une **analyse de sentiments** appliquée à des tweets.  
Cela consiste à déterminer automatiquement si un message exprime une opinion **positive** ou **négative**.  

L’analyse des sentiments est aujourd’hui une compétence essentielle pour les entreprises qui doivent suivre et comprendre ce que les clients expriment en ligne. Les réseaux sociaux comme Twitter sont des canaux privilégiés pour capter en temps réel :  

- Le **ressenti des utilisateurs** vis-à-vis d’un produit ou d’un service.  
- Les **tendances émergentes** dans un secteur donné.  
- La **réputation en ligne** d’une marque ou d’une organisation.  

Un tel projet peut donc être appliqué à des contextes variés :  
- **Marketing** : mesurer l’impact d’une campagne.  
- **Service client** : identifier rapidement les plaintes ou insatisfactions.  
- **Veille stratégique** : surveiller l’image d’une entreprise ou d’un concurrent.  

---

## 🛠️ Méthodologie

Le projet se déroule en plusieurs étapes :  

1. **Préparation et nettoyage des données** :  
   - Importation du dataset.  
   - Suppression des doublons, gestion des caractères spéciaux et des liens.  

2. **Exploration des données** :  
   - Analyse de la distribution des sentiments.  
   - Mise en avant des mots les plus fréquents selon la polarité.  
   - Visualisation par graphiques et nuages de mots.  

3. **Modélisation** :  
   - Transformation des tweets en représentations numériques (Bag of Words, TF-IDF).  
   - Entraînement de modèles supervisés (par exemple : **Logistic Regression**, **Naive Bayes**).  
   - Évaluation des performances avec des métriques standards (accuracy, precision, recall, F1-score).  

4. **Résultats** :  
   - Comparaison des modèles testés.  
   - Discussion sur les limites et pistes d’amélioration (par ex. utiliser des modèles de type deep learning comme LSTM ou BERT).  

---

## 📂 Organisation du projet

- `notebooks/analysis.ipynb` : Notebook principal contenant le code, les visualisations et les résultats.  
- `data/` : Dossier pour stocker les données téléchargées.  
- `README.md` : Présentation du projet.  
- `requirements.txt` : Liste des librairies nécessaires.  

---

## 🚀 Lancer le projet

1. **Télécharger le dataset Sentiment140** depuis ce lien :  
   [http://cs.stanford.edu/people/alecmgo/trainingandtestdata.zip](http://cs.stanford.edu/people/alecmgo/trainingandtestdata.zip)  

2. Extraire les fichiers dans le dossier `data/`.  

3. Installer les dépendances nécessaires (voir `requirements.txt`).  

4. Ouvrir le notebook et exécuter les cellules pour reproduire l’analyse.  

---

## 🔗 Ressources

- Dataset : [Sentiment140](http://cs.stanford.edu/people/alecmgo/trainingandtestdata.zip)  
- Documentation : [http://help.sentiment140.com/](http://help.sentiment140.com/)  

---

## 👩‍🎓 Auteur

Projet réalisé par Diop Alioune dans le cadre du **DU Data Analytics – Université Paris 1 Panthéon-Sorbonne**.  
