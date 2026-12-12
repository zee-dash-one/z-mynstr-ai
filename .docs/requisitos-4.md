---
id: z-mynstr-ai.requisitos-4
title: "Requisitos (parte 4)"
summary: "Parte 4 de Requisitos: 7. Requisitos jurídicos e de compliance; 8. Requisitos não funcionais; 9. Dados e integrações; 10. Operação e métricas."
kind: reference
tags: [z-mynstr-ai, requisitos]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.requisitos
---

# Requisitos (parte 4)

## Contexto

Parte 4 de 5 de [Requisitos](requisitos.md). Seções: 7. Requisitos jurídicos e de compliance; 8. Requisitos não funcionais; 9. Dados e integrações; 10. Operação e métricas.

## 7. Requisitos jurídicos e de compliance
7.1 Licença ao cliente
• RJ-01: oferecer licença de uso perpétua e não exclusiva; nunca prometer exclusividade nem direito autoral sobre a parte gerada por IA (Lei 9.610/98, art. 11: faixa 100% IA provavelmente não tem autoria protegida) [VALIDAR].
• RJ-02: repassar ao cliente as restrições dos motores (uso só de faixas baixadas por canais oficiais e dentro da cota; proibições de uso político, ilícito etc.), porque o Hil continua responsável perante o fornecedor.
• RJ-03: restringir o território ao Brasil por cláusula contratual, se desejado (os termos da Suno não limitam território).
• RJ-04: informar de forma transparente que a música é gerada por IA e que o cliente deve sinalizar isso quando a lei, a plataforma ou a campanha exigirem.
7.2 Conteúdo proibido (bloqueio automático e revisão humana)
• Propaganda eleitoral e conteúdo político-partidário.
• Difamação, discurso de ódio, assédio, conteúdo sexual envolvendo menores, apologia de crime.
• Imitação de artista, voz de pessoa real ou uso de marca de terceiros sem autorização.
• Reprodução ou paráfrase próxima de letra existente.
• Publicidade enganosa ou de produtos regulados sem autorização do cliente.
7.3 Responsabilidade
• RJ-05: Termo de Uso que atribua ao comprador a responsabilidade pelo uso, com cláusula de indenização, mas ciente de que o Hil pode responder solidariamente se participou da geração do conteúdo ilícito (Código Civil, arts. 12, 20 e 942). Por isso, o filtro de compliance faz parte do produto e não é opcional.
• RJ-06: guardar prova por 5 anos [VALIDAR]: briefing, aceite, prompt, ID e plano do motor, data, versão da letra aprovada, e-mails de entrega.
• RJ-07: processo de notificação e retirada (canal de contato para reclamações com prazo de resposta definido).
7.4 Consumidor e dados
• RJ-08: CDC: informações claras, prazo, política de revisão e reembolso; direito de arrependimento em compra online (art. 49) com exceção para produto personalizado a ser avaliado por advogado [VALIDAR].
• RJ-09: LGPD: base legal por finalidade, política de privacidade, minimização (coletar só o necessário), retenção definida, exclusão a pedido, cuidado com dados de menores e com histórias pessoais; controlar quais fornecedores de IA recebem dados do cliente.
• RJ-10: revisão por advogado do modelo de contrato, do Termo de Uso, da Política de Privacidade e do certificado de licença antes do lançamento.
7.5 Oferta e publicidade
• RJ-11: preço riscado, "de/por" e percentual de economia só com preço anterior real e praticado; é vedado somar extras avulsos para inflar a âncora (CDC, art. 37, §1º).
• RJ-12: notas e depoimentos devem ser verificáveis e, de preferência, hospedados em plataforma independente (Google, Reclame Aqui, Trustpilot). Selo "cliente verificado" emitido pelo próprio site não substitui prova.
• RJ-13: não prometer "100% de satisfação" nem garantia incondicional sem processo definido de reescrita e reembolso por trás da promessa.
• RJ-14: a licença e o certificado devem cobrir explicitamente o vídeo e as camadas que ele contém (faixa, fonte, imagem de fundo e foto do cliente), e não apenas a faixa.
Pior caso conhecido: indenização de alguns milhares a dezenas de milhares de reais (estimativa sem jurisprudência verificada), cobrança pela Suno e ordem de retirada. Mitigação: filtros, cota controlada, termos claros e seguro/reserva financeira [VALIDAR].

## 8. Requisitos não funcionais
• Desempenho: resposta do agente em até 5 s; pedido pago iniciado em até 1 min; entrega-alvo de 24 h (MVP) e 2 h (fase de automação).
• Disponibilidade: 99% na loja e no checkout; a produção pode degradar para modo manual.
• Segurança: HTTPS, segredos em cofre, chaves por ambiente, autenticação do painel com 2FA, links de entrega assinados e com expiração, princípio do menor privilégio; o acesso remoto de administração (ex.: Tailscale) em rede privada.
• Privacidade: logs sem dados pessoais desnecessários; criptografia em repouso para áudios e briefings; exclusão sob pedido.
• Observabilidade: logs estruturados por pedido, métricas de custo e latência por motor, alertas de fila e de falha.
• Custo: orçamento máximo de motor por pedido e alerta diário; contador de gerações por faixa final.
• Manutenibilidade: adaptadores de motor independentes; prompts versionados; testes automatizados do fluxo.
• Resiliência: reexecução idempotente de etapas; se o motor falhar, o fallback entra; o cliente é avisado de atraso.
• Acessibilidade e idioma: interface em pt-BR; linguagem simples; e-mails e mensagens legíveis no celular.
• Governança de IA: avaliação periódica dos agentes com um conjunto de casos de teste (pedidos normais, casos-limite de compliance, tentativas de manipulação do agente).

## 9. Dados e integrações
Entidades principais: Cliente, Pedido, Produto, Pagamento, Briefing, Letra (versões), Faixa (candidatas), Motor, Plano/Cota do motor, Aprovação, Entrega, Licença (certificado), Revisão, Reembolso, Avaliação, Cupom, Evento de auditoria.
Integrações:
• Pagamento: Pix e cartão via Mercado Pago, Asaas ou Stripe [DECIDIR].
• Mensageria: WhatsApp Business API e e-mail transacional.
• LLMs dos agentes: Claude e outros, com roteamento por tarefa.
• Motores: Lyria (API), ElevenLabs (conector já existente), ACE-Step via fal.ai, Mureka e Suno em modo assistido.
• Armazenamento de áudio com URL assinada; banco relacional; fila de tarefas.
• Fiscal: emissão de NFS-e ou recibo [VALIDAR].
• Operação interna: ClickUp (tarefas), agenda (prazos), Malfoyd (assistente) e, se for usado, o Router Control com o roteador de modelos (confirmar se «NineHouter» é o 9Router na porta 20128).

## 10. Operação e métricas
Processo diário: o operador revisa a fila de aprovação, ouve as candidatas, aprova ou pede regeneração, trata exceções e responde reclamações escaladas.
KPIs: pedidos por semana; conversão visita → pedido; tempo médio de entrega; gerações por faixa final; custo de motor por faixa; margem por pedido; taxa de revisão; taxa de reembolso; NPS ou nota média; recorrência e indicações; percentual de pedidos bloqueados por compliance.
Metas iniciais sugeridas: entrega em até 24 h em 90% dos pedidos; nota média ≥ 4,5; revisões ≤ 25%; reembolso ≤ 5%; no máximo 5 gerações por faixa final.
