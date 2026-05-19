# Caderno Temático com NotebookLM — Clean Architecture aplicada a projetos .NET

> Projeto desenvolvido para o desafio da DIO: criação de um caderno temático usando Inteligência Artificial como ferramenta de aprendizagem ativa, com curadoria de fontes, engenharia de prompts, registro de dificuldades e consolidação do aprendizado.

## 1. Contexto

O tema escolhido para este caderno temático foi **Clean Architecture aplicada ao desenvolvimento de APIs e aplicações web com .NET**.

A escolha do tema surgiu da necessidade de compreender melhor como estruturar sistemas backend de forma organizada, testável e sustentável, principalmente em projetos que utilizam **ASP.NET Core**, **Entity Framework Core**, **camadas bem definidas**, **injeção de dependência**, **casos de uso** e **separação entre domínio, aplicação, infraestrutura e apresentação**.

Clean Architecture é um tema muito citado no mercado, mas nem sempre aplicado com clareza. Muitas vezes, desenvolvedores copiam estruturas prontas sem entender o motivo das separações, o fluxo de dependência e os custos de complexidade envolvidos. Por isso, este projeto busca ir além de um resumo superficial e transformar o estudo em um material prático, crítico e reutilizável.

## 2. Objetivos de estudo

Os principais objetivos deste caderno são:

- Entender os fundamentos da Clean Architecture.
- Compreender a regra de dependência e por que as camadas internas não devem depender de detalhes externos.
- Relacionar Clean Architecture com projetos ASP.NET Core reais.
- Diferenciar responsabilidades das camadas Domain, Application, Infrastructure e Presentation/API.
- Identificar quando Clean Architecture faz sentido e quando pode ser exagero.
- Criar um miniguia de revisão para consultas futuras.
- Documentar prompts e dificuldades encontradas durante o uso da IA no processo de aprendizagem.

## 3. Ferramenta utilizada

A ferramenta utilizada como apoio ao estudo foi o **NotebookLM**, a partir do upload de fontes abertas selecionadas. O uso da IA foi tratado como apoio à aprendizagem, não como substituto da análise crítica.

A estratégia adotada foi:

1. Selecionar fontes confiáveis e abertas.
2. Fazer upload das fontes no NotebookLM.
3. Criar perguntas estratégicas sobre conceitos, práticas e dúvidas comuns.
4. Comparar respostas com as fontes originais.
5. Registrar dificuldades, limitações e ajustes de prompt.
6. Consolidar o aprendizado em um miniguia.

## 4. Curadoria de fontes

Foram selecionadas fontes abertas, com foco em documentação oficial, referências conceituais e exemplos práticos.

