# SmartMaintain

SmartMaintain est un mini-projet de maintenance industrielle construit selon une
architecture microservices. Il couvre le suivi des équipements, la gestion des
interventions et le stock des pièces de rechange.

## Architecture de départ

```text
Client
  |
  v
api-gateway -- validation JWT --> auth-service
  |                                  ^
  +-- découverte dynamique ----------+
  |
  +--> equipment-service <---appel synchrone--- maintenance-service
  |                                               |
  +--> inventory-service                         +-- événement RabbitMQ
                                                  v
                                        notification-service

Tous les services : discovery-server + config-server
Base de données : PostgreSQL (base isolée par service)
Messages : RabbitMQ
```

Les responsabilités détaillées, les entités, les échanges et le plan de travail
sont décrits dans [docs/architecture.md](docs/architecture.md).

## Modules prévus

| Module | Responsabilité principale |
| --- | --- |
| `api-gateway` | Point d'entrée, routage dynamique via Discovery et validation JWT |
| `discovery-server` | Enregistrement et découverte des services |
| `config-server` | Configuration centralisée |
| `auth-service` | Inscription, connexion et émission de JWT |
| `equipment-service` | Équipements et relevés des capteurs |
| `maintenance-service` | Ordres de travail et interventions |
| `inventory-service` | Pièces de rechange et mouvements de stock |
| `notification-service` | Consommation des événements RabbitMQ et persistance des notifications |

## Technologies et exigences du cours

- Java 21 (LTS), Maven et Spring Boot **4.2.0**.
- Spring Cloud pour Gateway, Discovery, Config et OpenFeign.
- PostgreSQL et Flyway pour les migrations de chaque microservice métier.
- RabbitMQ pour la communication asynchrone.
- Spring Security et JWT pour sécuriser les API.
- DTO entre la présentation et la logique métier, notamment dans
  `maintenance-service`.

Spring Initializr ne liste actuellement plus la version 4.2.0, mais son parent
Maven est disponible. La version sera donc épinglée explicitement à `4.2.0`
dans les POM Maven générés.

## Démarrage par étapes

1. Valider cette architecture et créer le dépôt GitHub public.
2. Générer les modules techniques et métier avec Spring Initializr / IntelliJ.
3. Implémenter les entités et les migrations Flyway.
4. Ajouter la communication synchrone, RabbitMQ, JWT et le routage dynamique.
5. Tester les scénarios de démonstration et préparer le rapport technique.

Le périmètre suit les consignes du mini-projet : au moins trois microservices
métier, migrations Flyway, communications synchrone et asynchrone avec RabbitMQ,
DTO, JWT, ainsi que Gateway, Discovery et Config.
