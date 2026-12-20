# 🏁 Plataforma multi-tenant (white-label) para pequenos negócios

Projeto pessoal que nasceu como o site de um parque de kart e virou uma **plataforma
white-label**: um único código atende vários clientes (tenants), cada um com **seu próprio
banco, marca e módulos**. Esta é a **vitrine**; o código é privado.

## Para quem

Pequenos negócios de lazer e alimentação (parque de kart, lanchonete, espaço de eventos) que
precisam de um site com agenda, reservas e cardápio sem contratar um sistema caro, e de um painel
simples para atualizar tudo sozinhos.

## O que ele faz

- **Site + painel administrativo** por cliente, com marca, tema e conteúdo próprios.
- **Módulos ligáveis por tenant**: reservas, eventos, galeria, leads e **delivery**.
- **Módulo de delivery**: cardápio, carrinho, checkout, acompanhamento de pedido em tempo real
  e painel de pedidos. A versão de demonstração usa **pedidos e pagamento simulados**, com selo
  "DEMO" e sem indexação em buscadores.
- **PWA** instalável no celular.

## Telas

Capturas do **tenant de demonstração** ("Parque Demo Kart"): nomes, endereços, preços e
depoimentos são fictícios.

| Início (desktop) | Início (celular) |
|---|---|
| <img src="docs/prints/home-desktop.png" alt="Página inicial no desktop" width="480"/> | <img src="docs/prints/home-mobile.png" alt="Página inicial no celular" width="200"/> |

| Cardápio (desktop) | Cardápio (celular) |
|---|---|
| <img src="docs/prints/cardapio-desktop.png" alt="Cardápio do delivery no desktop" width="480"/> | <img src="docs/prints/cardapio-mobile.png" alt="Cardápio do delivery no celular" width="200"/> |

| Eventos | Galeria |
|---|---|
| <img src="docs/prints/eventos-desktop.png" alt="Agenda de eventos" width="480"/> | <img src="docs/prints/galeria-desktop.png" alt="Galeria com filtros" width="480"/> |

| Reservas (desktop) | Reservas (celular) |
|---|---|
| <img src="docs/prints/reservas-desktop.png" alt="Formulário de reserva no desktop" width="480"/> | <img src="docs/prints/reservas-mobile.png" alt="Formulário de reserva no celular" width="200"/> |

## Arquitetura

```mermaid
flowchart LR
  V[Visitante] --> R[Roteador por tenant<br/>/{slug}/...]
  R --> APP[Next.js + React]
  APP --> CMS[Payload CMS<br/>coleções e globals]
  CMS --> DB1[(SQLite<br/>tenant A)]
  CMS --> DB2[(SQLite<br/>tenant B)]
  CMS --> DB3[(SQLite<br/>tenant ...)]
  FLAG[Flags de módulo<br/>por tenant] --> APP
```

## Stack

Next.js (App Router) · React · Payload CMS · SQLite (um banco por tenant) · TypeScript ·
Vitest · GitHub Actions (typecheck, testes, build e auditoria de dependências).

## Decisões que valem contar

- **Um banco por tenant**: isolamento simples e backup/remoção por cliente sem risco de vazar dado de outro.
- **Módulo desligado = rota inexistente**: com a flag desligada, páginas e APIs do delivery respondem
  exatamente como uma rota que não existe (teste de não-regressão garante).
- **Seed reprodutível** (`seed:delivery`): cria um tenant de delivery do zero a partir de um cardápio
  e de uma marca em JSON.
- **Auditoria de dependências no CI** com baseline versionado e justificado; advisories críticos nunca são aceitos.

## O que aprendi

- Multi-tenancy por arquivo (SQLite) é **muito mais simples** de operar do que parece quando o
  volume por cliente é pequeno.
- Feature flag por tenant precisa de teste que prove o "desligado" tão bem quanto o "ligado".
- Teste de ponta a ponta no celular (viewport pequeno) achou bugs que o desktop escondia: faixa fixa
  cobrindo o carrinho, botão levando para uma tela de administrador, título que não mudava após o pedido.

> 🔒 Este repositório não contém código, configurações nem dados de clientes.
