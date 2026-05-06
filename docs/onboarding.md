# Onboarding do Desenvolvedor

Seja bem-vindo ao projeto! Este documento contém as diretrizes necessárias para configurar seu ambiente e atuar de acordo com nossos padrões de engenharia.

## 🤖 Governança de Agentes (Cursor / IDE)
Este projeto utiliza perfis especializados (`docs/perfis/`) para garantir que a IA tome decisões alinhadas à nossa arquitetura — **vale para repositórios de front, de back ou full-stack**. Antes de qualquer interação, certifique-se de que o contexto esteja configurado:

- **Arquitetura/Design:** `@docs/perfis/perfil-arquiteto.md`
- **Implementação no cliente (UI, web, mobile web):** `@docs/perfis/perfil-engenheiro-front.md`
- **Implementação no servidor (APIs, jobs, dados, integrações):** `@docs/perfis/perfil-engenheiro-back.md`
- **Revisão de PR/MR, QA técnico, cobertura e textos (pt-BR / EN):** `@docs/perfis/perfil-engenheiro-qualidade.md`

A stack específica (React, Vue, Spring, Node, etc.) fica no `README.md` ou no handbook do produto; os perfis descrevem **papel e princípios**, não um runtime único.

> **Regra de Ouro:** O arquivo `.cursorrules` na raiz já orquestra esses perfis automaticamente. Não altere a lógica de governança sem atualizar a documentação correspondente.

## 🏗️ Estrutura do Workspace
- `docs/`: Documentação técnica (ADRs, Planos de Implementação, Perfis).
- **Código da aplicação:** use a convenção do produto. Exemplos comuns:
  - **Um único app:** `src/` (front ou back) e `tests/` na raiz ou co-localizados (`src/**/*.test.*`).
  - **Monorepo:** `apps/web`, `apps/api` (ou nomes equivalentes) e `packages/` para bibliotecas compartilhadas.
- O importante é documentar no `README` ou `HANDBOOK.md` onde mora o front e onde mora o back, para agentes e humanos não assumirem um layout “só Java” ou “só Node” por padrão.

## 🚀 Setup e Desenvolvimento
1. **Pré-requisitos:** dependem do repositório (ex.: Node para front, JDK ou runtime da API para back, Docker quando houver). Liste-os no `README.md` deste clone.
2. **Configuração**:
   - Clone o repositório.
   - [Comando de setup/build].
3. **Padrões**: Todo novo código deve seguir a estrutura de pastas definida no `HANDBOOK.md` (se houver).

## ⚖️ Padrões de Qualidade e CI
- **Cobertura de Código**: Mínimo de 90% (Line & Branch Coverage).
- **Branching**: PRs para `develop`. `master` é restrito.
- **Commits**: Utilize padrão [Conventional Commits].

*Dúvidas? Consulte o `README.md` para entender o contexto do produto ou fale com o tech lead.*