| Nº | Fonte | Tipo | Motivo da escolha |
|---|---|---|---|
| 1 | [Microsoft Learn — Arquiteturas comuns de aplicativos Web .NET](https://learn.microsoft.com/pt-br/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) | Artigo / eBook online | Apresenta arquitetura em camadas, organização de projetos ASP.NET Core e aplicação da Clean Architecture em contexto Microsoft. |
| 2 | [Microsoft .NET Architecture Guides](https://dotnet.microsoft.com/en-us/learn/dotnet/architecture-guides) | Página de guias e eBooks | Reúne guias oficiais e PDFs gratuitos sobre arquitetura de aplicações .NET. |
| 3 | [Uncle Bob — The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) | Artigo clássico | Fonte conceitual original sobre a regra de dependência, independência de frameworks, banco, UI e testabilidade. |
| 4 | [Jason Taylor — Clean Architecture Solution Template](https://github.com/jasontaylordev/CleanArchitecture) | Repositório GitHub | Exemplo prático de template moderno para ASP.NET Core com Clean Architecture. |
| 5 | [Engenharia de Software Moderna — Construindo Sistemas com uma Arquitetura Limpa](https://engsoftmoderna.info/artigos/arquitetura-limpa.html) | Artigo em português | Explicação didática em português sobre camadas, entidades, casos de uso e responsabilidades. |

## 5. Engenharia de prompts e cicatrizes

Esta seção registra os prompts utilizados no NotebookLM, as intenções por trás de cada pergunta, as respostas esperadas e as dificuldades encontradas.

### Prompt 1 — Compreensão inicial

```text
Explique Clean Architecture de forma prática para um desenvolvedor .NET que já conhece APIs, Entity Framework Core e injeção de dependência. Use exemplos de camadas Domain, Application, Infrastructure e Presentation.
```

**Objetivo:** obter uma visão geral conectada ao ecossistema .NET.

**Resultado esperado:** explicação objetiva das camadas e do fluxo de dependência.

**Cicatriz / dificuldade:** respostas muito genéricas tendem a transformar Clean Architecture apenas em uma lista de pastas. Foi necessário pedir exemplos mais práticos e contextualizados.

---

### Prompt 2 — Regra de dependência

```text
Com base nas fontes enviadas, explique a regra de dependência da Clean Architecture e mostre o que não deve acontecer em um projeto ASP.NET Core.
```

**Objetivo:** entender a regra mais importante da arquitetura.

**Resultado esperado:** deixar claro que dependências de código devem apontar para dentro, protegendo regras de negócio contra detalhes externos.

**Cicatriz / dificuldade:** a IA inicialmente explicava a regra, mas não mostrava violações comuns. Foi necessário pedir exemplos negativos, como Domain dependendo de Entity Framework ou Application dependendo diretamente de classes concretas de infraestrutura.

---

### Prompt 3 — Responsabilidade das camadas

```text
Monte uma tabela comparando as responsabilidades das camadas Domain, Application, Infrastructure e Presentation/API em um projeto .NET com Clean Architecture. Inclua exemplos do que pertence e do que não pertence em cada camada.
```

**Objetivo:** criar um mapa rápido para evitar confusão entre camadas.

**Resultado esperado:** tabela prática para consulta futura.

**Cicatriz / dificuldade:** algumas respostas misturavam regras de negócio com regras de aplicação. Foi necessário reforçar que Domain deve conter regras essenciais do negócio, enquanto Application coordena casos de uso.

---

### Prompt 4 — Quando usar e quando evitar

```text
Analise criticamente quando Clean Architecture faz sentido e quando pode ser exagero. Considere tamanho do projeto, domínio, equipe, prazo, manutenção e testes.
```

**Objetivo:** evitar uma visão dogmática do tema.

**Resultado esperado:** compreensão equilibrada, reconhecendo benefícios e custos.

**Cicatriz / dificuldade:** a IA tende a defender a arquitetura como sempre positiva. A melhor resposta surgiu ao pedir uma análise crítica com trade-offs.

---

### Prompt 5 — Aplicação prática em API

```text
Crie um exemplo conceitual de uma funcionalidade de cadastro de cliente em uma API .NET usando Clean Architecture. Mostre quais arquivos/classes poderiam existir em cada camada, sem escrever código completo.
```

**Objetivo:** visualizar a aplicação em uma feature real.

**Resultado esperado:** exemplo com Entity, Command/UseCase, Interface de repositório, implementação na infraestrutura e Controller.

**Cicatriz / dificuldade:** a resposta inicial ficou muito focada em CRUD. Foi necessário pedir para destacar regras de negócio, validação e dependências.

## 6. Miniguia de estudo

### 6.1 Resumo estruturado

#### O que é Clean Architecture?

Clean Architecture é uma abordagem arquitetural que organiza o sistema em camadas com responsabilidades bem definidas. O objetivo principal é proteger as regras de negócio contra mudanças externas, como banco de dados, frameworks, interfaces gráficas, serviços externos e detalhes de infraestrutura.

A ideia central é que o domínio da aplicação deve ser o núcleo mais estável do sistema. As partes externas podem mudar com mais frequência, mas não devem forçar mudanças desnecessárias nas regras centrais.

#### Ideia principal

A regra mais importante é a **regra de dependência**:

> Dependências de código devem apontar para dentro, em direção às regras de negócio, e não para fora.

Isso significa que:

- Domain não deve depender de Infrastructure.
- Application não deve depender de detalhes concretos de banco, APIs externas ou frameworks.
- Infrastructure pode depender de Application e Domain para implementar interfaces.
- Presentation/API pode chamar casos de uso, mas não deve concentrar regra de negócio.

#### Camadas comuns em projetos .NET

| Camada | Responsabilidade | Exemplos |
|---|---|---|
| Domain | Regras essenciais do negócio | Entidades, Value Objects, Domain Events, regras invariantes |
| Application | Casos de uso e orquestração | Commands, Queries, Handlers, DTOs, interfaces de serviços |
| Infrastructure | Detalhes externos | EF Core, DbContext, migrations, repositórios concretos, integrações externas |
| Presentation/API | Entrada e saída do sistema | Controllers, endpoints, middlewares, autenticação, documentação Swagger |

#### Exemplo simples

Em uma funcionalidade de cadastro de cliente:

- **Domain:** entidade `Customer`, regra de documento obrigatório, regra de e-mail válido.
- **Application:** caso de uso `CreateCustomer`, validações de entrada, interface `ICustomerRepository`.
- **Infrastructure:** implementação `CustomerRepository` usando EF Core.
- **Presentation/API:** endpoint `POST /customers` chamando o caso de uso.

#### Benefícios

- Melhor separação de responsabilidades.
- Código mais testável.
- Menor acoplamento com frameworks.
- Facilidade para trocar detalhes externos.
- Maior clareza em sistemas com domínio complexo.

#### Cuidados

- Pode gerar complexidade desnecessária em sistemas pequenos.
- Pode virar apenas uma estrutura de pastas se o time não entender os princípios.
- Exige disciplina para respeitar dependências.
- Pode aumentar o número de arquivos e abstrações.
- Não substitui boas decisões de modelagem e simplicidade.

### 6.2 Glossário

| Termo | Definição |
|---|---|
| Clean Architecture | Estilo arquitetural que separa regras de negócio de detalhes externos. |
| Regra de dependência | Princípio que determina que dependências devem apontar para as camadas internas. |
| Domain | Camada que representa regras essenciais e conceitos centrais do negócio. |
| Application | Camada que coordena casos de uso e fluxo da aplicação. |
| Infrastructure | Camada responsável por detalhes técnicos como banco de dados, arquivos, e-mail e APIs externas. |
| Presentation | Camada de entrada do sistema, como API, UI ou console. |
| Entity | Objeto de domínio com identidade e regras próprias. |
| Value Object | Objeto de domínio sem identidade, definido por seus valores. |
| Use Case | Ação de negócio executada pela aplicação. |
| DTO | Objeto usado para transportar dados entre camadas ou fronteiras. |
| Repository | Abstração para acesso a dados. |
| Dependency Injection | Técnica para fornecer dependências externamente, reduzindo acoplamento. |
| EF Core | ORM da Microsoft usado para persistência de dados em .NET. |
| Testabilidade | Capacidade de testar partes do sistema de forma isolada. |
| Acoplamento | Grau de dependência entre partes do sistema. |

### 6.3 Prompts reutilizáveis

```text
Explique [TEMA] de forma prática para um desenvolvedor .NET, usando exemplos aplicados a APIs ASP.NET Core.
```

```text
Compare [CONCEITO A] e [CONCEITO B] em uma tabela, mostrando responsabilidades, exemplos e erros comuns.
```

```text
Com base nas fontes enviadas, identifique os principais trade-offs de aplicar [TEMA] em projetos pequenos, médios e grandes.
```

```text
Crie um checklist para revisar se um projeto .NET está aplicando corretamente [TEMA].
```

```text
Mostre violações comuns de [TEMA] e explique como corrigir cada uma sem reescrever o projeto do zero.
```

```text
Gere perguntas de revisão sobre [TEMA], com respostas curtas e objetivas, para eu estudar antes de uma entrevista técnica.
```

## 7. Checklist de aprendizado

- [x] Selecionei um tema relevante para minha carreira.
- [x] Escolhi fontes abertas e confiáveis.
- [x] Usei IA como ferramenta de apoio, não como fonte única.
- [x] Registrei prompts estratégicos.
- [x] Documentei dificuldades e ajustes de prompt.
- [x] Consolidei um miniguia de estudo.
- [x] Criei material reutilizável para revisão futura.

## 8. Conclusão

Este projeto mostrou que usar IA para estudar não significa apenas pedir um resumo. O maior valor está em formular boas perguntas, comparar respostas com fontes confiáveis, identificar falhas, ajustar prompts e consolidar o aprendizado em um material próprio.

Ao estudar Clean Architecture com apoio do NotebookLM, ficou claro que a arquitetura não deve ser aplicada como moda ou checklist. Ela faz mais sentido quando existe necessidade real de manutenção, testes, separação de responsabilidades e evolução do sistema. Em projetos menores, a simplicidade pode ser mais importante do que uma estrutura excessivamente sofisticada.

O principal aprendizado foi que arquitetura boa não é a mais bonita no diagrama, mas aquela que protege o sistema contra mudanças, facilita manutenção e ajuda o time a entregar valor com clareza.

## 9. Como executar este projeto localmente

Este repositório é documental. Para visualizar:

```bash
git clone https://github.com/SEU-USUARIO/caderno-notebooklm-clean-architecture-dotnet.git
cd caderno-notebooklm-clean-architecture-dotnet
```

Abra o arquivo `README.md` no GitHub ou em um editor Markdown, como VS Code.

## 10. Estrutura sugerida do repositório

```text
caderno-notebooklm-clean-architecture-dotnet/
├── README.md
├── docs/
│   ├── fontes.md
│   ├── engenharia-prompts.md
│   └── miniguia-clean-architecture.md
├── prompts/
│   └── prompts-reutilizaveis.md
└── LICENSE
```

## 11. Autor

Desenvolvido por **Betre** como parte do desafio de projeto da DIO.
