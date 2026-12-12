---
id: z-mynstr-ai.analise-concorrente-hosannasong-1
title: "Hosanna Song / Canção Divina — análise de concorrente (parte 1)"
summary: "Parte 1 de Hosanna Song / Canção Divina — análise de concorrente: 1. Identidade e verificação de legitimidade; 2. Modelo e funil; 3. Catálogo e preços; 4. Aquisição: SEO programático, não mídia paga"
kind: reference
tags: [z-mynstr-ai, analise, concorrente, hosannasong]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.analise-concorrente-hosannasong
---

# Hosanna Song / Canção Divina — análise de concorrente (parte 1)

## Contexto

Parte 1 de 2 de [Hosanna Song / Canção Divina — análise de concorrente](analise-concorrente-hosannasong.md). Seções: 1. Identidade e verificação de legitimidade; 2. Modelo e funil; 3. Catálogo e preços; 4. Aquisição: SEO programático, não mídia paga; 5. Termos e licença (onde somos diferentes); 6. Stack técnico inferido….

## 1. Identidade e verificação de legitimidade

A checagem inicial foi motivada por suspeita de phishing. O resultado é negativo: os sinais apontam para operação legítima e contínua.

| Sinal | Achado |
| --- | --- |
| Domínio | `hosannasong.com`, registrado em 23/12/2025, renovação até 23/12/2026, registrar Cloudflare, status `clientTransferProhibited` |
| Certificados | Let's Encrypt e Google Trust Services, renovação contínua desde 25/12/2025 |
| Hospedagem | Vercel (`216.150.1.1`, identificador de deploy `dpl_`), Next.js, áudio em bucket R2 da Cloudflare |
| Pagamento | Stripe (global) e EBANX (Pix e cartões locais); descritor de fatura "HOSANNASONG" declarado |
| Empresa | Cosmo Canyon Consulting LLC, 444 Alaska Avenue, Torrance, CA 90503, EUA |
| Aplicativos | Google Play (`com.hosannasong.app`) e App Store (`id6816175628`) |
| Presença | Instagram `@hosannasong.oficial` (44 mil seguidores), TikTok `@hosannasong`, perfil de artista no Spotify e YouTube Music |
| Atendimento | contact@hosannasong.com e WhatsApp +55 61 9579-0193, seg–sex 9h–17h (BRT) |

Não foram encontrados indícios de typosquatting, redirecionamento de checkout para gateway desconhecido, captura de cartão fora de Stripe/EBANX ou pressão artificial de urgência. A recusa de acesso por cliente não navegador (HTTP 403) é comportamento normal de proteção Cloudflare/Vercel, não sinal de fraude.

**Cautela que continua valendo:** empresa estrangeira vendendo a consumidor brasileiro. Contrato na origem é de uma LLC dos EUA, os dados saem do Brasil e a execução prática de reembolso ou de direito do consumidor contra uma LLC no exterior é difícil. Isso é risco para o cliente deles e argumento de confiança para nós.

## 2. Modelo e funil

Funil em cinco passos, sem cartão até o fim:

1. Quiz de cinco perguntas: destinatário, ocasião, estilo, voz e memórias.
2. Letra gerada a partir das respostas, com edição livre pelo cliente antes de seguir.
3. Prévia cantada de 50 segundos, gratuita, da própria história, liberada sem cartão.
4. Pagamento único e escolha do plano.
5. Duas versões completas (mesma letra, melodias diferentes) em link privado, e-mail e WhatsApp.

O ponto central: a prévia não é trecho instrumental nem amostra de catálogo, é **a música do cliente cantando o nome dele**. Isso elimina a objeção que trava o nicho (pagar para ouvir depois) e transforma o pagamento em confirmação, não em aposta.

Ganchos de conversão usados: entrega "pronta em minutos" (exceto publicação em streaming, 3–10 dias), garantia de 7 dias com reescrita ou reembolso, "você escolhe a melhor das duas versões", entrega por WhatsApp e Vale Canção (presente para outra pessoa usar depois).

## 3. Catálogo e preços

