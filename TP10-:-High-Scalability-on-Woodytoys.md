## Microservices
Dans cette partie, nous allons diviser notre infrastructure en microservices afin de repartir la charge de l'api sur les différentes machines.

* Service d'authentification : pour les endpoints relatifs aux utilisateurs (/api/users/). 
* Service des produits : pour les endpoints relatifs aux produits (/api/products/). 
* Service des commandes : pour les endpoints relatifs aux commandes (/api/home/*).
Pour la création de micro-services, nous avons créé un seul sachant que les autres pour être créer suivrons le même procéssu 

```
//home_service.py


from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Bonjour et bienvenue sur le site woody'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=3000)

```

```
//dockerfile


FROM python:3.9-slim


WORKDIR /app

COPY requirements.txt /app/requirements.txt

RUN pip install -r requirements.txt

EXPOSE 3000

COPY ./app /app

CMD ["python", "home_service.py"]

```
```
//requirements.txt


Flask==2.0.2
Werkzeug==2.0.2
redis
```

```//compose.yml

version: "3.9"

services:
  db:
    image: daat007/woody_database:latest
    cap_add:
      - SYS_NICE
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    image: daat007/woody_api:latest
    deploy:
      replicas: 2

  front:
    image: daat007/woody_front:latest

  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    restart: always

  reverse:
    image: daat007/woody_rp:latest
    ports:
      - "8080:8080"
    depends_on:
      - front
      - api

  home:
    image: daat007/woody_home:v2
    ports:
      - "3000:3000"
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure```

![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/6a0c4e41-d522-457d-88b7-291faeeb82b7)

## Communication Assynchrone
Dans le cadre de ce TP, nous allons utiliser RabbitMQ, qui est un service de messagerie basé sur des files d’attente: des (micro)service peuvent envoyer des messages et d’autres peuvent venir lire ses messages (pour faire des choses en fonction).
