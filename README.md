# 🎫 collectionTestApiEventService

Collection do Postman para testes de integração (end-to-end) do **EventService** do projeto *Catálogo de Eventos*. A collection cobre os CRUDs de **organizadores de eventos**, **categorias de eventos** e **eventos**, além da **busca do mapa estático** de um evento, incluindo cenários de sucesso, erros de validação, erros de autenticação/autorização e erros vindos da dependência de geolocalização (Mapbox).

Além da collection, este repositório também hospeda **dois conjuntos de mappings do WireMock**:

- **`wiremock/`** — simula o **EventService**, reaproveitado pela collection de testes do [`userService`](https://github.com/LucasMCFidelis/collectionTestApiUserService) para testar o fluxo de favoritos sem depender do EventService real.
- **`wiremock-mapbox/`** — simula a **API do Mapbox** (geocodificação e mapa estático), consumida pelo próprio EventService durante os testes, sem precisar de chave/cota do Mapbox.

Ambos seguem o mesmo padrão em que o `collectionTestApiUserService` fornece os mocks do UserService para o `auth-service` e para o `email-service`.

---

## ▶️ Como executar

Essa collection é usada de duas formas: **automaticamente**, dentro do `docker compose` do serviço testado, ou **manualmente**, via Postman/Newman, para depurar um cenário específico. Veja a seção [🌎 Ambientes disponíveis](#-ambientes-disponíveis) para saber qual environment usar em cada caso.

Para rodar manualmente — seja pelo Postman, seja pelo Newman — primeiro suba o ambiente de teste do EventService via `docker compose`, no repositório do serviço, [`event-service-eventsCatalog`](https://github.com/LucasMCFidelis/event-service-eventsCatalog) — é lá que estão as instruções detalhadas de setup, profiles e variáveis de ambiente:

```bash
docker compose --profile test up --build -d
```

Isso builda este repositório internamente (tanto o runner do Newman quanto o mock do Mapbox) e já roda a collection automaticamente (contra `ci.environment.json`), mas mantém o EventService e os mocks do AuthService, UserService e Mapbox publicados nas portas padrão do host (`8084`/`8082`/`8081`/`8085`) enquanto os containers estiverem de pé — é contra essas portas que o environment `local` aponta, usado abaixo em ambas as opções. Para subir só o ambiente, sem rodar a collection automaticamente, use `docker compose --profile test up -d --build --scale tests=0`. Ao terminar, encerre o ambiente com `docker compose --profile test down -v` no repositório do EventService.

Clone este repositório também — é dele que vêm a collection e os environments usados nas duas opções abaixo:

```bash
git clone https://github.com/LucasMCFidelis/collectionTestApiEventService.git
cd collectionTestApiEventService
```

### Opção 1 — Postman (interface gráfica)
1. Importe a collection em `postman/collections/events-service.postman_collection.json`.
2. Importe o(s) environment(s) desejado(s) em `postman/environments/` (`local.environment.json` e/ou `ci.environment.json`).
3. Selecione o environment no canto superior direito do Postman.
4. Preencha as variáveis obrigatórias (ver seção [Variáveis](#️-variáveis-necessárias-para-executar-a-collection) abaixo) — os dois environments já vêm preenchidos por padrão, só ajuste se necessário.
5. Execute a collection inteira via **Runner**, ou cada request/pasta individualmente.

### Opção 2 — Newman (linha de comando)

Com o `docker compose` já rodando e o repositório clonado, aponte o Newman direto para o environment `local`, sem precisar sobrescrever nenhuma URL:

```bash
npm install -g newman

newman run postman/collections/events-service.postman_collection.json \
  -e postman/environments/local.environment.json
```

Para rodar só uma pasta específica — por exemplo, apenas os testes de eventos:

```bash
newman run postman/collections/events-service.postman_collection.json \
  -e postman/environments/local.environment.json \
  --folder "Eventos"
```

---

## 🌎 Ambientes disponíveis

Só existem **dois** arquivos de environment neste repositório — mantidos deliberadamente enxutos, um para cada forma de execução:

| Ambiente  | Arquivo                                       | `event_service_url`         | `auth_service_url`              | `user_service_url`               | Quando usar |
| --------- | --------------------------------------------- | --------------------------- | ------------------------------- | -------------------------------- | ----------- |
| **Local** | `postman/environments/local.environment.json` | `http://localhost:8084`     | `http://localhost:8082/auth`    | `http://localhost:8081/users`    | Rodar a collection manualmente (Postman ou Newman), com o `docker compose` do EventService já rodando na máquina (portas padrão do host). Ideal para depurar um cenário específico sem esperar o CI. |
| **CI**    | `postman/environments/ci.environment.json`    | `http://event-service:8080` | `http://auth-service:8080/auth` | `http://user-service:8080/users` | Uso interno, automático: é o environment que o próprio `docker compose` do EventService injeta no container `tests`. Os hostnames são os *aliases* de rede dos serviços dentro do Compose, não `localhost` — porta interna sempre `8080`. Normalmente você não precisa selecionar esse environment manualmente. |

Os dois já vêm com `useMock="true"` e `adminEmail`/`adminPassword` preenchidos com credenciais fixas de mock — não é preciso configurar nada para rodar contra o ambiente de teste (mockado) do EventService, seja localmente, seja no CI.

> ℹ️ A URL do Mapbox **não** aparece nos environments: quem chama o Mapbox é o próprio EventService (via `MAPBOX_API_URL`, já apontada para o `mapbox-mock` no `docker-compose.yml` do serviço). A collection só escolhe o cenário do mock, através do header `X-Mock-Mapbox-Scenario`.

---

## ⚙️ Variáveis necessárias para executar a Collection

Para que esta collection funcione corretamente no Postman, configure as seguintes variáveis no **Environment**:

---

### 🌐 URLs dos serviços obrigatórios

| Variável            | Descrição |
| ------------------- | --------- |
| `event_service_url` | URL base do EventService sendo testado — sempre uma instância real (porta padrão local: `http://localhost:8084`). As rotas são montadas a partir dela: `/events`, `/events-organizers`, `/events-categories` e `/map`. |
| `auth_service_url`  | URL base do AuthService, usado para obter o token do admin (`performLogin`) (porta padrão local: `http://localhost:8082/auth`). |
| `user_service_url`  | URL base do UserService, usado pelas funções auxiliares de criação/remoção de usuário de teste (porta padrão local: `http://localhost:8081/users`). |

---

### 🎭 Modo de execução (mock x real)

| Variável  | Descrição |
| --------- | --------- |
| `useMock` | `"true"` para rodar contra o EventService com as dependências mockadas (AuthService, UserService e Mapbox); `"false"` para rodar a integração real ponta a ponta, removendo os dados criados ao final de cada teste. |

Quando `useMock` é `"true"`:
- O login do admin (`performLogin`) e as funções auxiliares de criação (`createOrganizerRequest`, `createCategoryRequest`, `createEventRequest`) enviam o header `x-mock-auth-scenario` (e, no caso de eventos, também `x-mock-mapbox-scenario`), para que os mocks retornem a resposta do cenário desejado — a chamada ao EventService continua acontecendo de verdade.
- As funções de remoção (`deleteOrganizerRequest`, `deleteCategoryRequest`, `deleteEventRequest`, `deleteSimpleUserRequest`) são puladas — o banco de teste é descartável (`tmpfs`) e é destruído junto com o ambiente.

Independente do `useMock`, os próprios requests da collection já enviam os headers de cenário fixos (`X-Mock-Auth-Scenario` e, quando aplicável, `X-Mock-Mapbox-Scenario`). O EventService só repassa esses headers para os mocks quando roda com `ACTIVE_MOCK="true"` — fora disso, eles são ignorados.

---

### 🧩 Headers de cenário dos mocks

Diferente dos outros serviços, o EventService fala com **duas** dependências mockadas na mesma requisição (ex.: criar um evento valida o token **e** consulta o Mapbox). Por isso há um header de cenário para cada uma — o EventService repassa cada um deles ao mock correspondente como `X-Mock-Scenario`:

| Header enviado pela collection | Mock acionado | Cenários usados na collection |
| ------------------------------ | ------------- | ----------------------------- |
| `X-Mock-Auth-Scenario`         | AuthService (`POST /auth/validate-token`) | `SUCCESS_VALIDATE_TOKEN_ADMIN`, `SUCCESS_VALIDATE_TOKEN_USER` |
| `X-Mock-Mapbox-Scenario`       | Mapbox (geocoding e mapa estático) | `SUCCESS_MAPBOX`, `MAPBOX_OUT_OF_BOUNDS` |

---

### 👤 Credenciais do Admin

Toda rota de escrita do EventService (criação, atualização e exclusão) é restrita a `Admin`. Essas variáveis permitem que a collection faça login como administrador antes de cada pasta.

| Variável        | Descrição              |
| --------------- | ---------------------- |
| `adminEmail`    | Email do administrador |
| `adminPassword` | Senha do administrador |

---

### 🧪 Variáveis de fluxo (preenchidas automaticamente)

Essas variáveis são criadas e atualizadas automaticamente pelos scripts da collection (pre-request/test scripts), a partir das funções auxiliares registradas como variáveis de collection. Não é necessário preenchê-las manualmente.

| Variável | Escopo | Descrição |
| -------- | ------ | --------- |
| `adminToken` | environment | Token JWT do admin, obtido via `performLogin` |
| `organizerRecentCadastreId` / `Name` / `Cnpj` / `Email` / `PhoneNumber` | collection | Dados do organizador de teste criado por `createOrganizerRequest` |
| `organizerConflictId` / `Email` / `Cnpj` | collection | Dados de um segundo organizador, criado só para testar conflito de CNPJ/e-mail duplicado |
| `validCnpj` | collection | CNPJ aleatório em formato válido, gerado por `randomValidCnpj` antes de cada request de organizadores |
| `categoryRecentCadastreId` / `Name` / `Description` | collection | Dados da categoria de teste criada por `createCategoryRequest` |
| `categoryConflictId` / `Name` | collection | Dados de uma segunda categoria, criada só para testar conflito de nome duplicado |
| `eventRecentCadastreId` / `Title` | collection | Dados do evento de teste criado por `createEventRequest` |
| `ruaJoaoPessoa` / `bairroJoaoPessoa` | collection | Rua e bairro sorteados de uma lista fixa de endereços de João Pessoa, usados no corpo dos eventos |
| `startDateTime` / `endDateTime` | environment | Datas de início/término geradas no futuro (formato ISO 8601) para os cadastros de eventos |
| `userRecentCadastreId` / `Email` / `Password` / `Token` | collection | Dados de um usuário comum, usados nos testes de "token de usuário comum" (`403`) |
| `min*Characters` / `max*Characters` / `*BelowMinCharacters` / `*ExceedMaxCharacters` | collection | Limites de tamanho e strings geradas a partir deles para os testes de validação de nome/descrição de organizadores e categorias |
| `oldOrganizer*` / `oldCategory*` | collection | Dados anteriores à atualização, usados para comparar o antes/depois nos testes de **Update** |

> ℹ️ Os dados de teste (organizador, categoria e evento) são criados no pre-request da pasta que depende deles e removidos ao final de cada request (test script da pasta), evitando resíduos de dados entre execuções. Em modo mock, a remoção é pulada. A pasta **Eventos** também tem uma limpeza automática: se um `POST /events` que deveria falhar acabar criando um evento (`200`/`201` com `eventId`), o evento é excluído na sequência.

---

## ✔️ Resumo rápido

### 🔧 Configure manualmente:
- `event_service_url`
- `auth_service_url`
- `user_service_url`
- `useMock`
- `adminEmail`
- `adminPassword`

### 🤖 Variáveis gerenciadas automaticamente pelos scripts:
- `adminToken`
- `organizerRecentCadastre*` / `organizerConflict*` / `validCnpj`
- `categoryRecentCadastre*` / `categoryConflict*`
- `eventRecentCadastreId` / `eventRecentCadastreTitle`
- `ruaJoaoPessoa` / `bairroJoaoPessoa`
- `startDateTime` / `endDateTime`
- `userRecentCadastre*`

---

## 🧪 Testes da collection

A collection está organizada em quatro pastas: **Organizadores de eventos**, **Categorias de eventos**, **Eventos** e **Mapa Estático**. Todos os requests validam o status HTTP retornado e, nos cenários de erro, a presença da propriedade `message` no corpo da resposta e o conteúdo textual da mensagem retornada.

Os cenários *sem token* enviam o `Authorization: Bearer` com token vazio (`401`). Os cenários *com token de usuário comum* / *usuário não autorizado* enviam `X-Mock-Auth-Scenario: SUCCESS_VALIDATE_TOKEN_USER`, fazendo o mock do AuthService decodificar o token como `roleName: "User"` — e a API deve negar a operação (`403`).

### 📂 Organizadores de eventos (`{{event_service_url}}/events-organizers`)

Antes de cada request da pasta, o pre-request faz login como admin (`performLogin`) e gera um CNPJ válido (`validCnpj`). As subpastas **Get**, **Delete** e **Update** também criam um organizador de teste (`createOrganizerRequest`) antes de cada request.

#### Post (`POST /events-organizers`)
| Cenário | Retorno esperado |
| ------- | ---------------- |
| Cadastro com dados válidos (confirma `organizerId`) | `201` |
| Cadastro com telefone não fornecido *(telefone é opcional)* | `201` |
| Cadastro com telefone vazio | `200` |
| Cadastro com usuário não autorizado | `403` |
| Cadastro sem token | `401` |
| Cadastro com CNPJ / e-mail já cadastrado — "Este organizador já está cadastrado" | `409` |
| Nome vazio / menor que o esperado (mín. 3) / maior que o esperado (máx. 100) / não fornecido | `400` |
| CNPJ vazio / em formato inválido / não fornecido | `400` |
| E-mail vazio / em formato inválido / não fornecido | `400` |
| Telefone sem DDD | `400` |

#### Get
| Cenário | Requisição | Retorno esperado |
| ------- | ---------- | ---------------- |
| Listar organizadores | `GET /events-organizers` | `200` |
| Buscar organizador existente | `GET /events-organizers/{{organizerRecentCadastreId}}` | `200` |
| Buscar organizador inexistente — "Organizador de eventos não encontrado" | `GET /events-organizers/{uuid}` | `404` |
| Buscar com id inválido — "O id deve estar no formato de uuid v4" | `GET /events-organizers/a12323a` | `400` |

#### Delete (`DELETE /events-organizers/{id}`)
| Cenário | Retorno esperado |
| ------- | ---------------- |
| Deletar organizador existente | `200` |
| Deletar organizador inexistente | `404` |
| Deletar com id inválido — "O id deve estar no formato de uuid v4" | `400` |
| Deletar com id vazio — "O id não pode ser vazio" | `400` |
| Deletar com token de usuário comum | `403` |
| Deletar sem token | `401` |

#### Update (`PUT /events-organizers/{id}`)
| Cenário | Retorno esperado |
| ------- | ---------------- |
| Atualizar com dados válidos / sem modificar os dados | `200` |
| Atualizar sem fornecer nome, CNPJ, e-mail ou telefone *(campos opcionais na atualização)* | `200` |
| Atualizar com telefone vazio / nulo | `200` |
| Atualizar com id inválido — "O id deve estar no formato de uuid v4" | `400` |
| Atualizar sem token | `401` |
| Atualizar com token de usuário comum | `403` |
| Atualizar com CNPJ / e-mail já cadastrado por outro organizador | `409` |
| Nome vazio / menor que o esperado / maior que o esperado | `400` |
| CNPJ vazio / em formato inválido | `400` |
| E-mail vazio / em formato inválido | `400` |
| Telefone sem DDD | `400` |

### 📂 Categorias de eventos (`{{event_service_url}}/events-categories`)

Antes de cada request da pasta, o pre-request faz login como admin (`performLogin`). As subpastas **Get**, **Delete** e **Update** também criam uma categoria de teste (`createCategoryRequest`) antes de cada request.

#### Post (`POST /events-categories`)
| Cenário | Retorno esperado |
| ------- | ---------------- |
| Cadastro com dados válidos | `201` |
| Cadastro com descrição vazia / não fornecida *(descrição é opcional)* | `201` |
| Cadastro com usuário não autorizado | `403` |
| Cadastro com nome já cadastrado | `409` |
| Nome vazio / não fornecido / menor que o esperado / maior que o esperado | `400` |
| Descrição maior que o esperado | `400` |

#### Get
| Cenário | Requisição | Retorno esperado |
| ------- | ---------- | ---------------- |
| Listar categorias | `GET /events-categories` | `200` |
| Buscar categoria existente | `GET /events-categories/{{categoryRecentCadastreId}}` | `200` |
| Buscar categoria inexistente — "Categoria de evento não encontrada" | `GET /events-categories/{uuid}` | `404` |
| Buscar com id inválido — "O id deve estar no formato de uuid v4" | `GET /events-categories/a12323a` | `400` |

#### Delete (`DELETE /events-categories/{id}`)
| Cenário | Retorno esperado |
| ------- | ---------------- |
| Deletar categoria existente | `200` |
| Deletar categoria inexistente — "Categoria de evento não encontrada" | `404` |
| Deletar com id inválido — "O id deve estar no formato de uuid v4" | `400` |
| Deletar com id vazio — "O id não pode ser vazio" | `400` |
| Deletar com token de usuário comum | `403` |
| Deletar sem token | `401` |

#### Update (`PUT /events-categories/{id}`)
| Cenário | Retorno esperado |
| ------- | ---------------- |
| Atualizar com dados válidos / sem editar os dados da própria categoria | `200` |
| Atualizar com id inválido — "O id deve estar no formato de uuid v4" | `400` |
| Atualizar sem token | `401` |
| Atualizar com token de usuário comum | `403` |
| Atualizar com nome já cadastrado por outra categoria | `409` |
| Nome menor que o esperado / maior que o esperado | `400` |
| Descrição maior que o esperado | `400` |

### 📂 Eventos (`{{event_service_url}}/events`)

Antes de cada request da pasta, o pre-request sorteia uma rua e um bairro de João Pessoa (`ruaJoaoPessoa`/`bairroJoaoPessoa`), cria uma categoria e um organizador de teste e faz login como admin. Ao final de cada request, organizador e categoria são removidos (e, se for o caso, o evento criado — ver limpeza automática acima). As subpastas **Get**, **Delete** e **Update** também criam um evento de teste (`createEventRequest`) antes de cada request.

Os requests de criação/atualização com dados válidos enviam `X-Mock-Mapbox-Scenario`, já que o EventService geocodifica o endereço do evento no Mapbox e valida se as coordenadas ficam dentro dos limites de João Pessoa.

#### Post — cenários gerais (`POST /events`)
| Cenário | `X-Mock-Mapbox-Scenario` | O que valida | Retorno esperado |
| ------- | ------------------------ | ------------ | ---------------- |
| Cadastro de evento com campos obrigatórios | `SUCCESS_MAPBOX` | Confirma a presença de `eventId` | `201` |
| Cadastro de evento com todos os campos | `SUCCESS_MAPBOX` | Confirma a presença de `eventId` | `201` |
| Cadastro de evento fora de João Pessoa | `MAPBOX_OUT_OF_BOUNDS` | O mock devolve coordenadas de São Paulo; confirma a mensagem "Coordenadas do evento estão fora dos limites de João Pessoa." | `400` |

#### Post — validação por campo

Cada subpasta `Cadastro campo: <campo>` envia um corpo válido alterando só o campo testado.

| Campo | Cenários e mensagem validada | Retorno esperado |
| ----- | ---------------------------- | ---------------- |
| **Título** | Vazio ("Título não pode estar vazio"); não informado ("Título é obrigatório"); só espaços / menor que o esperado ("Título deve conter no mínimo 3 caracteres"); tipo inválido ("Título deve ser uma string"); maior que o limite ("Título deve conter no máximo 120 caracteres") | `400` |
| **Descrição** | Vazia ("Descrição não pode estar vazia"); só espaços / menor que o esperado ("Descrição deve conter no mínimo 3 caracteres"); tipo inválido ("Descrição deve ser uma string"); maior que o limite | `400` |
| | Não informada *(descrição é opcional)* | `201` |
| **Link** | Vazio ("O link não pode estar vazio"); só espaços ("O link deve ser uma URL válida"); tipo inválido ("O link deve ser uma string") | `400` |
| | Não informado *(link é opcional)* | `201` |
| **Preço** | Não informado ("Preço é obrigatório"); negativo ("Preço não pode ser negativo"); tipo inválido ("Preço deve ser um número válido"); maior que o limite ("Preço não pode ultrapassar R$ 999.999,99") | `400` |
| | Igual a zero *(evento gratuito)* | `201` |
| **Nome da rua** | Vazia ("Rua não pode estar vazia"); só espaços / menor que o esperado ("Rua deve conter no mínimo 10 caracteres"); tipo inválido ("Rua deve ser uma string"); maior que o limite ("Rua deve conter no máximo 120 caracteres") | `400` |
| **Número da rua** | Vazio ("Número não pode estar vazio"); tipo inválido ("Número deve ser uma string"); só espaços / caractere inválido ("Número aceita apenas caracteres alfanuméricos"); maior que o limite ("Número deve conter no máximo 8 caracteres") | `400` |
| **Bairro** | Vazio ("Bairro não pode estar vazio"); só espaços / menor que o esperado ("Bairro deve conter no mínimo 5 caracteres"); tipo inválido ("Bairro deve ser uma string"); maior que o limite ("Bairro deve conter no máximo 35 caracteres") | `400` |
| **Complemento** | Vazio / só espaços ("Complemento não pode estar vazio"); tipo inválido ("Complemento deve ser uma string"); maior que o limite ("Complemento deve conter no máximo 30 caracteres") | `400` |
| | Não informado *(complemento é opcional)* | `201` |
| **Acessibilidade** | Só espaços / tipo inválido / valor fora do enum ("Nível de acessibilidade inválido") | `400` |
| | Vazio / não informado *(assume o valor padrão `NAO_INFORMADA`)* | `201` |
| **Data de início** | Vazia / tipo inválido / fora do padrão ("Data de início deve ser válida"); não informada ("Data de início é obrigatória"); anterior à atual ("Data de início não pode ser anterior à data atual") | `400` |
| **Data de término** | Vazia / tipo inválido / fora do padrão ("Data de término deve ser válida"); anterior à de início ("Data de término não pode ser menor que a data de início") | `400` |
| | Não informada *(data de término é opcional)* | `201` |

#### Get
| Cenário | Requisição | O que valida | Retorno esperado |
| ------- | ---------- | ------------ | ---------------- |
| Listar eventos | `GET /events` | Resposta é um array e todo item possui `eventId` | `200` |
| Buscar evento com ID válido | `GET /events/{{eventRecentCadastreId}}` | Confirma a presença de `eventId` | `200` |
| Buscar evento com ID inválido | `GET /events/a9e0d3` | "O id deve estar no formato de uuid v4" | `400` |
| Buscar evento inexistente | `GET /events/{uuid}` | — | `404` |

#### Delete (`DELETE /events/{id}`)
| Cenário | O que valida | Retorno esperado |
| ------- | ------------ | ---------------- |
| Deletar evento existente | — | `201` |
| Deletar evento inexistente | "Evento não encontrado" | `404` |

#### Update (`PUT /events/{id}`)
| Cenário | `X-Mock-Mapbox-Scenario` | O que valida | Retorno esperado |
| ------- | ------------------------ | ------------ | ---------------- |
| Editar evento existente | `SUCCESS_MAPBOX` | `message` = "Evento atualizado com sucesso" e `updatedEvent.eventTitle` diferente do título original (`eventRecentCadastreTitle`) | `200` |
| Editar evento inexistente | — | "Evento não encontrado" | `404` |

### 📂 Mapa Estático (`GET {{event_service_url}}/map?latitude=...&longitude=...`)

| Cenário | O que valida | Retorno esperado |
| ------- | ------------ | ---------------- |
| Buscar mapa estático | Com `X-Mock-Mapbox-Scenario: SUCCESS_MAPBOX`, confirma que a resposta é a imagem do mapa (`Content-Type: image/png`) | `200` |
| Buscar mapa estático sem informar latitude | Resposta em `application/json` com `message` contendo "Erro ao carregar o mapa" | `400` |
| Buscar mapa estático sem informar longitude | Resposta em `application/json` com `message` contendo "Erro ao carregar o mapa" | `400` |

---

## 🛠️ Funções auxiliares (scripts de collection)

Definidas no **pre-request script da collection**, serializadas via `.toString()` e recuperadas em cada request pelo helper `use(fnName)` (que faz `eval` da função salva como variável de collection) — padrão usado para compartilhar funções entre requests no Postman.

- **`use(fnName)`** — resolve e recria uma função auxiliar salva como variável de collection.
- **`parseJwt(token)`** / **`isTokenExpired(token)`** — decodificam o payload de um JWT e verificam se ele já expirou (`exp`).
- **`randomValidCnpj()`** — gera um CNPJ aleatório em formato válido (`12.XXX.XXX/0001-90`).
- **`performLogin(email, password, scenario, tokenVarName = "adminToken")`** — loga em `{{auth_service_url}}/login` e salva o token na variável de **environment** indicada. Envia `x-mock-auth-scenario` em modo mock.
- **`createSimpleUserRequest(attempt = 1, scenario = "SUCCESS_CREATE_USER")`** — cria um usuário comum no `user_service_url` com dados aleatórios, com até 5 tentativas. Ao ter sucesso, preenche `userRecentCadastreId/Email/Password/Token`.
- **`deleteSimpleUserRequest(token, userId)`** — remove o usuário de teste e limpa as variáveis `userRecentCadastre*`. Pulado em modo mock. É chamado pelo test script da collection após cada request.
- **`createOrganizerRequest(token, saveVariablesForConflict = false, scenario = "SUCCESS_VALIDATE_TOKEN_ADMIN")`** — cria um organizador com nome, CNPJ e e-mail aleatórios, com até 5 tentativas. Salva os dados em `organizerRecentCadastre*` ou, com `saveVariablesForConflict = true`, em `organizerConflict*` (usado nos testes de conflito `409`).
- **`deleteOrganizerRequest(token, organizerId)`** — remove o organizador de teste e limpa as variáveis `organizerRecentCadastre*`. Pulado em modo mock.
- **`createCategoryRequest(token, saveVariablesForConflict = false, scenario = "SUCCESS_VALIDATE_TOKEN_ADMIN")`** — cria uma categoria com nome e descrição aleatórios, com até 5 tentativas. Salva os dados em `categoryRecentCadastre*` ou, com `saveVariablesForConflict = true`, em `categoryConflict*`.
- **`deleteCategoryRequest(token, categoryId)`** — remove a categoria de teste e limpa as variáveis `categoryRecentCadastre*`. Pulado em modo mock.
- **`createEventRequest(token, scenarioAuth = "SUCCESS_VALIDATE_TOKEN_ADMIN", scenarioMapbox = "SUCCESS_MAPBOX")`** — cria um evento gratuito em um endereço de João Pessoa, vinculado à categoria e ao organizador de teste (`categoryRecentCadastreId`/`organizerRecentCadastreId`). Em modo mock, envia `x-mock-auth-scenario` e `x-mock-mapbox-scenario`. Salva `eventRecentCadastreId`/`eventRecentCadastreTitle`; diferente das demais, não tenta de novo — lança erro se o cadastro falhar.
- **`deleteEventRequest(token, eventId)`** — remove o evento de teste e limpa as variáveis `eventRecentCadastre*`. Pulado em modo mock.

---

## 🧩 Mocks do EventService (WireMock)

Assim como o `collectionTestApiUserService` mantém mappings que simulam o UserService, este repositório mantém os mappings que simulam o **EventService** (pasta `wiremock/`), consumidos pela collection do [`userService`](https://github.com/LucasMCFidelis/collectionTestApiUserService) — especificamente pelo fluxo de **gerenciamento dos eventos favoritos**, que depende de dados válidos de eventos fornecidos pelo EventService.

| Arquivo                     | Endpoint simulado       | `X-Mock-Scenario`                      | Resposta |
| --------------------------- | ----------------------- | -------------------------------------- | -------- |
| `01-success-get-event.json` | `GET /events/{eventId}` | `SUCCESS_GET_EVENT`                    | `200` — retorna um evento mockado completo, ecoando o `eventId` do path na resposta (via `response-template`) |
| `00-fallback.json`          | `ANY /*`                | *(qualquer cenário não mapeado acima)* | `500` — "Scenario not defined" |

O `{eventId}` precisa estar no formato UUID (36 caracteres) para casar com o mapping de sucesso; caso contrário, a requisição cai no fallback.

### Subindo o mock isoladamente

Use a imagem buildada a partir do `docker/mock.Dockerfile` deste repositório — os mappings já ficam embutidos na imagem (`COPY wiremock /home/wiremock`), sem precisar de bind-mount:

```bash
docker build -f docker/mock.Dockerfile -t event-service-mock .

docker run -d --name wiremock-event-service -p 8084:8080 event-service-mock
```

Isso expõe o mock em `http://localhost:8084` (porta padrão utilizada no projeto para o EventService — a mesma usada pelo `event-service-mock` no `docker-compose.yml` do UserService). Depois, basta apontar a variável de URL do EventService do serviço/collection sendo testado para esse endereço e enviar o header `X-Mock-Scenario` desejado.

> ⚠️ Como o mock usa a mesma porta do EventService real, não suba os dois ao mesmo tempo na mesma máquina (ex.: o mock isolado junto com o `docker compose --profile test` do EventService).

---

## 🧩 Mocks da dependência de Mapbox (WireMock)

Esse mock (pasta `wiremock-mapbox/`) é consumido pelo próprio **EventService**, especificamente nos fluxos de **criação de eventos**, **atualização de eventos** e **busca do mapa estático de um evento**, por dependerem de respostas diretas da API de geolocalização do Mapbox. A collection escolhe o cenário com o header `X-Mock-Mapbox-Scenario`, e o EventService o repassa ao mock como `X-Mock-Scenario`.

| Arquivo | Endpoint simulado | `X-Mock-Scenario` | Resposta |
| ------- | ----------------- | ----------------- | -------- |
| `01-geocoding-forward-success.json` | `GET /geocoding/v5/mapbox.places/{endereço}.json` | `SUCCESS_MAPBOX` ou `MAPBOX_REVERSE_ERROR` | `200` — endereço em João Pessoa (Av. Epitácio Pessoa, coordenadas `-34.845, -7.1195`) |
| `02-geocoding-reverse-success.json` | `GET /geocoding/v5/mapbox.places/{lng},{lat}.json` | `SUCCESS_MAPBOX` | `200` — mesmo endereço em João Pessoa |
| `03-static-map-success.json` | `GET /styles/v1/mapbox/streets-v11/static/...` | `SUCCESS_MAPBOX` | `200` — imagem PNG fixa (`__files/static-map.png`) |
| `10-geocoding-forward-out-of-bounds.json` | `GET /geocoding/v5/mapbox.places/{endereço}.json` | `MAPBOX_OUT_OF_BOUNDS` | `200` — endereço em São Paulo (fora dos limites de João Pessoa) |
| `11-geocoding-reverse-out-of-bounds.json` | `GET /geocoding/v5/mapbox.places/{lng},{lat}.json` | `MAPBOX_OUT_OF_BOUNDS` | `200` — endereço em São Paulo |
| `12-geocoding-forward-address-not-found.json` | `GET /geocoding/v5/mapbox.places/{endereço}.json` | `MAPBOX_ADDRESS_NOT_FOUND` | `200` — `features` vazio (endereço não encontrado) |
| `13-geocoding-reverse-address-not-found.json` | `GET /geocoding/v5/mapbox.places/{lng},{lat}.json` | `MAPBOX_ADDRESS_NOT_FOUND` | `200` — `features` vazio |
| `14-geocoding-forward-error.json` | `GET /geocoding/v5/mapbox.places/{endereço}.json` | `MAPBOX_GEOCODING_ERROR` | `500` — "Internal Server Error" |
| `15-geocoding-reverse-error.json` | `GET /geocoding/v5/mapbox.places/{lng},{lat}.json` | `MAPBOX_REVERSE_ERROR` | `500` — "Internal Server Error" |
| `16-static-map-error.json` | `GET /styles/v1/mapbox/streets-v11/static/...` | `MAPBOX_MAP_IMAGE_ERROR` | `500` — "Internal Server Error" |
| `00-fallback.json` | `ANY .*` | *(qualquer cenário não mapeado acima)* | `500` — "Scenario not defined" |

O cenário `MAPBOX_REVERSE_ERROR` casa com dois mappings de propósito: a geocodificação direta (`01`) responde com sucesso e só a reversa (`15`) falha, permitindo testar o erro na segunda etapa do fluxo. A geocodificação reversa também aceita `null` no lugar das coordenadas, para cobrir chamadas feitas sem latitude/longitude.

### Subindo o mock isoladamente

Use a imagem buildada a partir do `docker/mock-mapbox.Dockerfile` deste repositório — os mappings já ficam embutidos na imagem (`COPY wiremock-mapbox /home/wiremock`), sem precisar de bind-mount:

```bash
docker build -f docker/mock-mapbox.Dockerfile -t mapbox-mock .

docker run -d --name wiremock-mapbox -p 8085:8080 mapbox-mock
```

Isso expõe o mock em `http://localhost:8085` (porta padrão utilizada no projeto para essa dependência, já padronizada no `docker-compose.yml` do EventService). Para usá-lo com o EventService rodando fora do Docker (`npm run dev`), basta definir `MAPBOX_API_URL=http://localhost:8085` e `ACTIVE_MOCK=true` no `.env` do serviço.
