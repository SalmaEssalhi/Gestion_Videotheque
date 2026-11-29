# Vidéothèque en ligne

Application web JEE de gestion d'une vidéothèque : catalogue de films en streaming, catégories, emprunts temporaires avec paiement simulé.

Projet du module **J2EE – Architecture JEE**, ENSA Agadir, Université Ibn Zohr (2026–2027).
Réalisé par : _ESSALHI SALMA_ et _ELFARSSI SAFA_. Encadrant : _Pr.BENIDER ZAHRA_

## Fonctionnalités

- **Visiteur** : consulter et rechercher dans le catalogue (titre, réalisateur, catégorie, année), s'inscrire, se connecter.
- **Adhérent** : emprunter un film (accès de 48 h après paiement simulé), le visionner en ligne, le rendre, consulter ses emprunts et ses paiements.
- **Administrateur** : gérer les films, catégories et adhérents, consulter emprunts, paiements et tableau de bord.
- Contrôle d'accès à la vidéo à chaque lecture, expiration automatique des emprunts, mots de passe hachés (BCrypt).

## Technologies

| Élément         | Choix                                                 |
| --------------- | ----------------------------------------------------- |
| Langage         | Java 21                                               |
| Serveur         | Apache Tomcat 10.1 (Jakarta EE : Servlets, JSP, JSTL) |
| ORM             | Hibernate 6                                           |
| Base de données | MySQL 8                                               |
| Interface       | Bootstrap 5 (CDN)                                     |
| Build           | Maven                                                 |
| Modélisation    | UML (PlantUML)                                        |

## Architecture

MVC en couches : `Servlet (controller) → Service → DAO → Hibernate → MySQL`, vues en JSP/JSTL.

```
src/main/java/ma/ensa/videotheque/
  model/  dao/  service/  controller/  filter/  listener/  util/
src/main/webapp/WEB-INF/views/   (pages JSP)
src/main/resources/hibernate.cfg.xml
```

## Prérequis

- JDK 21, Maven 3.9+
- MySQL 8 démarré (port 3306)
- Apache Tomcat 10.1

## Installation et lancement

1. Cloner le dépôt : `git clone https://github.com/SalmaEssalhi/Gestion_Videotheque.git`
2. Mot de passe MySQL : par défaut `root` (voir `hibernate.cfg.xml`). Pour un autre mot de passe, définir la variable d'environnement `DB_PASSWORD`.
3. Construire : `mvn clean package`
4. Copier `target/videotheque.war` dans le dossier `webapps` de Tomcat, puis démarrer Tomcat.
5. Ouvrir `http://localhost:8080/videotheque/`

La base `videotheque` et ses tables sont créées automatiquement au premier démarrage (Hibernate `hbm2ddl.auto=update`).

## Comptes

| Rôle           | Login                      | Mot de passe                   |
| -------------- | -------------------------- | ------------------------------ |
| Administrateur | `admin`                    | `admin123` (créé au démarrage) |
| Adhérent       | à créer via `/inscription` |                                |

## Données de démonstration

Exécuter `src/main/resources/data-demo.sql` dans MySQL Workbench (si le fichier est présent) pour remplir le catalogue.

## Vidéos

Le lecteur utilise la balise HTML5 `<video>` : renseigner pour chaque film un chemin local ou un lien direct vers un fichier MP4 (pas de page YouTube). Les vidéos sont servies par une servlet qui vérifie l'emprunt.

## Règles de paiement simulé

Aucune transaction réelle. Carte de 16 chiffres, date d'expiration future, CVV de 3 chiffres. Une carte finissant par `0000` est refusée (cas de test d'échec).

## Organisation Git

Branches `main` (versions stables), `dev` (intégration), `feature/*` (une fonctionnalité). Fusion par Pull Request relue par l'autre membre du binôme. Jalons : tags `v0.1`, `v0.2`, `v0.3`...

## Diagrammes UML

Cas d'utilisation, classes, états-transitions et séquences : voir le rapport.
