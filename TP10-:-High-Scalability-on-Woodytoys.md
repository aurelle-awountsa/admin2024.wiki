## Microservices
Dans cette partie, nous allons diviser notre infrastructure en microservices afin de repartir la charge de l'api sur les différentes machines.

* Service d'authentification : pour les endpoints relatifs aux utilisateurs (/api/users/). 
* Service des produits : pour les endpoints relatifs aux produits (/api/products/). 
* Service des commandes : pour les endpoints relatifs aux commandes (/api/orders/*).

