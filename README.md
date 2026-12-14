# Busca de Produtos MCP

Servidor MCP local, de uso pessoal, que permite a um assistente de IA
buscar produtos no Mercado Livre por meio da API oficial.

## O que faz
- Recebe um termo de busca (ex.: uma peça de carro ou um eletrônico).
- Consulta a API oficial do Mercado Livre em modo somente leitura.
- Devolve título, preço e link dos anúncios para comparação.

## O que não faz
- Não publica, edita nem remove anúncios.
- Não acessa dados de vendas, envios ou pagamentos.
- Não coleta nem compartilha dados de terceiros.

## Como funciona
O servidor roda apenas no computador do próprio autor (STDIO local), sem
servidor público. A autenticação usa OAuth com as credenciais do app,
guardadas localmente e nunca publicadas.

## Uso
Projeto pessoal, com um único usuário (o autor).
