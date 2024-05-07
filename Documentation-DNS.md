## Configuration 

Afin de configurer notre serveur DNS, nous avons besoin de 3 fichiers à savoir le fichier **dockerfile** pour la construction de l'image du serveur. La configuration du DNS via BIND9 se trouve dans 2 fichiers, un fichier pour configurer le DNS **named.conf** et un deuxième pour configurer notre zone ou se trouve nos enregistrements **l2-8.zone**.
### dockerfile
Pour notre Dockerfile, on utilise l'image de bind9 sur laquelle on va ajouter des fichiers qu'on a configurer avant. On expose aussi le port 53 qui correspond au port sur lequel le vps récupère les requêtes.

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/42f4728e-9ea5-4acb-80f7-a2dec4aecef4)

### named.conf
![image](https://github.com/siwar142001/dev3-2024/assets/64193958/384cea44-118f-4af9-9bbf-7e8d119be59a)

### l2-8.zone
Dans le fichier de zone, on spécifie nos différents service accessible en public avec la même adresse IP (celle du VPS).

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/16e7e0d2-aeef-40d6-b29e-1119db069304)
