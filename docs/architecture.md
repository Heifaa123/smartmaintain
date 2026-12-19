# Architecture préliminaire — SmartMaintain

## 1. Découpage des services

Chaque microservice métier possède ses propres entités, règles métier, API et
base PostgreSQL. Un service ne lit pas directement la base d'un autre service.

| Service | Entités métier initiales | Responsabilité |
| --- | --- | --- |
| `equipment-service` | `Equipment`, `SensorReading` | Inventaire des équipements et historique des mesures de capteurs |
| `maintenance-service` | `WorkOrder`, `Intervention` | Création et suivi des ordres et interventions de maintenance |
| `inventory-service` | `SparePart`, `StockMovement` | Gestion des pièces et traçabilité des entrées/sorties de stock |
| `notification-service` | `Notification` | Création et consultation des notifications déclenchées par les événements |
| `auth-service` | `UserAccount` | Inscription, authentification, rôles et émission de JWT |

Les trois premiers services sont les microservices métier principaux. Les deux
services supplémentaires donnent une place claire à l'asynchronisme et à la
sécurité demandés.

## 2. Services techniques

- **`api-gateway`** : seul point d'entrée client. Il valide les JWT et utilise
  les noms enregistrés dans Discovery pour router les requêtes dynamiquement
  (par exemple `lb://EQUIPMENT-SERVICE`), sans coder les adresses des instances.
- **`discovery-server`** : registre des microservices et résolution de leurs
  instances.
- **`config-server`** : distribution des configurations partagées et
  spécifiques à chaque service. Les secrets ne sont pas stockés dans Git.

## 3. Communication synchrone

Lors de la création d'un `WorkOrder`, `maintenance-service` doit vérifier que
l'équipement ciblé existe. Il appelle donc l'API
`GET /api/equipment/{id}` de `equipment-service` via **Spring Cloud OpenFeign**.
Une réponse introuvable empêche la création; les erreurs d'indisponibilité sont
retournées explicitement au client.

Ce contrôle synchrone garantit que l'ordre est rattaché à un équipement connu au
moment de sa création. L'identifiant de l'équipement est conservé comme
référence dans le service de maintenance, sans partager les bases de données.

## 4. Communication asynchrone avec RabbitMQ

Après la planification réussie d'une intervention, `maintenance-service`
publie un événement `InterventionScheduledEvent` sur l'échange
`smartmaintain.events`, avec la clé de routage `intervention.scheduled`.
`notification-service` consomme l'événement et crée une `Notification`
persistante, consultable via son API. Le consommateur ne se limite donc pas à
afficher le message dans sa console.

Le message transporte des identifiants et les données nécessaires à la
notification, plutôt qu'une entité JPA. Le consommateur devra être idempotent;
les erreurs temporaires devront être rejouées ou envoyées vers une file d'échec.

## 5. Sécurité JWT

`auth-service` gère `UserAccount`, les mots de passe hachés, les rôles et les
opérations sign-up/sign-in. Après authentification, il émet un JWT signé qui
contient au minimum l'identifiant utilisateur et ses rôles. Le Gateway vérifie
la signature et l'expiration avant de router une requête protégée. Les routes
publiques (inscription et connexion) sont explicitement limitées; les autres
routes appliquent des règles d'autorisation par rôle.

Les clés et mots de passe sont fournis par configuration d'environnement et ne
doivent jamais être commités.

## 6. Données et migrations

PostgreSQL est utilisé avec une base logique dédiée à chaque service
(`equipment`, `maintenance`, `inventory`, `notification`, `auth`). Chaque
microservice qui persiste des données possède ses scripts Flyway versionnés
dans ses ressources. Les bases ne sont pas partagées par les repositories Java.

## 7. Organisation Maven cible

```text
smartmaintain/
├── pom.xml
├── api-gateway/
├── discovery-server/
├── config-server/
├── auth-service/
├── equipment-service/
├── maintenance-service/
├── inventory-service/
├── notification-service/
├── config-repo/
├── infra/
│   └── docker-compose.yml
└── docs/
    └── architecture.md
```

Les services seront générés comme projets Spring Boot Maven avec Spring
Initializr. Le POM parent fixera Spring Boot à `4.2.0`; les dépendances Spring
Cloud seront choisies dans une version compatible avec cette version de Boot.

## 8. Ordre d'implémentation proposé

1. Créer le dépôt public et le POM parent multi-module.
2. Générer `discovery-server`, `config-server` et `api-gateway`.
3. Générer les trois services métier, leurs entités et migrations Flyway.
4. Ajouter l'appel OpenFeign de maintenance vers équipements et les DTO.
5. Ajouter RabbitMQ et le consommateur qui persiste les notifications.
6. Ajouter `auth-service`, la validation JWT au Gateway et la configuration des
   rôles.
7. Ajouter les tests, les scénarios de démonstration et les éléments du rapport.
