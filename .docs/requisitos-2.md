---
id: z-mynstr-ai.requisitos-2
title: "Requisitos (parte 2)"
summary: "Parte 2 de Requisitos: 4. Arquitetura agêntica."
kind: reference
tags: [z-mynstr-ai, requisitos]
status: stable
updated: 2026-12-11
parent: z-mynstr-ai.requisitos
---

# Requisitos (parte 2)

## Contexto

Parte 2 de 5 de [Requisitos](requisitos.md). Seções: 4. Arquitetura agêntica.

## 4. Arquitetura agêntica
Princípio: um orquestrador determinístico (máquina de estados) chama agentes especializados com entradas e saídas estruturadas (JSON). Agentes não decidem sozinhos sobre pagamento, reembolso, entrega final ou conteúdo sensível; essas decisões passam por regras fixas ou por aprovação humana.
Agente
Função
Entrada → Saída
Guardrails
Atendimento/Briefing
Conversa, tira dúvidas, coleta o briefing
mensagens → briefing estruturado
Não promete prazo ou preço fora da tabela; não coleta dados sensíveis desnecessários; escala para humano se o cliente pedir ou houver reclamação
Compliance (pré-produção)
Analisa o briefing e a letra
briefing/letra → aprovado, ajustar ou bloqueado + motivo
Bloqueia política eleitoral, ódio, difamação, nomes de artistas ou imitação de voz, conteúdo sexual com menores, trechos de letras protegidas; roda antes da prévia gratuita e antes da geração final
Letrista
Escreve letra em pt-BR
briefing + estilo → letra com estrutura (verso, refrão) e métrica para a duração
Letra original; sem citar músicas existentes; respeita limite de palavras por duração
Diretor musical
Define prompt de estilo, andamento e voz; escolhe o motor
letra + produto + orçamento → plano de geração
Não usa nome de artista no prompt; segue a tabela de roteamento (seção 6)
Gerador
Executa a geração no motor (API ou fila para operador), inclusive a prévia antes do pagamento
plano → N candidatas com metadados + 1 prévia
Registra motor, versão, plano, data, ID e prompt de cada faixa, inclusive da prévia
QA/Curadoria
Analisa as candidatas
áudio + letra → ranking e checklist
Verifica duração, clipping, silêncio, pronúncia de nomes, aderência à letra, artefatos; transcreve o áudio e compara com a letra
Entrega
Monta pacote final
faixa aprovada → página de entrega, PDF de licença, capa, e-mail ou WhatsApp
Só dispara após aprovação humana (MVP)
Pós-venda
Revisões, avaliação, reativação
feedback → ação
Respeita limite de revisões; aciona o Hil em reembolso
Observador (opcional)
Monitora custo, filas e falhas
métricas → alertas
Alerta de custo diário e de fila parada
Estados do pedido: RASCUNHO → BRIEFING → LETRA_PROPOSTA → LETRA_APROVADA → PREVIA_GERANDO → PREVIA_ENVIADA → AGUARDANDO_PAGAMENTO → PAGO → GERANDO → CURADORIA → APROVAÇÃO_INTERNA → ENTREGUE → EM_REVISÃO → CONCLUÍDO; desvios: BLOQUEADO_COMPLIANCE, CANCELADO, REEMBOLSADO, EXPIRADO (prévia sem pagamento).
Abstração de motor: interface única MusicEngine com generate(lyrics, style, duration, voice, language), preview(lyrics, style, voice), status(), fetch_audio(), cost() e license_meta(). Cada motor é um adaptador. Motores sem API oficial (Suno, Mureka, provavelmente) operam em modo assistido: o agente prepara o prompt e a letra, o operador gera no site e envia o arquivo para a plataforma, que registra plano, data e ID. APIs de terceiros não oficiais da Suno ficam proibidas (violam os Termos). A prévia gratuita só roda em motor cuja licença comercial valha por geração, não por download, e nunca é o arquivo entregue.
