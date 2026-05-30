\# System Architecture



\## Overview



AgriMind AI follows a multi-layered Edge AI and IoT-based system architecture designed to provide intelligent agricultural monitoring, predictive analytics, and farmer-centric decision support in rural and low-connectivity farming environments.



The architecture combines IoT sensors, Edge Computing, Artificial Intelligence, and intelligent recommendation systems into a unified agricultural intelligence platform.



The complete system architecture is divided into six major layers:



\---



\## 1. IoT Sensor Layer



This layer is responsible for collecting real-time environmental and agricultural data from the farming environment.



The following sensors are integrated:



\### Temperature and Humidity Sensor (DHT11)



Used for monitoring environmental conditions affecting crop growth and disease formation.



\### Water Level Sensor



Used to monitor irrigation water availability and optimize water usage.



\### Pest Detection Sensor (PIR Motion Sensor)



Used for detecting pest activity and abnormal movement in agricultural fields.



The collected sensor data forms the primary input for intelligent agricultural decision-making.



\---



\## 2. Edge Data Acquisition Layer



The Raspberry Pi acts as the Edge Computing device responsible for:



\* Sensor data collection

\* Local preprocessing

\* Real-time monitoring

\* Data transmission management



The Edge Layer ensures minimal latency and enables localized agricultural intelligence.



\---



\## 3. Communication Layer



AgriMind AI utilizes a peer-to-peer TCP socket communication system for reliable and secure agricultural data transmission.



Features include:



\* Offline communication

\* Reliable data transfer

\* Low network dependency

\* Real-time environmental updates



This architecture removes dependency on cloud-based infrastructure, making the system suitable for rural agricultural regions.



\---



\## 4. AI Intelligence Layer



The intelligence layer forms the core of AgriMind AI.



The system integrates:



\### Llama 3.2 (via Ollama)



The Large Language Model processes sensor readings and converts environmental data into natural language recommendations for farmers.



Additionally, the AI layer includes:



\* Crop stress analysis

\* Disease risk prediction

\* Smart irrigation intelligence

\* Environmental anomaly detection

\* Resource optimization recommendations



\---



\## 5. Agricultural Decision Layer



This layer transforms AI insights into actionable agricultural decisions.



The system generates:



\* Irrigation recommendations

\* Crop health insights

\* Pest alerts

\* Disease warnings

\* Environmental risk notifications



This allows preventive farming instead of reactive farming.



\---



\## 6. Farmer Interaction Layer



The final layer provides an easy-to-understand interface for farmers.



Features include:



\* Smart dashboard

\* Real-time monitoring

\* Crop health score

\* AI-generated recommendations

\* Multilingual support (English + Hindi)



This improves usability and accessibility for farmers with limited technical expertise.



\---



\## Architecture Flow



IoT Sensors → Raspberry Pi → TCP Communication → AI Intelligence Engine → Agricultural Decision System → Farmer Dashboard



