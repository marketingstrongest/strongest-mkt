# 06 · Manual do Meta Muse Video 2: como escrever prompts que ele executa

Pesquisa de dezembro de 2026 (lançamento em 16/12/2026). As fontes são o guia de prompting da Meta (dev.meta.ai) e guias de plataformas que rodam o modelo (fal.ai, Masonry, HeyGen e outras). Algumas especificações podem mudar: se o Muse recusar algo, siga o que a tela dele disser.

## Especificações

| Item | Valor |
|---|---|
| Duração por geração | **4 a 30 segundos** (segundos inteiros) |
| Melhor aderência ao prompt | Takes de **até ~10s** por plano; clipes de 15–30s funcionam bem com a estrutura por planos ("Shot 1, Shot 2…") |
| Proporção | 16:9, **9:16**, 1:1, 4:3, 3:4, 21:9. **Use sempre 9:16** |
| Resolução | 720p, 24 fps (o Meta aceita no Reels; se quiser, faça upscale para 1080×1920 na edição) |
| Áudio | **Nativo e sincronizado** em toda geração: fala com lip-sync, efeitos, ambiente e música |
| Extensão | Continua a partir do último frame, somando de 4 a 30s. Use para vídeos de 31 a 45s |
| Referências | Modo *reference-to-video*: imagens marcadas **@Image1, @Image2…** (até ~20 imagens) |
| Seed | Não existe: o mesmo prompt gera um take diferente a cada vez |
| Prompt negativo | **Não existe.** Descreva o que você QUER, não o que não quer |

## Idioma

- **Escreva o prompt em inglês** (o modelo segue melhor).
- **As falas vão em português do Brasil, entre aspas**, com o falante nomeado e a instrução de idioma e sotaque:
  `Renata says in Brazilian Portuguese, with a natural neutral Brazilian accent: "Eu achava que proteína não era pra mim."`
- A Meta não publicou lista oficial de idiomas de fala, e os exemplos dela são em inglês. **Antes do primeiro lote, rode o Teste de calibração** (abaixo). Se o português falhar, use o Plano B com ElevenLabs.

## Estrutura padrão do prompt (sempre nesta ordem)

```
1. FORMAT        — vertical 9:16 + duração + gênero/estilo em 1 frase ("authentic UGC… not an ad")
2. REFERENCES    — o que é cada @Image (produto, persona, fundador)
3. CHARACTER     — descrição fixa da persona (copiada de 03-publicos-e-personas)
4. SETTING       — cenário concreto e objetos que importam
5. CAMERA        — UM modo de câmera para o vídeo (ou um por plano)
6. LOOK          — luz nomeada + textura real + imperfeições
7. SHOTS         — linha do tempo com segundos: "Shot 1 (0–4s): … She says: "…""
8. AUDIO         — voz (idioma, sotaque, timbre), ambiente (2–3 sons no máximo), música ou "No music."
9. ENDING        — como termina + "The frame shows only the live scene: no on-screen text, captions, subtitles, graphics or logos."
```

## Regras de ouro

1. **Uma ação e um movimento de câmera por plano.** Listas longas de ações deixam a cena encenada.
2. **"Hard cut to"** para mudar de plano. Sem isso, o Muse continua o plano atual.
3. **Planos de 3s ou mais.** Evite cortes muito rápidos no início.
4. **Cada fala entre aspas, com o falante nomeado.** Fala sem falante vai para a pessoa errada.
5. **Cada fala aparece uma única vez no prompt.** Não repita a fala no resumo nem nas notas.
6. **Sem meta-instruções** ("deixe espaço para legenda", "adicione o título depois"). O Muse pode **escrever isso na tela**. Descreva só o que se vê e se ouve.
7. **Sem texto gerado na imagem.** Legendas, preço, cupom e logo entram na edição. O Muse erra letras.
8. **Descreva o positivo**: em vez de "sem maquiagem pesada", escreva "bare face with light natural makeup".
9. **Luz com fonte nomeada** ("soft morning daylight from a window on the left"), nunca só "cinematic lighting".
10. **A descrição da persona é idêntica** em todos os planos e em todos os vídeos dela.
11. **Produto**: anexe a foto oficial como @Image1 e escreva: `The supplement tub is exactly the product in @Image1 — keep its shape, colors and label design identical to the reference.` Mostre o rótulo de frente por pouco tempo (1–2s) ou em 3/4. Closes longos no rótulo aumentam o risco de letras erradas. O pack shot fiel entra na cartela final da edição.
12. **Persona com ficha**: anexe a ficha de personagem (frente, 3/4 e perfil) como @Image2 em toda geração. Reanexe sempre, mesmo em extensões.
13. **Realismo UGC**: inclua `shot on an iPhone front camera`, `natural phone-camera quality with slight noise and auto-exposure shifts`, `real skin texture with pores and fine lines`, `lip movements match the speech exactly`, `not an ad`.
14. **Sem rostos ou nomes famosos, nem personagens conhecidos.** O Muse bloqueia.

## Aprendizados dos testes reais

**V01, take v3 (1 take analisado: trate como indício, não como regra fechada)**

