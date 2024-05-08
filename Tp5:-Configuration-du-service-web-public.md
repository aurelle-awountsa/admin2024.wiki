Pour ce Tp, il est question de réalier un serveur web nginx qui nous permettra d'héberger notre site. Nginx est un serveur web open-source qui, depuis son succès initial en tant que serveur web, est maintenant aussi utilisé comme reverse proxy, cache HTTP, et load balancer. Ses racines sont dans l’optimisation des performances à l’échelle, NGINX surpasse souvent d’autres serveurs web populaires dans les tests de benchmarks, en particulier dans les situations avec un contenu statique et/ou des requêtes simultanées élevées. Toutefois, nous l'utiliserons en tant que serveur web dans le cadre de ce tp.
## Objectifs 

* Configurer un ou plusieurs sites web sur un serveur (rappel du premier semestre),
* Mettre en place une base de données pour un site web dynamique
Pour la réalisation de ce tp, nous mettronns en place 3 containeurs

## Configuration du serveur web

La réalisation de cette étape fait appel à des fichiers tels que:

### nginx.conf
C'est le fichier de configuration de nos différents serveurs en utilisant une image de base de nginx.
* Nous avons utiliser aussi le principe du virtual hosting pour la configuration de plusieurs sites web sur un seul container Nginx ainsi que la mise à jour de la zone DNS pour pointer le nom DNS du virtual host vers la bonne IP.
* Utilisation de la directive log_format pour définir un format personnalisé.

`log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                '"$request" $body_bytes_sent';`

* Configuration de l'access_log pour utiliser le nouveau format.

`access_log /dev/stdout log_per_virtualhost;`

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/03c11d81-51d2-4d10-9a9d-170e31417ef6)
### PHP
Pour ce containeur, nous avons juste utiliser une image de php et installer mysqli <br/>
`
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli`