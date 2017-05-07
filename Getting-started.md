# Contents

The aim of the Getting Started guide is to help Khermes users start playing around with the tool by setting up an environment and an example of data generation use case. The use case will generate data for a pretend music on-line platform. So, we'll be simulating users playing songs by creating a template that includes: song title, artist, genre, album, duration, rating, city and so on...

1. [Docker-compose](https://github.com/Stratio/khermes/wiki/Getting-started#Docker-compose)

## Docker-compose

The easiest way to start playing around with khermes is by taking advantage of the docker-compose file that we have created for you. As a requirement you would need to install docker, see the docker official doc for further details: [Install docker](https://docs.docker.com/engine/installation/)

Once you have installed docker, go to the docker directory of the khermes project and execute the following command:

`docker-compose -f landoop-demo-compose.yml up`

This command will start the following components:

* Khermes cluster (1 seed, 3 nodes)
* [Landoop development environment](http://www.landoop.com/kafka/fast-data-dev/), that includes: Confluent OSS, Web tools and connectors.
* Elasticsearch
* Kibana

After the docker images get downloaded (it might take a while) you will have the following environment up & running:
[[https://github.com/Stratio/khermes/blob/master/doc/getting-started-env.jpg|alt=getting-started-environment]]

Once the docker images have been downloaded and everything is running follow the next steps to have the demo running on your box:

### 1. Setting up Khermes

We have create a handy web console to easily interact with your khermes cluster. To access the console access to the following url using your favourite browser:

`http://localhost:8080/console`

You should see the following console:

[[https://github.com/Stratio/khermes/blob/master/doc/khermes-console.png|alt=khermes-console]]

Try typing help to get the list of available commands!!

Khermes need four configurations to start producing data: the twirl template that khermes will use to produce data, the kafka cluster that khermes will get connected to, the avro configuration that will be stored within the schema registry and finally the own khermes configuration. This configurations will be stored in zookeeper , this way, you will be able to re-use them the next time you start your khermes cluster.

So let's start configuring the twirl template, to do so type the following command within the khermes web console:

`khermes> create kafka-config`

`khermes> kafka-config> Please introduce the kafka-config name>`

You should introduce a name for the kafka config that will be stored in zookeeper. And after that the console will ask you for a kafka configuration:

`khermes> kafka-config> Please introduce the kafka-config>`

Copy and paste the following kafka configuration example:

```
kafka {
  bootstrap.servers="localhost:9092"
  key.serializer = "io.confluent.kafka.serializers.KafkaAvroSerializer"
  value.serializer = "io.confluent.kafka.serializers.KafkaAvroSerializer"
  schema.registry.url = "http://localhost:8081"
}
```
Now it's time to configure the twirl template:

```
khermes> create twirl-template
khermes> twirl-template> Please introduce the twirl-template name> t1
```
And then copy and paste the following twirl template example:

```
@import scala.util.Random
@import com.stratio.khermes.helpers.faker.Faker

@(faker: Faker)
@defining(faker.Geo.geolocation, faker.Music.playedSong) { case (randomGeo, randomSong) =>
  {
    "song": "@(randomSong.song)",
    "artist": "@(randomSong.artist)",
    "album": "@(randomSong.album)",
    "genre": "@(randomSong.genre)",
    "playduration": @(faker.Number.number(3,Positive)),
    "rating": @(faker.Number.rating(5)),
    "user": "@(faker.Name.fullName)",
    "userType": "@(Seq("free", "membership")(Random.nextInt(2)))",
    "city": "@(randomGeo.city)",
    "location": "@(randomGeo.latitude),@(randomGeo.longitude)"
    "startTime": "@(s"${Random.nextInt(24)}:${Random.nextInt(60)}:${Random.nextInt(60)}.${Random.nextInt(1000)}")"
  }
}
```

TODO!!

1. CONFIGURACION KHERMES (GENERATOR-CONFIG, AVRO-CONFIG)
2. CREAR ELASTIC CONECTOR
3. CREAR ELASTIC TEMPLATE? INDEX?
4. START
5. CHECK EVERYTHING WORKING
