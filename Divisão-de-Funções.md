# Divisão de Tarefas Simplificada com Dependências

Acesse o Flow da Aplicação: https://www.mermaidchart.com/d/2cd57490-92d8-45cb-abdc-91985af3e84e
| Membro   | O que fazer                                                                                                                                                                                                                 | Pastas                         | Interação / Dependência                                                                   |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------- |
| CT       | Configurar servidor, middlewares e tratamento de erros. Garantir que o servidor rode corretamente.                                                                                                                          | index.js, middlewares/, utils/ | Todos dependem do servidor funcionando antes de criar rotas ou controllers.               |
| IZIDIO   | Criar rotas da API e endpoints de teste (/items). Inicialmente chamar controllers de teste que retornam apenas "ok" para validar rota.                                                                                      | routes/                        | Depende do CT para ter servidor rodando; controllers do RICK para integração real.        |
| RICK     | Criar controllers que recebem requisição e chamam funções de serviço. Inicialmente podem usar funções mock para testar integração com rotas.                                                                                | controllers/                   | Depende do CT (servidor) e IZIDIO (rotas) para conectar corretamente.                     |
| PAULISTA | Inicialmente criar funções de serviços que retornam dados simulados (mock) para que RICK consiga testar controllers e IZIDIO teste rotas. Depois integrar funções reais conforme lógica e banco de dados forem adicionados. | services/                      | Depende do RICK (controllers) para integrar serviços; pode começar isolado criando mocks. |
| INDIANO  | Testar a API no Postman/Insomnia e documentar endpoints no README. Pode sugerir melhorias e verificar se todos os passos anteriores funcionam.                                                                              | Todos                          | Depende de rotas + controllers + serviços funcionando para testar.                        |

## Guia Passo a Passo Simples

**CT**

* Configurar index.js com express e dotenv.
* Criar middleware básico (logger.js) para logar todas as requisições.
* Garantir que o servidor rode sem erro.

**IZIDIO**

* Criar arquivo de rotas (routes/itemsRoutes.js) com endpoint /items.
* Inicialmente chamar controller de teste que retorna "ok".

**RICK**

* Criar controllers (controllers/itemsController.js) que recebem requisições.
* Inicialmente usar funções mock de serviços para retornar dados.
* Integrar controllers às rotas do IZIDIO.

**PAULISTA**

* Criar funções de serviços (services/itemService.js) que retornam dados simulados (mock), como arrays vazios ou objetos de teste.
* Isso permite que RICK teste controllers e IZIDIO teste rotas.
* Depois integrar serviços reais conforme lógica completa seja implementada.

**INDIANO**

* Testar a API com Postman ou Insomnia para verificar se tudo funciona.
* Documentar endpoints no README.
* Pode sugerir melhorias, mas depende de rotas + controllers + serviços funcionando para testar.

## Ordem prática de trabalho para não ficar parado

CT → servidor + middleware.

IZIDIO → rotas básicas chamando controllers de teste.

RICK → controllers integrando funções mock.

PAULISTA → funções mock nos serviços e depois integrar reais.

INDIANO → testes e documentação.
