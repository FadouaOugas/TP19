# TP19 - Architecture Microservices avec Eureka et Gateway

##  Description du Projet

Ce projet implémente une architecture microservices complète avec :
- **Eureka Server** : Service de découverte et d'enregistrement des microservices
- **API Gateway** : Point d'entrée unique avec routage statique et dynamique
- **SERVICE-CLIENT** : Microservice de gestion des clients
- **SERVICE-VOITURE** : Microservice de gestion des voitures



## Tests des Endpoints

### Via Gateway - Routes Statiques

**SERVICE-CLIENT :**
- [Liste des clients](http://localhost:8888/clients)
- [Client par ID](http://localhost:8888/client/1)

**SERVICE-VOITURE :**
- [Liste des voitures](http://localhost:8888/voitures)
- [Voiture par ID](http://localhost:8888/voitures/1)
- [Voitures d'un client](http://localhost:8888/voitures/client/1)

### Via Gateway - Routes Dynamiques

- [SERVICE-CLIENT/clients](http://localhost:8888/SERVICE-CLIENT/clients)
- [SERVICE-VOITURE/voitures](http://localhost:8888/SERVICE-VOITURE/voitures)

### Accès Direct aux Microservices

**SERVICE-CLIENT (Port 8088) :**
- [Liste des clients](http://localhost:8088/clients)
- [Client par ID](http://localhost:8088/client/1)

**SERVICE-VOITURE (Port 8089) :**
- [Liste des voitures](http://localhost:8089/voitures)
- [Voiture par ID](http://localhost:8089/voitures/1)
- [Voitures d'un client](http://localhost:8089/voitures/client/1)

##  Structure du Projet

```
TP19/
├── Eureka-Server/          # Serveur de découverte Eureka
│   └── src/main/
│       ├── java/
│       └── resources/
│           └── application.yml
├── Client/                 # Microservice SERVICE-CLIENT
│   └── src/main/
│       ├── java/
│       │   └── com/example/client/
│       │       ├── ClientApplication.java
│       │       ├── controller/
│       │       ├── model/
│       │       └── repository/
│       └── resources/
│           └── application.yml
├── Voiture/                # Microservice SERVICE-VOITURE
│   └── src/main/
│       ├── java/
│       │   └── com/example/voiture/
│       │       ├── VoitureApplication.java
│       │       ├── controller/
│       │       ├── model/
│       │       └── repository/
│       └── resources/
│           └── application.yml
└── GateWay/                # API Gateway
    └── src/main/
        ├── java/
        │   └── com/example/gateway/
        │       └── GatewayApplication.java
        └── resources/
            └── application.yml
```
## Résultat 

![alt text](image.png)
*Capture d'écran du dashboard Eureka montrant les trois services enregistrés (SERVICE-CLIENT, SERVICE-VOITURE, et gateway) avec le statut UP.*

![alt text](image-2.png)
*Capture d'écran des tests des endpoints via la Gateway et les microservices directs, confirmant le bon fonctionnement du routage.*
