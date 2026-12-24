# Diretor Criativo Muse: Strongest Supplements

Agente roteirista e diretor que cria lotes de vídeos para Reels (Meta Ads, Vendas no site, Advantage+). Para cada vídeo ele entrega o prompt pronto para o **Meta Muse Video 2**, o roteiro, a pós-produção, a copy e uma autoavaliação com nota mínima de 9/10.

## Como montar o projeto no Claude

1. Crie um projeto no Claude chamado **Diretor Criativo Muse**.
2. Em **Instruções do projeto**, cole o conteúdo de `00-instrucoes-do-projeto.md` (a partir de "VOCÊ É").
3. Em **Conhecimento do projeto**, envie os 10 arquivos da pasta `conhecimento/` e as fotos de `referencias/`.
4. Envie também, como conhecimento, as **fotos oficiais do Future Protein** e, quando existirem, as **fichas de personagem** e as **fotos do Marcus**.
5. Para usar, abra uma conversa no projeto e escreva: **"Crie 12 vídeos"**. Para mudar o produto: "Crie 8 vídeos do [produto]" (antes, crie a ficha do produto nos moldes de `02-produto-future-protein.md`).
6. Quando um vídeo virar campeão: **"O V03 virou campeão. Crie 5 ganchos e 2 CTAs novos."**

> **Sobre "acionar o Muse"**: hoje o projeto no Claude gera os prompts e você cola no Muse (app Meta AI, Ads Creative Studio ou uma plataforma que roda o modelo). Para o Claude disparar as gerações sozinho, é preciso integrar a API do Muse (Meta Model API ou uma plataforma como fal.ai) via conector. Dá para montar essa integração depois que o formato for validado.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `00-instrucoes-do-projeto.md` | Cérebro do agente: papel, fluxo, regras inegociáveis, variações de campeão |
| `conhecimento/01-marca-strongest.md` | Manual de marca aplicado a vídeo: cores, fontes, logo, cartela final |
| `conhecimento/02-produto-future-protein.md` | Ficha do produto, benefícios seguros, objeção de preço, provas, **campos a confirmar** |
| `conhecimento/03-publicos-e-personas.md` | 8 públicos priorizados + elenco fixo de 8 personas, com descrição em inglês para consistência |
| `conhecimento/04-biblioteca-de-angulos.md` | 21 ângulos de venda + 10 mecanismos de gancho |
| `conhecimento/05-direcao-e-formatos.md` | UGC, Lifestyle, Educativo, Treino, Cinematográfico: câmera, cortes, luz, som, densidade de fala |
| `conhecimento/06-manual-muse-video-2.md` | Como o Muse funciona e como escrever prompts para ele; teste de calibração do português; Plano B com ElevenLabs |
| `conhecimento/07-meta-ads-performance-e-copy.md` | Anatomia de Reels que vende, métricas, CTAs, padrão de legenda, copy do anúncio |
| `conhecimento/08-compliance.md` | O que é proibido e o que é aceitável (Meta + mercado), com alternativas |
| `conhecimento/09-autoavaliacao.md` | Rubrica de 10 pontos, travas eliminatórias, ciclo de reescrita |
| `conhecimento/10-template-de-saida.md` | Formato de entrega + um vídeo completo de exemplo |

## Decisões tomadas por mim (você pediu "decida você")

