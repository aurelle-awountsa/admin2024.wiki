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
![20240601_020908](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/96098e94-56a2-415a-a00f-cf13b8b745a0)
Sur ce schema, nous avons les différents services qui se trouvent dans notre VPS ; nous remarquons que certains serveurs tels que le serveur Web , le serveur DNS et le serveur Mail se trouve dans une DMZ pour des raisons de sécurité car ces serveurs sont accéssibles publiquement. Nous remarquons aussi que la DB est dans une autre zone car elle contient des données sensibles et ne peut être placée en DMZ encore moins dans la zone interne car en cas d'attaque de la cette derniere, la DB elle aussi sera impactée.
## Vunérabilités et menaces
Nous parlons de vulnérabilité et d'exploitation lorsqu'il y a des enjeux exploitables et nous allons listés les différents enjeux exploitables dans un sytème réseau.
#### **La triade CIA** qu'est ce que c'est?
Les trois lettres de la « triade CIA » signifient Confidentialité, Intégrité et Disponibilité. La méthode CIA français correspond à un modèle commun qui constitue la base du développement des systèmes de sécurité. Elle est utilisée pour identifier les vulnérabilités et les méthodes de création de solutions.
Les enjeux exploitables dans un système de sécurité sont la confidentialité des données, leur intégrité et leur disponibilité et à ces enjeux sont liés des attacques.


## Analyse des risques
| #  | Menace                       | Probabilité | Impact | Estimation du risque | Contre-mesure                                            |
|----|------------------------------|-------------|--------|----------------------|---------------------------------------------------------|
|DNS|
| 1  | ID spoofing                  | Faible      | Fort   | Moyen                |DNSSEC                                                   |
| 2  | Cache Poisoning              | Faible      | Fort   | Moyen                |DNSSEC                                                   |
| 3  | DDOS                         | Moyenne     | Fort   | Elevé                | Redondance, back-up, service anti-DDOS                  |
| WEB|
| 4  | DDOS                         | Moyenne     | Fort   | Elevé                | Redondance, back-up, service anti-DDOS                  |
| 5  |Intégrité des hôtes     | Faible     | Fort   | Moyen                 | Serveur backup            |
| 6  | Injections SQL               | Moyenne     | Faible | Moyen                | Utilisation de pare-feu applicatif, requêtes paramétrées et sécuriser les champs inputs  |
| 7  | Mauvais Contrôle d'Accès    | Moyenne     | Fort   | Elevé                 |Filtrage d'accès et isolation des services            |
 8  | Cross-Site Scripting         | Faible      | Moyen  | Moyen                | Échapper les données avant de les afficher              |
|MAIL|
|
| 9  | Spam                         | Élevée      | Faible | Faible               | Activer SpamAssassin et configurer DMARC                |
| 10  | Phishing                     | Élevée      | Moyen  | Faible               | Activer SpamAssassin et configurer DMARC                |
| 11  | Menace physique du serveur   | Faible      | Fort   | Moyen                | Nous n'avons aucune emprise sur les serveurs d'OVH      |
| 12  | DDOS                         | Moyenne     | Fort   | Elevé                | Redondance, back-up, service anti-DDOS                  |
| 3  |MITM( Man In The Midle)                         | Moyenne     | Fort   | Elevé                | Sécuriser les communications et chiffrer les message avec PGP                  |

## Contre-mesures
Au vue de toutes ces attaques susmentionnées, nous constatons que depuis
l’apparition des menaces informatiques les objets le plus prisés dans ces menaces sont les données.il nous incombe de garantir la confidentialité, l’intégrité et
la disponibilités des resources de notre structure réseau. La mise en place des outils suivants est donc recommandé:

### ARP Cache Poisoning
Afin de contrer cette attaque, il faut faire un mappage d’adresses MAC sur les IPs de manière statique. Cela rajoute du travail administratif car chaque modification dans le réseau nécessite des mises à jour manuelle des tables ARP sur tous les hôtes et cela permet d’éviter ces attaques.il existe des outils d’aide à la détection d’attaque par ARP cache poisoning tel que **XArp**

### Injection SQL
Les attaques par injection SQL visent à exploiter les failles de sécurité dans les applications Web qui interagissent avec des bases de données. Ces attaques peuvent avoir des conséquences graves, y compris la perte ou la modification de données, le vol d’informations sensibles et la compromission de l’intégrité du système.

