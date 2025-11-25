# Aperçu du Projet (Project Overview)

Cette page présente une vue d’ensemble du fonctionnement du module Arduino conçu pour le projet **Home Trainer – Capteurs sur le Vivant**. Elle permet de comprendre rapidement comment les différents composants interagissent, comment les mesures physiologiques sont traitées, et comment les données sont transmises vers l’interface Node-RED.

L’objectif est d’offrir une vision claire du rôle de chaque élément dans la chaîne complète :

**Capteurs → Arduino → MQTT → Node-RED → Dashboard → Feedback vers buzzer**.

## Diagramme fonctionnel général

Le fonctionnement global du système peut se résumer ainsi :

\[Capteur FC analogique KY039\]    →  
                                   \\
                                    → Traitement Arduino → MQTT → Dashboard Node-RED
                                   /
\[Capteur FC + SpO₂ DFRobot\]       →

\[ADKey 10 Keys\] → Commandes utilisateur (Start / Stop / Reset)

Node-RED → Analyse → Détection seuil FC → Renvoi MQTT → Buzzer

Ce schéma illustre les trois flux essentiels :

1.  **Acquisition des données physiologiques**
2.  **Interaction utilisateur**
3.  **Rétroaction (feedback) via le buzzer**

## Architecture globale du système

Le module repose sur trois couches principales, chacune assurant un rôle précis.

### 1. **Acquisition physiologique**

La carte Arduino collecte deux signaux distincts :

-   Le **Joy-it SEN-KY039HS** (capteur photopléthysmographique analogique)
-   Le **DFRobot Heart Rate & Oximeter V1.0.0** (capteur numérique I2C)

Le second capteur fournit également la **saturation en oxygène SpO₂**.

Les deux fréquences cardiaques sont ensuite :

-   filtrées,
-   stabilisées,
-   puis combinées pour produire une **fréquence cardiaque moyenne**, plus fiable et moins sensible au bruit.

### 2. **Contrôle et interaction utilisateur**

L’utilisateur interagit avec le système grâce au **DFRobot ADKey Board 10 Keys**, un clavier analogique à 10 touches sur une seule entrée analogique.

Dans notre implémentation, trois commandes sont utilisées :

-   **Start** – démarre un nouvel enregistrement
-   **Stop** – met en pause l’acquisition ou le suivi
-   **Reset** – réinitialise le timer, les compteurs, et les valeurs dans Node-RED

Ces commandes sont envoyées en MQTT sous forme d’événements.

### 3. **Communication réseau et dashboard**

L’Arduino UNO R4 WiFi transmet :

-   la fréquence cardiaque analogique,
-   la fréquence cardiaque oxymètre,
-   la SpO₂,
-   la fréquence cardiaque moyenne,
-   les commandes utilisateur,

vers **un broker MQTT (EMQX)**.

Node-RED reçoit ces données, les traite, et alimente un **dashboard**, qui met en avant :

-   la fréquence cardiaque actuelle,
-   la zone d’effort,
-   un timer d’entraînement,
-   les objectifs fixés (seuils),
-   les alertes.

Lorsqu’un seuil critique est dépassé, Node-RED renvoie une commande MQTT à l’Arduino, qui active le **buzzer Murata**.

## Vue d’ensemble des échanges MQTT

Donnée publiée par ArduinoDescription`homeTrainer/hr_ky`FC issue du capteur KY039`homeTrainer/hr_oxi`FC issue de l’oxymètre`homeTrainer/spo2`Saturation en oxygène`homeTrainer/hr_avg`Moyenne des deux FC`homeTrainer/key_event`Start / Stop / Reset

Donnée reçue par ArduinoRôle`homeTrainer/buzzer`Active/Désactive le buzzer

## Rôle du module dans le projet Home Trainer

Ce prototype constitue une **brique technologique autonome**, qui pourra être :

-   intégrée dans le Home Trainer final comme module de suivi physiologique,
-   exhibée comme démonstrateur au CHL pour montrer les compétences acquises,
-   réutilisée dans d’autres projets étudiant/capteurs IoT.

Il démontre :

-   la maîtrise de capteurs biomédicaux,
-   la communication sans fil via MQTT,
-   l’intégration dans un dashboard interactif,
-   la conception d’un feedback utilisateur.