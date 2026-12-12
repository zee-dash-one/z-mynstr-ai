---
id: z-mynstr-ai.requisitos-1
title: "Requisitos (parte 1)"
summary: "Parte 1 de Requisitos: 1. Visão e proposta de valor; 2. Público, produtos e preço; 3. Jornada do cliente."
kind: reference
tags: [z-mynstr-ai, requisitos]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.requisitos
---

# Requisitos (parte 1)

## Contexto

Parte 1 de 5 de [Requisitos](requisitos.md). Seções: 1. Visão e proposta de valor; 2. Público, produtos e preço; 3. Jornada do cliente.

## 1. Visão e proposta de valor
Visão: uma loja online que vende músicas curtas (1–2 min), personalizadas, com letra e voz em português do Brasil, entregues em horas e não em dias, com custo de produção baixo graças a agentes de IA que cuidam do atendimento, da letra, da geração, da curadoria e da entrega, com o Hil como aprovador final nas fases iniciais.
Proposta ao cliente: «Conte sua história em 3 minutos, receba sua música pronta no mesmo dia, com licença de uso clara.»
Diferenciais:
• Briefing guiado por agente (WhatsApp ou site), sem formulário longo.
• Letra aprovada pelo cliente antes de gastar geração de música.
• Curadoria humana final: nada sai sem ouvir (MVP).
• Licença comercial perpétua e não exclusiva, com certificado em PDF e rastreabilidade de cada faixa.
• Múltiplos motores de música com roteamento por custo e qualidade, sem depender de um único fornecedor.
• Prévia cantada grátis de 30 s antes do pagamento, apenas nos produtos de 2 min, com a letra já aprovada [validado no concorrente direto; ver analise-concorrente-hosannasong.md].
• Licença comercial perpétua com certificado em PDF, e não apenas licença pessoal de presente.
Fora de escopo (por ora): exclusividade de obra, registro de direito autoral de faixa 100% IA, clonagem de voz de pessoas reais, cobertura de músicas existentes, venda para cinema, TV, rádio ou games de estúdio, distribuição em streaming em nome do cliente.

## 2. Público, produtos e preço
Públicos iniciais: (1) presentes e datas (aniversário, casamento, formatura, Dia das Mães, declarações); (2) pequenos negócios (jingle simples, vinheta para redes sociais); (3) criadores de conteúdo (trilha com voz para vídeos). A hipótese principal é o público 1, que aceita o preço de R$20–50 e dispensa contrato complexo.
Catálogo inicial (hipóteses a validar com pedidos reais):
Produto
Conteúdo
Preço sugerido
Revisões
Mini
até 1 min, letra curta, 1 estilo, versão para Reels e Shorts (sem prévia cantada)
R$20–25
1
Padrão
até 2 min, letra completa, capa simples
R$39
2
Presente
Padrão + vídeo com letra e dedicatória
R$49–59
2
Negócio
Padrão + versão instrumental + licença comercial ampliada
R$79–149 [VALIDAR]
2
Posicionamento de preço [DECIDIR]: o piso do mercado de música personalizada já está em R$49,90 com prévia cantada grátis e duas versões (analise-concorrente-hosannasong.md §3). Não competir por preço: cobrar pela licença comercial, pelo certificado e pela aprovação humana, que os concorrentes diretos não oferecem. A faixa de R$39 do produto Padrão tende a ficar abaixo do valor percebido e deve ser reavaliada à luz do teste cego e dos primeiros pedidos. A prévia cantada fica restrita aos produtos de 2 min e passa a funcionar como argumento de upgrade: quem quer ouvir antes escolhe o produto em que a margem está. O Mini, de 1 min, atende Reels e Shorts com preço menor e sem prévia, porque numa faixa de 1 min qualquer prévia relevante entregaria quase o produto inteiro. O Mini fica em R$20–25 para abrir R$14 de degrau até o Padrão.

Regras de oferta: prazo-alvo de entrega de 24 h no MVP; revisão limitada a ajustes de letra, ritmo ou estilo (não troca total de tema); reembolso se a entrega falhar ou se o resultado não corresponder ao briefing aprovado, nos termos do Termo de Uso.
Economia unitária (estimativa, sem conversão cambial): o custo de motor por faixa final é baixo porque cada faixa consome em média 3–6 gerações. Referências: Lyria 3.5 via API a US$0,08 por música; Mureka Pro a US$10/mês com até 500 músicas; Suno Pro a US$10 por 20 downloads comerciais (cerca de US$0,50 por faixa baixada); ElevenLabs a 900 créditos por minuto. Os custos relevantes tendem a ser tempo humano de curadoria, taxas de pagamento, impostos e reembolsos, e não o motor. [VALIDAR com 20–30 pedidos reais] Com a prévia gratuita nos produtos de 2 min, cada interessado consome ao menos uma geração adicional, convertendo ou não. A prévia precisa rodar em motor de custo marginal próximo de zero e com licença comercial por geração (ACE-Step, Treblo ou Lyria a US$0,08); nunca em motor com cota por download.

## 3. Jornada do cliente
1. Descoberta: landing page, Instagram, WhatsApp, indicação.
2. Pedido: escolhe o produto e informa nome, ocasião, e-mail e WhatsApp; aceita o Termo de Uso e a Política de Privacidade (checkbox registrado).
3. Briefing: o agente de atendimento conversa por WhatsApp ou web e coleta ocasião, pessoas, memórias, nomes, palavras que devem aparecer, estilo, humor, voz (feminina, masculina, neutra) e o que evitar.
4. Letra: o agente propõe a letra; o cliente lê, edita e aprova (limite de rodadas por produto).
5. Prévia gratuita (só nos produtos de 2 min): com a letra aprovada e o compliance liberado, o sistema gera 30 s da música cantada com o nome do homenageado e libera sem cartão. A prévia não é a entrega e não é baixável. O Mini de 1 min não tem prévia cantada.
6. Pagamento: Pix primeiro; cartão como segunda opção. A geração da faixa completa só começa após confirmação do pagamento (webhook).
7. Produção: agentes geram candidatas, curam e escolhem a melhor.
8. Aprovação interna: o Hil ouve e aprova (MVP).
9. Entrega: link privado com player, download MP3, certificado de licença, capa e (se contratado) vídeo.
10. Revisão e pós-venda: pedido de ajuste, avaliação, cupom de indicação, lembrete de datas futuras.
