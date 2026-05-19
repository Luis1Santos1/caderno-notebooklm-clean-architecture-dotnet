# Engenharia de Prompts e Cicatrizes

Este documento registra os prompts usados no NotebookLM e as dificuldades encontradas durante o processo de estudo.

## Prompt 1 — Visão geral

```text
Explique Clean Architecture de forma prática para um desenvolvedor .NET que já conhece APIs, Entity Framework Core e injeção de dependência. Use exemplos de camadas Domain, Application, Infrastructure e Presentation.
```

### Intenção

Gerar uma explicação inicial conectada ao universo .NET.

### Cicatriz

A primeira tendência da IA foi explicar Clean Architecture como uma estrutura fixa de pastas. Para melhorar, foi necessário pedir exemplos práticos e reforçar que o foco deveria estar no fluxo de dependência e nas responsabilidades.

---

## Prompt 2 — Regra de dependência

```text
Com base nas fontes enviadas, explique a regra de dependência da Clean Architecture e mostre o que não deve acontecer em um projeto ASP.NET Core.
```

### Intenção

Entender a regra central da arquitetura.

### Cicatriz

A resposta explicou o conceito, mas faltaram exemplos de violações. O prompt foi ajustado para pedir o que não deve acontecer, como Domain dependendo de EF Core ou Application chamando diretamente classes concretas de infraestrutura.

---

## Prompt 3 — Responsabilidades das camadas

```text
Monte uma tabela comparando as responsabilidades das camadas Domain, Application, Infrastructure e Presentation/API em um projeto .NET com Clean Architecture. Inclua exemplos do que pertence e do que não pertence em cada camada.
```

### Intenção

Criar um material de consulta rápida.

### Cicatriz

A IA misturou regras de negócio e regras de aplicação. A melhoria veio ao pedir exemplos do que pertence e do que não pertence em cada camada.

---

## Prompt 4 — Análise crítica

```text
Analise criticamente quando Clean Architecture faz sentido e quando pode ser exagero. Considere tamanho do projeto, domínio, equipe, prazo, manutenção e testes.
```

### Intenção

Evitar uma visão dogmática.

### Cicatriz

A IA inicialmente respondeu apenas com benefícios. Ao pedir trade-offs, surgiram pontos mais úteis sobre complexidade, custo inicial e maturidade do time.

---

## Prompt 5 — Exemplo aplicado

```text
Crie um exemplo conceitual de uma funcionalidade de cadastro de cliente em uma API .NET usando Clean Architecture. Mostre quais arquivos/classes poderiam existir em cada camada, sem escrever código completo.
```

### Intenção

Visualizar a aplicação dos conceitos em uma feature real.

### Cicatriz

A resposta inicial ficou muito parecida com CRUD genérico. Foi necessário pedir destaque para regras de negócio, validações e dependências entre camadas.
