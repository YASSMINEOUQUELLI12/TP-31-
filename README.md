# 📨 Microservices Spring Boot avec RabbitMQ (messagerie JSON + persistance MySQL)
## Producteur / Consommateur — JSON + Persistance MySQL

Ce TP introduit la messagerie asynchrone entre microservices en utilisant **RabbitMQ (AMQP)** avec Spring Boot.

Deux mini-projets sont réalisés :

1️⃣ **Messagerie JSON** : Producer → RabbitMQ → Consumer  
2️⃣ **Messagerie + Persistance** : Producer → RabbitMQ → Consumer → MySQL

---

## 🎯 Objectifs d’apprentissage

À la fin du TP, vous serez capable de :

✔ Déclarer dynamiquement (via Spring Boot) :  
- un **exchange**
- une **queue**
- un **binding**

✔ Publier un message REST depuis un Producer  
✔ Consommer un message via **@RabbitListener**  
✔ Visualiser les messages dans l’UI RabbitMQ  
✔ Sérialiser / désérialiser en JSON (Jackson)  
✔ Persister les messages consommés dans **MySQL** via Spring Data JPA  

---

## 🧰 Pré-requis

- RabbitMQ en cours d’exécution  
  - `5672` → port AMQP  
  - `15672` → interface Web
- JDK 17+  
- Maven  
- Postman / curl  
- MySQL + phpMyAdmin (requis pour la **partie 2**)

> 💡 Astuce recommandée : lancer RabbitMQ avec Docker.

---


