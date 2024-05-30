## Explication du problème initial
Lors du TP10, il nous a été demandé de mettre en place un massage brocker ceci en utilisant Rabbitmq; la mise en place consiste à créer un producteur(celui qui envoie un message dans la queue) et un receveur (qui lui est chargé de recevoir le message afin d'exécuté une action). Lors de la création de ces deux ééléments, j'ai eu des méssages d'erreur avec un code qui semblait plutôt correct et ayant au préalable créer (installerà le service rabbitmq.
## Collecte des Symptômes
### `Docker ps`
En exécutant la commande `docker ps` le container semble fonctionné et est en cours d'exécution
### `Docker logs`
L'exécution de la commande `docker logs rabbitmq` nous montre au début que tout semble fonctionné pour le mieux 
```
aurelle@primaryvps:~/woody_10/services$ curl http://172.28.0.6:3000
Bonjour et bienvenue sur le site woodyaurelle@primaryvps:~/woody_10/services$ docker service logs l2-8_stack_rabbitmq
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | =INFO REPORT==== 29-May-2024::11:34:50.343056 ===
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |     alarm_handler: {set,{system_memory_high_watermark,[]}}
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:13.843852+00:00 [notice] <0.44.0> Application syslog exited with reason: stopped
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:13.887511+00:00 [notice] <0.254.0> Logging: switching to configured handler(s); following messages may not be visible in this log output
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:13.894416+00:00 [notice] <0.254.0> Logging: configured log handlers are now ACTIVE
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:13.964740+00:00 [info] <0.254.0> ra: starting system quorum_queues
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:13.964924+00:00 [info] <0.254.0> starting Ra system: quorum_queues in directory: /var/lib/rabbitmq/mnesia/rabbit@54e1f4ec3726/quorum/rabbit@54e1f4ec3726
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.352820+00:00 [info] <0.268.0> ra system 'quorum_queues' running pre init for 0 registered servers
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.433154+00:00 [info] <0.269.0> ra: meta data store initialised for system quorum_queues. 0 record(s) recovered
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.526256+00:00 [notice] <0.274.0> WAL: ra_log_wal init, open tbls: ra_log_open_mem_tables, closed tbls: ra_log_closed_mem_tables
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.611185+00:00 [info] <0.254.0> ra: starting system coordination
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.611313+00:00 [info] <0.254.0> starting Ra system: coordination in directory: /var/lib/rabbitmq/mnesia/rabbit@54e1f4ec3726/coordination/rabbit@54e1f4ec3726
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.617576+00:00 [info] <0.282.0> ra system 'coordination' running pre init for 0 registered servers
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.624794+00:00 [info] <0.283.0> ra: meta data store initialised for system coordination. 0 record(s) recovered
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.626060+00:00 [notice] <0.288.0> WAL: ra_coordination_log_wal init, open tbls: ra_coordination_log_open_mem_tables, closed tbls: ra_coordination_log_closed_mem_tables
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.637435+00:00 [info] <0.254.0> ra: starting system coordination
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:14.637543+00:00 [info] <0.254.0> starting Ra system: coordination in directory: /var/lib/rabbitmq/mnesia/rabbit@54e1f4ec3726/coordination/rabbit@54e1f4ec3726
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:15.223301+00:00 [info] <0.254.0> Waiting for Khepri leader for 30000 ms, 9 retries left
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:15.237854+00:00 [notice] <0.292.0> RabbitMQ metadata store: candidate -> leader in term: 1 machine version: 0
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:15.342173+00:00 [info] <0.254.0> Khepri leader elected
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.796906+00:00 [info] <0.254.0>
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.796906+00:00 [info] <0.254.0>  Starting RabbitMQ 3.13.2 on Erlang 26.2.5 [jit]
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.796906+00:00 [info] <0.254.0>  Copyright (c) 2007-2024 Broadcom Inc and/or its subsidiaries
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.796906+00:00 [info] <0.254.0>  Licensed under the MPL 2.0. Website: https://rabbitmq.com
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   ##  ##      RabbitMQ 3.13.2
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   ##  ##
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   ##########  Copyright (c) 2007-2024 Broadcom Inc and/or its subsidiaries
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   ######  ##
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   ##########  Licensed under the MPL 2.0. Website: https://rabbitmq.com
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Erlang:      26.2.5 [jit]
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   TLS Library: OpenSSL - OpenSSL 3.1.5 30 Jan 2024
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Release series support status: supported
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Doc guides:  https://www.rabbitmq.com/docs
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Support:     https://www.rabbitmq.com/docs/contact
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Tutorials:   https://www.rabbitmq.com/tutorials
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Monitoring:  https://www.rabbitmq.com/docs/monitoring
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Upgrading:   https://www.rabbitmq.com/docs/upgrade
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Logs: <stdout>
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Config file(s): /etc/rabbitmq/conf.d/10-defaults.conf
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    |   Starting broker...2024-05-29 11:35:17.812873+00:00 [info] <0.254.0>
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.812873+00:00 [info] <0.254.0>  node           : rabbit@54e1f4ec3726
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.812873+00:00 [info] <0.254.0>  home dir       : /var/lib/rabbitmq
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.812873+00:00 [info] <0.254.0>  config file(s) : /etc/rabbitmq/conf.d/10-defaults.conf
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.812873+00:00 [info] <0.254.0>  cookie hash    : kARA5a5u0FzVSACBkRGvuA==
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.812873+00:00 [info] <0.254.0>  log(s)         : <stdout>
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:17.812873+00:00 [info] <0.254.0>  data dir       : /var/lib/rabbitmq/mnesia/rabbit@54e1f4ec3726
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.334868+00:00 [info] <0.254.0> Running boot step pre_boot defined by app rabbit
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.335011+00:00 [info] <0.254.0> Running boot step rabbit_global_counters defined by app rabbit
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.335454+00:00 [info] <0.254.0> Running boot step rabbit_osiris_metrics defined by app rabbit
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.335606+00:00 [info] <0.254.0> Running boot step rabbit_core_metrics defined by app rabbit
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.335783+00:00 [info] <0.254.0> Running boot step rabbit_alarm defined by app rabbit
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.393760+00:00 [info] <0.329.0> Memory high watermark set to 779 MiB (817810636 bytes) of 1949 MiB (2044526592 bytes) total
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.419926+00:00 [info] <0.331.0> Enabling free disk space monitoring (disk free space: 8914710528, total memory: 2044526592)
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.420057+00:00 [info] <0.331.0> Disk free limit set to 50MB
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.427796+00:00 [info] <0.254.0> Running boot step code_server_cache defined by app rabbit
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.427983+00:00 [info] <0.254.0> Running boot step file_handle_cache defined by app rabbit
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.447911+00:00 [info] <0.334.0> Limiting to approx 1048479 file handles (943629 sockets)
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.450481+00:00 [info] <0.335.0> FHC read buffering: OFF
l2-8_stack_rabbitmq.1.jxi3vvqlb0l1@primaryvps    | 2024-05-29 11:35:22.450631+00:00 [info] <0.335.0> FHC write buffering: ON
```
### `Python`
En exécutant la commande `python3 consumer.py`, je reçois un méssage d'erreur
```
aurelle@primaryvps:~/woody_10/services/worker$ python3 consumer.py
Traceback (most recent call last):
  File "consumer.py", line 11, in <module>
    connection = pika.BlockingConnection(connection_parameters)
  File "/home/aurelle/.local/lib/python3.7/site-packages/pika/adapters/blocking_connection.py", line 360, in __init__
    self._impl = self._create_connection(parameters, _impl_class)
  File "/home/aurelle/.local/lib/python3.7/site-packages/pika/adapters/blocking_connection.py", line 451, in _create_connection
    raise self._reap_last_connection_workflow_error(error)
  File "/home/aurelle/.local/lib/python3.7/site-packages/pika/adapters/utils/selector_ioloop_adapter.py", line 567, in _resolve
    self._flags)
  File "/usr/lib/python3.7/socket.py", line 748, in getaddrinfo
    for res in _socket.getaddrinfo(host, port, family, type, proto, flags):
socket.gaierror: [Errno -2] Name or service not known

```
## Description du problème
L'erreur **_socket.gaierror: [Errno -2] Name or service not known_** indique que le programme n'a pas pu résoudre le nom d'hôte rabbitmq en une adresse IP. Cela peut se produire lorsque le nom d'hôte n'est pas défini dans le fichier /etc/hosts ou que le service RabbitMQ n'est pas accessible à partir de cet hôte.
## Outils utilisé pour la résolution
* Réexécuter la commande `python3 consumer.py` plusieurs fois
* Vérifiez la résolution du nom d'hôte : Assurez-vous que le nom d'hôte rabbitmq est correctement défini dans le fichier /etc/hosts ou qu'il peut être résolu par le système DNS.
* Assurez-vous que RabbitMQ est accessible : Vérifiez que le service RabbitMQ est en cours d'exécution et accessible depuis l'hôte où s'exécute votre script. Vous pouvez essayer de vous connecter au gestionnaire RabbitMQ via le navigateur ou en utilisant l'interface de ligne de commande.
*  exécuter cette commande `docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
`
## Correction du problème et validation de la solution

En changeant host='rabbitmq' et en utilisant l' adresse IP du conteneur 172.17.0.2
docker Rabbitmq (dans mon cas, docker inspect rabbitmq),j'ai pu obtenir cette adresse IP et relancé la commande `python3 consumer.py`.
le problème a été résolu

## La conclusion
En conclusion, l'erreur était dû à une erreur de configuration et la connexion de pouvait pas s'établir car rabbitmq n'était pas reconnu et en changeant par l'adresse ip du container existant, la connexion a pu être établiet le problème a été résolu.
```


import pika
import os


def on_message_received(ch, method, properties, body):
    print(f"received new message: {body}")
    os.system('touch test.aa')

connection_parameters = pika.ConnectionParameters('172.17.0.2
')

connection = pika.BlockingConnection(connection_parameters)

channel = connection.channel()

channel.queue_declare(queue='letterbox')

channel.basic_consume(queue='letterbox',
                      on_message_callback=on_message_received,
                      auto_ack=True)


print("starting consuming")
channel.start_consuming()
```