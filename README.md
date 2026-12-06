# Tutor — Front-end

Interface do **Tutor**, um app para repositores de supermercado descobrirem **onde fica cada produto** no estoque e **quando cada lote vence**.

> Projeto pessoal de estudo e portfólio.

![Angular](https://img.shields.io/badge/Angular-22-DD0031)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000000)

**App no ar:** [tutor-dom-frontend.vercel.app](https://tutor-dom-frontend.vercel.app) · **API (back-end):** [Tutoe-dom-backend](https://github.com/NandoJunioDev/Tutoe-dom-backend)

> A API roda no plano gratuito do Render, que "dorme" depois de um tempo sem uso. A primeira busca pode levar cerca de um minuto.

<!-- Coloque aqui prints das telas, por exemplo:
![Busca](docs/busca.png) ![Lotes](docs/lotes.png) ![Ficha](docs/ficha.png)
-->

---

## O fluxo

```mermaid
flowchart LR
    B[Busca] -->|Enter| R[Resultados]
    R -->|clique no produto| L[Produto e lotes]
    L -->|clique no lote| F[Ficha do lote]
    F -->|‹ voltar| L
    F -->|Nova busca| B
```

1. **Busca:** o repositor digita o nome do produto.
2. **Resultados:** os produtos encontrados, com foto e marca.
3. **Produto e lotes:** os dados do produto (foto, preço, grupo, código de barras) e os lotes, do que vence primeiro ao último.
4. **Ficha do lote:** código do lote, data de entrada, quantidade, validade e o **endereço completo** no estoque: setor → rua → gôndola → andar → lado → posição.

## Rotas

| Rota | Tela |
|---|---|
| `/` | Busca |
| `/produtos?nome=arroz` | Resultados da busca (o termo vai na URL como *query param*) |
| `/produtos/:id` | Produto e os seus lotes |
| `/lotes/:id` | Ficha do lote |

Como o termo buscado fica na URL, o botão de voltar do navegador (e do celular) leva de volta aos mesmos resultados.

## Estrutura

```
src/
├── app/
│   ├── models/        # interfaces Produto e Lote (o formato do JSON da API)
│   ├── services/      # ProdutoService e LoteService (chamadas HTTP)
│   ├── pages/
│   │   ├── busca/           # tela inicial
│   │   ├── lista-produtos/  # resultados
│   │   ├── lotes-produto/   # produto e lotes
│   │   └── ficha-lote/      # ficha do lote
│   └── app.routes.ts
└── environments/      # endereço da API em desenvolvimento e em produção
```

## Tecnologias e conceitos usados

- **Angular 22** com componentes *standalone*
- **Signals** para o estado das telas (`signal`, leitura com `()`, `.set()`)
- **HttpClient** e **Observables** para falar com a API
- **Injeção de dependência** com `inject()`
- **Roteamento** com parâmetros de rota (`:id`) e *query params* (`?nome=`)
- **Control flow** do template: `@if`, `@for` e `@empty`
- **Pipes** `date` e `currency`
- **Environments** para trocar o endereço da API entre o desenvolvimento e a produção
- **Tailwind CSS** no visual

## Como rodar localmente

**Pré-requisitos:** Node.js, Angular CLI e a [API](https://github.com/NandoJunioDev/Tutoe-dom-backend) rodando em `http://localhost:8080`.

```bash
npm install
ng serve
```

Abra `http://localhost:4200`.

## Ambientes

| Arquivo | Usado em | API |
|---|---|---|
| `environment.development.ts` | `ng serve` | `http://localhost:8080` |
| `environment.ts` | build de produção (Vercel) | `https://api-tutor-dom.onrender.com` |

Os environments guardam só o endereço do servidor. Cada service acrescenta o seu caminho (`/produtos`, `/lotes`...).

## Deploy

A Vercel faz o build de produção a cada `git push` na branch `main`.

## Próximos passos

- [ ] Selo de validade com cor (vencido, vencendo, ok) e "vence em X dias"
- [ ] Destaque do lote que deve sair primeiro
- [ ] Mensagem de "carregando" e de erro quando a API não responder
- [ ] Preço no formato brasileiro (R$ 29,90)
- [ ] Busca por voz
- [ ] Telas de alerta de validade, produtos em anúncio e cadastros
- [ ] Leitura do código de barras pela câmera

## Autor

**Fernando** — [@NandoJunioDev](https://github.com/NandoJunioDev)
