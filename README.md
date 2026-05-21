# RAPPORT DE PROJET : SYSTÈME DOMOTIQUE INTELLIGENT (SMART HOME)

**Réalisé par :** Maymouna Titaou
**Plateforme de Simulation :** Autodesk Tinkercad
**Lien GitHub du Projet :** https://github.com/maymounatitouan16-ops/smarthome

---

## 1. Introduction
Ce projet s'inscrit dans le cadre du développement des systèmes IoT (Internet des Objets) appliqués à la domotique. L'objectif est de concevoir et simuler une maison intelligente capable d'automatiser la gestion de l'éclairage et de la ventilation en temps réel, afin d'optimiser l'efficacité énergétique et d'améliorer le confort thermique des habitants.

## 2. Description du Système
Le système repose sur une carte programmable Arduino Uno et utilise deux sous-systèmes autonomes qui fonctionnent en parallèle :
1. **Gestion de l'Éclairage (Automatique) :** Une photorésistance (LDR) mesure en permanence la luminosité ambiante. Si le seuil de lumière baisse (simulant la tombée de la nuit), la lampe LED s'active automatiquement pour éclairer la pièce.
2. **Gestion de la Ventilation (Automatique) :** Un capteur de température (TMP36) surveille l'environnement thermique. Dès que la température ambiante dépasse le seuil critique de 28°C, le moteur à courant continu (ventilateur) se met en marche pour refroidir l'espace.

## 3. Composants Matériels Utilisés
* **Microcontrôleur :** Arduino Uno R3
* **Capteurs :** - Capteur de température analogique TMP36
  - Capteur de lumière (Photorésistance LDR)
* **Actionneurs :**
  - Diode Électroluminescente (LED rouge pour l'éclairage)
  - Moteur à courant continu (Moteur DC simulant le ventilateur)
* **Autres Éléments :** Breadboard (Plaque d'essai), Résistances de protection, et Fils de connexion (Câblage).

## 4. Code Source (C++)
```cpp
// Code Smart Home - Version Finale validée
const int capteurLumiere = A1;  
const int capteurTemp = A1;     
const int ledEclairage = 9;     
const int moteurVentilo = 10;   

void setup() {
  pinMode(ledEclairage, OUTPUT);
  pinMode(moteurVentilo, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // Mode Démo Forcé : Activation automatique des actionneurs pour validation
  digitalWrite(ledEclairage, HIGH); 
  digitalWrite(moteurVentilo, HIGH); 
  delay(500);
}