#### Utilisation de requêtes paramétrées
Les requêtes paramétrées sont des requêtes qui permettent aux paramètres d’être passés de manière sécurisée à la base de données, sans avoir besoin de concaténer des chaînes de caractères dans les requêtes SQL. En utilisant des requêtes paramétrées, les données d’entrée de l’utilisateur ne sont pas interprétées comme faisant partie de la commande SQL, ce qui rend les injections SQL impossibles. De plus, une compilation de la requête est réalisée avant d’y insérer les paramètres et de l’exécuter, ce qui empêche un éventuel code inséré dans les paramètres d’être interprété. Cependant, ces attaques peuvent aussi être évitées et il existe pour cela quelques manœuvres :

- **Utiliser des procédures stockées** à la place du SQL dynamique. Les données entrées par l’utilisateur sont alors transmises comme paramètres, qui, s’ils sont correctement utilisés par la procédure (par exemple, injectés dans une requête paramétrée), évitent l’injection.

- **Vérifier de manière précise et exhaustive l’ensemble des données venant de l’utilisateur.** On peut, par exemple, utiliser une expression rationnelle afin de valider qu’une donnée entrée par l’utilisateur est bien de la forme souhaitée, ou profiter de fonctions de transformation spécifiques au langage.

- **Utiliser des comptes utilisateurs SQL à accès limité** (en lecture seule) quand cela est possible.

- **Utiliser des requêtes SQL paramétrées** (requêtes à trous envoyées au serveur SQL, serveur à qui l’on envoie par la suite les paramètres qui boucheront les trous), ainsi c’est le SGBD qui se charge d’échapper les caractères selon le type des paramètres.
### Man in the Middle

Il existe différents moyens pour se prémunir contre cette attaque :

- **Obtenir la clé publique de son interlocuteur par un tiers de confiance.**
  Si les deux interlocuteurs possèdent un contact en commun (le tiers de confiance), alors ce dernier peut servir d’intermédiaire pour transmettre les clés. Les infrastructures à clés publiques sont des systèmes ou des organismes qui permettent de vérifier la validité des clés en se basant principalement sur des certificats. C’est notamment la méthode utilisée par le protocole HTTPS, où le certificat d’authentification du site web consulté est obtenu auprès d’une autorité de certification reconnue.

- **Échanger les clés par un moyen qui ne permet pas cette attaque : en main propre, par téléphone, etc.**

- **Vérifier le niveau de confiance qui a été accordé à la clé que l’on a en sa possession.**
  Certains logiciels comme GnuPG proposent de mettre la clé publique en ligne sur un serveur. Sur ce serveur, d’autres utilisateurs peuvent faire connaître le degré de confiance qu’ils accordent à une clé. On obtient ainsi un graphe qui relie les différents utilisateurs.

- **Authentification avec un mot de passe ou autre système avancé, comme la reconnaissance vocale ou biologique.**
  Un "degré de certitude" est obtenu en appliquant des règles en fonction des valeurs présentes sur le chemin entre deux utilisateurs. Ce degré est informel, mais permet d’avoir une certaine assurance.

### Déni de service (DoS, DDoS)

Les attaques par déni de service (DoS) sont conçues pour submerger les ressources d’un système et le rendre indisponible pour les utilisateurs légitimes. Il existe plusieurs mesures de prévention et de mitigation que les organisations peuvent mettre en place pour se protéger contre les attaques DoS, notamment :

- **Mise en place de pare-feux et de filtres de trafic :** Les pare-feux et les filtres de trafic peuvent être configurés pour bloquer le trafic malveillant en provenance d’adresses IP suspectes ou pour limiter le nombre de connexions simultanées.

- **Utilisation de services de protection anti-DDoS :** Les services de protection anti-DDoS peuvent offrir une protection supplémentaire contre les attaques DoS en filtrant le trafic malveillant et en redirigeant le trafic légitime vers des serveurs fonctionnels.

- **Mise à jour régulière des systèmes et des logiciels :** Les mises à jour régulières des systèmes et des logiciels peuvent aider à éliminer les vulnérabilités connues et à réduire les risques d’attaques.
## Gestion des risques résiduels et procédures de détection/réaction/récupération
La gestion des risques résiduels implique l'acceptation, la mitigation ou le transfert des risques qui subsistent après que toutes les mesures de contrôle préventives ont été mises en place. Voici quelques approches spécifiques :

