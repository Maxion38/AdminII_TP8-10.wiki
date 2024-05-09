## Analyse de swarm
* Grâce à docker node ls, on peut voir tous les nodes d'un swarm. Pour chauqes nodes, on y voit l'id, le nom de l'host, le status, et d'autres information pratiques.
 
~$ docker node ls<br>
| ID                          | HOSTNAME | STATUS | AVAILABILITY | MANAGER STATUS | ENGINE VERSION |
|-----------------------------|----------|--------|--------------|----------------|----------------|
| 912tmromv4iggr8zkckz4hgd7 * | Maxime   | Ready  | Active       | Leader         | 26.1.1         |
| xgnxzu4o26xxnroen1gqa5oqc   | ubuntu   | Ready  | Active       |                | 20.10.9        |
 
* Pour changer le type d'un node:<br>
docker node promote <ID> -> pour passer un node à manager<br>
docker node demote <ID> -> pour passer un node à worker
 
* Creer un service avec plusieurs réplica<br>

docker service create --name web -p 8080:80 --replicas 2 maxion78/web-img:1<br>
Ici nous publions le port 8080 sur tous les vps que le service gère. Ici --replicas 2 veut dire que le prot sera publié sur 2 vps. (si il y en a au moins 2)<br>
~# docker service ps <service> -> nous montre que le serveur web tourne en mode service sur deux nodes.

| ID           | NAME  | IMAGE                | NODE   | DESIRED STATE | CURRENT STATE          | ERROR | PORTS |
|--------------|-------|----------------------|--------|---------------|------------------------|-------|-------|
| pswbjdua02yv | web.1 | maxion78/site-test:1 | ubuntu | Running       | Running 18 seconds ago |       |       |
| hzh6gq9mc2ou | web.2 | maxion78/site-test:1 | Maxime | Running       | Running 35 seconds ago |       |       |
|              |       |                      |        |               |                        |       |       |

* Pour mettre à jour un service sans le stopper
Il faut utiliser docker, par example :<br>
docker service scale <votre_service>=3<br>
ou<br>
docker service update --image=<votre_nouvelle_image> <votre_service>