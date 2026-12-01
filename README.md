# CapShopp — Backend

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.2-6DB33F) ![H2](https://img.shields.io/badge/Database-H2-blue) ![Maven](https://img.shields.io/badge/Build-Maven-red) ![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0.3-green) ![Bruno](https://img.shields.io/badge/Testes-Bruno-orange)

API REST do **CapShopp**, um marketplace multi-lojas em que o cliente navega pelos produtos de todas as lojas, monta um único carrinho e compra de uma vez. Cada loja recebe o seu próprio pedido.

Projeto final da Residência Porto Digital – SENAC – 3º Período – Capgemini. É um projeto educacional, sem pagamento real.

- **Repositório backend:** https://github.com/EdsonAguiar888/backend-capshopp
- **Frontend (Angular):** https://github.com/igorbarbosaws/front-end-angular-capshopp
- **Frontend publicado:** https://capshopp.netlify.app/login

## Sumário

- [CapShopp — Backend](#capshopp--backend)
  - [Sumário](#sumário)
  - [Equipe](#equipe)
  - [Sobre o projeto](#sobre-o-projeto)
    - [Perfis](#perfis)
  - [Tecnologias](#tecnologias)
  - [Como executar localmente](#como-executar-localmente)
    - [Pré-requisitos](#pré-requisitos)
    - [Passo a passo](#passo-a-passo)
    - [Banco de dados e seed](#banco-de-dados-e-seed)
    - [Dados de demonstração (seed)](#dados-de-demonstração-seed)
  - [Documentação da API](#documentação-da-api)
    - [Endpoints](#endpoints)
    - [Exemplos](#exemplos)
  - [Regras de negócio](#regras-de-negócio)
  - [Arquitetura](#arquitetura)
    - [Estrutura do repositório](#estrutura-do-repositório)
  - [Integração com o frontend](#integração-com-o-frontend)
  - [Testes realizados](#testes-realizados)
  - [Limitações conhecidas](#limitações-conhecidas)
  - [Referências](#referências)
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
## Equipe

| Integrante | Responsabilidade |
|---|---|
| [Edson Aguiar](https://github.com/EdsonAguiar888) | Desenvolvimento do backend |
| Jose Paulo | Desenvolvimento do backend |
| Igor Barbosa| Desenvolvimento do frontend |
| Evencio Neto | Desenvolvimento do frontend |
| Mayara Almeida | Desenvolvimento do frontend |

## Sobre o projeto

O cenário central é: o **lojista** cadastra produtos; o **cliente** consulta o catálogo e confirma uma compra; o backend valida o estoque, cria pedidos separados por loja e atualiza as quantidades; o **administrador** consulta indicadores e contas.

### Perfis

| Perfil | Responsabilidades |
|---|---|
| `ADMIN` | Consulta o dashboard (totais de lojas, clientes, produtos e contas). Não gerencia pedidos nem edita produtos. |
| `LOJISTA` | Cadastra, atualiza, desativa e exclui (quando permitido) os produtos da sua loja; consulta pedidos da loja; conclui ou cancela pedidos pendentes. |
| `CLIENTE` | Pesquisa o catálogo, confirma compras, consulta o histórico de pedidos e cancela pedidos pendentes. |

As responsabilidades acima descrevem o fluxo funcional de cada perfil, não permissões HTTP efetivamente impostas pelo backend.

O carrinho é responsabilidade do frontend: não existe entidade de carrinho no backend.

## Tecnologias

| Camada | Tecnologia | Versão |
|---|---|---|
| Linguagem | Java | 21 |
| Framework | Spring Boot (Spring Web MVC) | 4.1.2 |
| Persistência | Spring Data JPA / Hibernate | Gerenciada pelo Spring Boot |
| Banco de dados | H2 em memória | — |
| Build | Maven (Maven Wrapper incluído) | — |
| Documentação da API | Springdoc / Swagger UI / OpenAPI | OpenAPI 3.0.3 |
| Testes manuais | Bruno | — |

## Como executar localmente

### Pré-requisitos

- Git
- JDK 21

O Maven não precisa estar instalado: o projeto inclui o Maven Wrapper (`mvnw`).

### Passo a passo

```bash
git clone -b main https://github.com/EdsonAguiar888/backend-capshopp.git
cd backend-capshopp
./mvnw spring-boot:run
```

No Windows PowerShell, execute `.\mvnw.cmd spring-boot:run`.

A API sobe em `http://localhost:8080` e todos os endpoints ficam sob o prefixo `/api`.

### Banco de dados e seed

Com H2 em memória, a configuração é:

```properties
spring.datasource.url=jdbc:h2:mem:capshopp;DB_CLOSE_DELAY=-1
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
```

Ao iniciar, o Hibernate recria o esquema e o Spring executa `src/main/resources/data.sql`, que carrega os dados de demonstração. Como o H2 é em memória, **cadastros e pedidos feitos durante o uso são perdidos quando a aplicação é reiniciada**.

Console do H2: [http://localhost:8080/h2-console](http://localhost:8080/h2-console). Utilize a URL JDBC e as credenciais configuradas em `application.properties`.

### Dados de demonstração (seed)

Senha de todas as contas: `12345` (texto puro, apenas para demonstração local).

| Perfil | Nome | E-mail | ID nos testes |
|---|---|---|---|
| ADMIN | Administrador CapShopp | admin@teste.com | 1 |
| LOJISTA | Loja 1 | loja1@teste.com | 2 |
| LOJISTA | Loja 2 | loja2@teste.com | 3 |
| CLIENTE | Cliente 1 | cliente1@teste.com | 4 |
| CLIENTE | Cliente 2 | cliente2@teste.com | 5 |

| Loja | Produto | Preço | Estoque inicial |
|---|---|---|---|
| Loja 1 | Camiseta | R$ 59,90 | 15 |
| Loja 1 | Mochila | R$ 129,90 | 8 |
| Loja 2 | Mouse | R$ 79,90 | 10 |
| Loja 2 | Teclado | R$ 149,90 | 5 |

Cada produto é associado à loja pelo `lojista_id`; o script localiza o lojista por e-mail em uma subconsulta SQL, sem fixar IDs. Os IDs acima foram observados nos testes: o código deve depender dos IDs efetivamente gerados pelo banco.

## Documentação da API

A API CapShopp (versão 1.0.0) utiliza OpenAPI 3.0.3 e Swagger UI integrado ao Spring Boot.

| Recurso | Endereço |
|---|---|
| Swagger UI | [Acessar documentação](http://localhost:8080/apicapshopp/doc) |
| Especificação YAML | [swaggercapshopp.yaml](src/main/resources/static/swaggercapshopp.yaml) |
| YAML servido localmente | [Abrir YAML](http://localhost:8080/swaggercapshopp.yaml) |

Com o backend em execução, utilize o Swagger UI para consultar e testar as operações. A configuração utilizada é:

```properties
springdoc.swagger-ui.path=/apicapshopp/doc
springdoc.swagger-ui.url=/swaggercapshopp.yaml
```

Também é possível visualizar a especificação no [Swagger Editor](https://editor.swagger.io/).

### Endpoints

URL base local: `http://localhost:8080/api`

| Método | URL (após `/api`) | Descrição |
|---|---|---|
| POST | `/auth/login` | Valida credenciais e retorna o perfil |
| GET | `/usuarios` | Lista contas |
| GET | `/usuarios/{id}` | Consulta conta por ID |
| POST | `/usuarios` | Cria conta |
| PUT | `/usuarios/{id}` | Atualiza conta |
| DELETE | `/usuarios/{id}` | Exclui conta quando permitido |
| GET | `/admin/dashboard` | Indicadores administrativos |
| GET | `/catalogo?nome=` | Lista produtos ativos; filtro `nome` opcional |
| GET | `/produtos?lojistaId=2` | Lista produtos da loja; `lojistaId` obrigatório |
| GET | `/produtos/{id}` | Consulta produto, inclusive inativo |
| POST | `/produtos` | Cadastra produto |
| PUT | `/produtos/{id}` | Atualiza produto |
| PATCH | `/produtos/{id}/desativar` | Marca produto como inativo |
| DELETE | `/produtos/{id}` | Exclui produto sem pedidos associados |
| POST | `/compras` | Confirma a compra e gera pedidos por loja |
| GET | `/pedidos` | Lista todos os pedidos quando não há filtros |
| GET | `/pedidos?clienteId=4` | Lista pedidos do cliente |
| GET | `/pedidos?lojistaId=2` | Lista pedidos de uma loja |
| GET | `/pedidos/{id}` | Consulta pedido com itens |
| PATCH | `/pedidos/{id}/concluir` | Conclui pedido pendente sem nova baixa de estoque |
| PATCH | `/pedidos/{id}/cancelar` | Cancela pedido pendente e repõe o estoque |

### Exemplos

**Login.** Retorna `id`, `nome`, `email` e `perfil`. Credenciais incorretas retornam HTTP 401.

```http
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{"email":"cliente1@teste.com","senha":"12345"}
```

**Cadastro de produto.** Retorna HTTP 201 com o `ProdutoResponse` (inclui `id` e `ativo=true`).

```http
POST http://localhost:8080/api/produtos
Content-Type: application/json

{"lojistaId":2,"nome":"Fone","descricao":"Com fio",
 "preco":49.90,"estoque":20,"imagem":"https://example.com/fone.jpg"}
```

**Compra com produtos de duas lojas.** Retorna HTTP 201 com dois `PedidoResponse`, um por loja, cada um com seus itens, total e status `PENDENTE`.

```http
POST http://localhost:8080/api/compras
Content-Type: application/json

{"clienteId":4,"itens":[
 {"produtoId":1,"quantidade":1},
 {"produtoId":3,"quantidade":1}
]}
```

## Regras de negócio

| Regra | Comportamento |
|---|---|
| Estoque | Baixa na confirmação da compra; reposição no cancelamento de pedido pendente (uma única vez) |
| Pedido multi-loja | Um pedido por lojista, criado na mesma operação |
| Atomicidade | `PedidoService.comprar()` é `@Transactional`: se faltar estoque em qualquer item, a compra inteira falha, sem pedidos parciais |
| Estados do pedido | `PENDENTE`, `CONCLUIDO` e `CANCELADO`; conclusão e cancelamento apenas de pedidos `PENDENTE` |
| Preço histórico | O preço da compra fica salvo em `ItemPedido`, independentemente de reajustes futuros do produto |
| Produto inativo | Não aparece no catálogo e não pode ser comprado |
| Estoque zero | Produto ativo aparece no catálogo, mas a compra é bloqueada |
| Exclusão de produto | Produto usado em pedido não pode ser excluído; pode ser desativado |
| Validações | Compra sem itens, quantidade não positiva, cliente ausente ou inexistente e produto inexistente são rejeitados |
| Filtros de pedidos | Consulta sem filtro, por cliente ou por lojista; a combinação dos dois não faz parte do requisito atual |

## Arquitetura

O projeto segue a organização em camadas do Spring Boot. Fluxo de uma requisição:

```
Angular / Bruno -> Controller -> Service -> Repository -> Banco
                         DTO de resposta (JSON) <-
```

| Pacote | Responsabilidade |
|---|---|
| `Controller` | Define método HTTP, URL e parâmetros, e recebe o JSON |
| `dto` | Define os campos aceitos (`*Request`) e devolvidos (`*Response`) pela API, sem expor as entidades |
| `Service` | Aplica as regras de negócio: validações, estoque, perfis e status |
| `Repository` | Consultas e persistência via Spring Data JPA |
| `Entity` e `Enums` | Tabelas (`Usuario`, `Produto`, `Pedido`, `ItemPedido`) e valores permitidos (`PerfilUsuario`, `StatusPedido`) |

### Estrutura do repositório

```
backend-capshopp/
├── .mvn/
│   └── wrapper/
│       └── maven-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/com/capshopp/backend_capshopp/
│   │   │   ├── Controller/
│   │   │   │   ├── PedidoController.java
│   │   │   │   ├── ProdutoController.java
│   │   │   │   └── UsuarioController.java
│   │   │   ├── Entity/
│   │   │   │   ├── ItemPedido.java
│   │   │   │   ├── Pedido.java
│   │   │   │   ├── Produto.java
│   │   │   │   └── Usuario.java
│   │   │   ├── Enums/
│   │   │   │   ├── PerfilUsuario.java
│   │   │   │   └── StatusPedido.java
│   │   │   ├── Repository/
│   │   │   │   ├── ItemPedidoRepository.java
│   │   │   │   ├── PedidoRepository.java
│   │   │   │   ├── ProdutoRepository.java
│   │   │   │   └── UsuarioRepository.java
│   │   │   ├── Service/
│   │   │   │   ├── PedidoService.java
│   │   │   │   ├── ProdutoService.java
│   │   │   │   └── UsuarioService.java
│   │   │   ├── dto/
│   │   │   │   ├── ContaResponse.java
│   │   │   │   ├── ItemCompraRequest.java
│   │   │   │   ├── ItemPedidoResponse.java
│   │   │   │   ├── LoginRequest.java
│   │   │   │   ├── PedidoRequest.java
│   │   │   │   ├── PedidoResponse.java
│   │   │   │   ├── ProdutoRequest.java
│   │   │   │   ├── ProdutoResponse.java
│   │   │   │   └── UsuarioRequest.java
│   │   │   └── BackendCapshoppApplication.java
│   │   └── resources/
│   │       ├── static/
│   │       │   └── swaggercapshopp.yaml
│   │       ├── application.properties
│   │       └── data.sql
│   └── test/java/com/capshopp/backend_capshopp/
│       └── BackendCapshoppApplicationTests.java
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
├── README.md
└── pom.xml
```

## Integração com o frontend

O frontend Angular consome esta API pelo prefixo `/api`. No desenvolvimento, o `proxy.conf.json` do frontend encaminha `/api` para `http://localhost:8080`:

```bash
# na pasta do frontend
npm start -- --proxy-config proxy.conf.json
```

O frontend publicado está integrado ao backend real, conforme informado pela equipe. O backend não possui configuração explícita de CORS. O proxy local permite encaminhar as requisições durante o desenvolvimento; a estratégia de encaminhamento no ambiente publicado não é detalhada aqui.

Orientações usadas na integração:

- A URL base da API fica centralizada em um arquivo de configuração do frontend.
- O perfil devolvido no login define a tela inicial. Isso organiza a navegação, mas **não é proteção de segurança**.
- O catálogo exibe produtos ativos com estoque zero, mas com a ação de compra desabilitada; o backend também valida o estoque.
- Após confirmar ou cancelar uma compra, o frontend atualiza as listas de pedidos e produtos para refletir o estado do servidor.

## Testes realizados

Os testes funcionais foram executados manualmente no Bruno, com o backend em execução local e o banco H2 em memória.

| Cenário | Comportamento esperado |
|---|---|
| Login válido / inválido | Retorno da conta / HTTP 401 para credenciais incorretas |
| CRUD de usuários e produtos | Cadastro, consulta, atualização e exclusão quando permitida |
| Consulta do catálogo | Pesquisa por nome e listagem de produtos ativos |
| Compra multi-lojas | HTTP 201 e um pedido por lojista |
| Estoque insuficiente ou produto inativo | Compra rejeitada |
| Falha de validação na compra | Reversão das alterações no cenário testado |
| Cancelamento de pedido pendente | Reposição do estoque |
| Conclusão de pedido pendente | Alteração de status sem nova baixa de estoque |
| Exclusão de produto vinculado a pedido | Operação bloqueada |

Esses testes são manuais e não representam uma suíte automatizada nem uma medição de cobertura de código.

## Limitações conhecidas

Esta é uma versão didática e **não é adequada para exposição pública**:

- **Autenticação demonstrativa:** o login devolve o perfil, sem JWT, cookie de sessão ou proteção efetiva dos endpoints.
- **Sem autorização por usuário:** `clienteId` e `lojistaId` são informados pelo consumidor da API.
- **Senhas em texto puro** no seed, apenas para demonstração local.
- **Sem controle de concorrência** (bloqueio) para compras simultâneas; cenário não validado.
- **Imagem do produto** recebida como URL em texto; não há upload nem pagamento real.
- **Persistência temporária:** dados não persistem entre reinicializações, por usar H2 em memória.
- **CORS:** não há configuração explícita no backend.

A aplicação tem finalidade educacional. Não utilize dados pessoais ou credenciais reais na demonstração.

## Referências

- [Spring Boot: inicialização de dados SQL](https://docs.spring.io/spring-boot/how-to/data-initialization.html)
- [Spring Data JPA: transações](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [Spring Framework: REST controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html)

- [Java 21](https://docs.oracle.com/en/java/javase/21/)
- [H2 Database](https://www.h2database.com/html/main.html)
- [Maven Wrapper](https://maven.apache.org/wrapper/)
- [Springdoc OpenAPI](https://springdoc.org/)
- [Propriedades do Springdoc](https://springdoc.org/properties.html)
- [Swagger UI](https://swagger.io/docs/open-source-tools/swagger-ui/)
- [Bruno](https://docs.usebruno.com/)
- [Angular](https://angular.dev/)
