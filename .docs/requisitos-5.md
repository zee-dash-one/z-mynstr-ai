---
id: z-mynstr-ai.requisitos-5
title: "Requisitos (parte 5)"
summary: "Parte 5 de Requisitos: 11. Riscos e mitigações; 12. Roadmap; 13. Critérios de aceite do MVP; 14. Decisões abertas e pendências."
kind: reference
tags: [z-mynstr-ai, requisitos]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.requisitos
---

# Requisitos (parte 5)

## Contexto

Parte 5 de 5 de [Requisitos](requisitos.md). Seções: 11. Riscos e mitigações; 12. Roadmap; 13. Critérios de aceite do MVP; 14. Decisões abertas e pendências; 15. Próximos passos imediatos.

## 11. Riscos e mitigações
Risco
Impacto
Mitigação
Mudança de termos ou preços de um motor
Alto
Abstração de motor; revisão mensal dos termos; fallback pronto
Qualidade da voz em pt-BR insuficiente
Alto
Teste cego na Fase 0; escolher o motor por resultado, não por fama
Cota da Suno ou do plano esgotada
Médio
Controle de cota, roteamento para pay-per-use
Processo por conteúdo ilícito ou plágio
Alto
Filtros, aprovação humana, termos, registro de provas, jurídico
Ausência de direito autoral na faixa IA
Médio
Não prometer autoria; vender licença de uso; incluir parte humana (letra, edição) quando possível
Cliente insatisfeito e abuso de revisão
Médio
Limites claros, briefing aprovado, política de reembolso
Fraude de pagamento ou chargeback
Médio
Pix, confirmação por webhook, antifraude do gateway
Vazamento de dados pessoais
Alto
Minimização, criptografia, controle de acesso, política LGPD
Agente manipulado (prompt injection) pelo cliente
Médio
Saídas estruturadas, ferramentas com permissão mínima, ações críticas com aprovação humana
Dependência do Hil como único aprovador
Médio
Automatizar por amostragem nas fases seguintes e documentar o processo
Política de WhatsApp para bots
Médio
Canal web como alternativa; checar regras antes de lançar
Custo de prévias que não convertem
Médio
Prévia em motor de custo marginal ~zero, limite por visitante, métrica de custo por lead e de conversão prévia → pedido
Concorrente consolidado com prévia grátis e SEO programático
Alto
Diferir por licença comercial, certificado e aprovação humana; não competir por preço
Prévia canibaliza o produto curto
Médio
Prévia só nos produtos de 2 min, com corte de no máximo 40% da faixa e sem download
Mini vendido abaixo do custo percebido como "trilha de fundo"
Médio
Vender personalização e licença comercial, não trilha genérica; comparar com o substituto gratuito (analiseSWOT.md §3)
Ferramenta de vídeo com cláusula de não revenda
Médio
Pipeline próprio em ffmpeg; quando usar SaaS, ler o ToS e cotar plano customizado
Content ID reivindicando vídeos de clientes
Médio
Não registrar faixas em Content ID e manter lista de vídeos autorizados
Vídeo vendido abaixo do custo de produção
Alto
Automatizar antes de incluir no Presente, ou vender como add-on de R$19–29 (video-com-letra.md)

## 12. Roadmap
Fase 0 — Validação (≈2 semanas): teste cego dos motores; revisão jurídica inicial; landing page e catálogo; teste do funil dos concorrentes diretos (quiz, prévia, checkout) com dados descartáveis; 10–20 pedidos-piloto vendidos manualmente (Pix manual) para validar preço, prazo e demanda; fechar a escolha do gateway.
Fase 1 — MVP semi-manual (≈4–6 semanas): checkout com Pix, briefing assistido por agente, letrista, prévia cantada com limite de uso, geração em modo assistido ou API (Lyria), painel simples de curadoria, entrega com página e certificado, registro de auditoria, Termo de Uso e Política de Privacidade publicados.
Fase 2 — Automação (≈6–8 semanas): orquestrador completo, roteador de motores, QA automático (transcrição e métricas), WhatsApp integrado, vídeo com letra, cupons e indicações, relatórios.
Fase 3 — Escala: aprovação humana por amostragem, produto Negócio (jingles), assinatura ou combos, parcerias (cerimonialistas, fotógrafos, lojas de presente), API ou revenda, novos idiomas. O concorrente direto já opera assinatura mensal (R$39,90) com álbum privado, então vale testar recorrência antes da Fase 3.
Os prazos são estimativas e dependem da disponibilidade do Hil e dos resultados da Fase 0.

