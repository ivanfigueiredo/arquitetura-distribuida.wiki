# Diagrama de alto nível da arquitetura

![Diagrama Geral de Arquitetura](https://raw.githubusercontent.com/ivanfigueiredo/arquitetura-distribuida/master/diagrams/diagrama_geral.jpeg)


# Descrição dos principais componentes e suas interações

## 1. Kong API Gateway

<ul>
<li>Centraliza e expõe as APIs do sistema.</li>
<li>Autentica e autoriza requisições antes de encaminhá-las para os microsserviços.</li>
<li>Atua como um ponto de entrada único para todas as requisições externas.</li>
</ul>

## 2. Barramento (Java)

<ul>
<li>Recebe requisições do API Gateway e publica eventos no RabbitMQ.</li>
<li>Garante que as mensagens sejam entregues de maneira confiável aos microsserviços subscritos.</li>
<li>Envia traces e logs para o OpenTelemetry.</li>
</ul>

## 3. RabbitMQ

<ul>
<li>Facilita a comunicação assíncrona entre os microsserviços através de Exchanges, Routing Key e filas.</li>
<li>Permite que os microsserviços publiquem e consumam eventos de maneira desacoplada.</li>
</ul>

## 4. Microsserviços (User, Client, Account)

<ul>
<li>Implementam a lógica de negócio específica de cada domínio.</li>
<li>Interagem com seus respectivos bancos de dados para armazenar e recuperar informações.</li>
<li>Publicam e consomem eventos via RabbitMQ para coordenar ações entre si.</li>
<li>Enviam traces e logs para o OpenTelemetry.</li>
</ul>

## 5. Banco de dados

<ul>
<li>Cada domínio possui seu próprio banco de dados isolado em um contêiner Docker.</li>
<li>Apenas o microsserviço correspondente e o Flyway têm acesso ao banco de dados específico do domínio.</li>
</ul>

## 6. Flyway

<ul>
<li>Gerencia as migrações de banco de dados para garantir que os schemas estejam atualizados.</li>
<li>Executa scripts de migração conforme necessário durante o ciclo de vida do sistema.</li>
</ul>

## 7. Centralização de Logs e Traces com OpenTelemetry

<ul>
<li>OpenTelemetry: Coleta e envia traces e logs dos serviços para Grafana Tempo e Grafana Loki.</li>
<li>Grafana Tempo: Utilizado para rastreamento distribuído.</li>
<li>Grafana Loki: Utilizado para centralização e consulta de logs.</li>
</ul>