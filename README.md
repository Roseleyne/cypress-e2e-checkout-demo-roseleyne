# Cypress E2E Checkout Demo

Projeto de portfólio para demonstrar automação E2E com Cypress em um fluxo real de login, carrinho e checkout.

## Objetivo
Demonstrar boas práticas de automação para fluxos críticos de negócio:
- Login válido
- Login inválido
- Adição de item ao carrinho
- Checkout completo

## Stack
- Cypress
- JavaScript

## Aplicação alvo
Este projeto usa o ambiente público de demonstração:
- `https://www.saucedemo.com`

## Estrutura
```bash
cypress/
  e2e/
    checkout.cy.js
  support/
    e2e.js
cypress.config.js
package.json
```

## Como executar
```bash
npm install
npm run cy:open
```

Ou em modo headless:
```bash
npm test
```

## Diferenciais para portfólio
- Fluxo E2E completo
- Assertions de UI e navegação
- Caso positivo e negativo
- Estrutura pronta para Page Objects e CI/CD

## Próximos passos sugeridos
- Adicionar Page Objects
- Incluir `cy.intercept()` para validar APIs
- Integrar com GitHub Actions
- Gerar relatório Allure ou Mochawesome
