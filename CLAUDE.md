<!-- GSD:project-start source:PROJECT.md -->
## Project

**bona-http**

bona-http é um servidor HTTP extensível escrito em C puro para sistemas POSIX (Linux e macOS). Rotas são definidas via arquivo de configuração e os handlers são carregados dinamicamente como shared libraries (`.so`/`.dylib`) via `dlopen`. O servidor serve como base para APIs REST onde lógica de negócio é desacoplada do core do servidor.

**Core Value:** Um processo C leve que aceita conexões HTTP, roteia requisições para handlers `.so` definidos em config, e escala com thread pool — sem dependências externas.

### Constraints

- **Dependências**: Zero bibliotecas externas — apenas libc, pthreads e sockets POSIX
- **Portabilidade**: POSIX-compliant; deve compilar e rodar em Linux e macOS
- **Linguagem**: C99 ou C11
- **Modelo de concorrência**: Thread pool (tamanho configurável); sem event loop assíncrono
<!-- GSD:project-end -->

<!-- GSD:stack-start source:STACK.md -->
## Technology Stack

Technology stack not yet documented. Will populate after codebase mapping or first phase.
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
