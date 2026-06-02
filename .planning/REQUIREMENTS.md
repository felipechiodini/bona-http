# Requirements: bona-http

**Defined:** 2026-06-02
**Core Value:** Um processo C leve que aceita conexões HTTP, roteia requisições para handlers `.so` definidos em config, e escala com thread pool — sem dependências externas.

## v1 Requirements

### TCP/HTTP Parsing

- [ ] **TCP-01**: Servidor aceita conexões TCP na porta definida no arquivo de config
- [ ] **TCP-02**: Parser lê a request line (método, path, versão HTTP/1.1)
- [ ] **TCP-03**: Parser lê headers da requisição
- [ ] **TCP-04**: Parser lê body da requisição baseado em Content-Length (POST/PUT)

### Thread Pool

- [ ] **POOL-01**: Thread pool com N threads fixas, N configurável no arquivo de config
- [ ] **POOL-02**: Fila de requisições com mutex/condvar (produtor accept + consumidores workers)
- [ ] **POOL-03**: Shutdown gracioso ao receber SIGINT/SIGTERM (aguarda threads terminarem antes de encerrar)

### Roteamento

- [ ] **ROUTE-01**: Arquivo de config define mapeamentos método + path → caminho do arquivo `.so`
- [ ] **ROUTE-02**: Roteamento por matching exato de método + path
- [ ] **ROUTE-03**: Rotas não encontradas retornam 404 com body JSON `{"error":"not found"}`

### Plugin System

- [ ] **PLUGIN-01**: Servidor carrega handlers `.so` via `dlopen`/`dlsym` ao iniciar
- [ ] **PLUGIN-02**: Interface padrão para handlers: função exportada com assinatura fixa `handle(request*, response*)`
- [ ] **PLUGIN-03**: Exemplo de handler `.so` incluso no repositório (hello world ou echo)

### Response

- [ ] **RESP-01**: Handler define o status code da resposta (200, 201, 400, 404, 500...)
- [ ] **RESP-02**: Handler define headers customizados na resposta (Content-Type, etc.)
- [ ] **RESP-03**: Body da resposta é uma string montada e retornada pelo handler
- [ ] **RESP-04**: Header CORS `Access-Control-Allow-Origin` configurável no arquivo de config

## v2 Requirements

### Plugin System

- **PLUGIN-V2-01**: Hot-reload de handlers `.so` sem restart do servidor
- **PLUGIN-V2-02**: Unload seguro de `.so` anteriores após hot-reload

### Roteamento

- **ROUTE-V2-01**: Suporte a wildcard/parâmetros em rotas (ex: `/users/:id`)
- **ROUTE-V2-02**: Middleware global executado antes de qualquer handler

## Out of Scope

| Feature | Reason |
|---------|--------|
| HTTPS/TLS nativo | Complexidade de TLS fora do escopo v1; usar proxy reverso (nginx) |
| HTTP/2 | Requer ALPN/TLS; fora do escopo v1 |
| WebSockets | Upgrade de protocolo fora do escopo HTTP simples |
| JSON parser embutido | Handler recebe body como string e parseia por conta |
| Autenticação/JWT | Responsabilidade dos handlers, não do servidor core |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| TCP-01 | Phase 1 | Pending |
| TCP-02 | Phase 2 | Pending |
| TCP-03 | Phase 2 | Pending |
| TCP-04 | Phase 2 | Pending |
| POOL-01 | Phase 4 | Pending |
| POOL-02 | Phase 4 | Pending |
| POOL-03 | Phase 4 | Pending |
| ROUTE-01 | Phase 2 | Pending |
| ROUTE-02 | Phase 2 | Pending |
| ROUTE-03 | Phase 2 | Pending |
| PLUGIN-01 | Phase 3 | Pending |
| PLUGIN-02 | Phase 3 | Pending |
| PLUGIN-03 | Phase 3 | Pending |
| RESP-01 | Phase 2 | Pending |
| RESP-02 | Phase 2 | Pending |
| RESP-03 | Phase 2 | Pending |
| RESP-04 | Phase 2 | Pending |

**Coverage:**
- v1 requirements: 17 total
- Mapped to phases: 17
- Unmapped: 0 ✓

---
*Requirements defined: 2026-06-02*
*Last updated: 2026-06-02 after roadmap creation*
