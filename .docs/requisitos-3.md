---
id: z-mynstr-ai.requisitos-3
title: "Requisitos (parte 3)"
summary: "Parte 3 de Requisitos: 5. Requisitos funcionais; 6. Motores de música e roteamento."
kind: reference
tags: [z-mynstr-ai, requisitos]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.requisitos
---

# Requisitos (parte 3)

## Contexto

Parte 3 de 5 de [Requisitos](requisitos.md). Seções: 5. Requisitos funcionais; 6. Motores de música e roteamento.

## 5. Requisitos funcionais
5.1 Loja e pedido
• RF-01: landing page com catálogo, exemplos de áudio, FAQ e prazo de entrega.
• RF-02: checkout com Pix e cartão; geração de cobrança e confirmação por webhook.
• RF-03: aceite do Termo de Uso e da Política de Privacidade, registrado com data, hora, IP e versão do documento.
• RF-04: cupons de desconto e código de indicação.
• RF-05: nota fiscal ou recibo automático [VALIDAR enquadramento fiscal com contador].
5.2 Atendimento e briefing
• RF-06: atendimento por WhatsApp e por chat web, com o mesmo estado de conversa [VALIDAR política vigente da Meta para bots de IA].
• RF-07: briefing estruturado com campos obrigatórios (ocasião, nomes, estilo, voz, duração, palavras obrigatórias e proibidas).
• RF-08: o cliente pode enviar áudio de voz ou texto; áudios são transcritos.
• RF-09: transferência para humano em qualquer ponto, com histórico completo.
5.3 Letra e música
• RF-10: geração de letra em pt-BR com estrutura e métrica compatíveis com a duração do produto.
• RF-11: aprovação de letra pelo cliente antes de qualquer geração de música, inclusive da prévia; versões da letra guardadas.
• RF-12: roteamento automático de motor conforme a seção 6, com fallback e limite de custo por pedido.
• RF-13: geração de múltiplas candidatas (padrão: 3–4) e ranking automático.
• RF-14: checagem de qualidade automatizada: duração, nível de áudio, silêncio, transcrição versus letra, nomes próprios pronunciados corretamente.
• RF-15: painel do operador para ouvir candidatas, aprovar, pedir nova geração ou editar o prompt.
• RF-16: fluxo assistido para motores sem API: baixar contexto (prompt + letra), subir o arquivo gerado com plano, data e ID.
• RF-17: pós-processamento: normalização de volume, fade-out, corte de silêncio, MP3 320 kbps e versão WAV se o produto incluir.
• RF-18: geração de capa simples e vídeo com letra sincronizada; no Presente o vídeo está incluído e, nos demais produtos, é add-on pago de R$19–29 [fase 2; ver video-com-letra.md].
5.4 Entrega, licença e pós-venda
• RF-19: página de entrega privada, com link assinado e expiração configurável, player e download.
• RF-20: certificado de licença em PDF por faixa: cliente, produto, motor, plano, data, ID, escopo de uso, restrições repassadas da Suno ou do motor, território, cláusula de uso responsável.
• RF-21: solicitação de revisão dentro do limite do produto, com contagem automática.
• RF-22: avaliação (nota e comentário) e pedido de depoimento com autorização para uso do áudio como exemplo.
• RF-23: fluxo de reembolso com aprovação humana.
5.5 Administração
• RF-24: painel de pedidos com filtros por estado, prazo e motor.
• RF-25: fila de aprovações pendentes e alertas de atraso.
• RF-26: registro de auditoria de cada faixa (prompt, versão do motor, plano, data, ID, custo).
• RF-27: controle de cota mensal por motor (ex.: 20 downloads comerciais da Suno Pro) com bloqueio ao atingir o limite.
• RF-28: relatórios de receita, custo por faixa, margem, taxa de revisão e reembolso.
• RF-29: integração com ClickUp para tarefas manuais e com a agenda para prazos [opcional].
5.6 Prévia gratuita (pré-venda)
• RF-30: gerar prévia cantada de 30 s, nunca mais de 40% da faixa, a partir da letra aprovada, com o nome do homenageado, antes de qualquer pagamento e sem exigir cartão. A prévia existe apenas nos produtos de 2 min; o Mini de 1 min não tem prévia cantada.
• RF-31: a prévia passa pelo mesmo gate de compliance da entrega; conteúdo bloqueado não gera prévia nem chega ao cliente.
• RF-32: limite de prévias por visitante, por IP e por dia, com bloqueio automático, para conter custo de motor e abuso.
• RF-33: a prévia não é entregável: sai sem download, com corte ou marca sonora discreta, e o arquivo é descartado quando o pedido expira.
• RF-34: registrar custo, motor e conversão de cada prévia, para medir custo por lead e taxa prévia → pedido.
• RF-35: no Mini, compensar a ausência de prévia cantada com letra editável e aprovada, amostra de voz e estilo do catálogo, prazo e garantia de 7 dias explícitos na oferta.
5.7 Vídeo com letra
• RF-36: renderizar o vídeo por pipeline próprio (alinhamento por palavra, legenda .ass e ffmpeg), em 9:16 e 16:9, sem depender de SaaS com limite de exportação ou cláusula de não revenda.
• RF-37: registrar no vídeo a proveniência de cada camada (motor do áudio, fonte, banco de imagens e licença correspondente).
• RF-38: aceitar foto enviada pelo cliente somente com declaração de direito de uso, registrada com data e versão do termo.
• RF-39: o certificado do vídeo deve listar faixa, vídeo, fonte e imagem, com escopo de uso próprio, e não apenas a faixa.
• RF-40: não registrar as faixas em Content ID, para não reivindicar depois os vídeos dos próprios clientes.

