# 📦 3. Parts Required

## 🧩 Microcontrôleur

### **Arduino UNO R4 WiFi**

<img src="https://m.media-amazon.com/images/I/614tXIQWSRL.\_AC\_UF1000,1000\_QL80\_.jpg" width="250">

Utilisé pour lire les capteurs, gérer le keypad, communiquer via MQTT et piloter le buzzer.

## ❤️ Capteurs santé

### **1\. Joy-IT – Capteur de fréquence cardiaque analogique**

<img src="https://joy-it.net/files/files/Produkte/SEN-KY039HS/KY-039-01g.png" width="250">

Permet une mesure simple du pouls en analogique.

### **2\. DFRobot MAX30102 – Oxymètre / Capteur de FC**

<img src="https://dfimg.dfrobot.com/enshop/SEN0518/SEN0518_Main_01.jpg" width="250">

Mesure la SpO₂ et la fréquence cardiaque via I2C. Utilisé conjointement avec le Joy-IT pour stabiliser la mesure.

## ⌨️ Interface utilisateur

### ADKeyboard 10 keys DFROBOT

<img src="https://cdn2.botland.store/img/art/inne/19550_1_kwadrat.jpg" width="250">

Permet de lancer, arrêter et réinitialiser la séance, ainsi que de gérer les profils.

## 🔔 Actionneur

### **Murata PKM22EPP-40**

<img src="https://res.cloudinary.com/rsc/image/upload/b_rgb:FFFFFF,c_pad,dpr_1.0,f_auto,q_auto,w_700/c_pad,w_700/F5168252-02" width="250">

Déclenche une alerte lors d’un dépassement de zone maximale. Peut être activé localement ou via MQTT.

## 🔧 Éléments de connexion

### **MB102 Zhong YI Electronic**

<img src="https://fluxworkshop.com/cdn/shop/products/98c01e29-1cae-4c28-842a-202d35c043dd_2048x.jpg?v=1611601152" width="250">

Support de prototypage permettant de connecter proprement les capteurs et modules et évidemment les fils.

## 📚 Librairies (PlatformIO)

_(Sans explication ni installation, conformément aux consignes.)_

-   `WiFiS3`
-   `PubSubClient`
-   `Wire`
-   `DFRobot_BloodOxygen_S`
-   librairies du keypad & buzzer