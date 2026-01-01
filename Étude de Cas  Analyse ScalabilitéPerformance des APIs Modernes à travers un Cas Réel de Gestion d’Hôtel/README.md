# Étude de Cas : Gestion d’Hôtel & Analyse Scalabilité/Performance des APIs Modernes

Ce projet propose une plateforme de gestion d’hôtel permettant de comparer les performances des APIs REST, SOAP, GraphQL et gRPC sur les mêmes fonctionnalités métier.

## Fonctionnalités
- Gestion des réservations, chambres et clients
- Exposition des APIs via REST, SOAP, GraphQL et gRPC
- Tests de performance et scalabilité

## Prérequis
- Java 17+
- Maven
- Docker (pour la base de données)

## Installation
1. **Démarrer la base de données**
   ```bash
   docker-compose up -d
   ```
2. **Compiler le projet**
   ```bash
   mvn clean install
   ```
3. **Lancer l’application**
   ```bash
   mvn spring-boot:run
   ```

## Structure du projet
- `src/main/java/com/hotel/performance/` : Code source Java
- `src/main/proto/` : Définition gRPC
- `src/main/resources/` : Configuration et schémas

## Auteur
Projet adapté et commenté pour une meilleure compréhension et réutilisation.
