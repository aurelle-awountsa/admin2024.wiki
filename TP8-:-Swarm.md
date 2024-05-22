L'objectif de ce tp est de:
* Déployer une image Docker sur dockerHub
* Initialiser un Docker Swarm
* Exécuter et mettre à jour un service (ex : votre serveur web) sur votre cluster

## Publier une image Docker sur dockerHub
Après avoir créer mon compte dockerhub, j'ai créé un fichier **dockerfile** dans lequel se trouve ce code <br/>
```
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```
Une fois cela fait, je me suis connecté au dockerhub depuis le terminal `docker login
` et afin de publier l'image sur dockerhub j'ai exécuté la commande `docker push daat007/image_name:version
`
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/4f0c2b61-b06c-4c8d-922f-b2d66f5cdafa)
## Mise en place de votre Swarm
#### Initialisation de docker swarm
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/895bc3f9-d120-43ca-a8d4-31838666c405)
#### Gestion des nodes
Pour changer le status des nodes, on utilisera la commande:
* `docker node promote <node-id>
`  pour passer un status de **worker** à **leader**
* `docker node demote <node-id>
` pour passer de **leader** à **worker**
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/5e0736a5-5229-479f-866a-f03dc1951d0f)
#### Docker service
Créer un replicat
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/67c11379-c073-4bdd-b623-a1b25c728078)
Verification sur les 2 VPS
Ceci est le resultat de `docker ps` un premier vps
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/fdfd556b-527c-4708-8c49-ee44fc3a90fb)

Ceci est les resultat de `docker ps `sur le second vps
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/749c29d3-4174-4f48-bb1c-984bedf4f8a3)
* _Sur quels nodes vont être exécuté ce service_ ? : Ces services vont être exécutés sur tous les nodes qui ont l'image **image_name** télécharger depuis dockerhub
* _Notez qu’on a publié un port, mais sur quel VPS ? Tous les VPS du cluster ou seulement sur les VPS qui font tourner ce Nginx ?_ : On a publié le port sur les VPS qui font tourner ce Nginx
## DNS Round robin
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/74d16a9b-066d-48e4-9b23-2e0e2abf6484)
