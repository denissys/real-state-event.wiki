# Realtime State Events

## Objetivo
A solução de **realtime state events** tem como objetivo capturar a disponibilidade de aplicações e dispositivos _(podendo ser um Mobile App, sensores de IoT, aplicações em geral)_, transformando esses dados em métricas que auxiliem a identificar problemas em tempo real, como também a classificar os sellers.

## Arquitetura

### Big Pigture

![](https://raw.githubusercontent.com/denissys/ifood-backend-connection-test/master/doc/assets/bigpicture-realtime-state-events.png)

### MQTT Pub/Sub layers

![](https://github.com/denissys/ifood-backend-connection-test/blob/master/doc/assets/components-mqtt-architecture.png?raw=true)

### Client Metrics Manager

* Métricas de disponibilidade (Por hora)
  * Nessa primeira versão foi possível calcular a disponibilidade (Online/Offline)
  * Com os dados gerados no Redis também permite criar consultas para obter o status em tempo real, como:
    * Lista de clients offline nos últimos X minutos (existe um hash [lastHitTS] que armazena o ultimo update de Keep-Alive)
    * Health checks de porcentagem de clients OK e NOK nos últimos X minutos
    * Gerar score rating no **Commercial Dashboard (V2)** e **Seller Metrics API (V2)**, tanto de dados históricos quanto em tempo real
      * ![](https://www.elementous.com/wp-content/uploads/2015/06/elementous-wordpress-rating-manager.png)
  * Exemplo de informação gerada:
```bash
% Available Online (clientId: 14, date: 20180108 at 02:00) = 62%
{ 
    "_id" : ObjectId("5a55a5bf7a7794ce49738ae3"), 
    "type" : "hourly", 
    "clientId" : "23456", 
    "date" : ISODate("2018-01-10T02:00:00.000+0000"), 
    "hour" : NumberInt(2), 
    "maxHits" : NumberInt(60), 
    "clientHits" : NumberInt(44), 
    "percentOnlineTime" : 73.33, 
    "onlineTimeInMin" : NumberInt(44), 
    "offlineTimeInMin" : NumberInt(16)
}
```
  * Com a métrica **percentOnlineTime** temos um indicador de qualidade do seller. Podemos listar/ordenar os melhores/piores sellers com simples queries, além de poder tirar a média do seu score por período.

## Componentes

* **V1**
  * **Client Emulator**
    * _Microservice que emula dispositivos / aplicações que necessitam publicar o estado de Keep-Alive em uma solução de Pub/Sub_
  * **Client State Manager**
    * _Microservice que recebe o estado de Keep-Alive dos clients, escutando as mensagens do servidor MQTT (Subscribe channel), persistindo os eventos em uma base de dados in-memory (Redis)_
  * **Client Metrics Manager**
    * _Microservice responsável por consolidar os dados de Keep-Alive dos clients gerando métricas, como disponibilidade dos clients, qualidade do tempo de conexão, gerar score dos sellers, etc_
  * **Schedule API**
    * _Rest API (microservice) responsável pela geração e consulta de eventos de agendamento dos sellers, onde eles podem programar períodos onde estarão offline com base em status específicos_

## Estrutura de dados

A ideia de usar uma base de dados do tipo key-value store (Redis) foi para resolver alguns problemas:

1. Alta performance para gravação/leitura de dados, armazenando os dados em memória (possibilidade de persistência física [**snapshotting**] ou escalar na horizontal)
2. Para o nosso case de Keep-Alive, com o Redis foi necessário um único comando como o HINCRBY para realizar INSERT/UPDATE do valor de uma chave de forma incremental, criando um contador de HITs a cada vez que um sinal de Keep-Alive é recebido. Em um banco de dados relacional, teríamos diversas operações como SELECT, INSERT, UPDATE, com o uso de Sequences/PKs, ocasionando um problema comum de concorrência que gera locks e baixa performance
3. Outro aspecto importante é a volumetria, a chave foi estruturada de forma que não gere uma quantidade gigantesca de dados por client, assim como o valor armazenado não cria uma estrutura de dados de forma linear para que seja consolidado futuramente. Veja a nossa estrutura de key/value:
```bash
     cli_type  |id |date    |hour
     ----------+---+--------+----
key: app_seller-101-20180108-01

value: 'hit' 40
value: 'lastHitTS' 1515461801912
```
_Gerando poucos bytes para cada registro, onde +100k de clients X 24 horas gerariam alguns poucos megabytes por dia_

4. Explorar o recurso de TTL expire para ter o expurgo de dados de forma automática, sem a necessidade de criar rotinas de expurgo de dados
5. Utilizar o comando SCAN do Redis com o uso de CURSOR e MATCH para trabalhar com listas de forma paginada, sem a necessidade de desenvolver um algoritmo de paginação e realizar consultas de COUNT

## Conclusão

O foco desse projeto foi criar uma solução que possa atender uma grande volumetria de clients fornecendo dados de Keep-Alive em tempo real de maneira simples e leve. No caso de dispositivos mobile / IoT, foi pensado em algo que consuma pouca banda de dados e pouca bateria, além de uma solução segura e que possa garantir a qualidade do serviço.

A arquitetura escolhida foi a de microservices + Pattern Pub/Sub, além de banco de dados In-Memory, NoSQL e um protocolo de mensageria leve. Também foi pensando em uma arquitetura que seja escalável em uma solução de Cloud, onde todos os microservices podem ser conteinerizados e ter um processo de CI/CD simples, que não gerem indisponibilidade dos dispositivos, não gerem perda de dados durante o processo de deploy.

## Planejamento/Pendências

Alguns requisitos precisam ser continuados, tanto para melhoria quanto para dar continuidade ao MVP desse produto de **Realtime State Events**.

* **V1**
  * **Client State Manager**
    * _Gravar lista de timestamp de cada minuto do client utilizando REDIS HMSET_
  * **Client Metrics Manager**
    * _Implementar o conceito de Pub/Sub Channel do Redis_
  * **Schedule API**
    * _Implementar regras de validação de negócio mais fortes_
  * **Seller Metrics API**
    * Expor serviço para consulta de métricas
    * Expor serviço para listar melhores/piores sellers
  * Criar todos os scripts para a simulação (em andamento)
  * Criar uma simulação com +100k de clients
  * Organizar as configurações de conexão do Redis e Mongo no Projetos, assim como variáveis de ENV
