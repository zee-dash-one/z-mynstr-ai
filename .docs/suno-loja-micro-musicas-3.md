---
id: z-mynstr-ai.suno-loja-micro-musicas-3
title: "Loja de micro-músicas com IA (Suno) (parte 3)"
summary: "Parte 3 de Loja de micro-músicas com IA (Suno): Open source (rodar local ou via fal.ai)."
kind: reference
tags: [z-mynstr-ai, suno, loja, micro, musicas]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.suno-loja-micro-musicas
---

# Loja de micro-músicas com IA (Suno) (parte 3)

## Contexto

Parte 3 de 3 de [Loja de micro-músicas com IA (Suno)](suno-loja-micro-musicas.md). Seções: Open source (rodar local ou via fal.ai).

## Open source (rodar local ou via fal.ai)
- **ACE-Step 1.5:** licença **MIT**. O model card diz que dá para usar comercialmente e que foi treinado com dados licenciados ou royalty-free.
  - Suporta letras em 50+ idiomas, **incluindo português** (vocal_language="pt").
  - Roda com menos de 4 GB de VRAM. A equipe diz que a qualidade fica "entre Suno v4.5 e v5" (afirmação do próprio autor).
  - Na fal: US$0,0002/s, ~83 min por US$1 [terceiro].
  - Ainda há um pedido de esclarecimento sobre os termos do output em aberto (Discussion #1256).
  - Fontes: https://github.com/ace-step/ACE-Step-1.5 · https://huggingface.co/ACE-Step/Ace-Step1.5 · https://fal.ai/learn/tools/ai-music-generators
- **YuE:** Apache-2.0, comercial permitido [terceiro]. pt-BR e qualidade: [não confirmado].
- **Meta MusicGen/AudioCraft:** não pesquisei nesta rodada. Até onde sei, gera só instrumental e os pesos são não comerciais (CC-BY-NC): **[não confirmado]**.

## Outros apps de "música completa"
- **Boomy:** a partir de US$9,99, Pro US$29,99. O comercial só vale no pago. A Boomy fica com o copyright ou faz co-titularidade (comprar o copyright exige pedido manual). O free não tem download [terceiro]. https://aitrendtool.com/best/best-ai-music-generators-for-commercial-use
- **Musicful:** Free/Basic são não comerciais; Standard, Pro e Perpétuo são comerciais [oficial]. Preços: [não confirmado]. https://www.musicful.ai/pricing/
- **TopMediai:** de US$4,99/semana (1.500 créditos) a US$199,99/ano (60.000), com certificado PDF de licença; o free é só pessoal [oficial]. Muitas dessas ferramentas rodam modelos de terceiros por baixo [não confirmado]. https://www.topmediai.com/pricing/
- **Tad AI e Musci.io:** aparecem num comparador (Tad Standard US$7,99 com ~50 músicas; Musci Standard US$29,99 com ~600) [terceiro]. https://songcreator.pro/blog/ai-music-generator-pricing

## 2. Só instrumental (fundo, versão "sem voz")
- **Mubert:**
  - Free tem 25 faixas e 5 downloads, não comercial; Creator US$14, não comercial; Pro US$39, comercial; Business US$199.
  - **Proibido distribuir em streaming e registrar em Content ID.** A Mubert é dona e só licencia [oficial].
  - Tem API sob consulta. https://mubert.com/render/license
- **Soundraw:**
  - Creator US$16,99/mês (~US$11 no anual), com licença de música de fundo; Artist divide a titularidade 50/50.
  - Licença permanente. Content ID proibido [terceiro]. https://sonilo.com/help/licensing/ai-music-generator-licenses-compared
- **AIVA:**
  - Free é não comercial com atribuição. Standard €11/mês no anual, 15 downloads, monetização limitada.
  - **Pro €33/mês no anual, 300 downloads, copyright cedido a você** [terceiro]. Mesma fonte acima.
- **Beatoven.ai:**
  - A partir de US$6/mês. Cada download vem com licença comercial perpétua e não exclusiva; a Beatoven mantém a titularidade e não permite lançamento avulso em streaming.
  - Na fal, US$0,10/requisição [terceiro]. https://aitrendtool.com/best/best-ai-music-generators-for-commercial-use

## 3. Roteamento sugerido

| Necessidade | Rota principal | Por quê | Fallback |
|---|---|---|---|
| Prévia grátis pro cliente (não é a entrega) | Treblo/Sonauto grátis (ilimitado), ou ACE-Step local | Custo zero. O Treblo permite comercial até no free (confirmar ToS) | Gemini grátis (clipe de 30 s), Mureka free (4/dia, só ouvir) |
| Faixa final paga em pt-BR, volume | **Mureka Pro US$10** (downloads ilimitados, comercial) | Sem o teto de 20/60 da Suno | Lyria 3.5 via API (US$0,08/música, pt-BR oficial) |
| Faixa final "premium" ou cliente exigente | Suno Pro/Premier (gasta cota só com a versão aprovada) | Melhor percepção de qualidade, mas a cota é curta | ElevenLabs Creator (licenciado, até 5 min) |
| Automação por API (checkout → geração) | **Lyria 3.5 API** ou **ElevenLabs Music API** (conector já existe) | APIs oficiais, comercial no pago | ACE-Step na fal.ai (centavos) ou self-host |
| Instrumental / versão sem voz | Beatoven (US$6) ou Mureka Premier (stems) | Licença comercial por download | AIVA Pro, se quiser copyright cedido |
| Cota acabou no mês | Mureka → Lyria API (pay-per-use) → ACE-Step | Pay-per-use não tem teto | Tunee (multimodelo) |
| **Não usar** | Udio (sem download), MiniMax API (fechada), Mubert e Boomy (licença restrita para revenda) | — | — |

Regra de ouro: só entregar a faixa gerada **dentro de um plano pago** ou com licença que permita comercial (Treblo e ACE-Step são as exceções, a confirmar). Guardar plano, data e ID de cada faixa como prova.

## 4. O que assinar primeiro
1. **Mureka Pro (US$10/mês):** é o único plano barato com download ilimitado e direito comercial pleno, e resolve o gargalo da cota da Suno. Antes de assinar, testar a voz em pt-BR no free (4/dia).
2. **Lyria 3.5 via API do Gemini (pay-per-use, US$0,08/música):** não tem mensalidade, o pt-BR é oficial e já serve para automação.
3. **ElevenLabs:** se o plano atual do Hil for pago, a Music já está liberada para uso comercial. Ver o plano do conector antes de gastar mais. Subir para o Creator (US$22) só se precisar de streaming ou de mais minutos.
4. Suno Pro/Premier só como linha "premium", se o teste cego mostrar qualidade claramente superior em pt-BR.

## Pendências e lacunas
- Teste de qualidade em pt-BR (mesma letra em Mureka, Lyria, ElevenLabs, Suno, ACE-Step e Treblo): não feito.
- Confirmar no ToS: o comercial grátis do Treblo; o comercial no pago e a licença do Google no Producer.ai/Flow Music; os preços da Tunee e da Musicful; a duração máxima de Mureka e Suno.
- Meta MusicGen e YuE: os detalhes não foram verificados.
- Custo real de prévia gratuita por lead e taxa de conversão prévia → pedido: medir nos primeiros pedidos-piloto (ver analise-concorrente-hosannasong.md §9).
