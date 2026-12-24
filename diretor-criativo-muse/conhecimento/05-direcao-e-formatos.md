# 05 · Direção: formatos, câmera, cortes, cenário, luz e som

Predominância nos lotes: **UGC > Lifestyle/rotina > Educativo > Treino/academia > Cinematográfico**.

Linguagem técnica: **simples** nos quatro primeiros formatos e **completa** só no Cinematográfico.

**Limite de planos (vale para todos os formatos)**: cada geração do Muse tem **no máximo 3 planos**. O número de planos citado em cada formato é o do **vídeo final, já montado**. Com 4 a 6 planos, gere em Parte A (planos 1–3) e Parte B (os demais) e junte na edição. Veja o exemplo em `10-template-de-saida.md`.

---

## 1. UGC (formato principal)

**O que é**: uma pessoa comum gravando com o próprio celular, falando direto com quem assiste. Precisa parecer **não-anúncio**.

**Variações de setup (escolha uma por vídeo)**

| Setup | Câmera | Quando usar |
|---|---|---|
| Selfie na mão | Câmera frontal do iPhone, braço estendido, leve balanço | Confissão, opinião, prova de sabor |
| Celular apoiado | Apoiado na bancada ou cômoda, na altura do peito, estático, com tremidas leves quando ela esbarra | Preparo do shake + fala |
| Carro estacionado | Celular no suporte do painel, luz do dia lateral pela janela | Desabafo depois do treino ou do trabalho |
| Espelho | Celular na mão refletido no espelho do quarto | Rotina, "me arrumando e conversando" |
| Andando e falando | Selfie andando na calçada ou no parque | Energia, rotina, 40+ ativa |
| Reação a dois | Celular apoiado, duas pessoas (persona + marido ou amiga) | Desafio do sabor |

**Regras de autenticidade (sempre no prompt)**
- "authentic UGC, not an ad", "filmed on her own iPhone front camera"
- Pele real (poros, linhas finas), cabelo levemente desarrumado, luz natural da casa.
- Pequenas imperfeições: olhar de lado ao lembrar algo, risada curta, ajuste do cabelo, micro-pausa, enquadramento um pouco torto.
- Primeira imagem **já em ação** (no meio de uma frase ou de um gesto). Nunca "Oi, gente".
- Cortes: **jump cuts** a cada 3–5s ("Hard cut to" no prompt), sem transições elaboradas.
- Som: só a voz e o ambiente da casa (geladeira, rua ao longe). **Sem música** na geração. Trilha opcional na edição, bem baixa.

## 2. Lifestyle / rotina

**O que é**: mini-cenas da vida real com o produto inserido naturalmente. Pode ter fala para a câmera, voz em off da própria persona ou só ambiente com legenda.

- 3 a 6 planos de 3–5s cada no vídeo final (acima de 3, gere em Parte A e Parte B), com um "fio" contínuo (mesma roupa, mesma luz do dia, mesma caneca ou coqueteleira).
- Câmera: celular, mas mais estável (plano médio, plano detalhe das mãos preparando o shake, plano aberto da cozinha).
- Cortes: corte seco no movimento (*match cut*: a mão fecha a coqueteleira, corte, a mão abre a porta).
- Som: ambiente + **trilha instrumental leve gerada pelo Muse** (acoustic, lo-fi, bossa leve) bem baixa sob a fala. Para P1 e P7, prefira violão acústico ou bossa instrumental. Para P4 e P5, pop acústico animado.
- Luz: manhã dourada pela janela (rotina da manhã) ou fim de tarde.

## 3. Educativo

**O que é**: alguém explicando algo útil (mito × verdade, rótulo, erro comum) em tom de conversa, com inserts do produto.

- Base: talking head de frente (celular apoiado), plano médio-fechado, fundo simples da casa ou escritório.
- Inserts ("Hard cut to"): close das mãos girando o pote, pó no dosador, shake sendo batido.
- Ritmo: uma ideia por plano e uma frase por ideia.
- Apresentador: **Marcus (real, com fotos de referência)** ou uma persona "pessoa que pesquisou muito", **nunca** uma persona apresentada como profissional de saúde.
- Som: voz + ambiente. Sem música, ou trilha mínima.

### 3b. React (subformato do Educativo, o de maior ROAS real da conta)

- **Estrutura de edição**: tela dividida na vertical. Em cima, o **clipe do mito** (40% da tela); embaixo, a **resposta** (60%). Ou: o clipe do mito em tela cheia por 3–4s, um *freeze* e depois a resposta em tela cheia com o clipe pequeno no canto.
- **Geração no Muse**: **2 prompts separados**.
  1. **Clipe do mito** (5–8s): personagem fictício genérico (ex.: homem de 30 anos em estúdio de podcast caseiro, microfone na frente) dizendo o mito. **Nunca** imite uma pessoa real, um influenciador ou um programa existente.
  2. **Resposta** (15–25s, até 3 planos por geração): Marcus (com @Image3) ou a persona, de frente, apontando para cima (onde fica o clipe), tom calmo de quem corrige com dados.
