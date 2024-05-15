# Analyse de sécurité
## Introduction

Lors de la création d’Internet, le terme ”sécurité” ne semblait pas préoccupé
les informaticiens car à cette époque, le risque n’existait pas. Cependant avec
la maîtrise de l’outil informatique, la sécurité est devenue de
nos jours le point sensible de tout système informatique mis en place.
Avec des enjeux de plus en plus forts marqués ces dernières années par des attaques toujours plus nombreuses, conséquences de l’avènement des réseaux interconnectés,  la sécurité n’a jamais autant fait parler d’elle.
Il existe de nos jours plusieurs types d’attaques pour plusieurs types de services
et nous aurons pour but dans les prochaines lignes d’énumérer quelques risques
pour les serveurs de l’infrastructure de l’entreprise.

## Identification des biens à protéger
Notre réseau dispose de plusieurs serveurs et ces derniers ont des rôles particuliers. Les différents biens à protégés sont:
* #### Le vps
C'est le premier élément auquel il faut porté une attention particuliere car si ce dernier est attaqué, tous les serveur qui y sont le seront aussi.
* #### Le serveur DNS c'est sur ce dernier que le réseau entier repose;  son rôle est de traduire les noms de domaine lisibles par l'humai en adresses IP lisibles par les machines, ce qui permet aux utilisateurs d'accéder aux sites web et aux services en ligne 
*#### Le serveur Web Nginx Car c'est le point de contact du client et le réseau 
* #### La Base de données Une attaque de la base de données à elle seule viole tous principes de la triade CIA à savoir la non gagrantie de la confidentialité des données, leurs intégrités et leurs disonibilités
* #### Le serveur PHP il est chargé de connecter le frontend et la base de données
* #### Le serveur mail qui va être utilisé pour la communication dans l'entreprise

Le schéma ci dessous représente l'infrastructure du réseau.
![image](https://github.com/siwar142001/dev3-2024/assets/64193958/cf085005-e209-4a53-802b-48cb88b3069e)
Sue ce schema, nous avons les différents services qui se trouvent dans notre VPS ; nous remarquons que certains serveurs tels que le serveur Web , le serveur DNS et le serveur Mail se trouve dans une DMZ pour des raisons de sécurité car ces serveurs sont accéssibles publiquement. Nous remarquons aussi que la DB est dans une autre zone car elle contient des données sensibles et ne peut être placée en DMZ encore moins dans la zone interne car en cas d'attaque de la cette derniere, la DB elle aussi sera impactée.
## Vunérabilités et menaces
Nous parlons de vulnérabilité et d'exploitation lorsqu'il y a des enjeux exploitables et nous allons listés les différents enjeux exploitables dans un sytème réseau.
#### **La triade CIA** qu'est ce que c'est?
Les trois lettres de la « triade CIA » signifient Confidentialité, Intégrité et Disponibilité. La méthode CIA français correspond à un modèle commun qui constitue la base du développement des systèmes de sécurité. Elle est utilisée pour identifier les vulnérabilités et les méthodes de création de solutions.
Les enjeux exploitables dans un système de sécurité sont la confidentialité des données, leur intégrité et leur disponibilité et à ces enjeux sont liés des attacques.


## Analyse des risques
