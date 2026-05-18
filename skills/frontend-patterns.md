# Frontend Patterns Skill

use context7

## Objetivo

Todo frontend deve priorizar:

* composição
* legibilidade
* escalabilidade
* performance
* reutilização
* previsibilidade

O código deve parecer UI de produto SaaS premium.

---

# Regras Gerais

Preferir:

* Server Components
* Componentes pequenos
* Composição ao invés de abstração excessiva
* Props explícitas
* Tipagem forte

---

# Estrutura

```txt
presentation/
  components/
  hooks/
  containers/
  sections/
```

---

# Componentes

Componentes devem:

* ter responsabilidade única
* possuir no máximo ~150 linhas
* evitar lógica excessiva
* receber props tipadas

---

# Client Components

Usar "use client" apenas quando necessário.

Exemplos válidos:

* interação
* estado local
* animações
* browser APIs

---

# Server Components

Preferir Server Components por padrão.

Evitar:

* fetch desnecessário no client
* useEffect para carregamento inicial

---

# Hooks

Hooks devem:

* encapsular comportamento
* evitar múltiplas responsabilidades
* retornar API clara

Nunca criar hooks gigantes.

---

# Tailwind

Priorizar:

* consistência visual
* espaçamento previsível
* design system
* composição de classes

Evitar:

* classes duplicadas
* componentes visualmente inconsistentes

---

# UI/UX

A UI deve transmitir:

* software premium
* clareza
* minimalismo
* boa hierarquia visual

---

# Formulários

Sempre usar:

* React Hook Form
* Zod

Nunca usar validação manual repetitiva.

---

# Loading e Error States

Toda tela deve considerar:

* loading
* empty state
* error state
* success feedback

---

# Anti-patterns

❌ lógica de negócio no componente
❌ props drilling excessivo
❌ useEffect desnecessário
❌ componentes gigantes
❌ CSS inline desorganizado
❌ estado global desnecessário
