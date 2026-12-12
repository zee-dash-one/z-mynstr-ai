---
id: z-mynstr-ai.suno-loja-micro-musicas-2
title: "Loja de micro-músicas com IA (Suno) (parte 2)"
summary: "Parte 2 de Loja de micro-músicas com IA (Suno): 3. Mapa das plataformas de música com IA."
kind: reference
tags: [z-mynstr-ai, suno, loja, micro, musicas]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.suno-loja-micro-musicas
---

# Loja de micro-músicas com IA (Suno) (parte 2)

## Contexto

Parte 2 de 3 de [Loja de micro-músicas com IA (Suno)](suno-loja-micro-musicas.md). Seções: 3. Mapa das plataformas de música com IA.

## 3. Mapa das plataformas de música com IA
_Incorporado de `/workspace/suno/plataformas-musica-ia.md` em 16/10/2026, a pedido do Hil via Marketing._

Uso previsto: músicas personalizadas curtas (1–2 min), com voz em pt-BR, vendidas a R$20–50 com licença de uso (pessoal ou comercial). Como Hil revende a faixa, **todo uso conta como comercial**, então o plano grátis só serve para prévia ou rascunho (salvo exceções indicadas abaixo).
Legenda: **[oficial]** = página da própria empresa; **[terceiro]** = review/comparador (confirmar no checkout); **[não confirmado]** = não achei fonte confiável. Preços em US$/€, sem conversão. A qualidade da voz em pt-BR **não foi testada por mim** em nenhuma delas: onde houver, cito só o que a fonte diz sobre suporte ao idioma.

## 1. Músicas completas com voz e letra

## Suno (referência: swot-micromusicas.md)
- Grátis: ~10 músicas/dia, só uso não comercial [terceiro]. Pro ~US$10/mês com **20 downloads comerciais/mês**; Premier ~US$30/mês com **60/mês** (desde 03/09/2026). Só vale comercialmente a faixa baixada dentro da cota [oficial].
- Titularidade: no Pro/Premier a Suno cede o Output a você. Direito perpétuo sobre as faixas baixadas.
- pt-BR: usado na pesquisa anterior, mas sem teste formal. Duração máxima: [não confirmado].
- API: **não há oficial**. As "APIs Suno" de terceiros violam os Termos, então evitar.
- Fontes: https://help.suno.com/en/articles/13876865 · https://suno.com/terms · https://suno.com/pricing

## Udio
- Standard US$10 e Pro US$30/mês [terceiro]. **Downloads desativados em todos os planos desde out/2025** (acordo com a UMG), sem data de retorno. A saída é só para uso pessoal, a Udio fica com a titularidade e treina com o que você gera [terceiro].
- **Não serve para o negócio hoje.**
- Fontes: https://saasinspector.com/compare/mureka-vs-udio · https://undetectr.com/blog/mureka-ai-review

## Mureka (Kunlun/SkyMusic)
- Grátis: 4 músicas/dia no modelo v7.5, sem download e sem direito comercial, com crédito à Mureka.
- Pro US$10/mês (US$8 no anual): 5.000 Gold, "até 500 músicas", **downloads MP3 ilimitados** e direito comercial pleno, inclusive sobre faixas antigas.
- Premier US$30 (US$24 no anual): 20.000 Gold, WAV, 12 stems, MIDI e clonagem de voz [oficial + terceiro].
- Titularidade: sua nos planos pagos [terceiro]. Restrições: há um processo nos EUA sobre os dados de treino, e o vídeo exportado sai com marca d'água mesmo no plano pago [terceiro].
- pt-BR, duração máxima e API pública: [não confirmado].
- Fontes: https://www.mureka.ai/subscribe · https://undetectr.com/blog/mureka-ai-review · https://meikuio.com/best-ai-music-generators/

## Producer.ai (ex-Riffusion, hoje Google Flow Music)
- Comprada pelo Google em 24/02/2026 e roda o Lyria 3.
- Grátis: créditos limitados, uso pessoal com atribuição.
- Pagos: Starter US$8 (3.000 créditos), Plus US$24 (10.000) e Member US$64 (30.000). O direito comercial nos pagos é "intended" e **[não confirmado]** [terceiro].
- Titularidade: o output é seu, mas o Google mantém uma licença ampla e perpétua, inclusive para treino [terceiro].
- pt-BR: herda o Lyria, que suporta português.
- Fontes: https://www.theverge.com/tech/883307/google-producerai-deal-music · https://www.documentarytube.com/blog/producerai-joined-google-heres-what-google-flow-music-can-actually-do/

