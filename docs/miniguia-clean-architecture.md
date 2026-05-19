# Miniguia de Estudo — Clean Architecture em .NET

## O que é Clean Architecture?

Clean Architecture é uma abordagem que organiza o sistema em camadas, protegendo as regras de negócio contra mudanças externas. O objetivo é reduzir acoplamento e melhorar testabilidade, manutenção e evolução do software.

## Regra principal

As dependências devem apontar para dentro.

Isso significa que o núcleo do sistema não deve depender de detalhes externos, como banco de dados, frameworks, APIs externas ou interface gráfica.

## Camadas comuns

| Camada | Responsabilidade |
|---|---|
| Domain | Representa conceitos e regras essenciais do negócio. |
| Application | Coordena casos de uso e define contratos necessários. |
| Infrastructure | Implementa detalhes externos, como banco de dados e serviços terceiros. |
| Presentation/API | Expõe a aplicação para o mundo externo via endpoints, UI ou outros mecanismos. |

## Exemplo prático

Funcionalidade: cadastro de cliente.

- Domain: entidade `Customer` e regras essenciais.
- Application: caso de uso `CreateCustomer` e interface `ICustomerRepository`.
- Infrastructure: implementação do repositório com EF Core.
- Presentation/API: endpoint `POST /customers`.

## Quando faz sentido

- Sistemas com domínio relevante.
- Projetos que precisam evoluir por bastante tempo.
- Times que precisam testar regras de negócio com facilidade.
- Aplicações com integrações externas que podem mudar.
- Projetos médios ou grandes.

## Quando pode ser exagero

- CRUDs muito simples.
- Protótipos descartáveis.
- Projetos pequenos com baixa expectativa de evolução.
- Times que ainda não dominam os princípios e só copiam a estrutura.

## Checklist rápido

- [ ] O domínio está livre de dependências externas?
- [ ] O Application coordena casos de uso sem conhecer detalhes concretos?
- [ ] A Infrastructure implementa interfaces definidas nas camadas internas?
- [ ] A API não concentra regra de negócio?
- [ ] As regras principais podem ser testadas sem banco de dados?
- [ ] A estrutura escolhida faz sentido para o tamanho do projeto?

## Glossário

| Termo | Explicação |
|---|---|
| Domain | Núcleo de regras de negócio. |
| Application | Camada de casos de uso. |
| Infrastructure | Implementações técnicas externas. |
| Presentation | Entrada e saída do sistema. |
| Entity | Objeto de domínio com identidade. |
| Value Object | Objeto definido por seus valores. |
| DTO | Objeto para transporte de dados. |
| Repository | Abstração para persistência. |
| Use Case | Ação de negócio executada pela aplicação. |
| Dependency Injection | Técnica para fornecer dependências externamente. |
