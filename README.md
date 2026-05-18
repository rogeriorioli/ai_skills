# AI Coding Standards & Guidelines (.ai)

Este repositório contém as regras, padrões de arquitetura, estilos de código e exemplos práticos utilizados para padronizar o desenvolvimento. Ele serve como **fonte da verdade** tanto para desenvolvedores quanto para assistentes de IA (como Cursor, GitHub Copilot, etc.), garantindo que todo o código gerado seja consistente, escalável e de nível de produção.

O foco principal do repositório está no ecossistema **Next.js, TypeScript, Prisma e Clean Architecture**.

## 📂 Estrutura do Repositório

O repositório está organizado em duas categorias principais: diretrizes de código (`skills`) e exemplos de implementação (`examples`).

### 🧠 Skills (`/skills`)
Arquivos que definem as regras e padrões arquiteturais obrigatórios:

*   **[coding-rules.md](./skills/coding-rules.md)**: Filosofia geral do projeto. Define regras rigorosas para TypeScript, nomenclatura de variáveis e funções, tratamento de erros, organização de arquivos e princípios de *Clean Code*.
*   **[backend-architecture.md](./skills/backend-architecture.md)**: Padrões de Backend. Aborda a estruturação baseada em *Clean Architecture* com camadas bem definidas (`domain/`, `application/`, `infra/`, `presentation/`), o uso do Prisma ORM restrito à infraestrutura, Zod para validação e Server Actions.
*   **[frontend-patterns.md](./skills/frontend-patterns.md)**: Padrões de Frontend. Orienta sobre a utilização do Next.js App Router (Server Components vs. Client Components), boas práticas com Tailwind CSS, tratamento de estados (loading, errors) e guidelines de UI/UX premium.

### 📖 Exemplos (`/examples`)
Casos de uso reais demonstrando como aplicar as *skills* na prática:

*   **[create-user-feature-example.md](./examples/create-user-feature-example.md)**: Um guia prático de como desenvolver uma funcionalidade completa (Criação de Usuários) do início ao fim, passando pelas entidades, *Use Cases*, repositórios e integração com a UI.

---

## 🎯 Filosofia e Objetivos

Todo código desenvolvido com base nestas diretrizes deve priorizar:

1.  **Separação de Responsabilidades (SoC)**: Nunca misturar regras de negócio com UI, infraestrutura ou acesso a dados.
2.  **Previsibilidade e Tipagem Forte**: Uso rigoroso de TypeScript (sem `any`), tipagem explícita e validação de dados com Zod.
3.  **Simplicidade e Clareza**: Funções pequenas, *early return*, nomes semânticos e ausência de complexidade desnecessária.
4.  **Desempenho e UX**: Componentes performáticos, minimização de renderizações desnecessárias e interfaces com aparência de "produto SaaS premium".

## 🚀 Fluxo de Desenvolvimento Obrigatório

Sempre que uma nova funcionalidade for desenvolvida, o fluxo abaixo **deve** ser respeitado:

1.  Criar a entidade (*Domain*).
2.  Criar as interfaces (*Domain*).
3.  Criar o caso de uso / *Use Case* (*Application*).
4.  Criar o repositório / *Repository* (*Infra*).
5.  Criar as rotas ou *Server Actions* (*Presentation*).
6.  Criar a interface do usuário / UI (*Presentation*).

---

> **Nota:** Mantenha este repositório atualizado. Ele é o núcleo do comportamento da Inteligência Artificial e dos padrões da equipe de desenvolvimento.
