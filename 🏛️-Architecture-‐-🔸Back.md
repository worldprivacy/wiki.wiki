Cette page décrit les structures internes du backend

# Fichiers à la racine du projet :
* **composer.json** & **composer.lock** : Gestion des dépendances PHP via Composer
* **docker-compse.yml** : Orchestration des conteneurs Docker (PHP + Nginx)
* **install** & **start** & **stop** : Scripts facilitant l’installation et le lancement
* **index.php** : Point d’entrée de l’API

# 📂 Dossiers principaux :
* **docker** : Configuration des conteneurs (PHP et Nginx)
* **sqlite** : Scripts d’initialisation et de seed de la base SQLite
* **vendor** : Dépendances Composer (apparaît après ./install)
* **data** : Contient la base SQLite database.sqlite (apparaît après ./install)
* **src** : Contient le code source

# 📂 Structure du dossier src/
Le dossier **src/** suit une logique inspirée de DDD (Domain Driven Design), avec trois couches :
 * **Domain** : Contient la logique métier pure
    > * Model
 * **Application** : Contient les services applicatifs
    > * Service
 * **Infrastructure** : Contient les implémentations et les détails techniques
    > * Api : contrôleurs 
   > * Repository : implémentations des interfaces Domain