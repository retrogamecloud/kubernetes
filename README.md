🚀 Retro Game Hub (Evolución a Kubernetes)

Bienvenido a Retro Game Hub, una plataforma web para jugar juegos clásicos de DOS directamente en tu navegador. Este proyecto ha sido migrado de una arquitectura monolítica de docker-compose a una arquitectura de microservicios desplegada en Kubernetes (Minikube).

🎮 Arquitectura de Microservicios

El proyecto está compuesto por los siguientes servicios:

frontend: (Carpeta: /frontend) Un servidor Node.js/Express que sirve la aplicación web principal (HTML/CSS/JS).

backend (API): (Carpeta: /database) Una API de Node.js/Express que maneja la autenticación de usuarios, puntuaciones y rankings.

database (DB): (Carpeta: /database/init-db) Una base de datos PostgreSQL que almacena usuarios, juegos y puntuaciones.

cdn: (Carpeta: /infrastructure/cdn) Un servidor Nginx que sirve los assets pesados (imágenes y los archivos de juego .jsdos).

gateway (Kong): (Carpeta: /kong) Un API Gateway (Kong) que actúa como el único punto de entrada (Ingress) y enruta el tráfico al servicio correcto.

🛠️ Cómo Levantar el Proyecto

Existen dos métodos para levantar la aplicación:

Método 1: Local (Legacy con Docker Compose)

Este método es rápido para pruebas de un solo servicio, pero no replica el entorno de producción.

Asegúrate de tener docker-compose instalado.

Navega a la carpeta que contiene el stack principal:

cd database


Levanta todos los servicios:

docker-compose up -d --build


La aplicación estará disponible en http://localhost:8081 (el frontend) y el API Gateway en http://localhost:8000.

Método 2: Kubernetes (¡El Bueno!)

Este método despliega la aplicación completa en un clúster de Kubernetes local (Minikube).

Prerrequisitos

Minikube

kubectl

Docker

1. Iniciar el Clúster de Minikube

Inicia un clúster con suficientes recursos (4 CPUs, 4GB RAM) usando el docker driver.

# Inicia un clúster con el perfil 'gamehubk8s'
minikube start -p gamehubk8s --driver=docker --cpus 4 --memory 4096


2. (MUY IMPORTANTE) Arreglar el Código Frontend

El código original estaba "hard-codeado" para localhost. Antes de construir, asegúrate de que los archivos frontend/index.html y frontend/games.html usen rutas relativas:

index.html: const API = "/api/auth"; (en lugar de http://localhost:8000...)

games.html: const API = "/api/auth";

games.html: const SCORE_API = "/"; (en lugar de /api/scores)

games.html: const RANKING_API = "/games"; (en lugar de /api/rankings)

games.html: const CDN_URL = "/juegos"; (en lugar de http://localhost:8086...)

games.html: (Buscar y reemplazar) src="http://localhost:8086/img/ por src="/img/

3. Construir Imágenes Locales (Modo de Prueba)

Kubernetes no puede "ver" tus imágenes de Docker locales. Debes construir las imágenes dentro del Docker de Minikube.

# 1. Conecta tu terminal al Docker de Minikube
eval $(minikube docker-env -p gamehubk8s)

# 2. Construye el Backend (API)
cd database
docker build -t ghcr.io/retrogamecloud/database:latest .
cd ..

# 3. Construye el Frontend
cd frontend
docker build -t ghcr.io/retrogamecloud/frontend:latest .
cd ..

# 4. Construye el CDN
cd infrastructure/cdn
docker build -t ghcr.io/retrogamecloud/games-cdn:latest .
cd ../../


4. Desplegar en Kubernetes

Aplica todos los manifiestos YAML. Estos archivos crearán el namespace, Secrets, StatefulSet (Postgres), y todos los Deployments y Services.

kubectl apply -f kubernetes/


5. ¡Jugar!

Obtén la URL de tu API Gateway (Kong) y ábrela en tu navegador.

minikube service kong-service -n retrogamecloud -p gamehubk8s


¡Esto abrirá la aplicación en tu navegador!