## Google Lyria 3 / 3.5 (app Gemini + API)
- App Gemini, grátis: faixas de 30 s, limite diário não publicado.
- App Gemini, pago: Lyria 3 Pro gera **até 3 min**. Plus 10/dia, Pro 20/dia, Ultra 50/dia [terceiro].
- Comercial: permitido em assinatura paga, API paga ou Vertex. O grátis em geral não é comercial [terceiro].
- **API oficial:** Lyria 3.5 a **US$0,08 por música completa**; Lyria 3 Clip a US$0,04 por clipe de 30 s. Sem free tier na API [oficial].
- **pt-BR oficialmente suportado:** basta escrever o prompt em português que o modelo adapta a pronúncia [oficial].
- Fontes: https://ai.google.dev/gemini-api/docs/pricing · https://ai.google.dev/gemini-api/docs/music-generation · https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/lyria/lyria-3 · https://9to5google.com/2026/03/25/gemini-lyria-3-pro/

## ElevenLabs Music (Hil já tem o conector)
- Gasta 900 créditos por minuto, de um pool compartilhado com TTS etc. [oficial].
- Free: 10.000 créditos, até 11 min/mês, **sem download**, não comercial.
- Starter: US$6/mês, 30.000 créditos (~30 min de geração e download).
- Creator: US$22, 121.000 créditos (US$11 no 1º mês).
- Pro: US$99.
- Comercial: permitido em todos os planos pagos, exceto cinema, TV, rádio e games de estúdio. Distribuição em streaming só a partir do Creator [oficial]. Faixas geradas no plano pago continuam liberadas depois que você cancela [oficial].
- Duração de 3 s a 5 min, "vozes em vários idiomas". O pt-BR específico está **[não confirmado]** [terceiro].
- Treino com dados licenciados (Merlin, Kobalt etc.) [terceiro].
- API oficial: ~US$0,15/min na v2.5 [terceiro]. Atenção: recursos "Beta" não têm licença comercial [oficial].
- Fontes: https://elevenlabs.io/pricing · https://elevenlabs.io/music-terms · https://help.elevenlabs.io/hc/en-us/articles/13313564601361 · https://www.teamday.ai/blog/best-ai-music-models-2026

## Tunee
- Agente que roteia entre Mureka, MiniMax, TemPolor e ACE-Step.
- Free: a Tunee é dona da faixa, e o uso é não comercial com atribuição [oficial].
- Pagos: Basic/Plus/Pro, que segundo um terceiro custam US$18, US$38 e US$89/mês, com ~180, ~400 e ~1.150 músicas.
- Comercial e titularidade perpétuos no pago, e dá para "desbloquear" faixas antigas do free: 1/mês no Basic e no Plus, 3/mês no Pro [oficial].
- pt-BR, duração e API: [não confirmado]. Há uma camada de "Skills" para agentes [terceiro].
- Fontes: https://www.tunee.ai/faq · https://aitrustlist.com/ai/tunee

## Sonauto (agora Treblo)
- **App grátis, ilimitado, e os Termos cedem a música a você com uso comercial permitido mesmo no grátis** [terceiro, citando ToS]. Confirmar no ToS antes de vender.
- API paga: a partir de US$11/mês (20.000 créditos) [terceiro]. Também está na fal.ai por US$0,075/geração [terceiro].
- pt-BR e duração: [não confirmado]. Um review dá nota baixa de capacidade (52,2) [terceiro].
- Fontes: https://treblo.com/tos · https://treblo.com/blog/sonauto-is-now-treblo · https://treblo.com/api-terms · https://vouchaitools.com/tools/music-generators/treblo

## MiniMax Music
- **API paga fechada para novos usuários desde 20/08/2026, e as APIs grátis foram descontinuadas** [oficial]. O app MiniMax Audio continua existindo, mas o plano e o direito comercial dele estão [não confirmado].
- Pesos abertos do MiniMax Music 3 (Community License): uso comercial ok, mas exige exibir "MiniMax-Music3" no produto e pedir autorização acima de US$20M/ano [terceiro].
- Fontes: https://platform.minimax.io/docs/pricing/overview · https://www.teamday.ai/blog/best-ai-music-models-2026

## Stable Audio (Stability)
- Free: 50 créditos/mês, pessoal. Solo: US$12/mês, 660 créditos, comercial [terceiro].
- Pesos abertos: comercial grátis até US$1M/ano de receita [terceiro].
- Foco instrumental e efeitos. Voz com letra em pt-BR: [não confirmado], provavelmente fraca. Na fal, até 190 s por US$0,20 [terceiro].
- Fonte: https://undetectr.com/blog/stable-audio-review
