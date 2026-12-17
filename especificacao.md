# Especificação do app (formato OpenSpec)

Adaptada das páginas 25 a 28 do guia da aula.

## Proposta

Crie o **Rumo Viagens**, app web de uma agência de viagens fictícia, com um chat em português brasileiro. A assistente **Nina** ajuda o cliente, na hora de decidir sobre um pacote, a entender contas, saldos, transações e gastos em linguagem simples.

É uma demonstração educacional de IA, MCP e APIs financeiras. Todos os dados são fictícios. A documentação da Pluggy foi usada para estudar a integração brasileira; a Plaid Sandbox é o laboratório de dados. Os MCPs da minha IA **não** estão conectados a este app web.

## Identidade

- Foco em conversa, não em landing page. Desktop e celular.
- Verde profundo, branco e cinza claro; monograma "R"; boa legibilidade.
- Selo sempre visível: "Demonstração com dados fictícios. Referência: 17/12/2026.".
- Saudação: "Olá! Sou a Nina. Antes de fechar sua viagem, o que você quer entender sobre suas finanças?"
- Sugestões clicáveis: Mostrar minhas contas; Consultar meus saldos; Ver minhas últimas transações; Quanto gastei com alimentação?; Resumir minhas movimentações; O pacote cabe no meu saldo?

## Requisitos

### Requirement: Chat
O app DEVE ter campo fixo, botão de envio, carregamento, erros compreensíveis, nova conversa e histórico.
#### Scenario: envio
- WHEN o usuário tecla Enter, THEN a mensagem é enviada; Shift+Enter quebra a linha.
- WHEN a mensagem está vazia, THEN nada é enviado.
- WHEN clica numa sugestão, THEN o pedido é enviado de verdade.

### Requirement: Contas e saldos
O app DEVE listar contas, tipos, moeda, saldo atual e disponível, separando dinheiro disponível, dívidas e limites.
#### Scenario: saldos
- WHEN o usuário pede os saldos, THEN dívida e limite de cartão não são somados ao dinheiro.
- WHEN um campo não existe, THEN aparece "Não informado".

### Requirement: Transações
O app DEVE filtrar por período, conta e categoria, mostrar as cinco mais recentes e resumir por categoria, informando período e quantidade de registros.
#### Scenario: sinais
- Valor positivo é saída; negativo é entrada (convenção da Plaid). Na tela, escreva "Saída" ou "Entrada".
- Transferência não é consumo. Pendentes ficam fora dos totais confirmados.

### Requirement: Valores também em reais (melhoria)
Cada valor DEVE aparecer em dólar e em real, por exemplo "US$ 110,00 (≈ R$ 550,00)".
#### Scenario: conversão declarada
- Usar taxa fixa ILUSTRATIVA de US$ 1,00 = R$ 5,00, mostrada no rodapé e nas respostas, com o aviso "não é cotação de mercado".

### Requirement: Decisão da viagem
Pacote fictício "Fim de Semana na Serra": US$ 250,00 (≈ R$ 1.250,00).
#### Scenario: o pacote cabe no saldo?
- THEN responder: dinheiro disponível US$ 300,00 (Checking 100 + Saving 200); após o pacote sobrariam US$ 50,00 (≈ R$ 250,00).
- Não contar limite de cartão, não recomendar crédito e não dizer se o cliente deve comprar.

### Requirement: Honestidade
- Responder só com os dados abaixo. Pergunta sem suporte recebe a explicação da limitação e sugestões válidas.
- Nunca indicar "Conectado" a uma API não integrada.
- Sem pagamentos, transferências, contratação de crédito ou qualquer escrita bancária.

## Etapa 1 (entregar agora): dados locais, sem credenciais

Separe os dados da interface numa camada de serviço substituível. O código calcula os totais.

| Conta | Tipo | Saldo atual (US$) | Disponível (US$) |
|---|---|---|---|
| Plaid Checking | Corrente | 110,00 | 100,00 |
| Plaid Saving | Poupança | 210,00 | 200,00 |
| Plaid Credit Card | Cartão | 410,00 (dívida) | Não informado |
| Plaid Business Credit Card | Cartão empresarial | 5.020,00 (dívida) | 4.980,00 (crédito) |

Transações inventadas para a demonstração (todas confirmadas; 19/09 a 17/12/2026):

| Data | Descrição | Conta | US$ | Categoria |
|---|---|---|---|---|
| 14/12 | Uber | Plaid Checking | 6,33 | Transporte |
| 10/12 | Mercado Exemplo | Plaid Credit Card | 45,20 | Alimentação |
| 05/12 | Aluguel Exemplo | Plaid Checking | 500,00 | Aluguel e contas |
| 01/12 | Salário Exemplo | Plaid Checking | -900,00 | Entrada |
| 25/11 | KFC | Plaid Credit Card | 18,50 | Alimentação |
| 18/11 | Uber | Plaid Checking | 7,10 | Transporte |
| 10/11 | Transferência para poupança | Plaid Checking | 100,00 | Transferência |
| 05/11 | Aluguel Exemplo | Plaid Checking | 500,00 | Aluguel e contas |
| 01/11 | Salário Exemplo | Plaid Checking | -900,00 | Entrada |
| 22/10 | Mercado Exemplo | Plaid Credit Card | 52,80 | Alimentação |
| 15/10 | Uber | Plaid Checking | 5,40 | Transporte |
| 05/10 | Aluguel Exemplo | Plaid Checking | 500,00 | Aluguel e contas |

Totais para conferência: 12 registros; entradas US$ 1.800,00; saídas US$ 1.735,33; consumo (sem transferência) US$ 1.635,33; aluguel e contas US$ 1.500,00; alimentação US$ 116,50; transporte US$ 18,83.

## Etapa 2 (NÃO implementar agora)

Backend consultando apenas `https://sandbox.plaid.com`, com `POST /accounts/get` e `POST /transactions/get` (todas as páginas). `PLAID_CLIENT_ID`, `PLAID_SECRET` e `PLAID_ACCESS_TOKEN` só como segredos do backend. Tratar `PRODUCT_NOT_READY`, proteger o backend e vincular cada sessão aos dados autorizados. Sem webhook.

## Critérios de aceite

- [ ] Marca e chat como foco; desktop e celular utilizáveis
- [ ] Envio por botão e Enter; sugestões clicáveis; vazio bloqueado
- [ ] Contas, saldos e transações claros; totais coerentes
- [ ] Perguntas sem resposta tratadas sem inventar números
- [ ] Carregamento, erro e conjunto vazio previstos
- [ ] Nova conversa e histórico funcionando
- [ ] Modo local diferente de integração ativa
- [ ] Nenhuma credencial no navegador; nenhuma operação de escrita

Comece pela Etapa 1. Ao entregar, explique o que já funciona e o que falta para a Etapa 2.
