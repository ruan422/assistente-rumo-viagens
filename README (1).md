# Rumo Viagens: o banco onde o cliente decide a viagem

Chat em português em que a assistente Nina responde sobre contas, saldos e transações de um banco **de teste**. Projeto do desafio "MCP sem complicação" (DIO Academy, Expert Bruno Lima).

> **Demonstração com dados fictícios.** Nenhum dado pertence a uma pessoa real.

**Repositório GitHub:** [ruan422/assistente-rumo-viagens](https://github.com/ruan422/assistente-rumo-viagens)  
**App publicado (GitHub Pages):** ainda não publicado. O repositório está vazio no momento; depois de enviar os arquivos do projeto e configurar o GitHub Pages, substitua esta indicação pelo endereço público do aplicativo.

O app é uma página única ([index.html](index.html)), criada com o Claude em vez do Lovable. As respostas seguem regras programadas no código, sem modelo de IA rodando no app.

## Onde o cliente está e o que o assistente responde

O cliente está no app de uma agência de viagens (fictícia), decidindo se fecha um pacote. Ali a Nina mostra contas, saldos, últimas transações, gastos por categoria, período ou conta, e compara o preço do pacote com o dinheiro disponível. Dívida e limite de cartão não contam como dinheiro, e ela não recomenda crédito.

## De onde vem cada dado

| Onde | Fonte |
|---|---|
| Conceitos e endpoints da Pluggy (na minha IA) | MCP Pluggy, apenas documentação |
| Contas e transações de teste (na minha IA) | Plaid Sandbox |
| App publicado | **Amostra local inventada** (4 contas, 12 transações), sem conexão com API |
| Valor em reais | Taxa fixa ilustrativa: US$ 1 = R$ 5 (não é cotação) |
| Preço do pacote | Valor fictício definido na especificação |

### Da pergunta ao endpoint

| Pergunta | No app hoje | Endpoint na integração (Etapa 2, não implementada) |
|---|---|---|
| Mostrar minhas contas / saldos | Lista local de contas | `POST /accounts/get` |
| Últimas transações / gastos | Lista local, totais calculados em código | `POST /transactions/get` |
| O pacote cabe no saldo? | Disponível de Checking + Saving menos o preço | `POST /accounts/get` |

Na Plaid, valor positivo é saída e negativo é entrada. A Plaid é só um laboratório e não representa o Open Finance brasileiro, que em produção exige consentimento e segurança.

## Configuração dos servidores MCP (Codex)

### Pluggy
1. Configurações > MCPs > Adicionar.
2. Tipo **Streamable HTTP**, URL `https://mcp.pluggy.ai/mcp`, sem chave.
3. Reinicie, confira com `/mcp` e peça: "Explique o que é um Item e mostre as fontes".

Para transações, o endpoint atual é `GET /v2/transactions` (cursor). O antigo `GET /transactions` está descontinuado, com retirada anunciada para 31/12/2026.

### Plaid
1. No painel da Plaid, em Developers > Keys, copie o Client ID e o secret de **Sandbox**.
2. Instale o `uv` e descubra o caminho do `uvx` (`command -v uvx` no Mac/Linux, `where uvx` no Windows).
3. Adicione um servidor **STDIO**:

```toml
[mcp_servers.plaid]
command = "CAMINHO_DO_UVX"
args = ["mcp-server-plaid"]

[mcp_servers.plaid.env]
PLAID_CLIENT_ID = "SEU_CLIENT_ID"
PLAID_SECRET = "SEU_SECRET_SANDBOX"
```

4. Reinicie, confira com `/mcp`, crie um Item de teste com `transactions` e consulte contas e transações.

Nenhuma chave real é versionada neste repositório.

## Especificação usada

A especificação está em [especificacao.md](especificacao.md). Ela foi adaptada do guia da aula e enviada ao Claude, não ao Lovable.

**O que foi ajustado depois:** troca do Lovable pela criação do app no Claude; texto do período nas respostas por categoria.

## Referências de design

Depois da primeira versão, o visual foi revisto com base nos guias [Hallmark](https://github.com/Nutlope/hallmark), [Impeccable](https://github.com/pbakaus/impeccable) e [Taste Skill](https://github.com/Leonxlnx/taste-skill). Foram aplicados princípios deles (cores em tokens, foco visível, respostas sem cartões aninhados, movimento reduzido e texto simples). Nenhum código desses repositórios foi incluído no app.

## Melhoria escolhida

**Valores também em reais, com a conversão declarada.** Cada valor aparece em US$ e em R$, com a taxa ilustrativa informada na tela, para o cliente brasileiro entender a ordem de grandeza sem confundir com cotação real.

## Evidências

Capturas de tela do aplicativo local, com dados fictícios. Elas documentam o funcionamento da interface e das respostas programadas; não representam uma conexão ativa com banco, API ou servidor MCP.

### Tela inicial
![Tela inicial da Rumo Viagens, com a apresentação da Nina e sugestões de perguntas](evidencias/chat-inicial.png)

### Últimas transações
![Tabela com as cinco transações mais recentes e seus valores em dólares e reais](evidencias/chat-transacoes.png)

### Saldos, dívidas e limites
![Saldos disponíveis em contas separados de dívidas e limites de cartões](evidencias/chat-saldos.png)

### Comparação do pacote com o saldo
![Comparação entre o dinheiro disponível, o preço fictício do pacote e o valor restante](evidencias/chat-pacote.png)

### Evidências ainda pendentes

- **Contas e resumo por categoria:** adicionar capturas dessas respostas, caso sejam exigidas na entrega.
- **Consultas MCP na IA:** adicionar uma captura das tabelas de contas e transações retornadas pela IA ao consultar o MCP. As imagens acima são do aplicativo local e não substituem essa evidência.