| O que aconteceu | O que fazer no prompt |
|---|---|
| O rótulo ficou estável e legível por 5s com o pote apoiado na bancada e a câmera parada | Pote **apoiado** e câmera fixa sempre que o rótulo aparecer. Letras pequenas e detalhes do logo ainda saem alterados: evite close |
| Pediu-se 24s em 5 planos e o vídeo final saiu com 17,6s, sem o último plano (pote + assinatura) | **Até 3 planos por geração.** Roteiro maior: gere em partes e junte na edição. Produto e assinatura nunca ficam só no fim de uma geração longa |
| A fala começou com a coqueteleira ainda na boca | Separe ação e fala: `She finishes the sip, lowers the shaker completely away from her mouth, and only then speaks` |
| A roupa mudou entre planos (cardigã e depois suéter fechado) | Descreva a peça exata (`cream chunky-knit crew-neck pullover sweater, closed, no cardigan`) e anexe um quadro aprovado como @Image2 |
| Pausa de cerca de 1s entre as falas | A persona falou a mais de 3 palavras por segundo. Reduza a duração do plano, evite reticências nas falas e corte o que sobrar na edição |
| Surpresa virou olho arregalado demais | Peça reação contida: `a small, believable raise of the eyebrows, relaxed eyes` |

| **Parte B:** a última palavra ("sal") foi cortada na troca de cena, pela segunda vez | Fala com ação antes (gole): no máximo 6 palavras em 5s. Termine com `She finishes the sentence, closes her mouth and holds still for one second before the cut` |
| **Parte B:** o Muse inventou um texto de sabor no rótulo | Anexe a foto do **mesmo sabor** citado no roteiro. Sem essa foto, não cite o sabor na fala nem na tela |

**Consertar sem refazer**: se parte do take está boa, guarde essa parte e gere só o trecho com erro.

## Vídeos de 31 a 45s (extensão)

1. Gere a parte 1 com até 30s, terminando em um gesto natural (sem fala no último 1s).
2. Use **Extend / Continue** com o prompt da parte 2, que começa assim:
   `Continue the previous video seamlessly from its last frame. Same person, same outfit, same location, same lighting, same camera style, same 9:16 framing.`
   Em seguida repita a descrição da persona e os @Image, e escreva os planos da parte 2 com segundos contados a partir do zero.
3. Atenção: voz e música podem mudar entre as partes. Por isso, **prefira 15–30s**. Use extensão só quando o roteiro realmente pedir.

## Fluxo de geração recomendado

1. Gere **2 a 3 takes** de cada prompt e escolha o melhor (é a forma mais confiável de ter boa atuação).
2. Se um take errar, **corrija só a instrução ligada ao erro** (por exemplo, a fala saiu cortada: reduza 3 palavras) e gere de novo.
3. Confira no take escolhido: a fala foi dita uma vez e completa, as mãos e o pote estão sem deformação, o rótulo está coerente e nenhum texto foi gerado.

## Teste de calibração do português (fazer uma vez, antes do primeiro lote)

```
Vertical 9:16 video, 8 seconds. Authentic UGC selfie video, not an ad, shot on an iPhone front camera.
A 38-year-old Brazilian woman with shoulder-length wavy dark-brown hair sits in a bright apartment kitchen, soft morning daylight from a window on the left, real skin texture.
Shot 1 (0–7s): she looks into the camera, slightly amused, and says in Brazilian Portuguese with a natural neutral Brazilian accent: "Gente, eu juro que nunca imaginei que proteína pudesse ter gosto de sobremesa."
Audio: her clear warm mid-pitch voice, quiet kitchen room tone. No music. Lip movements match the speech exactly.
The frame shows only the live scene: no on-screen text, captions, subtitles, graphics or logos.
```

Critérios: pronúncia natural (sem sotaque estrangeiro), lip-sync correto e frase completa. **Passou**: use o Plano A (o Muse fala). **Falhou**: use o Plano B.

## Plano B: voz no ElevenLabs (se o português do Muse não passar)

- **Formatos com voz em off** (Lifestyle, Cinematográfico, Educativo com inserts): o Muse gera as cenas com `No speech.` e apenas ambiente. A narração da persona é gerada no ElevenLabs (modelo multilíngue, voz PT-BR com a descrição da persona em `03-publicos-e-personas.md`) e entra na edição.
- **UGC falado para a câmera**: o Muse gera a cena com a persona falando (lip-sync em inglês não serve). A alternativa é gerar a cena com `She speaks silently, mouthing words naturally` e depois aplicar a voz do ElevenLabs com uma ferramenta de lip-sync. Como isso reduz o realismo, **no Plano B, priorize formatos com voz em off** até o Muse suportar bem o português.
- Configuração sugerida no ElevenLabs: stability ~45%, similarity ~80%, style ~20%, speaker boost ligado. Texto com pontuação de fala ("Gente… eu juro.") para pausas naturais.

## Fundador (pessoa real) no Muse

- A política da Meta proíbe gerar a voz ou a imagem de uma pessoa real **sem consentimento**. Usar a **própria imagem** (com fotos suas como referência) é o caminho permitido e documentado.
- Para o Marcus: anexe 3–5 fotos dele (frente, 3/4, perfil, boa luz) como @Image3 e escreva `the man in @Image3, exactly as he appears in the reference`. A semelhança pode variar um pouco: gere mais takes e escolha o mais fiel.
- Guarde o registro do consentimento (ele mesmo autoriza).

## Transparência

- A Meta pode aplicar o rótulo **"Informações de IA"** em anúncios feitos ou muito editados com IA. Isso é normal e não impede a veiculação.
- Não apresente personas de IA como clientes reais com resultados reais (veja `08-compliance.md`).