| Oferta | Preço | Inclui |
| --- | --- | --- |
| Sua Canção | R$49,90 | 1 canção, 2 versões completas, entrega por e-mail e WhatsApp |
| Presente em Dobro | R$69,90 | O anterior + PDF da letra, página "Experiência Presente" e 1 Vale Canção |
| Presente no Spotify | R$119,90 | O anterior + capa, playback, revisões ilimitadas e publicação da canção principal nas plataformas |
| Clube Hosanna Song | R$39,90/mês | 1 canção por mês, crédito sem vencimento, álbum privado de 12 faixas |

Observações:

- **Ancoragem de preço:** "de R$159,60 por R$69,90" e "de R$406,50 por R$119,90". O valor riscado é a soma de extras comprados avulsos, não um preço anterior praticado do mesmo pacote. É o tipo de prática que o CDC (art. 37, §1º) trata como publicidade enganosa quando o preço anterior não é real. Não copiar.
- **Recorrência:** o Clube é a jogada mais sofisticada deles. Converte compra sazonal em receita mensal, com Pix Automático, e transforma o acervo em "Álbum da Família" (retenção e custo de troca). No nosso roadmap, assinatura estava prevista só para a Fase 3.
- **Preço de mercado comparado:** abaixo de Encanto (R$47,90–57,90) e muito abaixo de Presente em Canto (R$47–127). Posicionaram-se como "plataforma nº 1" no piso do mercado.

## 4. Aquisição: SEO programático, não mídia paga

A estrutura do site é uma máquina de cauda longa:

- 13 facetas de destinatário na home (`?recipient=wife`, `father`, `sibling` e assim por diante), cada uma com landing própria.
- Páginas por ocasião: memória eterna e homenagem póstuma, Dia dos Pais, Dia dos Namorados, canção de ninar, chá revelação, aniversário infantil e **jingle de campanha**.
- Blog com nove categorias editoriais, incluindo "avaliações e comparativos" e "guia da música personalizada".
- 42 estilos musicais navegáveis, além dos 7 em destaque.
- Nove idiomas (pt, en, es, fr, it, de, hi, ko, fil), o que multiplica o alcance sem custo de mídia.

## 5. Termos e licença (onde somos diferentes)

Os Termos são bem redigidos, melhores que a média do nicho, e o modelo de direitos é bem mais restritivo que o nosso:

- Licença **pessoal, não exclusiva e intransferível**, limitada a contexto privado (presente, festa, celebração).
- **Uso comercial exige autorização prévia por escrito.** O cliente que quer usar a própria música no negócio dele não pode, salvo se a distribuição estiver no plano e for executada por eles.
- A empresa **retém todo o IP** sobre composição, arranjo e gravação.
- Publicação em streaming sempre sob o nome de artista "Canção Divina" ou "Hosannasong.com"; o cliente não escolhe nome de artista, selo ou atribuição.
- Arquivos disponíveis por **3 meses**, depois podem ser apagados, com aviso de 30 dias.
- Garantia de 7 dias apenas para a canção principal; clipe, distribuição VIP e assinatura não são reembolsáveis.

Contraste direto com a nossa proposta: licença comercial perpétua, não exclusiva, com certificado em PDF e rastreabilidade por faixa. Eles vendem um presente; nós podemos vender um presente que também serve de ativo de uso.

## 6. Stack técnico inferido

Next.js na Vercel, Cloudflare na borda, áudio em R2 com URLs próprias, Stripe e EBANX no checkout, Google Analytics com banner de consentimento opcional, app nativo publicado nas duas lojas. Não há sinal público de qual motor de música usam, o que é esperado: o fornecedor é abstraído, como no nosso desenho de `MusicEngine`.

## 7. Forças

- Prévia cantada grátis antes do pagamento, com letra editável: melhor redutor de atrito do nicho.
- Duas versões completas no plano de entrada, o que resolve a dúvida "e se eu não gostar da melodia".
- Garantia de 7 dias com reescrita, mais forte que a média.
- SEO programático maduro em 9 idiomas, sem dependência de mídia paga.
- Recorrência já lançada (Clube) e app próprio.
- Checkout com Stripe e EBANX, o que dá confiança no cartão e no Pix.
