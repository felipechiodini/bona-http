# bona-http

## What This Is

bona-http é um servidor HTTP extensível escrito em C puro para sistemas POSIX (Linux e macOS). Rotas são definidas via arquivo de configuração e os handlers são carregados dinamicamente como shared libraries (`.so`/`.dylib`) via `dlopen`. O servidor serve como base para APIs REST onde lógica de negócio é desacoplada do core do servidor.

## Core Value

Um processo C leve que aceita conexões HTTP, roteia requisições para handlers `.so` definidos em config, e escala com thread pool — sem dependências externas.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Aceitar conexões TCP e parsear requests HTTP/1.1 (método, path, headers, body)
- [ ] Thread pool com N threads fixas processando fila de requisições
- [ ] Arquivo de configuração define mapeamento rota → arquivo `.so`
- [ ] Carregar handlers dinamicamente via `dlopen`/`dlsym` ao iniciar
- [ ] Suporte a métodos GET, POST, PUT, DELETE
- [ ] Passar body da requisição como raw string para o handler
- [ ] Handlers retornam HTTP response (status code + headers + body)
- [ ] Roteamento por método + path exato
- [ ] Respostas com Content-Type, status code e body JSON
- [ ] Shutdown gracioso (SIGINT/SIGTERM drena fila antes de encerrar)

### Out of Scope

- HTTPS/TLS — sem OpenSSL; usar proxy reverso (nginx) se necessário
- Parser JSON no servidor — handler recebe body como string e parseia por conta
- Wildcard/regex em rotas — matching exato apenas na v1
- WebSockets — fora do escopo HTTP simples
- HTTP/2 — somente HTTP/1.1

## Context

Projeto pessoal em C como base reutilizável para APIs REST. A arquitetura de plugins via `dlopen` permite que cada endpoint seja compilado e atualizado independentemente sem recompilar o servidor. Thread pool garante isolamento de falhas entre requisições concorrentes sem o overhead de criar uma thread por conexão.

Sistema alvo: POSIX — Linux (epoll disponível mas não obrigatório; `select`/`poll` para portabilidade com macOS).

## Constraints

- **Dependências**: Zero bibliotecas externas — apenas libc, pthreads e sockets POSIX
- **Portabilidade**: POSIX-compliant; deve compilar e rodar em Linux e macOS
- **Linguagem**: C99 ou C11
- **Modelo de concorrência**: Thread pool (tamanho configurável); sem event loop assíncrono

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Thread pool em vez de thread por conexão | Limita consumo de recursos; N configurável | — Pending |
| Handlers como shared libraries via dlopen | Desacopla lógica de negócio do core do servidor; handlers compilados independentemente | — Pending |
| Zero dependências externas | Portabilidade máxima; sem gerenciamento de pacotes; aprendizado completo | — Pending |
| Rotas definidas em arquivo de config | Não requer recompilação do servidor para adicionar/remover rotas | — Pending |
| HTTP apenas (sem TLS) | Complexidade de TLS fora do escopo; proxy reverso resolve para produção | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-02 after initialization*
