# Domain: User

## Fluxo de execução: Criar-Usuário
### Descrição do fluxo:
1. O usuário envia uma requisição para o API Gateway.
2. O API Gateway recebe a requisição e a roteia para o barramento Java.
3. O barramento Java processa a requisição e faz uma requisição Síncrona para o microsserviço create-user.
4. O microsserviço cria o usuário e faz uma requisição Síncrona para o microsserviço que gera um código para ativação do E-mail.
5. O microsserviço que gera código de validação do E-mail faz uma requisição Síncrona para o microsserviço que publica a notificação por E-mail.
6. Todos os serviços compartilham o mesmo TraceId que é coletado pelo OpenTelemetry.

### Diagrama de Sequência

![Diagrama de Sequência](https://raw.githubusercontent.com/ivanfigueiredo/arquitetura-distribuida/master/diagrams/diagrama_execucao_create_user.jpeg)

# Domain: Client

# Domain: Account