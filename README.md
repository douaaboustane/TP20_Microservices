# Architecture Microservices avec Eureka, Gateway, Client et Car Services

Ce projet implémente une architecture microservices complète avec :
- **Eureka Server** : Service de découverte des services
- **Client Service** : Microservice de gestion des clients
- **Gateway Service** : Passerelle API avec routage dynamique
- **Car Service** : Microservice de gestion des voitures

## Prérequis

- Java 17 ou supérieur
- Maven 3.6+
- MySQL 8.0+ (en cours d'exécution sur le port 3306)
- MySQL configuré avec :
  - Username: `root`
  - Password: (vide par défaut)

## Structure du projet

```
TP20/
├── eureka-server/          # Serveur Eureka (port 8761)
├── client-service/         # Service Client (port 8081)
├── gateway-service/        # Service Gateway (port 8888)
└── car-service/            # Service Car (port 8082)
```

## Ordre de démarrage

### 1. Démarrer MySQL
Assurez-vous que MySQL est en cours d'exécution sur `localhost:3306`.

### 2. Démarrer Eureka Server
```bash
cd eureka-server
mvn spring-boot:run
```
Accédez au tableau de bord Eureka : http://localhost:8761

### 3. Démarrer Client Service
```bash
cd client-service
mvn spring-boot:run
```
Le service sera disponible sur : http://localhost:8081
Il s'enregistrera automatiquement auprès d'Eureka.

### 4. Démarrer Gateway Service
```bash
cd gateway-service
mvn spring-boot:run
```
Le service sera disponible sur : http://localhost:8888

### 5. Démarrer Car Service
```bash
cd car-service
mvn spring-boot:run
```
Le service sera disponible sur : http://localhost:8082
Il s'enregistrera automatiquement auprès d'Eureka.

## Bases de données

Les bases de données sont créées automatiquement lors du premier démarrage :
- `clientservicedb` : Base de données pour le service Client
- `carservicedb` : Base de données pour le service Car

## Endpoints disponibles

### Via la Gateway (port 8888)

#### Service Client
- **GET** `http://localhost:8888/SERVICE-CLIENT/api/client` - Liste tous les clients
- **GET** `http://localhost:8888/SERVICE-CLIENT/api/client/{id}` - Récupère un client par ID
- **POST** `http://localhost:8888/SERVICE-CLIENT/api/client` - Crée un nouveau client

#### Service Car
- **GET** `http://localhost:8888/SERVICE-CAR/api/car` - Liste toutes les voitures avec détails clients
- **GET** `http://localhost:8888/SERVICE-CAR/api/car/{id}` - Récupère une voiture par ID avec détails client

### Accès direct aux services

#### Client Service (port 8081)
- **GET** `http://localhost:8081/api/client`
- **GET** `http://localhost:8081/api/client/{id}`
- **POST** `http://localhost:8081/api/client`

#### Car Service (port 8082)
- **GET** `http://localhost:8082/api/car`
- **GET** `http://localhost:8082/api/car/{id}`

## Exemples de requêtes

### Créer un client
```bash
curl -X POST http://localhost:8888/SERVICE-CLIENT/api/client \
  -H "Content-Type: application/json" \
  -d '{"nom":"John Doe","age":30}'
```

### Récupérer tous les clients
```bash
curl http://localhost:8888/SERVICE-CLIENT/api/client
```

### Récupérer une voiture avec détails client
```bash
curl http://localhost:8888/SERVICE-CAR/api/car/1
```

## Vérification

1. **Tableau de bord Eureka** : http://localhost:8761
   - Vérifiez que tous les services sont enregistrés (SERVICE-CLIENT, SERVICE-CAR, Gateway)

2. **Health Check Gateway** : http://localhost:8888/actuator/health

3. **Routes Gateway** : http://localhost:8888/actuator/gateway/routes

## Notes importantes

- Le service Car communique avec le service Client via la Gateway pour récupérer les informations des clients
- Tous les services s'enregistrent automatiquement auprès d'Eureka au démarrage
- La Gateway découvre dynamiquement les routes à partir des services enregistrés dans Eureka
- Les bases de données sont créées automatiquement si elles n'existent pas

## Technologies utilisées

- Spring Boot 3.1.5
- Spring Cloud 2022.0.4
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- Spring Data JPA
- MySQL
- Lombok
- Maven

