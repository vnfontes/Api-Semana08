[README.md](https://github.com/user-attachments/files/35941095/README.md)
# API Final – Produtos, JWT, RBAC e Swagger

> 🌐 **Deploy:** https://SEU-APP.onrender.com  &nbsp;|&nbsp; 📖 **Swagger:** https://SEU-APP.onrender.com/api-docs
> *(o plano gratuito hiberna: abra `/health` alguns minutos antes de usar)*

![Demonstração](docs/evidencias/demo.gif)

Projeto final da disciplina **Desenvolvimento de APIs e Backend (Semana 8)**. Integra o que foi construído no semestre: CRUD, validação e tratamento global de erros, paginação com filtros e HATEOAS, autenticação com JWT, RBAC e documentação Swagger/OpenAPI, agora com testes, evidências e deploy.

## Stack

Java 17 · Spring Boot 3.3 (Web, Data JPA, Security, Validation) · PostgreSQL · jjwt 0.12 · springdoc-openapi 2.6 · JUnit 5 + MockMvc · Docker · Render

## Funcionalidades

| Semana | Entrega | Onde está |
|---|---|---|
| 5 | Validação + `GlobalExceptionHandler` com padrão JSON de erro | `exception/GlobalExceptionHandler`, `dto/ErroResponse` |
| 6 | Paginação, ordenação, filtros, metadados e HATEOAS | `GET /produtos`, `ProdutoService`, `PaginaResponse` |
| 7 | Hash BCrypt, JWT, middleware de autenticação, RBAC e Swagger | `security/`, `SecurityConfig`, `OpenApiConfig` |
| 8 | Testes, evidências, deploy e apresentação | `postman/`, `http/`, `docs/`, `Dockerfile`, `render.yaml` |

## Endpoints

| Método | Rota | Acesso | Resposta |
|---|---|---|---|
| POST | `/register` | Público | 201, 400, 409 |
| POST | `/login` | Público | 200, 400, 401 |
| GET | `/perfil` | Autenticado | 200, 401 |
| GET | `/usuarios` | admin | 200, 401, 403 |
| DELETE | `/usuarios/{id}` | admin | 204, 401, 403, 404 |
| GET | `/produtos` | Público | 200, 400 |
| GET | `/produtos/{id}` | Público | 200, 404 |
| POST | `/produtos` | admin | 201, 400, 401, 403 |
| PUT | `/produtos/{id}` | admin | 200, 400, 401, 403, 404 |
| DELETE | `/produtos/{id}` | admin | 204, 401, 403, 404 |
| GET | `/health` | Público | 200 (health check do deploy) |
| GET | `/api-docs` | Público | Swagger UI |

Exemplo de listagem: `GET /produtos?page=2&limit=5&sort=preco&order=desc&categoria=Monitores&minPrice=50&maxPrice=400`

```json
{
  "data": [ { "id": 7, "nome": "Monitor modelo 4", "preco": 99.90, "categoria": "Monitores", "estoque": 17 } ],
  "meta": { "page": 2, "limit": 5, "totalItems": 10, "totalPages": 2 },
  "links": { "first": "…?page=1", "prev": "…?page=1", "last": "…?page=2" }
}
```

Padrão de erro (todos os 4xx): `{ "status", "error", "message", "details", "timestamp" }`.

## Como rodar localmente

1. Crie o banco: `CREATE DATABASE api_seguranca;`
2. Copie `.env.example` para `.env` e preencha (o `.env` **não** é versionado).
3. `mvn spring-boot:run` (ou execute `ApiSegurancaApplication` no IntelliJ, com *Working directory* na raiz do projeto).
4. Abra http://localhost:8080/api-docs

Sem PostgreSQL: `mvn spring-boot:run -Dspring-boot.run.profiles=h2` (ainda precisa de `JWT_SECRET`, `DB_USER` e `DB_PASSWORD` no `.env`, mesmo que fictícios).

Na primeira execução são criados o **admin** (`ADMIN_EMAIL`/`ADMIN_SENHA`) e 30 produtos de exemplo (`SEED_PRODUTOS=true`).

## Testes

- **Automatizados:** `mvn test` (JUnit + MockMvc, banco H2): cadastro, login, 401, 403, 400, 404, 409, CRUD, paginação e filtros.
- **Coleção Postman:** `postman/api-final.postman_collection.json` (+ ambientes `local` e `producao`). Rode com *Collection Runner*; cada requisição tem asserções.
- **Arquivo .http:** `http/api.http` (IntelliJ ou VS Code REST Client) com ambientes `local` e `producao`.

Evidências (prints e GIFs): [`docs/EVIDENCIAS.md`](docs/EVIDENCIAS.md)

## Deploy

Passo a passo no Render com Docker + PostgreSQL: [`docs/DEPLOY.md`](docs/DEPLOY.md)

## Documentação complementar

Modelo de banco, rotas, casos de uso, classes e atividades: [`docs/DOCUMENTACAO_BANCO_E_DIAGRAMAS.md`](docs/DOCUMENTACAO_BANCO_E_DIAGRAMAS.md) · Roteiro do pitch: [`docs/ROTEIRO_APRESENTACAO.md`](docs/ROTEIRO_APRESENTACAO.md)

## Arquitetura

```
Cliente (Swagger / Postman / .http)
        │  HTTPS
        ▼
JwtAuthenticationFilter ──► SecurityConfig (rotas públicas / autenticadas / admin)
        │                          │ 401 / 403 em JSON
        ▼                          ▼
   Controllers  ──►  Services  ──►  Repositories (JPA)  ──►  PostgreSQL
        │
        └─ GlobalExceptionHandler (400 / 404 / 409 no padrão de erro)
```

## Segurança e revisão de código

- Nenhuma senha ou chave no código: `JWT_SECRET`, `DB_USER`, `DB_PASSWORD`, `ADMIN_*` vêm de variáveis de ambiente (`.env` local; painel do Render em produção). `application.properties` não tem valores padrão para esses segredos.
- `.env` e `http-client.private.env.json` estão no `.gitignore`; a coleção Postman não traz senhas.
- Senhas com hash BCrypt; a API nunca retorna o campo senha.
- `/register` sempre cria perfil `comum`; o admin vem do ambiente.
- Paginação com `limit` máximo de 100 e ordenação restrita a uma lista de campos (evita ordenação por campo arbitrário e consultas pesadas).

## Reflexão (Parte 4)

**Qual a diferença entre "funciona na minha máquina" e "está pronto para produção"?**

Na minha máquina o ambiente é controlado: banco local sempre ligado, um único usuário testando, rede sem latência, sem HTTPS e com segredos num arquivo qualquer. Em produção a API roda num servidor que eu não controlo: o banco pode estar em outra máquina e demorar a responder, vários usuários chamam ao mesmo tempo (concorrência), o tráfego passa pela internet (HTTPS, proxies, tokens interceptáveis), o servidor reinicia ou hiberna e os segredos precisam vir de variáveis de ambiente. "Pronto para produção" significa que o sistema se comporta de forma previsível nessas condições: erros tratados e padronizados, configuração fora do código, acesso controlado e a certeza de que sobe do zero em outro ambiente (por isso o Dockerfile).

**Por que Documentação, Testes e Deploy separam um projeto de estudante de um projeto profissional?**

- **Documentação (Swagger/OpenAPI):** é o contrato da API. Qualquer pessoa descobre rotas, parâmetros, respostas e como autenticar sem ler o código, o que reduz erros de integração e acelera a entrada de novos desenvolvedores.
- **Testes (JUnit e coleção Postman):** provam que os fluxos funcionam e continuam funcionando depois de cada mudança, inclusive os erros esperados (400, 401, 403, 404, 409). Um teste reproduzível vale mais do que "eu testei aqui e deu certo".
- **Deploy (nuvem):** só quando a API está online, acessível pela URL pública e rodando com configuração real, ela está realmente entregue e pode ser usada e avaliada por outras pessoas.

Juntos, os três fecham o ciclo de vida do software: o código é entendido por outros, comprovadamente correto e disponível. Código que só roda no computador do autor, sem documentação e sem testes, depende da memória e da sorte de quem o escreveu.
