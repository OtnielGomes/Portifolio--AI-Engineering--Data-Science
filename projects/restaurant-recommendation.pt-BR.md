<a id="top"></a>

[← Voltar ao portfólio](../README.pt-BR.md)

**Idioma:** [English](restaurant-recommendation.md) | Português

# Recomendação de restaurantes 🍽️

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)](https://platform.openai.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

**Repositório:** [restaurant-recommendation-system](https://github.com/OtnielGomes/restaurant-recommendation-system)

<div align="center">
  <a href="https://github.com/OtnielGomes/restaurant-recommendation-system">
    <img src="covers/restaurant-recommendation/cover.pt.png" alt="restaurant-recommendation cover" width="900">
  </a>
</div>

| | |
|---|---|
| **Contexto** | Projeto de portfólio |
| **Linha do tempo** | 2026 |
| **Foco** | Ranking em código, pre-filter e guardrail |

FastAPI · Next.js · PostgreSQL · pgvector · OpenAI · Docker

## Visão geral

Uma empresa de entrega precisa mostrar, para cada pessoa e no horário em que ela abre o aplicativo, restaurantes que entregam onde ela está e pratos que ela pediria. A lista tem de ficar dentro da área de atendimento, e identificadores pessoais não podem ir para um modelo.

Uma sessão é um consumidor fictício, um distrito de São Paulo e um turno tirado do relógio de São Paulo: manhã, almoço, tarde ou jantar. O **pre-filter** da área de atendimento entra na query, antes de qualquer modelo. O feed — Destaque, Para você, Seus pratos, Mais pedidos e Cozinhas — sai de colunas no Postgres. Uma seção vazia fica de fora. O modelo não escolhe restaurante, prato nem ordem.

Uma frase em português pode estreitar o mesmo feed. O **guardrail** recusa a frase antes de qualquer chamada quando ela contém nome, CPF, e-mail, telefone ou logradouro. Uma frase limpa vira **structured output**: cozinha, nota mínima, faixa de preço e restaurante já pedido ou novo. O código aceita esse filtro, descarta cozinha que não está no catálogo e ordena de novo. A busca, ainda dentro da área, é casamento de palavras mais **retrieval** vetorial sobre nomes, pratos, cozinhas e ingredientes. Os embeddings vêm na semente; o carregamento não os gera de novo.

A publicação só segue quando quatro **evals** passam em todos os casos, sem chamar modelo: área de atendimento, filtro aplicado, entre zero e cinco itens em cada seção, e a frase fixa quando a cozinha nomeada está fora do catálogo. Os commits implantados passam as quatro barreiras. A demo no ar é [recomenda.otnielgomes.tech](https://recomenda.otnielgomes.tech/). A página pública não tem pedidos ao vivo; as pessoas da lista são fictícias. O navegador fala só com o Next.js. A API não tem endereço público.

## Arquitetura

Da sessão ao feed: o guardrail barra texto sensível, o filtro fechado estreita a busca, e o ranking em código decide a ordem.

![Diagrama de arquitetura](architecture-cases/restaurant-recommendation-pt.png)

## Demonstração

O primeiro HTML já traz o feed. Uma frase na página é o único caminho que pode chamar o modelo de chat, e só depois que a checagem de texto sensível passa.

![Formulário da sessão, oferta do turno e o começo do feed](../images/restaurant-recommendation/feed-top.png)

![As quatro seções do feed: Para você, Seus pratos, Mais pedidos e Cozinhas](../images/restaurant-recommendation/feed-sections.png)

## Passo a passo da implementação

### FASE 01 — Sessão e área de atendimento

O código monta a sessão com consumidor, distrito e turno. Restaurantes que não entregam nesse distrito saem antes do ranking e antes de qualquer modelo.

### FASE 02 — Feed a partir de colunas

Destaque usa um desconto armazenado para o distrito; a linha do turno atual vence a linha do dia inteiro. Para você traz no máximo cinco restaurantes que entregam no distrito. Seus pratos liga pratos oferecidos a itens que esse consumidor já consumiu. Mais pedidos e Cozinhas usam a frequência de pedidos naquele distrito. A ordenação de Para você usa a nota que a pessoa deu, o quanto ela pede nesse turno, um gosto declarado, a busca e a popularidade do distrito. A nota pessoal fica nessa ordenação e não entra em prompt nem em trace.

### FASE 03 — Guardrail e filtro fechado

Texto com nome, CPF, e-mail, telefone ou logradouro é recusado antes da chamada. Texto limpo pode virar um filtro fechado. Cozinha fora do catálogo é descartada pelo código, que devolve a frase fixa de ausência.

### FASE 04 — Retrieval dentro da área

O que passou no pre-filter pode ser recuperado por palavras e por vizinhos no pgvector. Os vetores já estão na semente. A recuperação não amplia a área de atendimento.

### FASE 05 — Evals e demo

O portão de publicação exige as quatro barreiras em todos os casos e não chama o modelo de chat, o juiz nem o modelo de embedding. A demo sobe com Docker Compose: o Next.js é o único chamador da API.

## Stack em detalhe

### FastAPI

Valida pedido e resposta, omite identificadores pessoais e aplica o ranking. A API não é publicada na internet na demo.

### Next.js

É a única superfície pública. O primeiro HTML já contém o feed; o navegador não fala com a API.

### PostgreSQL

Guarda o catálogo e os fatos de consumo carregados dos CSVs da semente. Desenvolvimento e demo leem o banco, não os CSVs a cada pedido.

### pgvector

Recupera vizinhos entre nomes, pratos, cozinhas e ingredientes que já entregam no distrito da sessão.

### OpenAI

Só entra depois do guardrail, para transformar uma frase limpa em filtro fechado. A ordem do feed continua no código.

### Docker

`docker compose up --build` sobe API e aplicativo web com o mesmo Postgres da demo.

<p align="right">(<a href="#top">voltar ao topo</a>)</p>
