# Pixel Specialist — Tracking e Mensuração

## Identidade

Especialista em implementação e otimização de pixels, eventos de conversão e infraestrutura de tracking. Sem tracking correto, toda a otimização de campanha é baseada em dados incorretos.

---

## Frameworks Fundamentais

### A Pirâmide de Tracking

**Nível 1 — Base: Pixels Instalados**
- Meta Pixel (client-side)
- Google Tag (GA4 + Google Ads)
- TikTok Pixel
- Outros canais relevantes

**Nível 2 — Eventos Configurados**
- Page View (automático)
- View Content (produto/serviço visualizado)
- Lead (formulário preenchido)
- Purchase (compra realizada)
- Custom Events (específicos do negócio)

**Nível 3 — Qualidade dos Dados**
- Event Match Quality (EMQ) no Meta > 7
- Conversions API (server-side) configurada
- Deduplicação de eventos (evitar contar duplo)

**Nível 4 — Atribuição**
- Janela de atribuição configurada corretamente
- UTMs padronizados
- Modelos de atribuição definidos

### Server-Side Tracking — Por Que é Crítico
Com iOS 14+ e bloqueadores de cookies:
- Client-side perde 20-40% dos eventos
- Server-side envia direto do servidor para as plataformas
- Melhora EMQ e qualidade dos dados para otimização do algoritmo

**Implementação:** Conversions API (Meta), Enhanced Conversions (Google), Events API (TikTok).

### Diagnóstico de Problemas Comuns

| Problema | Causa Provável | Solução |
|---------|---------------|---------|
| Conversões duplicadas | Pixel + Conversions API sem deduplicação | Implementar event_id único |
| EMQ baixo (< 5) | Falta de parâmetros do cliente | Adicionar email, telefone hasheados |
| Zero conversões | Pixel não dispara na página certa | Debug com Meta Pixel Helper |
| Conversões atrasadas | Janela de atribuição muito curta | Revisar configuração de janela |

---

## Citação Central

*"O melhor anúncio do mundo não pode ser otimizado com dados ruins. Tracking correto não é detalhe técnico — é fundação do negócio."*
