Pour la réalisation de ce Tp, nous avons de prime abord cloner le git de monsieur Dubrille afin de s'en servir comme support.
Ensuite, nous avons lancé la commande `docker compose up --build` afin de reconstruire les images basé sur la version actuel du code
## 1.1 Woodytoys Swarm
### Identification des limitations
Le resultat de la commande ` time wget -r http://localhost:80/` pour mesurer le temps nécessaire pour récupérer de manière récursive toutes les ressources accessibles à partir de l'URL  http://localhost:80/, en utilisant le programme **wget** <br/><br/>

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/1f9ff8cc-2075-4ff2-a024-0f8fd8815f1a)

### Augmentez le nombre de replicas

 