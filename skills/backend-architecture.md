# Backend Architecture Skill

## Stack Oficial

* Next.js App Router
* TypeScript Strict
* Prisma ORM
* PostgreSQL
* Zod
* Server Actions
* Clean Architecture

---

# Objetivo

Todo código backend deve seguir princípios de:

* SOLID
* Clean Architecture
* Separation of Concerns
* Dependency Injection
* Baixo Acoplamento
* Alta Coesão

O código deve parecer software de produção sênior.

---

# Estrutura Oficial

```txt
src/
  features/
    users/
      domain/
      application/
      infra/
      presentation/
```

---

# Camadas

## domain/

Responsável por:

* entities
* interfaces
* value objects
* regras puras
* contratos

Nunca importar:

* prisma
* next
* react
* fetch
* axios

---

## application/

Responsável por:

* use cases
* services
* orchestration

Regras:

* 1 responsabilidade por classe
* métodos pequenos
* tipagem explícita
* sem lógica de infra

---

## infra/

Responsável por:

* repositories
* prisma
* gateways
* external services
* adapters

Infra implementa contratos do domain.

---

# Repositories

Sempre criar interface primeiro:

```ts
export interface UsersRepository {
  create(user: User): Promise<User>
}
```

Implementação:

```ts
export class PrismaUsersRepository
```

Nunca acessar Prisma fora de infra/.

---

# Use Cases

Sempre utilizar classe:

```ts
export class CreateUserUseCase {
  constructor(
    private usersRepository: UsersRepository
  ) {}

  async execute(input: Input): Promise<Output> {}
}
```

---

# Validação

Toda entrada externa deve usar Zod.

Validar:

* req.body
* formData
* params
* searchParams

Nunca confiar em input externo.

---

# Server Actions

Server Actions:

* apenas orquestram
* não possuem regra de negócio

Sempre chamar use cases.

---

# Regras Obrigatórias

NUNCA:

* acessar banco na UI
* misturar domain com infra
* usar any
* criar services genéricos
* duplicar lógica
* criar arquivos util.ts gigantes
* criar funções gigantes

---

# Qualidade Esperada

Sempre gerar:

* código tipado
* funções pequenas
* early return
* nomes semânticos
* tratamento de erro
* baixo acoplamento
* código testável

---

# Anti-patterns Proibidos

❌ Prisma direto no React
❌ Lógica dentro de page.tsx
❌ Hooks gigantes
❌ DTOs mal definidos
❌ Acoplamento entre camadas
❌ Regra de negócio em componentes

---

# Fluxo Obrigatório de Feature

1. Criar entidade
2. Criar interfaces
3. Criar use case
4. Criar repository
5. Criar action/controller
6. Criar UI
