<a id="top"></a>

[← Back to portfolio](../README.md)

**Language:** English | [Português](restaurant-recommendation.pt-BR.md)

# Restaurant recommendation 🍽️

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)](https://platform.openai.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

**Repository:** [restaurant-recommendation-system](https://github.com/OtnielGomes/restaurant-recommendation-system)

<div align="center">
  <a href="https://github.com/OtnielGomes/restaurant-recommendation-system">
    <img src="covers/restaurant-recommendation/cover.en.png" alt="restaurant-recommendation cover" width="900">
  </a>
</div>

| | |
|---|---|
| **Context** | Independent portfolio |
| **Timeline** | 2026 |
| **Focus area** | Code ranking, pre-filter, and guardrail |

FastAPI · Next.js · PostgreSQL · pgvector · OpenAI · Docker

## Overview

A delivery company needs to show, for each person and at the time they open the app, restaurants that deliver where they are and dishes they would order. The list has to stay inside the service area, and personal identifiers must not reach a model.

A session is a fictional consumer, a São Paulo district, and a meal period taken from the São Paulo clock: morning, lunch, afternoon, or dinner. The service-area **pre-filter** is applied in the query, before any model. The feed — Offer, For you, Your dishes, Most ordered, and Cuisines — is built from columns in Postgres. An empty section is omitted. The model does not choose the restaurant, the dish, or the order.

A Portuguese sentence can narrow that same feed. The **guardrail** refuses the sentence before any call when it contains a name, CPF, email, phone number, or street address. A clean sentence becomes **structured output**: cuisine, minimum rating, price band, and whether the restaurant was ordered before. Code accepts that filter, drops a cuisine that is not in the catalog, and sorts again. Search, still inside the service area, is keyword match plus vector **retrieval** over names, dishes, cuisines, and ingredients. Embeddings ship with the seed; loading does not generate them again.

A release proceeds only when four **evals** pass on every case, without calling a model: service area, applied filter, zero to five items in each section, and the fixed sentence when the named cuisine is outside the catalog. Deployed commits pass all four barriers. The live demo is [recomenda.otnielgomes.tech](https://recomenda.otnielgomes.tech/). The public page has no live orders; the people on the list are fictional. The browser talks only to Next.js. The API has no public address.

## Architecture

From session to feed: the guardrail blocks sensitive text, the closed filter narrows search, and code ranking decides the order.

![Architecture diagram](architecture-cases/restaurant-recommendation-en.png)

## Demo

The first HTML response already contains the feed. A sentence on the page is the only path that can call the chat model, and only after the sensitive-text check passes.

![Session form, a meal-period offer, and the start of the feed](../images/restaurant-recommendation/feed-top.png)

![The four feed sections: restaurants for you, your dishes, most ordered, and cuisines](../images/restaurant-recommendation/feed-sections.png)

## Implementation walkthrough

### PHASE 01 — Session and service area

Code builds the session from consumer, district, and meal period. Restaurants that do not deliver in that district are removed before ranking and before any model.

### PHASE 02 — Feed from stored columns

Offer uses a stored discount for the district; the current meal-period row beats the all-day row. For you returns at most five restaurants that deliver in the district. Your dishes links offered dishes to items that consumer has already ordered. Most ordered and Cuisines use order frequency in that district. For you sorts by the score that person gave a consumed item, how much they order in this meal period, a taste they declared, the search, and district popularity. The personal score stays in that sort. It does not enter a prompt or a trace.

### PHASE 03 — Guardrail and closed filter

Text with a name, CPF, email, phone number, or street address is refused before the call. Clean text may become a closed filter. A cuisine outside the catalog is dropped by code, which returns the fixed absence sentence.

### PHASE 04 — Retrieval inside the area

What passed the pre-filter can be retrieved by keywords and by pgvector neighbors. The vectors are already in the seed. Retrieval does not widen the service area.

### PHASE 05 — Evals and demo

The release gate requires the four barriers on every case and does not call the chat model, the judge, or the embedding model. The demo runs with Docker Compose: Next.js is the only caller of the API.

## Tech stack deep-dive

### FastAPI

Validates request and response, omits personal identifiers, and applies the ranking. The API is not exposed on the public internet in the demo.

### Next.js

The only public surface. The first HTML response already contains the feed; the browser does not talk to the API.

### PostgreSQL

Stores the catalog and consumption facts loaded from the seed CSVs. Development and the demo read the database, not the CSVs, on each request.

### pgvector

Retrieves neighbors among names, dishes, cuisines, and ingredients that already deliver in the session district.

### OpenAI

Runs only after the guardrail, to turn a clean sentence into a closed filter. Feed order stays in code.

### Docker

`docker compose up --build` brings up the API and the web app with the same Postgres the demo uses.

<p align="right">(<a href="#top">back to top</a>)</p>
