# Feature Example — Create User

## Objetivo

Este exemplo representa o padrão oficial esperado pelo projeto.

Toda nova feature deve seguir estrutura semelhante.

---

# Estrutura da Feature

```txt
src/features/users/

  domain/
    entities/
      user.ts

    repositories/
      users-repository.ts

  application/
    use-cases/
      create-user-use-case.ts

  infra/
    repositories/
      prisma-users-repository.ts

  presentation/
    actions/
      create-user-action.ts

    components/
      create-user-form.tsx
```

---

# Domain Entity

```ts
// domain/entities/user.ts

export type UserProps = {
  id: string
  name: string
  email: string
}

export class User {
  constructor(private props: UserProps) {}

  get id() {
    return this.props.id
  }

  get name() {
    return this.props.name
  }

  get email() {
    return this.props.email
  }
}
```

---

# Repository Contract

```ts
// domain/repositories/users-repository.ts

import { User } from "../entities/user"

export interface UsersRepository {
  create(user: User): Promise<User>
  findByEmail(email: string): Promise<User | null>
}
```

---

# Use Case

```ts
// application/use-cases/create-user-use-case.ts

import { randomUUID } from "crypto"

import { User } from "../../domain/entities/user"
import { UsersRepository } from "../../domain/repositories/users-repository"

type Input = {
  name: string
  email: string
}

type Output = {
  user: User
}

export class CreateUserUseCase {
  constructor(
    private usersRepository: UsersRepository
  ) {}

  async execute(input: Input): Promise<Output> {
    const userAlreadyExists =
      await this.usersRepository.findByEmail(input.email)

    if (userAlreadyExists) {
      throw new Error("User already exists")
    }

    const user = new User({
      id: randomUUID(),
      name: input.name,
      email: input.email
    })

    await this.usersRepository.create(user)

    return {
      user
    }
  }
}
```

---

# Prisma Repository

```ts
// infra/repositories/prisma-users-repository.ts

import { prisma } from "@/lib/prisma"

import { User } from "../../domain/entities/user"
import { UsersRepository } from "../../domain/repositories/users-repository"

export class PrismaUsersRepository
  implements UsersRepository {

  async create(user: User): Promise<User> {
    await prisma.user.create({
      data: {
        id: user.id,
        name: user.name,
        email: user.email
      }
    })

    return user
  }

  async findByEmail(email: string) {
    const user = await prisma.user.findUnique({
      where: {
        email
      }
    })

    if (!user) {
      return null
    }

    return new User(user)
  }
}
```

---

# Server Action

```ts
// presentation/actions/create-user-action.ts

"use server"

import { z } from "zod"

import { CreateUserUseCase } from "../../application/use-cases/create-user-use-case"

import { PrismaUsersRepository }
  from "../../infra/repositories/prisma-users-repository"

const schema = z.object({
  name: z.string().min(3),
  email: z.email()
})

export async function createUserAction(
  formData: FormData
) {
  const data = schema.parse({
    name: formData.get("name"),
    email: formData.get("email")
  })

  const repository =
    new PrismaUsersRepository()

  const useCase =
    new CreateUserUseCase(repository)

  return useCase.execute(data)
}
```

---

# React Component

```tsx
// presentation/components/create-user-form.tsx

"use client"

import { useTransition } from "react"

import { createUserAction }
  from "../actions/create-user-action"

export function CreateUserForm() {
  const [isPending, startTransition] =
    useTransition()

  async function handleSubmit(
    formData: FormData
  ) {
    startTransition(async () => {
      await createUserAction(formData)
    })
  }

  return (
    <form action={handleSubmit}>
      <input
        name="name"
        placeholder="Nome"
      />

      <input
        name="email"
        placeholder="Email"
      />

      <button disabled={isPending}>
        Criar usuário
      </button>
    </form>
  )
}
```

---

# O que este exemplo demonstra

✅ Clean Architecture
✅ SOLID
✅ Dependency Injection
✅ Prisma isolado na infra
✅ Server Action limpa
✅ Validação com Zod
✅ Use Case isolado
✅ UI sem regra de negócio
✅ Tipagem forte
✅ Separação de responsabilidades

---

# Anti-patterns evitados

❌ Prisma no React
❌ Regra de negócio no componente
❌ Action gigante
❌ Lógica duplicada
❌ Acoplamento entre camadas
❌ any
❌ Hooks desnecessários

---

# Resultado Esperado

Toda nova feature deve manter:

* previsibilidade
* legibilidade
* escalabilidade
* isolamento de responsabilidades
* padrão arquitetural consistente
