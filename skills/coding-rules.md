# Coding Rules

## Filosofia

O projeto prioriza:

* simplicidade
* previsibilidade
* escalabilidade
* manutenção
* clareza

O código deve parecer código de produção de empresa grande.

---

# TypeScript

Obrigatório:

* strict mode
* tipagem explícita
* evitar inferências complexas
* nunca usar any

Preferir:

```ts
type
```

ao invés de interfaces quando possível.

---

# Nomenclatura

Usar nomes:

* semânticos
* curtos
* previsíveis

Exemplos:

✅ createUser
✅ usersRepository
✅ CreateUserUseCase

Evitar:

❌ dataHandler
❌ processManager
❌ utilsHelper

---

# Funções

Funções devem:

* possuir responsabilidade única
* ter poucos parâmetros
* retornar tipos explícitos

Preferir early return.

---

# Organização

Separar:

* regra
* UI
* infra
* estado
* acesso externo

Nunca misturar responsabilidades.

---

# Imports

Preferir imports absolutos:

```ts
@/features/users
```

Evitar caminhos relativos longos.

---

# Erros

Sempre tratar erros.

Nunca:

```ts
catch (e) {}
```

---

# Comentários

Evitar comentários desnecessários.

O código deve ser autoexplicativo.

Comentar apenas:

* regras complexas
* decisões arquiteturais
* hacks inevitáveis

---

# Performance

Evitar:

* renders desnecessários
* useEffect excessivo
* estados duplicados
* fetch duplicado

---

# Clean Code

Priorizar:

* baixo acoplamento
* alta coesão
* legibilidade
* testabilidade

---

# Anti-patterns Proibidos

❌ any
❌ funções gigantes
❌ arquivos util.ts gigantes
❌ lógica duplicada
❌ abstração prematura
❌ acoplamento forte
❌ side effects ocultos
❌ componentes monolíticos
