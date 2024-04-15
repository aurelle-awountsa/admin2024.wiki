La réalisation de ce tp consiste en la sécurisation du serveur mail qui a été au préalable configuré et nous a été remis sous forme d'image Docker docker-mail-server, disponible sur le [Docker Hub](https://hub.docker.com/r/mailserver/docker-mailserver#!).
# 1.1. Configuration au niveau du DNS
Dans cette partie, nous avons defini dans le fichier de zone du vps le Resource Record de type MX pour indiquer le nom de votre serveur de mail et ce dernier est mail.l2-8.ephec-ti.be<br>

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/04d2bebf-8964-4da9-9d5a-625f96e09e1d)
#  1.2. Récupération des fichiers du serveur mail
Commande pour récupérer le serveur mail
`DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"`

Editez le fichier **mailserver.env** et mettre la variable SSL_TYPE à la valeur letsencrypt.<br>
![image](https://github.com/aurelle-awountsa/admin2024/assets/64193958/b362a1e4-9df2-42af-8038-067b73e9c104)
# 1.3. Certificats TLS
Générer le certificat `sudo certbot certonly --standalone -d vps-98cc71a8.vps.ovh.net`
Lancer le serveur:
Au premier lancement, j'ai reçue un avertissement qui indique de créer au moins un compte de messagerie pour démarrer Dovecot.Dovecot est un serveur IMAP et POP3 qui nécessite au moins un compte de messagerie configuré avant de pouvoir être démarré.
![image](https://github.com/siwar142001/dev3-2024/assets/64193958/8bc1df47-d455-4a96-aef1-b24ce78e5d3c)
Ce problème nécessitait la création d'un utilisateur; chose faite, lorsque je relance de nouveau j'obtiens cette erreur <br>![image](https://github.com/siwar142001/dev3-2024/assets/64193958/7fd4ac14-37c8-4f36-8a71-49a0c9fa1cf4)

