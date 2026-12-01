# CapShopp: Backend

API REST do **CapShopp**, um marketplace multi-lojas em que o cliente navega pelos produtos de todas as lojas, monta um único carrinho e compra de uma vez. Cada loja recebe o seu próprio pedido.

Projeto final da Residência Porto Digital – SENAC – 3º Período – Capgemini. É um projeto educacional, sem pagamento real.

- **Frontend (Angular):** https://github.com/igorbarbosaws/front-end-angular-capshopp
- **Aplicação publicada:** https://capshopp.netlify.app/login

## Equipe

| Integrante | Responsabilidade |
|---|---|
| Edson [sobrenome completo] | Desenvolvimento do backend |
| Paulo [sobrenome completo] | Desenvolvimento do backend |

O frontend foi desenvolvido por Igor Barbosa, Evencio Neto e Mayara Almeida (ver README do repositório do frontend).

## Sobre o projeto

O cenário central é: o **lojista** cadastra produtos; o **cliente** consulta o catálogo e confirma uma compra; o backend valida o estoque, cria pedidos separados por loja e atualiza as quantidades; o **administrador** consulta indicadores e contas.

### Perfis

| Perfil | Responsabilidades |
|---|---|
| `ADMIN` | Consulta o dashboard (totais de lojas, clientes, produtos e contas). Não gerencia pedidos nem edita produtos. |
| `LOJISTA` | Cadastra, atualiza, desativa e exclui (quando permitido) os produtos da sua loja; consulta pedidos da loja; conclui ou cancela pedidos pendentes. |
| `CLIENTE` | Pesquisa o catálogo, confirma compras, consulta o histórico de pedidos e cancela pedidos pendentes. |

O carrinho é responsabilidade do frontend: não existe entidade de carrinho no backend.

## Tecnologias

| Camada | Tecnologia | Versão |
|---|---|---|
| Linguagem | Java | 21 |
| Framework | Spring Boot (Spring Web MVC) | 4.1.2 |
| Persistência | Spring Data JPA / Hibernate | [versão, definida pelo Spring Boot] |
| Banco de dados | [H2 em memória ou PostgreSQL: confirmar] | [versão] |
| Build | Maven (Maven Wrapper incluído) | [versão] |
| Documentação da API | OpenAPI / Swagger (`swaggercapshopp.yaml`) | n/a |
| Testes manuais | Bruno / arquivo `.http` | n/a |

## Como executar localmente

### Pré-requisitos

- Git
- JDK 21

O Maven não precisa estar instalado: o projeto inclui o Maven Wrapper (`mvnw`).

### Passo a passo

```bash
git clone https://github.com/EdsonAguiar888/backend-capshopp.git
cd backend-capshopp
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080` e todos os endpoints ficam sob o prefixo `/api`. [8080]

### Banco de dados e seed

[Descrever o banco realmente usado. Se for H2 em memória, usar o texto abaixo; se for PostgreSQL, informar como criar o banco, a URL, o usuário e a senha em `application.properties` e remover as observações sobre H2.]

Com H2 em memória, a configuração é:

```properties
spring.datasource.url=jdbc:h2:mem:capshopp;DB_CLOSE_DELAY=-1
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
```

Ao iniciar, o Hibernate recria o esquema e o Spring executa `src/main/resources/data.sql`, que carrega os dados de demonstração. Como o H2 é em memória, **cadastros e pedidos feitos durante o uso são perdidos quando a aplicação é reiniciada**.

Console do H2: [caminho e credenciais, ex.: `/h2-console`, se estiver habilitado].

### Dados de demonstração (seed)

[Confirmar se o `data.sql` atual ainda corresponde às tabelas abaixo, pois o backend foi atualizado.]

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

A especificação OpenAPI está em [`docs/swaggercapshopp.yaml`](docs/swaggercapshopp.yaml) (há uma cópia em `src/main/resources/static/`). Para visualizá-la, abra o arquivo no [Swagger Editor](https://editor.swagger.io/). [Se a API servir a especificação ou uma interface Swagger UI em execução, informar a URL aqui.]

O arquivo `CapShopp_CRUD_REST.http` traz requisições prontas para testar a API.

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
| GET | `/catalogo?nome=` | Lista produtos ativos; busca por nome |
| GET | `/produtos?lojistaId=2` | Lista produtos da loja informada |
| GET | `/produtos/{id}` | Consulta produto |
| POST | `/produtos` | Cadastra produto |
| PUT | `/produtos/{id}` | Atualiza produto |
| PATCH | `/produtos/{id}/desativar` | Marca produto como inativo |
| DELETE | `/produtos/{id}` | Exclui produto sem pedidos associados |
| POST | `/compras` | Confirma a compra e gera pedidos por loja |
| GET | `/pedidos?clienteId=4` | Lista pedidos do cliente |
| GET | `/pedidos?lojistaId=2` | Lista pedidos de uma loja |
| GET | `/pedidos/{id}` | Consulta pedido com itens |
| PATCH | `/pedidos/{id}/concluir` | Conclui pedido pendente |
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
├── docs/
│   └── swaggercapshopp.yaml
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
├── CapShopp_CRUD_REST.http
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## Integração com o frontend

O frontend Angular consome esta API pelo prefixo `/api`. No desenvolvimento, o `proxy.conf.json` do frontend encaminha `/api` para `http://localhost:8080`:

```bash
# na pasta do frontend
npm start -- --proxy-config proxy.conf.json
```

Para usar a API, a flag `useMock` do frontend (`src/app/core/config.ts`) deve estar como `false`. CORS: [informar se há configuração de CORS no backend].

Orientações usadas na integração:

- A URL base da API fica centralizada em um arquivo de configuração do frontend.
- O perfil devolvido no login define a tela inicial. Isso organiza a navegação, mas **não é proteção de segurança**.
- O catálogo exibe produtos ativos com estoque zero, mas com a ação de compra desabilitada; o backend também valida o estoque.
- Após confirmar ou cancelar uma compra, o frontend atualiza as listas de pedidos e produtos para refletir o estado do servidor.

## Limitações conhecidas

Esta é uma versão didática e **não é adequada para exposição pública**:

- **Autenticação demonstrativa:** o login devolve o perfil, sem JWT, cookie de sessão ou proteção efetiva dos endpoints.
- **Sem autorização por usuário:** `clienteId` e `lojistaId` são informados pelo consumidor da API.
- **Senhas em texto puro** no seed, apenas para demonstração local.
- **Sem controle de concorrência** (bloqueio) para compras simultâneas; cenário não validado.
- **Imagem do produto** recebida como URL em texto; não há upload nem pagamento real.
- [Se aplicável: dados não persistem entre reinicializações, por usar H2 em memória.]

## Referências

- [Spring Boot: inicialização de dados SQL](https://docs.spring.io/spring-boot/how-to/datainitialization.html)
- [Spring Data JPA: transações](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [Spring Framework: REST controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvccontroller.html)
