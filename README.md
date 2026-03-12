# TP6 - Communication entre microservices

## Projet

Deux microservice Flask qui communiquent entre eux via Docker Compose. service-order appelle service-user pour récupérer les utilisateur et créer des commandes.

## Architecture

service-user/ API qui retourne une liste d'utilisateurs :5001
service-order/ API qui appelle service-user puis retourne des commandes :5002
docker-compose.yml

Les deux services communiquent grâce au réseau Docker interne, service-order appelle http://service-user:5001/users.

## Lancer le projet

docker compose up --build

Tester : curl http://localhost:5002/orders

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
