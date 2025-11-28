Le projet est séparé en deux parties :
* Back : API permettant de récupérer les informations de la carte et des questions du quiz
* Front : le site lui-même (interface utilisateur)

Cette page explique comment installer et exécuter le projet WorldPrivacy en local.

# 🔸 Back
> ## ⚙️ Prérequis
> Le backend utilise PHP, SQLite et tourne via Docker.
> Ce qu'il faut installer :
> * <a href="https://www.docker.com/get-started/" target="_blank">Docker</a>
> * [Composer](https://getcomposer.org/download/) (optionnel si non modif du code)

> ## Cloner et lancer le back
> ```bash 
> git clone https://github.com/worldprivacy/worldprivacy-back.git
> cd worldprivacy-back
> ```
> Installer les dépendances et lancer le projet :
> ```bash 
> ./install
> ./start
> ```
> Pour mieux comprendre ce qu’il se passe, consultez le [README du back](https://github.com/worldprivacy/worldprivacy-back)

> **Accéder au back: http://localhost:8080**

***

# 🔹 Front
> ## ⚙️ Prérequis
> Le frontend est fait avec Next.js et nécessite donc Node.js
> Installer Node.js : https://nodejs.org/fr/download
> Pour en apprendre plus sur Node.js, Next.js et React : [Découverte de Node.js, Next.js et React](https://www.youtube.com/watch?v=Z_A7ogdA_AY)

> ## Cloner et lancer le front
> ```bash 
> git clone https://github.com/worldprivacy/worldprivacy-front.git
> cd worldprivacy-back
> cd wordlfront
> ```
> Vous devez ensuite installer les dépendances : 
> ```bash 
> npm install
> ```
> Puis vous pouvez lancer le projet
> ```bash 
> npm run dev
> ```
> **Accéder au front: http://localhost:3000**