## 6. Motores de música e roteamento
Baseado no mapa de 16/10/2026. Os preços e termos mudam com frequência: o sistema deve guardar os dados de cada motor em configuração, e a revisão dos termos deve ocorrer mensalmente.
Necessidade
Rota principal
Fallback
Observação
Prévia grátis (não é a entrega)
Treblo/Sonauto, ACE-Step local ou Lyria API
Gemini grátis (30 s)
Custo marginal próximo de zero e licença comercial por geração; confirmar no ToS antes de usar
Faixa final padrão em pt-BR
Mureka Pro
Lyria 3.5 API
Testar a voz em pt-BR no plano grátis antes de assinar
Faixa premium
Suno Pro/Premier, só com a versão aprovada
ElevenLabs Creator
Cota curta: 20 ou 60 por mês
Automação por API
Lyria 3.5 ou ElevenLabs Music
ACE-Step na fal.ai ou self-host
APIs oficiais com uso comercial no plano pago
Instrumental
Beatoven ou Mureka Premier
AIVA Pro
Licença comercial por download
Cota esgotada
Mureka → Lyria API → ACE-Step
Tunee
Pay-per-use sem teto
Não usar: Udio (sem download), MiniMax API (fechada para novos usuários), Mubert e Boomy (licença restrita para revenda), APIs não oficiais da Suno.
Regras do roteador: (1) só entregar faixa gerada em plano pago ou com licença comercial confirmada; (2) respeitar o teto de custo por pedido; (3) preferir o motor com melhor nota no teste cego para o estilo pedido; (4) se um motor falhar duas vezes, usar o fallback e registrar; (5) nunca misturar prompts com nomes de artistas; (6) a prévia gratuita roda em motor de custo marginal próximo de zero e nunca consome cota de download comercial; (7) a prévia e a faixa final podem vir de motores diferentes, mas a diferença de voz precisa ser aceitável para o cliente.
Teste cego obrigatório (Fase 0): mesma letra e mesmo briefing em Mureka, Lyria, ElevenLabs, Suno, ACE-Step e Treblo; no mínimo 5 avaliadores; critérios: pronúncia em pt-BR, naturalidade da voz, aderência ao estilo, ausência de artefatos, emoção percebida. O resultado define a rota principal.
