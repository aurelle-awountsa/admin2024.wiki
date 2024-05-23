Pour la réalisation de ce Tp, nous avons de prime abord cloner le git de monsieur Dubrille afin de s'en servir comme support.
Ensuite, nous avons lancé la commande `docker compose up --build` afin de reconstruire les images basé sur la version actuel du code
## 1 Woodytoys Swarm
### Identification des limitations
Le resultat de la commande ` time wget -r http://localhost:80/` pour mesurer le temps nécessaire pour récupérer de manière récursive toutes les ressources accessibles à partir de l'URL  http://localhost:80/, en utilisant le programme **wget** <br/><br/>

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/1f9ff8cc-2075-4ff2-a024-0f8fd8815f1a)

### Augmentez le nombre de replicas
Une fois le nombre de replicas ajouté ayu docker-compose.yaml, en relancant la commande ` time wget -r http://localhost:80/` nous obtenons ceci.
![image](https://github.com/aurelle-awountsa/admin2024/assets/64193958/301a0cda-fd43-418b-bacf-98ead99d4d67).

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

  reverse:
    image: daat007/woody_rp:latest
    ports:
      - "80:8080"
    depends_on:
      - front
      - api

```
Une fois le fichier modifier et compatible avec le stack, je le lance avec la commande ` docker stack deploy -c docker-compose.yml l2-8_stack`
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/f04255ce-9d98-40ba-aaa0-9e4e01598316)
## 2. Mise en place d'une cache
après avoir modifier le backend et le docker compose, en observant les 2 images qui correspondent respectivement avant et après redis on observe une amélioration de 2 secondes

![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/32319322-720e-4854-a83b-bfed60356fee)
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/8a67b285-ee3c-4b53-998f-1431f35f132d)

## CDN

