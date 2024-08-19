La réalisation de ce tp consiste en la sécurisation du serveur mail qui a été au préalable configuré et nous a été remis sous forme d'image Docker docker-mail-server, disponible sur le [Docker Hub](https://hub.docker.com/r/mailserver/docker-mailserver#!).
# 1 Configuration au niveau du DNS
Dans cette partie, nous avons defini dans le fichier de zone du vps le Resource Record de type MX pour indiquer le nom de votre serveur de mail et ce dernier est mail.l2-8.ephec-ti.be<br>

![image](https://github.com/siwar142001/dev3-2024/assets/64193958/04d2bebf-8964-4da9-9d5a-625f96e09e1d)
## 1.2. Récupération des fichiers du serveur mail
Commande pour récupérer le serveur mail
`DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"`

Editez le fichier **mailserver.env** et mettre la variable SSL_TYPE à la valeur letsencrypt.<br>
![image](https://github.com/aurelle-awountsa/admin2024/assets/64193958/b362a1e4-9df2-42af-8038-067b73e9c104)
## 1.3. Certificats TLS
Générer le certificat `sudo certbot certonly --standalone -d mail.l2-8.ephec-ti.be`
![image](https://github.com/user-attachments/assets/7f98f4bb-da56-4492-b0fe-da56a9d20ef8)
## 1.4. Demarrage et test du serveur
![image](https://github.com/user-attachments/assets/6dbea373-a675-4790-b221-af2ad5a8d346)
![image](https://github.com/user-attachments/assets/393f0ee9-ef3c-4771-85a3-2d4c287cdef3)</br>
##### Tester la connexion TLS:  openssl s_client -connect mail.l2-8.ephec-ti.be:587 -starttls smtp
![image](https://github.com/user-attachments/assets/e960486b-7c04-4ad9-b312-92f09d6effae)

Lors du démarrage, le serveur mail va demander la configuration d’une première adresse mail endéans les deux minutes.
![image](https://github.com/user-attachments/assets/14b27ecf-aa42-4691-a9f6-584bb7775330)
Cela peut se faire via la commande : docker exec -ti \mailserver setup email add user@example.com

### Tester l'envoie des message
* En interne 
![image](https://github.com/user-attachments/assets/bc039deb-33b9-4033-8a20-aba2c752e66e)
* En externe
On recoit un mail nous disant que le mail ne peut être délivré
![image](https://github.com/user-attachments/assets/2e17fd24-17b6-42f3-a0e9-32f83d84775a)
# 2. Sécurisation du service mail
### Test avec MXToolbox 
![image](https://github.com/user-attachments/assets/04b33c26-4aec-4105-8579-f95d6142ea30)
## 2.1. Analyse du chiffrement TLS
Démarrez une capture Wireshark sur votre poste client avant d’envoyer un message depuis un compte de votre domaine, puis de le recevoir.
Pour l’envoi, quel est le numéro de port utilisé? S’agit-il de TLS implicite ou explicite (voir STARTTLS) ?
![image](https://github.com/user-attachments/assets/3b737f86-27a9-47d1-8c4d-005194ca0ffb)
* Pour l'envoie, le port utilisé est 3534
* Pour la reception, le port utilisé est le port 993
* Le protocol utilisé est TLS
## SPF
Afin de configurer le SPF, nous avons ajouter la ligne suivante dans le fichier de zone: `l2-8.ephec-ti.be. IN TXT "v=spf1 mx -all" ` 
![image](https://github.com/user-attachments/assets/bbe6ca4d-351d-4dd3-b22f-f0c60f21f65a)</br>
Nous avons ensuite fait le test sur MXToolbox en choisissant **SPF Record Lookup**: le résultat obtenu
![image](https://github.com/user-attachments/assets/b9239a87-da96-4387-9131-d2775145b0a0)
## DKIM
Afin de configurer le DKIM, nous avons ajouter cette ligne ` - ./config/dkim:/etc/opendkim/keys` qui est un volume dans le fichier `compose.yml` et nous avons entrer la commande `docker exec -it mailserver setup config dkim
`. Ensuite, nous avons récupérer la clée générée par cette commande en suivant le chemin `config/dkim/l2-8.ephec-ti.be` et la clée se trouvait dans le fichier `mail.txt`
![image](https://github.com/user-attachments/assets/dc68391f-435a-4ee2-8426-89643dbf9ad5)
## DMARC
![image](https://github.com/user-attachments/assets/76c94026-4b2d-4ec5-a669-e132aa334cbf)