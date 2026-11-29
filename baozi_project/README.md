# Baozi Store — API REST
Projeto didático de API REST CRUD para clientes, produtos e pedidos, com Java 17, Spring Boot, Spring Data JPA e H2.

## Executar
1. Instale Java 17 e Maven.
2. Abra a pasta do projeto em IntelliJ IDEA (ou VS Code com extensões Java).
3. Execute `BaoziStoreApplication.java` ou no terminal `mvn spring-boot:run`.
4. API: `http://localhost:8080`. H2 em memória: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:baozidb`, usuário `sa`, senha vazia).

## Endpoints
| Método | URL | Ação |
| POST | `/clientes` | cadastrar cliente |
| GET | `/clientes` | listar clientes |
| GET | `/clientes/{id}` | consultar cliente |
| PUT | `/clientes/{id}` | atualizar cliente |
| DELETE | `/clientes/{id}` | excluir cliente |
| POST | `/produtos` | cadastrar produto |
| GET | `/produtos` | listar produtos |
| GET | `/produtos/{id}` | consultar produto |
| PUT | `/produtos/{id}` | atualizar produto |
| DELETE | `/produtos/{id}` | excluir produto |
| POST | `/pedidos` | cadastrar pedido |
| GET | `/pedidos` | listar pedidos |
| GET | `/pedidos/{id}` | consultar pedido |
| PUT | `/pedidos/{id}` | atualizar pedido |
| DELETE | `/pedidos/{id}` | excluir pedido |

## Testes no Postman
Todos os POST/PUT: Body > raw > JSON. Exemplos (IDs criados normalmente começam em 1):

### POST Cliente — `http://localhost:8080/clientes`
```json
{"nome":"Cliente Exemplo - RU (substitua pelo nome e RU)","clienteDesde":"2026-11-28"}
```
### POST Produto — `http://localhost:8080/produtos`
```json
{"nome":"Baozi tradicional","preco":8.50,"estoque":true}
```
### POST Pedido — `http://localhost:8080/pedidos`
```json
{"clienteId":1,"produtoId":1,"quantidade":3}
```

Faça GET geral e GET por ID para as três entidades. DELETE por ID também deve ser testado. Para obter IDs, observe a resposta JSON de cada POST. Não exclua cliente/produto antes de criar o pedido. Para prints, deixe a URL, método, Body (quando POST) e resposta/status visíveis.

## Capturas obrigatórias para o relatório
- POST Cliente, POST Produto, POST Pedido
- GET geral de Cliente, Produto, Pedido
- GET por ID de cada entidade
- DELETE de cada entidade (pode mostrar status 200/204)

## GitHub
Crie um repositório no GitHub, adicione os arquivos deste projeto e faça commit/push. Copie a URL do repositório para a seção 5 do modelo. Não publique prints fictícios: registre as capturas durante a execução real.
