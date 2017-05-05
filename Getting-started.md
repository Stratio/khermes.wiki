# Contents

1. [Docker-compose](https://github.com/Stratio/khermes/wiki/Getting-started#Docker-compose)

## Docker-compose

The easiest way to start playing around with khermes is by taking advantage of the docker-compose file that we have created for you. As a requirement you would need to install docker, see the docker official doc for further details: [Install docker](https://docs.docker.com/engine/installation/)

Once you have installed docker, go to the docker directory of khermes project and execute the following command:

`docker-compose -f full-demo-compose.yml up`

This command will start the following components:

* Khermes cluster (1 seed, 3 nodes)
* Kafka cluster
* Confluent kafka schema-registry
* Confluent kafka connect
* Elasticsearch
* Kibana

With these components you will have the following development environment:

[METER ESQUEMA]

PASOS
-----

1. CONFIGURACION KHERMES (KAFKA, TWIRL-TEMPLATE, GENERATOR-CONFIG, AVRO-CONFIG)
2. CREAR ELASTIC CONECTOR
3. CREAR ELASTIC TEMPLATE? INDEX?
4. START
5. CHECK EVERYTHING WORKING
