# 03 · Públicos e elenco de personas

## Por que o público está no criativo

No Advantage+ a segmentação é aberta, e quem escolhe o público é o **criativo**. Os 3 primeiros segundos (rosto, cenário, primeira frase e texto na tela) dizem ao algoritmo para quem é o vídeo. Por isso, cada vídeo fala com **um** público só, de forma inconfundível.

## Públicos (em ordem de prioridade para o Future Protein)

| # | Público | Dor ou desejo central | Potencial | Por quê |
|---|---|---|---|---|
| P1 ★ | **Mulheres 40+** (núcleo atual de compradoras) | Energia, força para a vida, não perder massa com a idade, cuidar de si | Base de conversão | Quem já compra. É onde o CAC já é conhecido |
| P2 ★ | **Quem usa canetinhas (GLP-1)** | Come pouco e não bate a meta de proteína; quer cuidar da alimentação durante o tratamento | **Maior aposta para escala com CAC baixo** | Público grande e crescendo rápido no Brasil, com dor urgente e intenção alta. 25 g de proteína em 139 kcal por dose, sem lactose, combina com quem come pouco. Concorrência criativa ainda baixa |
| P3 ★ | **Desconforto com lactose ou caseína** (estufamento, peso, gases com whey) | Quer tomar proteína sem passar mal | **Escala ampla** | Uma parcela grande dos adultos brasileiros tem algum grau de má digestão da lactose. Muita gente desistiu do whey por isso |
| P4 | **Iniciantes de academia que começaram depois dos 35–40** | Insegurança, "já é tarde?", não sabe por onde começar | Alto engajamento | Identificação forte. Combina com a persona aspiracional e alcançável |
| P5 | **Mulher que quer definir** (35–45) | Firmeza, tônus, constância | Médio-alto | Sobrepõe com P1 e P4 |
| P6 | **Quem não gosta do sabor do whey** | Gosto artificial, de "remédio" ou de "terra" | Médio-alto | O sabor é diferencial da marca. Ângulo de curiosidade |
| P7 | **40+ que quer saúde** (homens e mulheres) | Envelhecer com autonomia e disposição | Médio | Mensagem de longevidade |
| P8 | **Veganos e vegetarianos** | Proteína vegetal que seja gostosa e completa | Nicho | Converte bem, mas tem volume limitado. Use 1 vídeo a cada lote de 10 ou mais |

**Recomendação estratégica (resposta à pergunta 23):** manter P1 como base e **abrir P2 (canetinhas) e P3 (desconforto com lactose) como públicos de escala**. Os dois se sobrepõem ao núcleo (mulheres 40+) e o algoritmo encontra mais pessoas parecidas com quem já compra. Os dois têm dor concreta, que vira gancho forte, e o CPM tende a ser menor, porque o criativo atrai públicos amplos e não só "fitness". Em todo lote, pelo menos 50% dos vídeos vão para P1, P2 e P3.

> **Atenção**: as dores da tabela servem para **entender** o público. No anúncio, fale de **fatos do produto** e de preferências, nunca de sintomas nem de efeitos no corpo (`08-compliance`).

## Elenco fixo de personas (IA)

Regras de uso:
- Use **a descrição em inglês palavra por palavra** em todo prompt daquela persona. Isso mantém a consistência entre vídeos.
- Recomendado: gere uma **ficha de personagem** de cada persona uma vez (no Muse Image 2, com frente, 3/4 e perfil) e anexe como **@Image2** sempre que ela aparecer.
- Biotipo padrão: **magra, com pouca musculatura, corpo real** (sem barriga negativa nem músculo marcado), pele com textura real e sem filtro.
- Roupas do dia a dia. Roupa de academia só no formato Treino.
- As personas falam de experiência (sabor, rotina, conforto, praticidade) e **nunca declaram números de resultado**.