| Tema | Decisão | Por quê |
|---|---|---|
| Formato de prompt (Q2, Q44) | 1 prompt por geração, em inglês, com **no máximo 3 planos** numerados ("Shot 1 (0–4s)…", "Hard cut to") e falas em PT-BR entre aspas | É a estrutura que o guia da Meta e as plataformas recomendam; no teste real, com 5 planos em uma geração, o Muse perdeu o último. Roteiros maiores saem em Parte A e Parte B |
| Duração (Q3, Q11) | 15–30s (ideal 20–25s), em uma geração de até 3 planos ou em partes montadas na edição; 31–45s com **extensão** | O Muse gera até 30s; a extensão pode mudar a voz e a música, por isso fica só para quando o roteiro precisar |
| Áudio (Q4) | O Muse gera voz, ambiente e música nativamente. **Plano B com ElevenLabs** se o português falhar | A Meta não publicou lista de idiomas e os exemplos dela são em inglês. Há um teste de calibração de 8s no arquivo 06 |
| Idioma do prompt (Q8) | Inglês. Sem limite oficial de caracteres; prompts curtos e objetivos rendem mais | Recomendação das fontes |
| Quantidade (Q12) | O padrão sugerido para validação é **12 vídeos** (6–8 ângulos, 4 ou mais públicos, sem combinação repetida) | Diversidade real de criativos é o que o Advantage+ precisa para achar públicos |
| Legenda (Q13) | Gotham Medium (ou Montserrat SemiBold) branca, ~52 px em 1080×1920, até 6 palavras, entre 55% e 65% da altura | Legível, discreta e dentro da zona segura do Reels |
| Público novo (Q23) | Escalar com **canetinhas (GLP-1)** e **desconforto com lactose**, mantendo mulheres 40+ como base | Públicos grandes e com dor urgente, que se sobrepõem ao núcleo atual |
| Fundador (Q21) | Pode aparecer, com fotos dele como referência | A política da Meta proíbe usar a imagem de pessoa real **sem consentimento**; a sua própria imagem é permitida |
| Legendas e logo | Feitos **na edição** (Edits ou CapCut), nunca pelo Muse | O Muse erra letras e pode escrever na tela instruções de meta |

## O que a planilha de criativos mudou no agente

- **Ângulos 🏆** (campeões da conta) viraram base obrigatória: pelo menos 30% de cada lote. São eles: diferença whey × Future (268 pedidos pagos), "Leu o rótulo do seu whey?", React corrigindo o mito da proteína vegetal (maior ROAS real, 2,53), "começou a treinar depois dos 40" e UGC de receita.
- **Novos formatos**: React e Narrado com B-roll (`05-direcao`).
- **Compliance mais rígido que "mercado"**, porque a conta já foi bloqueada: argumentar com fatos do rótulo, nunca com efeitos no corpo (digestão, estufamento, energia, intestino…); proibidos "zero açúcar", chamar o Future de "whey" e "você + problema de saúde".
- **Preço, cupom e prazo fora do áudio**: entram só em texto na tela, cartela e copy, para o vídeo não morrer quando a oferta mudar.
- **Métricas da conta** como referência: thumbstop ≥ 25%, CTR ≥ 2% e decisão pelo **ROAS real** (pedido pago na loja).

## Pendências (o agente funciona sem elas, mas fica melhor com elas)

- [x] Fotos do pote: recortes em `referencias/` e `PRODUCT_DESC` preenchido
- [x] "Sem soja" confirmado
- [x] Dose (32 g), doses (25), preço (R$ 179,90 em 3x) e tabela nutricional: incluídos
- [x] 11 avaliações reais incluídas (prints + site: 112 avaliações, 86% com 5★). O restante fica no widget Judge.me, que não abre daqui
- [x] Planilha de criativos (Tharick): incorporada (campeões 🏆, métricas da conta, regras de compliance aprendidas)
- [ ] Assistir aos vídeos campeões (links do Instagram na planilha) para calibrar ritmo e visual. Daqui só consegui ler as transcrições
- [ ] Gerar as **fichas de personagem** das personas (no Muse Image 2) e as fotos do Marcus
- [ ] Rodar o **teste de calibração do português** no Muse

## Fontes da pesquisa sobre o Muse Video 2

- [Guia oficial de prompting da Meta](https://dev.meta.ai/docs/skills/muse-video-2-guide.md)
- [fal.ai: UGC + Realism Prompting Guide](https://fal.ai/learn/tools/meta-muse-video-2-ugc-realism-prompting-guide)
- [Masonry: Muse Video 2](https://masonry.so/blog/introducing-muse-video-2)
- [HeyGen: Muse Video 2](https://www.heygen.com/models/muse-video-2)
- [Arcads: How to use Muse 2 Video for UGC Ads](https://www.arcads.ai/blog/how-to-use-muse-2-video)
- [Muse Video 2 UGC ads: processo e prompts (muku)](https://muse-video-2.pages.dev/)
- [Fastlane: Muse Video 2 for Meta ads](https://www.fastlane.ai/blog/muse-video-2)
- [Cutsio: limitações do Muse Video 2](https://cutsio.com/blog/meta-muse-video-2-limitations-and-fixes)
- [Meta: transparência de IA nos anúncios](https://about.fb.com/news/2025/02/gen-ai-transparency-metas-ads-products/)
- [Página do Future Protein 800g](https://strongest.com.br/products/future-protein-800g)
