# Vinicius Domingos · Analista de QA

Tenho quatro anos de experiência em qualidade de software e três anos anteriores em suporte técnico. Planejo e executo testes funcionais, exploratórios e de regressão em aplicações web, mobile e desktop. Investigo falhas, documento evidências e acompanho defeitos. Busco uma oportunidade como **QA Pleno**, remota no Brasil ou híbrida/presencial em Porto Alegre e região metropolitana.

## Estudo de caso profissional

[Pagamento duplicado: investigação e reteste](docs/casos-de-qa/pagamento-duplicado.md) — relato anonimizado de uma investigação em um fluxo financeiro, com testes de interface, reteste de API e validação de dados com SQL.

## Projetos em destaque

### SauceDemo · Estratégia de testes e automação com Playwright

Projeto independente em Playwright e TypeScript. A suíte cobre doze cenários de ponta a ponta em login, carrinho, checkout (incluindo campos obrigatórios e recuperação de erros) e ordenação de produtos. Também inclui quatro testes de API em um serviço separado, o JSONPlaceholder. O repositório reúne matriz de riscos, casos de teste e execuções no GitHub Actions.

[Ver projeto](https://github.com/viniciussundays/playwright-saucedemo-tests) · [Ler a estratégia de testes](https://github.com/viniciussundays/playwright-saucedemo-tests/blob/main/docs/estrategia-de-testes.md) · [Ver execuções](https://github.com/viniciussundays/playwright-saucedemo-tests/actions)

[Cenários BDD em Gherkin para carrinho e checkout](https://github.com/viniciussundays/playwright-saucedemo-tests/blob/main/docs/bdd/README.md) · [Exercício independente de SQL para QA com PostgreSQL](https://github.com/viniciussundays/playwright-saucedemo-tests/blob/main/docs/sql/README.md)

[Postman e Newman · regra de total e persistência em SQLite em uma API local independente](https://github.com/viniciussundays/playwright-saucedemo-tests/blob/main/docs/api-pedidos/README.md)

[Matriz de testes da API de pedidos](https://github.com/viniciussundays/playwright-saucedemo-tests/blob/main/docs/api-pedidos/matriz.md): 10 casos, 20 requisições e 60 verificações sem falhas com Postman CLI, incluindo partição de equivalência, valores-limite e tabela de decisão. A persistência dos registros foi conferida separadamente no SQLite. [Execução no GitHub Actions](https://github.com/viniciussundays/playwright-saucedemo-tests/actions/runs/51178673633).

[Duplicidade, contrato e desempenho da API local](https://github.com/viniciussundays/playwright-saucedemo-tests/blob/main/docs/api-pedidos/qualidade.md): dois testes HTTP aprovados, preservação dos dados após reenvio de referência, validação de respostas por JSON Schema, e smoke de desempenho com k6 (60 requisições, 120 verificações, zero falhas HTTP). A conferência independente do SQLite encontrou 30 registros íntegros no teste de desempenho. [Execução de API e k6](https://github.com/viniciussundays/playwright-saucedemo-tests/actions/runs/52973302749) · [Execução Playwright: 16 testes aprovados](https://github.com/viniciussundays/playwright-saucedemo-tests/actions/runs/52973302634). Extensão de estudo assistida por IA; o desempenho medido é local e não representa SLA de produção.

### Gerenciador de Tarefas do IFRS · Testes de persistência com pytest

Trabalho em grupo de Programação I em que minha contribuição foi a persistência em JSON. A versão de estudo de QA inclui testes para arquivo ausente ou inválido, gravação e leitura de dados com acentuação. A suíte usa arquivos temporários para isolar os cenários, e o workflow configura execuções para Linux e Windows com relatórios de testes e cobertura.

[Branch de demonstração de QA](https://github.com/viniciussundays/Gerenciador-de-tarefas-IFRS-/tree/portfolio/ci-validado): 71 testes aprovados em Windows e Linux, com 99,09% de cobertura de linhas do código medido (gate de 95%). [Execução verificada no GitHub Actions](https://github.com/viniciussundays/Gerenciador-de-tarefas-IFRS-/actions/runs/52973262673). A extensão foi preparada com auxílio de IA; a branch experimental de 100% e o trabalho de grupo original permanecem preservados.

[Ver a branch de estudo original](https://github.com/viniciussundays/Gerenciador-de-tarefas-IFRS-/tree/estudo/ci-cd)

[Estudo de caso sobre cobertura de testes e persistência em JSON](https://github.com/viniciussundays/Gerenciador-de-tarefas-IFRS-/blob/estudo/ci-cd/docs/estudo-cobertura.md)

## Ferramentas e formação

- **APIs e dados** · Postman, Swagger, SQL Server e PostgreSQL
- **Gestão de defeitos e colaboração** · Jira, TFS, Trello, Git e GitHub
- **Automação** · Experiência profissional pontual com Playwright e prática independente com Playwright, Cypress e Robot Framework
- **Formação** · Técnico em Informática e estudante de Análise e Desenvolvimento de Sistemas no IFRS Campus Restinga
- **Cursos complementares** · Gestão de testes, Gherkin e fundamentos de testes de software pela Qazando

[LinkedIn de Vinicius Domingos](https://www.linkedin.com/in/vinicius-domingos-b42051155/)
