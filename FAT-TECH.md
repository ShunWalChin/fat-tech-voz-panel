# fat-tech-voz-panel — Notas do rebrand

> Trabalho derivativo MIT do [james_painel_de_voz original](https://github.com/melgarafael/james_painel_de_voz) de Rafael Melgaco. Rebrand e adaptação por [Walfredo Figueiredo Neto](https://www.linkedin.com/in/walfredo-figueiredo-neto-2a04105b/) / [FAT Tech](https://fattech.com.br).

---

## Por que existe este fork

A FAT Tech entrega **agentes de voz para clientes** (consultórios médicos, advocacias, imobiliárias que recebem ligação). Um painel visual que mostre o agente operando — status, hologramas, métricas em tempo real — é peça de **demonstração comercial poderosa** em reuniões com prospect ("olha o agente conversando com cliente agora").

O `james_painel_de_voz` original entrega exatamente isso (React + Vite + widget ElevenLabs Convai + estética futurista). Este fork:

1. Reposiciona sob a marca **FAT Tech Voz**.
2. Substitui a palette por palette oficial FAT Tech (cyan/pink/purple — vai bem com a estética futurista holográfica existente).
3. Permite reaproveitar como demo para cada cliente FAT Tech que demanda agente de voz.

## O que mudou

| Item | Antes | Agora |
|---|---|---|
| `package.json#name` | `vite-react-typescript-starter` | `fat-tech-voz-panel` |
| `package.json#version` | `0.0.0` | `1.0.0` |
| Author | (não declarado) | Walfredo Figueiredo Neto / FAT Tech |
| LICENSE | (não existia) | MIT com dupla atribuição |
| README | original | Cabeçalho FAT Tech + instruções de uso como demo comercial |
| FAT-TECH.md | — | Este arquivo |
| docs/SECURITY.md | — | Política de segurança |
| `.github/workflows/ci.yml` | — | Vite build + npm audit + gitleaks |
| Scripts | dev/build/lint/preview | + `security:audit` e `lint:secrets` |

## Personalização sugerida pós-clone

Para usar como demo de cliente específico:

1. **Editar `src/App.tsx`** com nome do cliente no header
2. **Trocar widget Convai** — no `index.html`, atualizar `agent-id` para o agente real do cliente
3. **Aplicar palette FAT Tech** — em `tailwind.config.js`, registrar tokens FAT Tech (cyan `#00f0ff`, pink `#ff2d78`, purple `#a855f7`)
4. **Deploy** Vercel/Netlify

## Conexão com outros forks FAT Tech

```
fat-tech-growthOS  ─► gera roteiros/copy para o agente de voz ─► fat-tech-voz-panel demonstra
fat-tech-tino      ─► monitora updates da ElevenLabs/Anthropic ─► alimenta evolução do agente
fat-tech-kairos    ─► dashboard admin do agente em produção
```

## Contato

- WhatsApp FAT Tech: [wa.me/15559098369](https://wa.me/15559098369)
- Email: contato@fattech.com.br
- Issues: [github.com/ShunWalChin/fat-tech-voz-panel/issues](https://github.com/ShunWalChin/fat-tech-voz-panel/issues)
- Original: [github.com/melgarafael/james_painel_de_voz](https://github.com/melgarafael/james_painel_de_voz)

<sub>Original por [Rafael Melgaco](https://github.com/melgarafael). Rebrand FAT Tech por Walfredo Figueiredo Neto, 2026.</sub>