## 13. Critérios de aceite do MVP
• Pedido pago inicia o fluxo de geração final sem intervenção; pedido não pago não consome geração além da prévia gratuita.
• Prévia de 30 s é liberada sem cartão apenas nos produtos de 2 min, com o nome correto do homenageado, e nunca é confundida com a entrega.
• O Mini entrega sem prévia cantada, e a oferta deixa isso explícito antes do pagamento.
• Custo médio de motor por prévia fica abaixo de R$0,10 e o limite de prévias por visitante bloqueia abuso [VALIDAR com os primeiros 50 leads].
• Briefing completo coletado em até 10 mensagens em 80% dos casos de teste.
• Letra bloqueada nos casos de teste de compliance (política, artista, ódio, trecho de letra conhecida).
• Nenhuma faixa é entregue sem aprovação registrada.
• Cada faixa entregue tem motor, plano, data, ID, prompt e certificado vinculados.
• Todo vídeo entregue registra a licença de cada camada (áudio, fonte, imagem) e tem certificado que cobre o vídeo.
• Cota mensal de cada motor é controlada e bloqueia ao esgotar.
• Link de entrega expira e não é indexável.
• Pedido de exclusão de dados é atendido pelo painel.
• Termo de Uso, Política de Privacidade e modelo de licença revisados por advogado.
• Pelo menos 10 pedidos-piloto entregues dentro do prazo-alvo.

## 14. Decisões abertas e pendências
1. Escolha do gateway de pagamento e do enquadramento fiscal (MEI, ME, outro) com contador.
2. Motor principal após o teste cego em pt-BR.
3. Confirmar no ToS: uso comercial grátis do Treblo; licença do Google no Producer.ai/Flow Music; duração máxima de Mureka e Suno; existência de API oficial do Mureka.
4. Definir a política de reembolso e o tratamento do direito de arrependimento para produto personalizado.
5. Definir canal principal de atendimento (WhatsApp, site ou ambos) e conferir as regras para bots de IA.
6. Nome da marca, domínio e exemplos de áudio para a landing page.
7. Onde fica o repositório do Router Control e se o NineHouter é o 9Router da porta 20128.
8. Orçamento mensal de motores e teto de custo por pedido.
9. Quem opera quando o Hil estiver indisponível (prazo e plano de contingência).
10. Ambiente de hospedagem: nuvem gerenciada ou Docker próprio (WSL/Tailscale, como no teste do MausBot), considerando disponibilidade e segurança.
11. Limite de prévias grátis por visitante e política antiabuso, com bloqueio por IP e por dia.
12. Posicionamento de preço frente ao piso de R$49,90 do mercado, considerando a licença comercial e o certificado como argumento de valor.
13. Definir se o Mini é produto de entrada ou add-on de um pedido maior, e qual desconto ele sustenta sem canibalizar o Padrão.
14. Definir se o vídeo com letra entra no Presente ou vira add-on de R$19–29, e validar as licenças de revenda das ferramentas de vídeo.

## 15. Próximos passos imediatos
1. Rodar o teste cego com uma letra-padrão de 1 min.
2. Escrever a primeira versão do Termo de Uso, da Política de Privacidade e do certificado de licença e enviar para revisão jurídica.
3. Criar a landing page com 3 áudios de exemplo e vender os 10 primeiros pedidos manualmente.
4. Definir o schema de briefing e os prompts dos agentes Letrista e Compliance, com 30 casos de teste.
5. Escolher o gateway e abrir o fluxo de Pix com webhook.
6. Testar o funil de Hosanna Song até o checkout, com e-mail descartável, para medir telas do quiz, ponto de captura do contato e se a prévia sai sem cartão.
7. Rodar as prévias de 30 s em ACE-Step ou Lyria e medir custo e taxa de conversão com os primeiros leads, comparando com o Mini sem prévia.
