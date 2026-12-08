# Project EAD

Plataforma backend educacional de ensino a distância, desenvolvida com **Java 21, Spring Boot 3.5 e Spring Cloud**, durante a Formação Decoder 2.0, ministrada por Michelli Brito.

O projeto explora a decomposição de uma aplicação em microsserviços, comunicação síncrona e assíncrona, descoberta de serviços, configuração centralizada, segurança e resiliência.

---

## 🎯 Objetivo

Demonstrar decisões de engenharia backend em uma arquitetura distribuída, utilizando serviços de usuários, cursos, notificações e pagamentos como contexto de negócio. O projeto tem finalidade educacional e não representa uma plataforma comercial em produção.

---

## 📌 Status atual

Código dos oito módulos Maven disponível no repositório. A revisão estática de 08/12/2026 identificou implementações de integração REST, mensageria, segurança, configuração centralizada, Circuit Breaker e arquitetura hexagonal. A execução integrada, a cobertura de testes e a implantação em nuvem ainda precisam ser validadas para esta documentação.

## 🛠️ Stack tecnológica

| Tecnologia | Papel |
| --- | --- |
| Java 21 | Linguagem principal |
| Spring Boot 3.5.x | Framework dos serviços |
| Spring Cloud 2025.0.2 | Infraestrutura distribuída nos POMs examinados |
| Spring Cloud Gateway MVC | Entrada e roteamento de requisições |
| Netflix Eureka | Registro e descoberta de serviços |
| Spring Cloud Config | Configuração centralizada |
| Spring Security / JWT | Autenticação e autorização |
| Spring Data JPA / PostgreSQL | Persistência |
| RabbitMQ / Spring AMQP | Comunicação assíncrona |
| RestClient | Comunicação HTTP síncrona |
| Resilience4j | Circuit Breaker |
| Log4j2 / ECS Logging | Logging estruturado (dependências no authuser) |
| Spring Boot Actuator | Recursos de monitoramento |
| Stripe SDK | Integração educacional de pagamentos |
| Maven | Build e dependências |

---

## 🏗️ Arquitetura atual

Representação conceitual dos módulos e integrações identificados; não é um mapa de deployment validado.

```mermaid
flowchart TD
    Client[Cliente] --> Gateway[API Gateway]
    Gateway -. roteamento .-> Auth[Authuser]
    Gateway -. roteamento .-> Course[Course]
    Gateway -. roteamento .-> Notification[Notification]
    Gateway -. roteamento .-> Payment[Payment]
    Auth -->|REST| Course
    Auth -->|Eventos de usuário| Broker[RabbitMQ]
    Broker -->|Eventos| Course
    Broker -->|Comandos| Payment
    Broker -->|Comandos| Notification
    Broker -->|Comandos| Hex[Notification Hex]
    Payment --> Stripe[Stripe - integração de teste]
    Registry[Eureka Service Registry]
    Config[Config Server]
    Gateway -. descoberta .-> Registry
    Config -. registro .-> Registry
    Gateway -. configuração .-> Config
```

`notification-hex` representa a abordagem hexagonal do serviço de notificações; o diagrama não pressupõe que as duas variantes devam executar simultaneamente.

## 📂 Estrutura do repositório

```text
project-ead/
├── api-gateway/
├── authuser/
├── config-server/
├── course/
├── notification/
├── notification-hex/
├── payment/
├── service-registry/
└── collections/
```

| Módulo | Responsabilidade |
| --- | --- |
| api-gateway | Entrada para a arquitetura distribuída |
| service-registry | Registro e descoberta via Eureka |
| config-server | Centralização de configurações |
| authuser | Usuários, autenticação e autorização |
| course | Domínio de cursos e consumo de eventos de usuários |
| notification | Processamento de notificações |
| notification-hex | Variante com portas e adaptadores |
| payment | Processamento de comandos de pagamento e integração Stripe |

---

## 🔄 Comunicação síncrona

