# Roadmap: bona-http

## Overview

Um servidor HTTP em C puro que evolui em quatro fases naturais: primeiro o projeto compila e aceita conexões TCP; depois o ciclo completo de requisição/resposta funciona com roteamento estático; em seguida os handlers são desacoplados como shared libraries via dlopen; por fim a thread pool garante concorrência e shutdown gracioso. Cada fase entrega uma capacidade verificável.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Foundation** - Projeto compila e servidor aceita conexões TCP na porta configurada
- [ ] **Phase 2: HTTP Pipeline** - Requisições HTTP são parseadas, roteadas e respondidas corretamente
- [ ] **Phase 3: Plugin System** - Handlers são carregados como shared libraries via dlopen
- [ ] **Phase 4: Thread Pool & Lifecycle** - Requisições são processadas concorrentemente com shutdown gracioso

## Phase Details

### Phase 1: Foundation
**Goal**: O servidor compila sem erros e aceita conexões TCP na porta definida no arquivo de config
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: TCP-01
**Success Criteria** (what must be TRUE):
  1. `make` compila o projeto sem erros nem warnings em Linux e macOS
  2. O servidor inicia na porta especificada no arquivo de config
  3. Uma conexão TCP na porta do servidor é aceita (verificável com `nc` ou `telnet`)
**Plans**: TBD

### Phase 2: HTTP Pipeline
**Goal**: Requisições HTTP/1.1 chegam, são parseadas, roteadas por método+path e retornam respostas corretas
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: TCP-02, TCP-03, TCP-04, ROUTE-01, ROUTE-02, ROUTE-03, RESP-01, RESP-02, RESP-03, RESP-04
**Success Criteria** (what must be TRUE):
  1. Uma requisição `GET /hello` retorna o status code e body configurados pelo handler
  2. Um `POST /echo` com body envia o Content-Length correto e o body chega ao handler
  3. Uma requisição para uma rota inexistente retorna `404` com body JSON `{"error":"not found"}`
  4. A resposta inclui os headers definidos pelo handler (Content-Type e outros customizados)
  5. O header CORS `Access-Control-Allow-Origin` é incluído conforme configurado no arquivo de config
**Plans**: TBD

### Phase 3: Plugin System
**Goal**: Handlers são carregados dinamicamente como shared libraries (.so) sem código de negócio embutido no servidor
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: PLUGIN-01, PLUGIN-02, PLUGIN-03
**Success Criteria** (what must be TRUE):
  1. O servidor carrega um `.so` externo ao iniciar e o invoca para responder requisições
  2. Compilar um novo handler e apontar o config para ele funciona sem recompilar o servidor
  3. O repositório inclui um handler de exemplo (hello world ou echo) compilável e funcional
**Plans**: TBD

### Phase 4: Thread Pool & Lifecycle
**Goal**: Requisições concorrentes são processadas por uma thread pool de tamanho fixo e o servidor encerra de forma limpa
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: POOL-01, POOL-02, POOL-03
**Success Criteria** (what must be TRUE):
  1. Múltiplas requisições simultâneas são processadas corretamente sem condições de corrida
  2. O tamanho da thread pool (N) é configurável no arquivo de config
  3. Ao receber SIGINT ou SIGTERM, o servidor aguarda as requisições em andamento concluírem antes de encerrar
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/? | Not started | - |
| 2. HTTP Pipeline | 0/? | Not started | - |
| 3. Plugin System | 0/? | Not started | - |
| 4. Thread Pool & Lifecycle | 0/? | Not started | - |
