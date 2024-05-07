## Configuration 

Afin de configurer notre serveur DNS, nous avons besoin de 3 fichiers à savoir le fichier **dockerfile** pour la construction de l'image du serveur. La configuration du DNS via BIND9 se trouve dans 2 fichiers, un fichier pour configurer le DNS (named.conf) et un deuxième pour configurer notre zone ou se trouve nos enregistrements (l2-8.ephec-ti.be).

`options {directory "/var/cache/bind";

 `