[MongoDB](https://hub.docker.com/_/mongo) is a document database. 

Use `docker pull mango` to download the image.

Create a directory for the Mongo Docker-Compose file.

Create a docker-compose file in the directory called stack.yml

`vi stack.yml`

<pre>
version: '3.3'

services:

     mongo:
          image: mongo
          restart: always
          environment:
               MONGO_INITDB_ROOT_USERNAME: root
               MONGO_INITDB_ROOT_PASSWORD: genericPassword

     mongo-express:
          image: mongo-express
          restart: always
          ports:
            - 8081:8081
          environment:
               ME_CONFIG_MONGODB_ADMINUSERNAME: root
               ME_CONFIG_MONGODB_ADMINUSERNAME: example
</pre>

Write that into the stack.yml that you edit.

Run `docker-compose -f stack.yml` up and access it via a web browser on `http://`+`host-ip:8081`