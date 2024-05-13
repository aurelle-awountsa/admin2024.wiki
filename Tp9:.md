Pour la réalisation de ce Tp, nous avons de prime abord cloner le git de monsieur Dubrille afin de s'en servir comme support.
Ensuite, nous avons lancé la commande `docker compose up --build` afin de reconstruire les images basé sur la version actuel du code
## 1.1 Woodytoys Swarm
### Identification des limitations
Le resultat de la commande ` time wget -r http://localhost:80/` pour mesurer le temps nécessaire pour récupérer de manière récursive toutes les ressources accessibles à partir de l'URL  http://localhost:80/, en utilisant le programme **wget** <br/><br/>

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/1f9ff8cc-2075-4ff2-a024-0f8fd8815f1a)

### Augmentez le nombre de replicas
Une fois le nombre de replicas ajouté ayu docker-compose.yaml, en relancant la commande ` time wget -r http://localhost:80/` nous obtenons ceci.
![image](https://github.com/aurelle-awountsa/admin2024/assets/64193958/301a0cda-fd43-418b-bacf-98ead99d4d67).

Afin que le docker-compose.yml soit compatible avec stack, il est impératif de le modifier et nous avons lle resultat suivant:

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/1f42053e-fdb3-4827-9250-078aae4f8362)
