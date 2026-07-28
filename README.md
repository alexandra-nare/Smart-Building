# 🏢 E-BUILT — EPF's Smart Building

**Projet bâtiment connecté — Transmission de l'information**
Année universitaire 2025/2026 — EPF Engineering School

> Dimensionnement et réalisation d'une chaîne de mesure intelligente pour le futur bâtiment connecté de l'EPF, conciliant **sécurité**, **efficacité énergétique** et **confort**.

## 👥 Équipe

- NDONGO Brayden Steven
- DIALLO Djeneba
- AKIN Melissa
- NARE Alexandra
- FAYAMA Afida

## 📖 Contexte

Face aux enjeux environnementaux, sociaux et sanitaires actuels, la domotique s'impose comme le pilier technologique des bâtiments connectés. Ce projet vise à traduire un cahier des charges couvrant les volets **sécurité**, **gestion énergétique** et **confort** en une solution technique intégrée, fiable et facile d'utilisation, répondant à la question :

> *Comment concevoir une chaîne de mesure intelligente, intégrée et fiable pour le bâtiment de l'EPF, capable de concilier sécurité, efficacité énergétique et confort tout en garantissant la compatibilité technique des capteurs, la facilité d'usage et la validation du système ?*

## ⚙️ Architecture du système

Le système repose sur une carte **Arduino MEGA** (cœur du système) reliée à deux cartes secondaires (Arduino Nano / ESP32) communiquant en UART, ainsi qu'à une interface PC/smartphone via Bluetooth.

```
CAPTEURS ──► Arduino Nano/ESP32 ──► Arduino MEGA ──► ACTIONNEURS
                                          │
                                    Bluetooth
                                          │
                                 Interface PC/Smartphone
```

### Fonctionnalités principales
- 🌬️ **Ventilation automatisée** (température, humidité, qualité de l'air)
- 💡 **Éclairage intelligent** (adaptation selon la luminosité ambiante)
- 🔐 **Gestion sécurisée des accès** (RFID, détection de présence, alarme gaz)

## 🔧 Composants utilisés

| Capteur / Actionneur | Rôle |
|---|---|
| Capteur de gaz (Gas Sensor V2) | Détection gaz inflammables/toxiques, alerte sécurité |
| Module RFID RC522 | Contrôle d'accès aux salles |
| Capteur température/humidité BME280 | Qualité de l'air intérieur |
| Capteur ultrasons Grove | Détection de présence / obstacles |
| Capteur de luminosité | Pilotage de l'éclairage |
| Capteur DHT22 / MH-Z19B (CO2) | Température, humidité, CO2 |
| Relais + Ventilateur | Ventilation automatisée |
| Servomoteur | Simulation d'ouverture de porte |
| Écran LCD RGB (Grove) | Affichage des paramètres d'ambiance |
| Buzzer piézoélectrique / LED | Alertes visuelles et sonores |

*(Détails techniques complets — tensions, consommations, interfaces — dans le rapport PDF)*

## 🧪 Bancs de test

Le système a été validé par 7 tests répartis en 3 sous-systèmes :

**Sécurité**
1. Contrôle d'accès par badge RFID
2. Détection de présence par capteur ultrasonique
3. Détection de gaz et déclenchement d'alarme

**Gestion énergétique**
4. Éclairage intelligent en fonction de la luminosité
5. Pilotage automatique de la ventilation

**Confort et supervision**
6. Mesure et affichage des paramètres d'ambiance
7. Scénario intégré « salle en fonctionnement »

## 💰 Aspect socio-économique

- **Coût total de fabrication du prototype : ~171,33 €**
- Impacts sociaux : confort, sécurité, inclusion numérique, sensibilisation à la consommation énergétique, cohésion sociale

## 🌱 Impact énergétique et environnemental

- Réduction des dépenses énergétiques globales estimée entre **20 et 30 %** grâce à la gestion active (occupation dynamique + régulation lumineuse)
- Amélioration de la qualité de l'air (seuil CO2 à 1000 ppm) et de l'hygrométrie (40–60 %) pour la santé et la concentration
- Maintenance prédictive pour prolonger la durée de vie des équipements et limiter les déchets électroniques

## 🚀 Perspectives

Intégration future d'un modèle de **Machine Learning** pour anticiper l'inertie thermique du bâtiment à partir des prévisions météo à 24h et de l'occupation des locaux, afin d'améliorer la régulation du chauffage et de la ventilation.

## 📂 Contenu du dépôt

```
├── docs/
│   ├── Rapport_SmartBuilding_EBUILT.pdf     # Rapport de projet complet
│   └── Cahier_des_charges_SmartBuilding.pdf # Cahier des charges initial
└── README.md
```

## 📄 Cahier des charges (résumé)

Le projet répond à un cahier des charges structuré autour de 6 axes : objectifs et besoins, dispositifs et technologies, interface utilisateur, sécurité, gestion de l'énergie, et interface de contrôle à distance. Le détail complet est disponible dans [`docs/Cahier_des_charges_SmartBuilding.pdf`](docs/Cahier_des_charges_SmartBuilding.pdf).

---

*Projet réalisé dans le cadre du module "Transmission de l'information" — EPF Engineering School, 2025/2026.*
