Le fichier de configuration d'exemple ce trouve dans le répertoire **examples/develop/** sous le nom de **docker-compose.yml**

copier le a la racine du projet et editer le
Ce fichier (.yml) est au format YAML (YAML Ain't Markup Language), il suit une logique propre a son format.
Les espaces devant chaque text de son contenu sont **important**

"services:" est un bloc comprenant chaque eggdrop souhaiter
```
services:
  eggnet-master:
    ..
  eggnet-slave1:
    ..
  eggnet-slave2:
    ..
```
Chaque service sera un eggdrop; vous devez spécifier autant de services (a nom unique) que vous désirer d'eggdrop a votre eggnet
sous chaque services, vous avez les options de ceux ci avec des sous bloques
```
  eggnet-master:
    build: 
      ...
    environment:
      ..
    container_name: "eggnet-master"
    restart: always
    volumes:
      ..
    ports:
      ..
    networks:

```
* build : sont les options de la construction de l'image "eggnet"
* environment : contient les options pour configurer votre service eggnet
* container_name : est le nom que l'image/contenaire aura. il permettra de le différencier des autres dans "docker-compose"
* restart : Et si le service s'arrête (plantage, ou "die" du eggdrop), si il doit redémarrer, par default il est sur always "toujours"
* volumes : Les volumes sont le répertoire à mapper entre votre machine et celui du services. 
* ports : permet de mapper un port local a un port du services -> relier un port de votre machine au port eggdrop du services
* networks: défini un réseau virtuel dans le quel les eggnet appartiendrons et s'échangerons entre eux. 




