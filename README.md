<h1 align="center">Nourelhouda Louhichi</h1>

<p align="center">
  <b>Software Engineering Student · AI & Machine Learning · LLM Applications · Full-Stack Development</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ISSAT_Sousse-Software_Engineering-0A66C2?style=flat-square" alt="ISSAT Sousse"/>
  <img src="https://img.shields.io/badge/PFE_2027-Ouverte_aux_opportunit%C3%A9s-2EA44F?style=flat-square" alt="PFE 2027"/>
  <a href="https://www.linkedin.com/in/nourelhouda-louhichi-736857283"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/NOUR479"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

Étudiante en génie logiciel à l'**ISSAT Sousse (Tunisie)**. Je construis des applications intelligentes et des systèmes logiciels fiables, à l'intersection du **Deep Learning, de la Computer Vision, des applications LLM et du génie logiciel**. J'aime mener un projet de l'expérimentation et l'évaluation rigoureuse des modèles jusqu'à une application concrète et interactive.

| | |
|---|---|
| 🎓 **Formation** | Génie logiciel, ISSAT Sousse (Tunisie) |
| 🧠 **Domaines** | Machine Learning, Deep Learning, Computer Vision, séries temporelles, LLM, RAG |
| 💻 **Développement** | Python, C#/.NET, backend, API REST, applications full-stack |
| ✅ **Pratiques** | Évaluation de modèles, tests automatisés, reproductibilité, fiabilité logicielle |
| 🌍 **Langues** | Arabe tunisien, français, anglais |
| 🎯 **Recherche** | Stage de fin d'études (PFE) de 4 à 6 mois en IA, LLM ou génie logiciel, 2027 |

---

## 🚀 Projets

### Polyp Segmentation in Colonoscopy

