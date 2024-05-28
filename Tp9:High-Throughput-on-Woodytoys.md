Pour la réalisation de ce Tp, nous avons de prime abord cloner le git de monsieur Dubrille afin de s'en servir comme support.
Ensuite, nous avons lancé la commande `docker compose up --build` afin de reconstruire les images basé sur la version actuel du code
## 1 Woodytoys Swarm
### Identification des limitations
Le resultat de la commande ` time wget -r http://localhost:80/` pour mesurer le temps nécessaire pour récupérer de manière récursive toutes les ressources accessibles à partir de l'URL  http://localhost:80/, en utilisant le programme **wget** <br/><br/>

![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/858c9d40-926f-489d-a618-ae0098a0ac61)
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/5da7df44-0b18-4b97-893a-2db1e74985b9)

### Augmentez le nombre de replicas
Une fois le nombre de replicas ajouté ayu docker-compose.yaml, en relancant la commande ` time wget -r http://localhost:80/` nous obtenons ceci.
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/2e73c466-5d54-4922-92f3-ca2db283cfd1)

Afin que le docker-compose.yml soit compatible avec stack, il est impératif de le modifier et nous avons lle resultat suivant:
```

version: "3.9"

services:
  db:
    image: daat007/woody_database:latest
    cap_add:
      - SYS_NICE
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    image: daat007/woody_api:latest
    deploy:
      replicas: 2

  front:
    image: daat007/woody_front:latest
  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    restart: always
  reverse:
    image: daat007/woody_rp:latest
    ports:
      - "8080:8080"
    depends_on:
      - front
      - api

```
Une fois le fichier modifier et compatible avec le stack, je le lance avec la commande ` docker stack deploy -c docker-compose.yml l2-8_stack`
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/f04255ce-9d98-40ba-aaa0-9e4e01598316)
## 2. Mise en place d'une cache
après avoir modifier le backend et le docker compose, en observant les 2 images qui correspondent respectivement avant et après redis on observe une amélioration de 2 secondes

![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/32319322-720e-4854-a83b-bfed60356fee)
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/fc4f38af-ea7c-4fb0-9722-635de642c92d)
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/9dd4c523-63e8-4879-85ad-b554389f6ec5)


## CDN

![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/d309f19f-53e3-4203-98c8-ac4b8c495dcb)
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/c9d67d49-6cf5-413d-9ed8-6dd16adab60d)
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/e5c4003a-ce53-41c9-b1a6-6b8548e1b48f)
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/19aed8e5-1a1e-4077-af59-09ab41ffe417)

## Database
#### Mise en cache des données
* **Avantage** l'utilisation d'une cache permet d'optimiser l'utilisation des pages web, elle garde en mémoire des données qui faciliteront l'accès lors de vos prochaines visites sur un site et reduit ainsi le temps de réponse du site et évite n accès repétitif à la base de données.

* **Invonvénient** La mise en cache peut entraîner des problèmes de cohérence des données si elle n'est pas correctement gérée, elle risque ne pas être sychrone avec la base de données principale ce qui constitu un problème pour l'utilisateur

* **Particularité**  Les stratégies de remplacement sont nécessaires lorsque la mémoire cache atteint sa capacité maximale. Elles déterminent quelles données doivent être éliminées de la cache pour permettre l'ajout de nouvelles données.