O `CourseClient`, no módulo `authuser`, utiliza `RestClient` para consultar cursos associados a um usuário. A chamada propaga o cabeçalho de autorização e trata falhas HTTP e de acesso ao serviço remoto.

```text
Authuser → CourseClient → RestClient → Course
```

A comunicação síncrona oferece resposta imediata, mas introduz dependência temporal entre serviços.

## 📬 Comunicação assíncrona

O `UserEventPublisher` publica eventos por meio de `RabbitTemplate`. O `UserConsumer` do módulo `course` consome eventos de uma exchange FANOUT e aplica operações CREATE, UPDATE e DELETE à representação local do usuário.

```text
Authuser → UserEventPublisher → RabbitMQ → UserConsumer → Course
```

Esse fluxo demonstra Event-Carried State Transfer. A atualização local reduz a necessidade de consultas remotas, mas exige atenção à consistência eventual, duplicidades e ordenação.

Os consumidores de pagamento e notificações utilizam comandos via exchanges TOPIC e filas duráveis. A durabilidade da fila, isoladamente, não garante entrega exatamente uma vez ou idempotência de negócio.

## 🛡️ Resiliência

O `CourseClient` utiliza `@CircuitBreaker(name = "circuitbreakerInstance")` com Resilience4j. Existem exemplos de retry e métodos de fallback no código, mas as respectivas anotações alternativas estão comentadas na versão examinada.

A configuração de limiares, timeouts e recuperação deve ser validada em testes de falha. Não se presume retry ativo nem fallback automático.

## 🔐 Segurança

O módulo `authuser` utiliza `SecurityFilterChain`, filtro JWT, sessões stateless, tratamento de acesso negado e hierarquia de papéis (ADMIN, INSTRUCTOR, STUDENT e USER). A autenticação é separada da autorização por papéis.

O Config Server e o Service Registry possuem dependências de Spring Security. As credenciais devem ser externas ao código. A implementação educacional não constitui auditoria de segurança.

## ⚙️ Configuração e descoberta de serviços

O `config-server` utiliza `@EnableConfigServer`. O Gateway importa configurações via `configserver:` e identifica o serviço `ead-config-server`. O Eureka Server e seus clientes compõem a infraestrutura de descoberta.

A centralização reduz duplicação de configuração, mas introduz dependências de inicialização e disponibilidade. As rotas efetivas e os parâmetros externos precisam ser conferidos no ambiente utilizado.

## 🧩 Arquitetura hexagonal

O módulo `notification-hex` separa domínio, portas e adaptadores. O `NotificationConsumer` recebe um comando RabbitMQ, converte o DTO para `NotificationDomain` e invoca `NotificationServicePort`.

```text
RabbitMQ → Adaptador de entrada → Porta → Núcleo de domínio
```

A abordagem busca reduzir o acoplamento entre regras de negócio e infraestrutura de mensageria.

## 💳 Pagamentos

O `PaymentConsumer` recebe comandos e delega ao serviço de pagamentos. `PaymentStripeServiceImpl` utiliza Payment Intents da Stripe, trata respostas de sucesso, recusa e erro e atualiza o estado do pagamento.

O código utiliza métodos de pagamento de teste. Não utilizar dados reais de cartão nem chaves de produção. A formação aborda Saga Pattern, mas a implementação completa de compensações e garantias de consistência distribuída não foi validada nesta revisão.

## 🔎 Observabilidade

O `authuser` inclui Log4j2, ECS Logging, Actuator e filtro de logging de requisições. A formação contempla Elastic Stack (ELK). A ingestão e visualização de logs em uma infraestrutura ELK completa não foram verificadas nesta revisão.

---

## ▶️ Execução local e testes

### Pré-requisitos

- JDK 21 e Maven (ou Maven Wrapper de cada módulo);
- PostgreSQL e RabbitMQ configurados para os serviços;
- fonte de configuração compatível com o Config Server;
- credenciais de teste da Stripe, se o fluxo de pagamento for exercitado.

