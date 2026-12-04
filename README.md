# Covoiturage API

API REST de covoiturage développée en Java 17 et Spring Boot 3.4.3. Elle gère les comptes, conducteurs, passagers, véhicules, trajets, points d'arrêt et réservations.

## Prérequis

- JDK 17 ;
- Docker Desktop avec Docker Compose, pour PostgreSQL ;
- Git.

Maven n'a pas besoin d'être installé : le projet fournit le Maven Wrapper.

## Installation et configuration

```shell
git clone <url-du-depot>
cd Covoiturage
docker compose up -d
```

Le fichier `docker-compose.yml` démarre PostgreSQL 16 avec la configuration locale suivante :

| Paramètre | Valeur |
|---|---|
| Base | `covoiturage_db` |
| Utilisateur | `postgres` |
| Mot de passe local | `password` |
| Port hôte | `5435` |

L'API lit la configuration depuis `src/main/resources/application.yaml` et écoute sur le port `8087`. Adaptez les paramètres datasource si votre installation diffère. Pour une utilisation hors développement, remplacez les identifiants par des variables d'environnement/secrets et configurez HTTPS ; ne déployez pas les identifiants d'exemple.

Hibernate utilise `ddl-auto: update` pour le développement local. Pour une production, préférez des migrations versionnées et une configuration qui ne modifie pas le schéma au démarrage.

## Exécution

Windows :

```powershell
.\mvnw.cmd spring-boot:run
```

Linux/macOS :

```shell
./mvnw spring-boot:run
```

L'API est disponible à `http://localhost:8087`.

## Authentification

L'inscription est ouverte :

- `POST /api/auth/register/conducteur`
- `POST /api/auth/register/passager`

Les autres routes `/api/**` requièrent actuellement **HTTP Basic**. Dans Postman, sélectionnez **Authorization > Basic Auth**, avec l'e-mail et le mot de passe utilisés à l'inscription. Cette API ne délivre pas de JWT et ne possède pas de route de login par token. Voir [la documentation de sécurité](docs/SECURITY.md).

## Endpoints

| Ressource | Routes principales |
|---|---|
| Authentification | `POST /api/auth/register/conducteur`, `POST /api/auth/register/passager` |
| Conducteurs | `GET/POST /api/conducteurs`, `GET/PUT /api/conducteurs/{id}`, `GET /api/conducteurs/search?q=...` |
| Passagers | `GET/POST /api/passagers`, `GET/PUT /api/passagers/{id}`, `GET /api/passagers/search?q=...` |
| Véhicules | `POST /api/vehicules`, `GET /api/vehicules/{id}`, `GET /api/vehicules/conducteur/{conducteurId}`, `PUT/DELETE /api/vehicules/{id}` |
| Trajets | `POST /api/trajets`, `GET /api/trajets/{id}`, `GET /api/trajets/conducteur/{conducteurId}`, `GET /api/trajets/search`, `PATCH /api/trajets/{id}/terminer`, `PATCH /api/trajets/{id}/annuler` |
| Réservations | `POST /api/reservations`, `GET /api/reservations/passager/{passagerId}`, `PATCH /api/reservations/{id}/annuler` |

Les listes paginées acceptent `page`, `size` et `sort`. Les paramètres et corps JSON sont détaillés dans [la documentation API](docs/API.md).

## Vérification avec Postman

Importez dans Postman :

- `Covoiturage.postman_collection.json` ;
- `Covoiturage.postman_environment.json` (environnement local).

Sélectionnez l'environnement, puis exécutez une des requêtes d'inscription avant les scénarios protégés. La collection renseigne l'authentification Basic à partir de l'inscription réussie et contient des exemples pour les ressources principales. Les requêtes d'écriture modifient la base locale.

## Tests

Windows :

```powershell
.\mvnw.cmd test
```

Linux/macOS :

```shell
./mvnw test
```

Pour compiler et créer l'artefact :

```shell
./mvnw clean package
```

Sous Windows, remplacez `./mvnw` par `.\mvnw.cmd`.

## Documentation et suivi

- [Sécurité Web et Spring Security](docs/SECURITY.md) : architecture et flux HTTP Basic avec diagrammes.
- [Référence des endpoints](docs/API.md) : accès, paramètres, exemples et réponses.
- [Suivi de projet importable dans Jira](docs/JIRA-IMPORT.csv) : tâches proposées et état constaté dans le dépôt. Ce fichier n'est pas un historique Jira synchronisé.

## Technologies

Java 17, Spring Boot 3.4.3, Spring Web, Spring Security, Spring Data JPA, Hibernate, PostgreSQL 16, Bean Validation, Lombok, MapStruct, JUnit 5 et Mockito.