| ID | Nome | Idade | Público | Quem é | Voz (para o Muse e para o fallback ElevenLabs) |
|---|---|---|---|---|---|
| REN | **Renata** | 38 | P4, P5, P3 | Analista administrativa, mãe de dois, começou a musculação aos 37. Prática e um pouco tímida, ri de si mesma | Feminina, 30–40 anos, média-grave, calorosa, ritmo natural |
| CLA | **Cláudia** | 44 | P1, P7, P6 | Professora, acorda cedo, quer disposição para o dia todo. Expressiva e bem-humorada | Feminina, 40–50 anos, média, sorridente, articulada |
| PAT | **Patrícia** | 41 | P2 | Gerente comercial, usa canetinha há alguns meses, come bem menos e percebeu que faltava proteína no prato. Direta e honesta | Feminina, 40 anos, média-grave, tom de confidência |
| JUL | **Juliana** | 36 | P3, P6 | Designer, trabalha em home office, desistiu do whey porque nunca combinou com ela. Leve e irônica | Feminina, 30–35 anos, média-aguda, descontraída |
| FER | **Fernanda** | 39 | P8, P6 | Vegetariana há anos, cozinha muito, exigente com sabor | Feminina, 35–40 anos, média, calma e segura |
| LUC | **Luciana** | 47 | P1, P7 | Empresária, entrou na fase da menopausa, preocupada em não perder força. Elegante e objetiva | Feminina, 45–50 anos, grave, segura, pausada |
| RIC | **Ricardo** | 43 | P2, P7 | Contador, usa canetinha, começou caminhada e musculação leve. Simpático, "pai de família" | Masculina, 40–45 anos, média-grave, amigável |
| MAR | **Marcus (fundador, real)** | — | Ângulos de marca e educativos | O fundador real. **Somente com fotos dele como referência (@Image3) e o consentimento dele** | Voz do Muse ou voz clonada no ElevenLabs (com consentimento) |

### Descrições em inglês (copiar exatamente no prompt)

- **REN Renata**: `Renata, a 38-year-old Brazilian woman, slim with little muscle definition, light-brown skin, shoulder-length wavy dark-brown hair often in a loose low ponytail, thin eyebrows, small gold stud earrings, natural makeup, real skin texture with faint smile lines`
- **CLA Cláudia**: `Cláudia, a 44-year-old Brazilian woman, slim and lean with soft arms, fair skin with light freckles, straight chin-length chestnut bob haircut, expressive eyes, light-pink lipstick, delicate silver necklace, visible fine lines around the eyes`
- **PAT Patrícia**: `Patrícia, a 41-year-old Brazilian woman who recently lost weight, slim frame, medium-tan skin, long straight black hair with a middle part, minimal makeup, small hoop earrings, warm, hopeful eyes`
- **JUL Juliana**: `Juliana, a 36-year-old Brazilian woman, slim with a slender build, olive skin, curly dark hair tied in a high messy bun, round tortoiseshell glasses, no makeup, a cream chunky-knit crew-neck pullover sweater, closed, no cardigan`
- **FER Fernanda**: `Fernanda, a 39-year-old Brazilian woman, slim and slender, warm brown skin, short natural curly black hair, small nose ring, linen shirt, calm confident expression`
- **LUC Luciana**: `Luciana, a 47-year-old Brazilian woman, slim with little muscle tone, fair skin, straight shoulder-length honey-blonde hair with subtle gray roots, pearl earrings, light makeup, visible expression lines, elegant posture`
- **RIC Ricardo**: `Ricardo, a 43-year-old Brazilian man, average build who recently lost weight, slightly loose polo shirt, light-brown skin, short dark hair graying at the temples, trimmed stubble, friendly face with laugh lines`
- **MAR Marcus**: `the man in @Image3, exactly as he appears in the reference` (sempre com foto real anexada)

## Cenários-base por persona (casa real brasileira, classe média)

- **Renata**: cozinha americana de apartamento, bancada de granito clara, armários brancos, luz da janela. Carro (estacionamento da academia).
- **Cláudia**: cozinha com azulejo antigo e plantas na janela, sala de aula vazia no fim do dia, varanda com rede.
- **Patrícia**: closet ou quarto com espelho, mesa de escritório, cozinha moderna escura.
- **Juliana**: home office com notebook e plantas, sofá com manta, cozinha pequena colorida.
- **Fernanda**: cozinha cheia de potes de vidro, temperos e frutas, feira livre.
- **Luciana**: sala clara e elegante, banheiro de mármore (rotina da manhã), caminhada no parque.
- **Ricardo**: cozinha simples com mesa de madeira, calçadão de praça, carro.
