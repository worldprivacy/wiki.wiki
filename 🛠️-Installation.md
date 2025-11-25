Cette page explique comment installer et exécuter le projet WorldPrivacy en local. 

# 🚀 Installation du Backend
> ## ⚙️ Prérequis
> Le backend utilise PHP, SQLite et tourne via Docker.
> Voici ce qu'il faut pour le faire tourner :
> * Docker - Télécharger : https://www.docker.com/get-started/
> * Composer (optionnel si non modif du code) - Télécharger : https://getcomposer.org/download/

> ## Cloner et lancer le back
> ```bash 
> git clone https://github.com/worldprivacy/worldprivacy-back.git
> cd worldprivacy-back
> ```
> Pour installer les dépendances et lancer le projet : 
> ```bash 
> ./install
> ./start
> ```
> Pour mieux comprendre ce qu'il se passe nous vous invitons à lire le [README](https://github.com/worldprivacy/worldprivacy-back)

> **Accéder au back: http://localhost:8080**

***

# 🔹 Frontend (Next.js)
> ## ⚙️ Prérequis
> Le frontend nécessite Node.js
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