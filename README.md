# Aristide Mibo Kapiley · Data Scientist

<table>
  <tr>
    <td width="150px">
      <img src="img/amk.jpg" width="120px" alt="Photo d'Aristide Mibo"/>
    </td>
    <td>
      <h3>Data Scientist junior · Machine Learning appliqué aux problèmes métier</h3>
      <p>Je construis des modèles évalués comme en production (découpage temporel, pas de fuite de données) et je traduis leurs résultats en coûts et en décisions.</p>
    </td>
  </tr>
</table>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aristide-mibo)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/aristidemibo)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aristidemibo)
[![IBM Data Science](https://img.shields.io/badge/IBM_Data_Science-Certifi%C3%A9-052FAD?style=for-the-badge&logo=ibm&logoColor=white)](https://coursera.org/verify/professional-cert/JTONOGXOPT6D)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:miboaristide@gmail.com)

---

## 🎓 Certification

**IBM Data Science Professional Certificate** (Coursera) · 12 cours validés

👉 **[Vérifier le certificat](https://coursera.org/verify/professional-cert/JTONOGXOPT6D)**

---

## Projet phare : détection de fraude mobile money

**[Voir le projet →](https://github.com/aristidemibo/detection_fraude_mobile_money)**

**Question métier :** un opérateur de mobile money peut-il détecter automatiquement les fraudes sans bloquer trop de clients honnêtes ?

Résultats sur les ~16 derniers jours de données, jamais vus à l'entraînement :

| Stratégie | Fraudes détectées | Montant fraudé intercepté | Transactions honnêtes signalées |
| :--- | :---: | :---: | :---: |
| Règle actuelle de l'entreprise | 0,3 % | 1 % | 0 % |
| **Gradient boosting + seuil optimisé par le coût** | **72 %** | **96 %** | 4,3 % |

➡️ Coût total de la fraude **divisé par ~24** (hypothèse : 1 000 par alerte injustifiée).

Ce que ce projet montre :
- **Découpage temporel** (60/20/20) : on prédit le futur à partir du passé, comme en production.
- **Aucune fuite de données** : seules les informations connues au moment de l'autorisation sont utilisées.
- **Esprit critique sur les données** : j'ai repéré que les variables de solde donnaient un score parfait (AP = 1,00) parce que le modèle retrouvait la règle du simulateur, et je les ai écartées.
- **Métriques adaptées au déséquilibre** (0,13 % de fraudes) : AP pour choisir le modèle, fonction de coût métier pour choisir le seuil.

`Python` `Pandas` `Scikit-Learn` `Gradient Boosting` `Matplotlib` `Seaborn`

---

## Autres projets

| Projet | Description | Outils |
| :--- | :--- | :--- |
| [🚀 Falcon 9 : atterrissage du premier étage](https://github.com/aristidemibo/Capstone-en-science-des-donn-es-appliqu-e) | Projet final du certificat IBM : collecte via API et web scraping, analyse exploratoire, cartes interactives, dashboard et classification pour prédire la réussite de l'atterrissage. | Python, SQL, Folium, Plotly Dash, Scikit-Learn |
| [🎗️ Cancer du sein](https://github.com/aristidemibo/cancer_project_prediction) | Classification de tumeurs (maligne / bénigne). | Python, Scikit-Learn |

---

## Compétences

- **Langages et données :** Python, SQL, Pandas, NumPy
- **Machine Learning :** Scikit-Learn, classification, gradient boosting, gestion du déséquilibre de classes, choix de seuil par le coût
- **Visualisation :** Matplotlib, Seaborn, Plotly
- **Outils :** Jupyter, Git, GitHub

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=postgresql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626.svg?style=for-the-badge&logo=Jupyter&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

---

## Statistiques GitHub

![Statistiques GitHub d'Aristide Mibo](https://github-readme-stats.vercel.app/api?username=aristidemibo&show_icons=true&theme=radical)

---

## Me contacter

Je suis ouvert aux opportunités de stage, d'alternance ou de poste en Data Science.

- 💼 **LinkedIn :** [linkedin.com/in/aristide-mibo](https://www.linkedin.com/in/aristide-mibo)
- 📧 **Email :** [miboaristide@gmail.com](mailto:miboaristide@gmail.com)
- 🏅 **Kaggle :** [kaggle.com/aristidemibo](https://www.kaggle.com/aristidemibo)
