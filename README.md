# Agent Solar BÉNIN

Agent IA autonome pour le déploiement du solaire au Bénin : Devis, Dimensionnement, Monitoring et Maintenance Prédictive.

![Statut](https://img.shields.io/badge/Statut-Soumis-brightgreen)
![Hackathon](https://img.shields.io/badge/Hackathon-AI%20Hackathon-blue)

## 1. Vision
Au Bénin, moins de 15% des ménages ont accès à une énergie stable. Le solaire est la solution, mais 3 freins majeurs bloquent : 
1. `Délai` : 3 à 7 jours pour un devis par un technicien.
2. `Coût` : Devis opaque, surdimensionné, pas adapté au budget local.
3. `Pannes` : Après installation, aucune surveillance. 80% des pannes sont vues 6 mois trop tard.

`Agent Solar BÉNIN` résout les 3 problèmes avec 1 seul agent IA.

## 2. Comment fonctionne Agent Solar BÉNIN

L'agent fonctionne en 3 modules. L'utilisateur n'a qu'à entrer son besoin 1 fois.

### Module 1 : Devis Solaires IA - Avant l'achat
Objectif : Générer un devis fiable en <2 min sans déplacement.

**Workflow :**
1. `Input` : L'utilisateur entre sur Streamlit : Ville, Budget FCFA, Surface toit m², Consommation kWh/mois, Type de toiture.
2. `Agent Météo` : Appelle l'API Splunk/OpenWeather pour récupérer l'irradiation GHI, la température, l'ensoleillement de la ville.
3. `Agent Dimensionnement` : Calcule avec Pandas/NumPy : 
    - Puissance crête kWc nécessaire
    - Nombre de panneaux, type de batterie Lithium/Plomb
    - Onduleur, régulateur, section de câble, structure
4. `Agent Prix Local` : Applique le référentiel prix Bénin 2026 : coût matériel Cotonou, main d'oeuvre, transport, TVA 18%, marge installateur.
5. `Agent Gemini` : Rédige 2 livrables : 
    - `Devis PDF Pro` : Pour l'installateur, avec détail technique.
    - `Note Client` : En français simple, pour expliquer au ménage le ROI et les économies.

**Output Module 1** : Devis PDF, ROI en années, Économies sur 25 ans, Schéma d'implantation.

### Module 2 : Moniteur SolarOps - Après l'achat
Objectif : Surveiller l'installation 24h/24 et détecter les pannes.

**Workflow :**
1. `Collecte Temps Réel` : Connexion Modbus/API à l'onduleur. Récupération : Production kW, Tension, Courant. 
    Connexion API Splunk pour : Irradiation, Poussière, Température module.
2. `Agent Performance` : Compare `Prod Réelle` vs `Prod Théorique`. Si écart >15% pendant 2h = Anomalie.
3. `Agent Diagnostic` : Classifie la panne via ML Scikit-learn :
    - `Code P1` : Encrassement/Poussière : Perte lente 10-30%
    - `Code P2` : Ombrage : Chute brutale à heure fixe
    - `Code P3` : Onduleur/String HS : Prod = 0
    - `Code P4` : Vol de panneau : Perte = X% de la puissance
4. `Agent Alerte` : Envoie notification WhatsApp/SMS/Email : "Alerte SolarOps: Perte 22% String 3. Nettoyage recommandé à Cotonou."
5. `Agent Rapport` : Gemini génère un rapport hebdo PDF : Santé système %, kWh produits, actions préventives.

**Output Module 2** : Dashboard temps réel, Alertes instantanées, Rapport maintenance.

### Module 3 : Agent Maintenance Prédictive
Objectif : Prédire la panne 7 à 30 jours avant qu'elle arrive.

**Workflow :**
1. `Agent Historique` : Stocke 6 mois de données dans InfluxDB.
2. `Agent ML` : Modèle de série temporelle Prophet/LSTM détecte la dérive de performance.
3. `Agent Prévision` : "Risque de défaillance onduleur dans 18 jours. Probabilité 87%. Action : Planifier contrôle."

**Output Module 3** : Calendrier de maintenance, Réduction 40% du coût d'intervention.

## 3. Architecture Technique
