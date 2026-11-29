[English](README.md) · **Português**

# Salvy

**App de solicitação de linhas telefônicas que continua funcionando quando a API da operadora falha: os pedidos que falham ficam pendentes, são refeitos em segundo plano e o usuário recebe um e-mail.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![Desafio: processo seletivo Salvy (2024)](https://img.shields.io/badge/desafio-processo%20seletivo%20Salvy%20%C2%B7%202024-2563eb)

## Objetivo

Este foi um desafio técnico do **processo seletivo da Salvy** (maio de 2024). O enunciado pedia um backend em Node.js, um frontend em Next.js, TypeScript em tudo e testes unitários.

A parte interessante era a API externa da operadora (a "API TOM"), que falha de vez em quando. O app precisava dar uma resposta imediata ao usuário nos dois casos e garantir que nenhuma linha solicitada ficasse sem ser criada para sempre.

## O que ele faz

1. O usuário preenche um formulário curto (e-mail, DDD e plano: WhatsApp, 1 GB, 3 GB ou 5 GB) e o `POST /lines` chama a API TOM com uma `idempotencyKey` gerada.
2. **Se a chamada dá certo**, a linha é salva com o número e a interface mostra o novo número na hora.
3. **Se falha**, a linha é salva como `pending` e a interface avisa que o número vai chegar por e-mail.
4. Um job do `node-cron` roda **a cada minuto**, tenta de novo todas as linhas pendentes com a **mesma chave de idempotência**, marca as que deram certo como criadas e envia um e-mail ao usuário pelo Nodemailer (MailHog no ambiente local).
5. Quando uma rodada cria linhas, o backend emite o evento `newPendingLines` via Socket.IO, e o frontend mostra um botão de "novas linhas disponíveis" para atualizar a lista.
6. O `GET /lines` retorna só as linhas que já não estão pendentes.

## Arquitetura

As principais decisões estão registradas na [ADR](./ADR%20-%20Projeto%20Salvy.md). Resumindo: como a API TOM não é confiável, uma falha na criação **não** vira erro para o usuário. O pedido é salvo como pendente junto com a chave de idempotência e uma rotina em segundo plano tenta de novo até conseguir, sem risco de criar linhas duplicadas. O **e-mail** é o principal canal para avisar que a linha ficou pronta. Notificações em tempo real ficaram fora do escopo, porque gastariam tráfego com um cliente que pode nem estar aberto; só um evento leve de socket avisa a página aberta para atualizar.

```
Next.js (MUI, Formik) ──HTTP──▶ API Express :5050 ──▶ API TOM (instável)
        ▲                        ├── routes → controllers → services → models
        │                        └── job cron (a cada minuto): refaz linhas pendentes
        └──── Socket.IO "newPendingLines"        │
                                                 ├──▶ MongoDB (linhas, flag pending)
                                                 └──▶ MailHog (e-mail de confirmação)
```

## O que aprendi

- Projetar em volta de uma **dependência instável**: resposta imediata para o usuário, estado persistido para o caso de falha e um ciclo de novas tentativas que termina o trabalho em algum momento.
- **Chaves de idempotência**: gerar a chave uma vez por pedido e reaproveitá-la em toda nova tentativa, para que o provedor não crie a mesma linha duas vezes.
- Escrever uma **ADR** antes de codar: contexto, direcionadores da decisão, o que fica fora do escopo e um roteiro de implementação.
- Jobs em segundo plano com **node-cron**, e-mail transacional com **Nodemailer** + MailHog e atualizações em tempo real com **Socket.IO**.
- Validação nos dois lados: **Joi** na API e **Yup** + **Formik** no formulário.
- Testes unitários com **Jest** e **Supertest** no backend e **React Testing Library** nos componentes do frontend.

## Olhando para trás

- O job de novas tentativas roda dentro do processo da API e tenta todas as linhas pendentes a cada minuto, sem backoff e sem limite. Uma fila de verdade com backoff seria mais segura. Os limites de rodar trabalho em segundo plano dentro do processo são justamente algo que estou estudando agora no [DocExtract](https://github.com/juniopereirab/docextract).
- No frontend, o `createLine` captura o erro e retorna `undefined`, e a página depois lê `response.pending`; então um erro de rede quebra o envio do formulário em vez de mostrar uma mensagem.
- Os testes do backend se conectam a um cluster MongoDB remoto fixo no código em vez de um banco local ou em memória, então dependem da rede e desse cluster estar disponível.

## Stack

- **Backend:** Node.js, TypeScript, Express, Mongoose (MongoDB), Joi, node-cron, Nodemailer, Socket.IO, axios, Jest, Supertest
- **Frontend:** Next.js 14, React 18, TypeScript, MUI, Formik, Yup, socket.io-client, Jest, React Testing Library
- **Infra:** Docker Compose, MongoDB, MailHog

## Rodando localmente

O Docker Compose sobe quatro serviços: MailHog, MongoDB, o backend e o frontend.

```bash
mkdir -p frontend/.next    # o Dockerfile do frontend copia essa pasta, que não está no repositório
docker-compose up --build
```

- Frontend: http://localhost:3000
- Backend: http://localhost:5050
- MailHog (e-mails enviados): http://localhost:8025

A URL real da API TOM foi trocada pelo placeholder `API_EXTERNA` em `backend/src/Services/line.service.ts` e `backend/src/Jobs/line.jobs.ts`, e a chave da API vem de `TOM_API_TOKEN` no `backend/.env`. Sem elas, toda requisição cai no caminho de falha: as novas linhas ficam pendentes e o job registra suas tentativas no console a cada minuto.

Testes:

```bash
(cd backend && npm install && npm test)   # Jest em modo watch
(cd frontend && npm install && npm test)
```
