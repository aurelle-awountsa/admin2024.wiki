![image](https://github.com/siwar142001/dev3-2024/assets/64193958/fa20aae0-6e08-4609-9e65-b0768a3fb69e)

auto signature
![image](https://github.com/siwar142001/dev3-2024/assets/64193958/68b2d3a5-9cfd-4052-ac06-48b73e0915dd)
Et pour visualiser le certificat obtenu :

openssl x509 -noout -text -in certificate/nginx-selfsigned.crt

On peut constater qu’il est effectivement auto-signé, puisque le champ “Issuer” est identique au champ “subject”.
![image](https://github.com/siwar142001/dev3-2024/assets/64193958/52051930-96f8-45d1-b1f7-61cac51dddf2)
## Obtention automatique d’un certificat Let’s Encrypt pour le site www

Une fois que l'installation de cerbot et du module nginx` sudo apt install certbot python3-certbot-nginx` terminée,il faut à présent obtenir le certificat `sudo certbot --nginx -d www.lx-y.ephec-ti.be`
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/fa86f432-decf-44ec-b840-7e41946ac153)
1. Trouvez les trois challenges ACME proposés par let’s encrypt, et le token utilisé
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/bc2d4ef5-2c48-42df-a4c8-9a2ee57d25bf)
2. Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/922bd56f-ded8-40bf-9b10-bfc1b6c2cceb)
3. Quelle est l’URL où se trouve le token sur votre serveur nginx?
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/826f5ce3-aa43-4142-a533-b703de00c905)
4. Voyez-vous le certificat reçu? De combien de parties se compose-t-il?
Oui il se compose de 2 partie encadrée chacune par `-----BEGIN CERTIFICATE-----
` et `-----END CERTIFICATE-----
`
5. Où sont stockés les fichiers du certificat et de la clé privée générées par certbot?
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/4fae9bb1-c1dd-4538-9787-b179556b55e9)