```bash
git clone https://github.com/jardsguimaraes/project-ead.git
cd project-ead
```

Revise os arquivos `application.yaml`, `application-dev.yaml` e `application-prod.yaml` existentes em cada módulo. Configure as variáveis de ambiente e a fonte de configuração antes de iniciar os serviços. Por exemplo, o Gateway referencia `CONFIG_SERVER_USERNAME` e `CONFIG_SERVER_PASSWORD`. Não publique valores reais.

### Build e testes por módulo

```bash
cd authuser
./mvnw clean verify
```

Repita nos demais módulos, usando `mvn clean verify` quando necessário. Alguns testes podem exigir dependências externas. A existência de arquivos de teste não comprova aprovação da suíte.

### Inicialização sugerida

Em terminais separados, a partir da raiz do repositório:

```bash
(cd service-registry && mvn spring-boot:run)
# Em outro terminal, após o registro estar disponível:
(cd config-server && mvn spring-boot:run)
```

Após validar a configuração e a infraestrutura, inicialize `authuser`, `course`, `payment`, a variante de notificações apropriada e `api-gateway` com o mesmo comando em seus respectivos diretórios. A ordem exata depende das configurações externas; esta sequência é uma orientação, não uma execução comprovada.

### Validação funcional proposta

1. Verificar registro dos serviços e configuração centralizada.
2. Autenticar um usuário e validar autorização JWT.
3. Consultar cursos via integração REST.
4. Verificar publicação e consumo de eventos de usuário.
5. Exercitar comandos de notificação e pagamento com dados de teste.
6. Simular indisponibilidade do serviço Course e observar o Circuit Breaker.

---

## 🗺️ Roadmap

### Implementações identificadas

- [x] Estrutura de microsserviços e módulos Maven
- [x] Spring Cloud Gateway, Eureka e Config Server
- [x] Spring Security e JWT
- [x] Comunicação REST e Circuit Breaker
- [x] Eventos e comandos RabbitMQ
- [x] Variante de notificações com arquitetura hexagonal
- [x] Integração educacional Stripe

### Validação e possíveis evoluções

- [ ] Documentar variáveis de ambiente, portas e configuração externa sem segredos
- [ ] Validar build e execução integrada dos serviços
- [ ] Consolidar testes de integração e cenários de falha
- [ ] Verificar idempotência, reentrega e compensações distribuídas
- [ ] Validar observabilidade ponta a ponta
- [ ] Avaliar ambiente reproduzível com Docker Compose
- [ ] Avaliar Kafka e Kubernetes como evoluções independentes da formação original

## ⚠️ Limitações e cuidados

Não foram comprovados deploy atual, disponibilidade, escalabilidade, benchmarks, cobertura de testes, atomicidade distribuída ou prontidão para produção. Antes de divulgar o projeto amplamente, revisar logs versionados, artefatos `target/`, arquivos de configuração e histórico Git para evitar exposição de credenciais e dados. Não atribuir ao projeto tecnologias ausentes do código, como Kafka e Kubernetes.

## 🎓 Conceitos demonstrados

Java 21 · Spring Boot · Spring Cloud · Gateway · Eureka · Config Server · REST · RabbitMQ · Event-Driven Architecture · Event-Carried State Transfer · Command Messages · Circuit Breaker · JWT · RBAC · JPA · PostgreSQL · Arquitetura Hexagonal · Stripe.

## 📄 Créditos e uso

Projeto educacional desenvolvido durante a **Formação Decoder 2.0 — Michelli Brito**. A documentação não concede licença sobre materiais ou código de terceiros; observar os termos da formação e eventuais licenças aplicáveis.

## 👨‍💻 Autor do repositório

**Jards Guimarães** — Backend Developer | Java | Spring Boot | Quarkus

[GitHub](https://github.com/jardsguimaraes) · [FilePulse](https://github.com/jardsguimaraes/FilePulse)

> **Project EAD** — estudo prático de arquitetura distribuída, integração, segurança e resiliência com Java e Spring.
