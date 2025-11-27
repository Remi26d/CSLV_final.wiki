# 📦 3. Parts Required

## 🧩 Microcontrôleur

### **Arduino UNO R4 WiFi**

<a href="https://store.arduino.cc/products/uno-r4-wifi"> <img src="https://store.arduino.cc/cdn/shop/products/ABX00087\_02.iso\_1.jpg?v=1688053576" width="260"> </a>

Utilisé pour lire les capteurs, gérer le keypad, communiquer via MQTT et piloter le buzzer.

## ❤️ Capteurs santé

### **1\. Joy-IT – Capteur de fréquence cardiaque analogique**

<a href="https://joy-it.net/en/products/SEN-HRM"> <img src="https://joy-it.net/files/files/Produkte/SEN-HRM/SEN-HRM\_01.jpg" width="220"> </a>

Permet une mesure simple du pouls en analogique.

### **2\. DFRobot MAX30102 – Oxymètre / Capteur de FC**

<a href="https://www.dfrobot.com/product-1559.html"> <img src="https://dfimg.dfrobot.com/nobody/wiki/dfrobot\_image/DFRobot\_MEAS30102\_02.jpg" width="220"> </a>

Mesure la SpO₂ et la fréquence cardiaque via I2C. Utilisé conjointement avec le Joy-IT pour stabiliser la mesure.

### **3\. Capteur de température**

<a href="https://store.arduino.cc/products/temperature-sensor-module"> <img src="https://docs.arduino.cc/static/522469fdc4e7fcc8c3fb83f4acd560f0/AC\_HO\_Large.png" width="220"> </a>

Ajoute une mesure supplémentaire affichée dans le dashboard Node-RED.

## ⌨️ Interface utilisateur

### **Keypad 4×4**

<a href="https://www.adafruit.com/product/3845"> <img src="https://cdn-shop.adafruit.com/970x728/3845-00.jpg" width="220"> </a>

Permet de lancer, arrêter et réinitialiser la séance, ainsi que de gérer les profils.

## 🔔 Actionneur

### **Buzzer actif**

<a href="https://www.dfrobot.com/product-1132.html"> <img src="https://dfimg.dfrobot.com/nobody/image/sku/DFR0032/DFR0032.jpg" width="220"> </a>

Déclenche une alerte lors d’un dépassement de zone maximale. Peut être activé localement ou via MQTT.

## 🔧 Éléments de connexion

### **Breadboard & Câbles Dupont**

<img src="https://store.arduino.cc/cdn/shop/files/ABX00087_00.front_1000x750.jpg?v=1749566714" width="260">

Support de prototypage permettant de connecter proprement les capteurs et modules.

## 📚 Librairies (PlatformIO)

_(Sans explication ni installation, conformément aux consignes.)_

-   `WiFiS3`
-   `PubSubClient`
-   `Wire`
-   `DFRobot_BloodOxygen_S`
-   librairies du keypad & buzzer