![Computer Vision](https://img.shields.io/badge/Computer_Vision-5C3EE8?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square)

Prototype de recherche en deep learning réalisé avec **Ranim Rtimi**. Il compare la capacité de généralisation de trois architectures de segmentation sémantique pour les polypes colorectaux : entraînement sur **Kvasir-SEG**, évaluation sur des jeux de données externes.

- Entraînement et comparaison de **SegFormer (MiT-B2), U-Net et U-Net++ (ResNet-34)**.
- Évaluation sur CVC-ClinicDB, CVC-ColonDB et ETIS-Larib (non utilisés à l'entraînement), avec Dice, IoU, sensibilité, précision et intervalles de confiance bootstrap.
- Application **Gradio** : segmentation d'images et de vidéos, comparaison côte à côte des modèles.
- Export **ONNX** validé numériquement face à PyTorch (écart maximal d'environ 1e-4).

| Modèle (ETIS-Larib, 196 images) | Dice (IC 95 %) | IoU | FPS |
|---|---:|---:|---:|
| SegFormer-B2 | **0.738 (0.695-0.776)** | **0.649** | 58 |
| U-Net (ResNet-34) | 0.677 (0.628-0.726) | 0.608 | **92** |
| U-Net++ (ResNet-34) | 0.669 (0.618-0.716) | 0.590 | 48 |

**Résultat clé :** SegFormer obtient les meilleurs Dice et IoU en évaluation externe, U-Net est le plus rapide.

**Stack :** PyTorch, SegFormer, U-Net, ONNX Runtime, Gradio, OpenCV, Albumentations | [Dépôt](https://github.com/NOUR479/polyp-seg-main)

*Prototype à visée éducative et de recherche uniquement. Ce n'est pas un dispositif médical.*

---

### EduQuest Island

![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor_WASM-512BD4?style=flat-square&logo=blazor&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Tests](https://img.shields.io/badge/tests-181_passed-2EA44F?style=flat-square)

Jeu éducatif 3D pour enfants de 6 à 10 ans (maths, lecture, logique, sciences ; français, anglais, arabe avec support RTL), réalisé avec **Ranim Rtimi** pour la validation du module .NET. L'enfant explore une île 3D et résout des défis ; chaque réponse alimente un moteur d'apprentissage qui suit **33 compétences** et adapte la difficulté.

- Moteur d'apprentissage : maîtrise par **score Elo**, révisions espacées (**Leitner**), pratique entrelacée et difficulté adaptative.
- **Clean Architecture** avec modèle de domaine riche, jeu piloté côté serveur et règles d'architecture vérifiées par des tests.
- Espaces parent (tableau de bord, flux en direct via SignalR), enseignant (classes, devoirs) et administrateur (banque de questions, import CSV).
- Monde 3D entièrement procédural (Three.js), compagnon IA optionnel pour les indices, accessibilité (police dyslexie, contraste, mouvement réduit).
- Sécurité et vie privée : JWT, hachage PBKDF2, limitation de débit, export et suppression des données (RGPD).
- Qualité : **181 tests automatisés**, tests de mutation (Stryker.NET), CI GitHub Actions, observabilité OpenTelemetry, 11 Architecture Decision Records.

**Stack :** C# 14, .NET 10, ASP.NET Core, Blazor WebAssembly, EF Core, PostgreSQL, SignalR, OpenTelemetry, Three.js, Docker | [Dépôt](https://github.com/NOUR479/EduQuest-Island)

---

### Diabetes Readmission Prediction

![Machine Learning](https://img.shields.io/badge/Machine_Learning-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SHAP](https://img.shields.io/badge/Explicabilit%C3%A9-SHAP-8E44AD?style=flat-square)
![Healthcare](https://img.shields.io/badge/Donn%C3%A9es-Sant%C3%A9-E11D48?style=flat-square)

Étude de bout en bout de la réadmission à 30 jours de patients diabétiques (**101 766 hospitalisations, 130 hôpitaux américains**).

- Évaluation sans fuite de données (séparation par patient, sélection de modèle par validation croisée).
- Calibration des probabilités, intervalles de confiance bootstrap, decision curve analysis.
- Explicabilité (SHAP), analyse d'équité par sous-groupes, régression de la durée de séjour et segmentation K-Means.

**Stack :** scikit-learn, imbalanced-learn, SHAP, Pandas | [Dépôt](https://github.com/NOUR479/Projet-readmission-diabetiques-DataScience)

---

### GRU Temperature Forecasting

![Deep Learning](https://img.shields.io/badge/Deep_Learning-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Time Series](https://img.shields.io/badge/S%C3%A9ries_temporelles-0EA5E9?style=flat-square)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)

Prévision de température univariée avec un réseau **GRU** (TensorFlow/Keras).

- Fenêtre glissante de 30 pas, découpage chronologique train/test, normalisation MinMax.
- Modèle GRU(32) + Dense(1), évalué par MAE, MSE, RMSE et comparé à une baseline naïve.

**Stack :** TensorFlow/Keras, NumPy, Pandas, scikit-learn | [Dépôt](https://github.com/NOUR479/GRU-Deep-Learning)

---

### CodeGuardian AI

![LLM](https://img.shields.io/badge/LLM-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

Application de débogage Python basée sur l'API **Gemini** : diagnostics JSON structurés, explication des causes, corrections proposées et génération de tests pour les valider. Tableau de bord Streamlit avec export des rapports.

**Stack :** Python, Gemini API, Streamlit | [Dépôt](https://github.com/NOUR479/CodeGuardian)

---

### Autres projets

- 📱 **KidsCamp** : application Android (Kotlin, XML). [Dépôt](https://github.com/NOUR479/KidsCamp)
- 🔌 **Event Reservation API** : API REST de réservation d'événements (PHP). [Dépôt](https://github.com/NOUR479/event-reservation-api)
- 🛒 **My-Shop** : e-commerce full-stack (React, Node.js, PostgreSQL). [Dépôt](https://github.com/NOUR479/My-Shop)

---

## 🛠️ Compétences

| Domaine | Technologies |
|---|---|
| **Langages** | <img src="https://skillicons.dev/icons?i=py,cs,java,kotlin,js,ts,php" height="32" alt="Langages"/> |
| **IA et data** | <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv,pandas,numpy" height="32" alt="IA"/> <br/> Machine Learning, Deep Learning, Computer Vision, séries temporelles, LLM, RAG (bases), ONNX, Gemini API, évaluation de modèles |
| **.NET** | <img src="https://skillicons.dev/icons?i=dotnet,cs,blazor,visualstudio" height="32" alt=".NET"/> <br/> ASP.NET Core, Blazor WebAssembly, Entity Framework Core, SignalR, xUnit, Clean Architecture |
| **Web et backend** | <img src="https://skillicons.dev/icons?i=react,nodejs,postgres,sqlite" height="32" alt="Web"/> <br/> API REST, JWT, Streamlit, Three.js |
| **Mobile** | <img src="https://skillicons.dev/icons?i=kotlin,androidstudio" height="32" alt="Mobile"/> |
| **Outils et pratiques** | <img src="https://skillicons.dev/icons?i=git,github,githubactions,docker,vscode" height="32" alt="Outils"/> <br/> OpenTelemetry, tests automatisés, tests de mutation, Jupyter, Google Colab, CUDA |

---

## 🎯 Objectifs

- Concevoir des applications d'IA utiles, qui répondent à de vrais problèmes.
- Approfondir les systèmes basés sur les LLM et le RAG.
- Écrire du code maintenable, testé et reproductible.
- Rejoindre un stage PFE sur des projets d'IA ou de génie logiciel ambitieux.

---

## 📫 Contact

<a href="https://www.linkedin.com/in/nourelhouda-louhichi-736857283"><img src="https://img.shields.io/badge/LinkedIn-Nourelhouda_Louhichi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://github.com/NOUR479"><img src="https://img.shields.io/badge/GitHub-NOUR479-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
