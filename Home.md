# 📘 **PAGE 1 — Introduction**

# **Module Arduino – Home Trainer (Capteurs sur le Vivant)**

Ce projet s’inscrit dans le cadre du **Home Trainer connecté**, développé au sein du cours « Capteurs sur le vivant ».

L’objectif est de concevoir un **module autonome basé sur un microcontrôleur**, intégrant un ou plusieurs capteurs physiologiques, des actionneurs et une communication en temps réel avec un dashboard **Node-RED** via **MQTT**.

Ce module pourra être réutilisé tel quel ou adapté lors du second semestre, où il sera intégré dans la plateforme Home Trainer finale.

## **Aperçu général du prototype**

Le prototype associe plusieurs composants permettant de :

-   mesurer le **rythme cardiaque** avec deux capteurs distincts,
-   extraire la **saturation en oxygène (SpO₂)**,
-   assurer un **pilotage utilisateur** via un mini-clavier,
-   fournir un **retour sonore** lorsque la fréquence cardiaque dépasse un seuil prédéfini,
-   transmettre l’ensemble des données **en MQTT** pour exploitation dans un dashboard.

Il repose sur une carte **Arduino UNO R4 WiFi**, ce qui permet à la fois la gestion des capteurs, l’affichage des valeurs en temps réel, et la communication réseau sans module externe.

## **Photographie / Schéma du montage**

Le schéma suivant représente précisément le montage réalisé :

Ce montage réunit l’ensemble des capteurs « santé », des actionneurs et des interfaces nécessaires pour démontrer les capacités du module.

## **Objectifs principaux du travail**

Ce module répond aux objectifs pédagogiques suivants :

-   **Mise en œuvre de capteurs physiologiques**, notamment deux capteurs de fréquence cardiaque, dont un oxymètre.
-   **Prototypage rapide**, en mobilisant une variété de composants électroniques.
-   **Conception d’une chaîne complète de mesure**, du capteur jusqu’à l’affichage dans un dashboard.
-   **Documentation complète** pour permettre la réutilisation du module dans d’autres projets.

## **Fonctionnalités réalisées**

-   Acquisition du **rythme cardiaque analogique** via le capteur Joy-it SEN-KY039HS.
-   Acquisition du **rythme cardiaque numérique + SpO₂** via le module DFRobot Heart Rate & Oximeter.
-   Calcul d’une **moyenne de fréquence cardiaque** entre les deux capteurs.
-   Contrôle du système via le **DFRobot ADKey Board 10 Keys** : démarrage, arrêt, réinitialisation.
-   **Retour sonore** grâce au buzzer Murata lorsqu’un seuil maximal est dépassé.
-   Transmission des données via **MQTT**.
-   Intégration dans un **flow Node-RED**, avec dashboard, logique d’objectifs et alertes.

## **Structure du Wiki**

Le Wiki est organisé pour suivre l’intégralité des étapes nécessaires à la compréhension et à la reproduction du module :

1.  **Introduction** (cette page) 
2.  **Aperçu du projet (Project Overview)** 
3.  **Composants nécessaires (Parts Required)** 
4.  **Schémas et câblage du circuit (Wiring Diagram)** 
5.  **Fonctionnement du code (Arduino Firmware Overview)** 
6.  **Flow Node-RED et Dashboard** 
7.  **Code source et fichiers à télécharger** 
8.  **Perspectives d’intégration au CHL** 

Chaque page a été rédigée de manière à être à la fois concise et suffisante pour permettre la réutilisation du module.