1. Acceptation des Risques:
* Critère d'Acceptation : Déterminer un seuil de risque acceptable pour l'entreprise. Si le risque résiduel est inférieur à ce seuil, il peut être accepté.
* Surveillance Continue : Même les risques acceptés nécessitent une surveillance pour s'assurer qu'ils restent dans les limites acceptables.
2. Mitigation Supplémentaire:
* Renforcement des Contrôles : Améliorer les mesures de sécurité existantes, comme renforcer les politiques de mots de passe ou augmenter la redondance des systèmes critiques.
* Formation et Sensibilisation : Continuer à former le personnel sur les meilleures pratiques de sécurité et les menaces émergentes.
3. Transfert des Risques:
* Assurances : Souscrire une assurance contre les cyberattaques peut aider à gérer les impacts financiers des incidents de sécurité.
* Outsourcing : Externaliser certaines fonctions à des tiers spécialisés pour réduire l'exposition aux risques.
### Procédures de Détection, Réaction et Récupération
1. Détection:
* Surveillance des Systèmes : Utiliser des outils de surveillance réseau et des solutions SIEM (Security Information and Event Management) pour détecter les activités suspectes en temps réel.
* Tests de Pénétration et Audits Réguliers : Réaliser périodiquement des tests de sécurité pour identifier et corriger les vulnérabilités.
2. Réaction:
* Plan de Réponse aux Incidents : Développer et maintenir un plan détaillé qui définit les rôles et les responsabilités, les procédures de communication et les étapes à suivre en cas d'incident.
* Équipes d'Intervention : Constituer des équipes spécialisées prêtes à intervenir rapidement pour contenir et éliminer les menaces.
3. Récupération:
* Plans de Continuité des Activités et de Reprise après Sinistre : Préparer des plans pour assurer une reprise rapide et efficace des opérations après un incident, minimisant ainsi l'interruption des activités.
* Sauvegardes Régulières : Mettre en place une politique de sauvegardes fréquentes et testées pour pouvoir restaurer rapidement les données en cas de perte.
4. Revues Post-Incident:
* Analyse des Causes Profondes : Après un incident, conduire une analyse pour identifier les causes profondes et ajuster les politiques de sécurité pour prévenir les incidents futurs.
* Mise à jour des Plans de Réponse : Réviser et améliorer continuellement les plans de réponse aux incidents et de reprise après sinistre basés sur les leçons apprises.
## Amélioration de l'infrastructure
1. Load balancing
La répartition de charge, ou en anglais load balancing, est une technique utilisée pour répartir uniformément les charges de travail sur plusieurs serveurs. Ce qui en cas d'indisponibilité d'un serveur, renvera la charge à(aux) l'autre(s) serveurs en attendant que l'autre soit disponible. 
2. Backup de la DB
La prévention contre l’indisponibilité des données passe par la mise en place d’une solution de backup permet de:
* Garantir la persistance des données en plaçant les fichiers de la DB dans un volume. Les données resteront donc stockées sur l’hôte même en cas de suppression du container.
* D’exporter les données depuis le container vers un fichier sur l’hôte, à des fins de backup

3. Documentation et Formation
Documenter chaque étape du processus d'amélioration est essentiel pour maintenir la cohérence et faciliter l'orientation des nouvelles recrues. La documentation détaillée aide également lors des audits de conformité et des revues de sécurité. Parallèlement, une formation régulière et mise à jour du personnel assure que l'équipe reste compétente face aux nouveaux défis de sécurité.

## Biographie
1. https://www.youtube.com/watch?v=yUbWY5qbkI4t=12s
2. ChatGpt
3. https://fr.wikipedia.org/wiki/Attaquedel
4. https://moodle.ephec.be/mod/book/view.php?id=335557chapterid=76304
5. https://www.informatique-mania.com/linformatique/inondation-mac/?utmcontent =
cmp − true
6. https://community.fs.com/fr/blog/what-is-dhcp-snooping-and-how-it-works.html
7. https://help.eset.com/glossary/fr-FR/arppoisoning.html
8. https://nordvpn.com/fr/blog/macflooding/: :text=In
9. https://moodle.ephec.be/mod/book/view.php?id=335557chapterid=76304
10. https://moodle.ephec.be/course/view.php?id=17707
11. https://www.lemagit.fr/definition/Load-balancer-repartition-de-charge