- A resposta começa com uma reação ("Você viu o que ele acabou de falar?") e fecha com fatos do rótulo.

### 3c. Narrado com B-roll (estilo "matriz", campeão de volume da conta)

- **O que é**: voz em off da persona (ou do Marcus) sobre 4–6 planos de produto e uso: pote na bancada, pó no dosador, coqueteleira, gole, pessoa tomando no café da manhã.
- **Duração**: 15–25s. **Pergunta no 1º segundo** + **lista de fatos do rótulo** + chamada final.
- **Geração no Muse**: 2 prompts, Parte A (planos 1–3) e Parte B (os demais), cada um com seus planos ("Shot 1… Hard cut to…"), áudio `A calm female voice-over narrates in Brazilian Portuguese: "…"` (o narrador não aparece falando) e ambiente leve.
- Para a voz não mudar entre as partes, repita a mesma descrição de voz nos dois prompts.
- No **Plano B** (o Muse sem bom português), este é o formato mais fácil: `No speech.` no Muse + narração no ElevenLabs.
- Conta dentro de **Lifestyle** (com rotina) ou de **Educativo** (com foco no rótulo) na distribuição do lote.

## 4. Treino / academia

**O que é**: a persona na academia de bairro (não de fisiculturismo), em treino leve e realista.

- Exercícios acessíveis: agachamento com halter leve, remada na polia, elevação pélvica, esteira inclinada.
- Visual: academia comum, luz fluorescente misturada com janela, outras pessoas desfocadas ao fundo.
- O produto entra na **coqueteleira no banco ou no vestiário**, ou no shake depois do treino no carro.
- Câmera: celular apoiado no chão ou no banco (estilo "gravei meu treino") + selfie no fim.
- Som: ambiente de academia (anilhas, música abafada ao fundo). Trilha energética gerada pelo Muse só se não houver fala.
- **Proibido**: foco em partes do corpo, flexão de músculo para a câmera, corpo muito definido.

## 5. Cinematográfico (técnico completo)

**O que é**: peça de marca com estética de comercial, usada com moderação (~5% do lote), em geral no topo para marca ou para o fundador.

Especifique sempre:
- **Lente e enquadramento**: ex.: 35mm para ambiente, 85mm para retrato, 100mm macro para o pó caindo.
- **Movimento**: uma câmera por plano: *slow push-in*, *dolly lateral*, *orbit* de 90° lento, *crane-down*, *handheld* sutil.
- **Luz**: fonte nomeada ("late-afternoon sun through a kitchen window from camera left, soft bounce from a white wall"), contraste médio-alto, contraluz no vapor ou no pó.
- **Color grade**: pretos profundos, tons de pele naturais, acentos de verde-limão `#BDD42F` em objetos, sem saturação exagerada.
- **Velocidade**: câmera lenta só em planos de produto (pó caindo, shake sendo servido).
- **Som**: design de som (pó caindo, tampa clicando, líquido) + trilha original instrumental gerada pelo Muse (pulsante, moderna, crescendo até o final).
- Estrutura típica de 20s: 4–5 planos de 3–5s, gerados em 2 partes de até 3 planos, com "Hard cut to" entre os planos de cada parte, fechando em pack shot limpo, sem texto. O logo entra na edição.

---

## Cortes e transições: o que pedir ao Muse e o que fazer na edição

| Recurso | Onde fazer | Como |
|---|---|---|
| Jump cut | **Muse** | "Hard cut to" + descrição do novo plano (mesma pessoa e cenário) |
| Troca de cena | **Muse** | "Hard cut to" + novo cenário, mantendo a descrição da persona |
| Match cut no movimento | **Muse** | Descrever o fim da ação no plano A e a continuação no plano B |
| Punch-in (zoom de 110–120% para ênfase) | **Edição** | Na palavra-chave da fala |
| Whip pan, glitch, flash | **Edição**, com moderação | Só em Treino e Cinematográfico. Nunca em UGC |
| Speed ramp | **Edição** | Treino e Cinematográfico |
| Efeito sonoro de "pop" no texto | **Edição** | Opcional, volume baixo |

## Duração e densidade de fala (português)

- Fala natural em PT-BR ≈ **2,5 palavras por segundo**.
- 15s ≈ 30–35 palavras · 20s ≈ 45 · 25s ≈ 55–60 · 30s ≈ 65–70.
- Reserve ~1s sem fala no fim de cada geração, para o Muse não cortar a última palavra.
- A cartela final (1,5–2,5s) é adicionada **depois**, na edição, fora do tempo do Muse.

## Figurino e cenário: regras gerais

- Casa brasileira real de classe média, organizada mas vivida (um pano de prato, uma fruteira, um ímã na geladeira).
- Sem marcas visíveis de terceiros (canecas, eletrodomésticos, roupas).
- Roupa de cores neutras. Um acento verde-limão, verde ou preto é bem-vindo.
- Coqueteleira **preta lisa com bico verde-limão** (sem logo gerado pela IA). Para servir, prefira a **taça de vidro com pé**, assinatura visual das fotos da marca.
