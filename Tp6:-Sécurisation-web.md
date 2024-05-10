![image](https://github.com/siwar142001/dev3-2024/assets/64193958/fa20aae0-6e08-4609-9e65-b0768a3fb69e)

auto signature
![image](https://github.com/siwar142001/dev3-2024/assets/64193958/68b2d3a5-9cfd-4052-ac06-48b73e0915dd)
Et pour visualiser le certificat obtenu :

openssl x509 -noout -text -in certificate/nginx-selfsigned.crt

On peut constater qu’il est effectivement auto-signé, puisque le champ “Issuer” est identique au champ “subject”.
![image](https://github.com/siwar142001/dev3-2024/assets/64193958/52051930-96f8-45d1-b1f7-61cac51dddf2)
