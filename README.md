# ci-cd-teste-exemplo
Projeto simples para aulas de CI-CD
Arquivos alterados: misc.cy.js ; action.cy.js ; cypress-api-cy.js, ajustados para rodar os testes
blocos comentados ou alterados conforme erros devido incompatibilidade de recursos nova versão 16 cypress

misc.cy.js (bloco it('cy.exec'));

action.cy.js (bloco it(.scrollIntoView(),'not.be.visible)não compativeis com elementos não visiveis);

cypress-api-cy.js(comando Cypress.env, alterado para Cypress.expose), bloqueado pela nova versão


