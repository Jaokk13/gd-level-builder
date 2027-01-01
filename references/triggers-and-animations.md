# Triggers & Animações — Guia Prático GD 2.2 (Padrão Mythic / Legendary)

> Referência técnica de triggers, easings, loops, parallax e animação ambiental para o Geometry Dash 2.2. Todas as chaves raw e enums abaixo foram verificados contra `gd.docs/level-object.md`, `geode-sdk/bindings/include/Geode/Enums.hpp` e amostras reais extraídas dos níveis Mythic *Aperture* (`116284799`) e *WANNACRY* (`110774330`).

---

## 1. Arquitetura de Grupos & Organização de Triggers

Antes de criar qualquer animação ou trigger, aloque faixas fixas de **Group IDs (`57` nos objetos, `51` como alvo, `71` como centro/referência)** para evitar colisões entre sistemas:

| Faixa de Group ID | Finalidade | Observações |
| :---: | :--- | :--- |
| **`1 – 99`** | **Gameplay & Movimento** | Plataformas móveis, portas, obstáculos, blocos sincronizados |
| **`100 – 199`** | **Parallax, BG & Câmera** | Âncora `Lock Player X` (`100`), camadas parallax (`101–104`), alvos de `Static Camera` |
| **`200 – 299`** | **Props Animados & Pivôs (`71`)** | Bandeiras, lustres, engrenagens, pivôs únicos de `Rotate`/`Scale` |
| **`300 – 399`** | **Spawn Loops** | Loops recorrentes (`1268` recursivo) de cintilação, oscilação e pulsos |
| **`400 – 499`** | **Toggles de Cena & LDM** | Ligar/desligar salas inteiras (`1049`) e elementos pesados |
| **`500+`** | **Transições & Efeitos Complexos** | Cutscenes, boss fights, keyframes, Area Triggers |

### Convenção de Posicionamento no Editor
- **Setup global (`x = 0, y = -60 .. -240`):** Color Triggers (`899`), Camera Triggers iniciais (`1913`/`1916`/`1914`), Follow Triggers de parallax (`1347`), `Alpha 0` para marcadores invisíveis (`1007`) e o `Spawn Trigger` (`1268`) que dispara loops iniciais — todos escondidos abaixo do chão (`y < 0`), fora do viewport.
- **Triggers de seção:** alinhados exatamente no `x` onde o efeito deve começar (ou `120–350 units` antes se for entrada de plataforma de gameplay).
- **Grupos acionados por Spawn (`Spawn-Triggered`):** empilhados de forma limpa em `x = -120 .. -30, y = -60 .. -300`, todos marcados com **`62,1` (`Spawn Triggered`) + `87,1` (`Multi-Trigger`)**.

> **REGRA CRÍTICA — Center Groups (`key 71`):** Qualquer grupo referenciado como pivô/centro em **`Rotate (1346)`**, **`Scale (2067)`** ou alvo de **`Static Camera (1914)`** DEVE conter **EXATAMENTE 1 objeto** (por exemplo, um marcador `1764` ocultado via `Alpha Trigger 1007` com `35,0`). Colocar 2 ou mais objetos no mesmo grupo `71` quebra o centro de rotação/escala ou trava a câmera no ponto errado!

---

## 2. Tabela Oficial de `EasingType` (`key 30`) e `Easing Rate` (`key 85`)

Enum oficial extraído de `Geode/Enums.hpp` (`enum class EasingType`):

| Valor (`key 30`) | Nome Oficial (`EasingType`) | Perfil de Movimento | Melhor Uso Prático |
| :---: | :--- | :--- | :--- |
| **`0`** | `None` (Linear) | Velocidade constante | Parallax contínuo, esteiras, rotação infinita de engrenagens |
| **`1`** | `EaseInOut` | Acelera e desacelera suavemente | Zooms/offsets de câmera, elevadores, transições suaves |
| **`2`** | `EaseIn` | Começa devagar, termina rápido | Quedas, objetos saindo de cena, preparação de impacto |
| **`3`** | `EaseOut` | Começa rápido, freia suave | Entradas de plataformas, pop-ups legíveis |
| **`4`** | `ElasticInOut` | Efeito mola na entrada e saída | Efeitos cartoon/exagerados (usar com moderação) |
| **`5`** | `ElasticIn` | Recuo elástico antes de disparar | Antecipação dramática |
| **`6`** | `ElasticOut` | Chega passando e vibra como elástico | Cartoons, molas, efeitos de surpresa |
| **`7`** | `BounceInOut` | Quica no início e no fim | Objetos elásticos estilizados |
| **`8`** | `BounceIn` | Quiques crecendo antes do movimento | Efeitos lúdicos raros |
| **`9`** | `BounceOut` | Quica no destino como bola | Blocos caindo no chão com peso divertido |
| **`10`** | `ExponentialInOut` | Curva muito rápida no meio, suave nas pontas | Cortes de câmera cinematográficos dramáticos |
| **`11`** | `ExponentialIn` | Arrancada explosiva no final | Fechamento de portas/cortinas |
| **`12`** | `ExponentialOut` | **Entrada rápida + parada ultra suave** | **Entradas no beat, drops, UI e plataformas rápidas** |
| **`13`** | `SineInOut` | **Senoidal contínua orgânica** | **Loops de flutuação, bandeiras balançando, respiração** |
| **`14`** | `SineIn` | Aceleração trigonométrica sutil | Início suave de movimento natural |
| **`15`** | `SineOut` | Desaceleração trigonométrica sutil | Pouso orgânico suave |
| **`16`** | `BackInOut` | Recua levemente e passa antes de parar | Animações estilizadas eUI expressiva |
| **`17`** | `BackIn` | Puxa para trás antes de sair | Preparação de ataque/salto de chefe |
| **`18`** | `BackOut` | **Passa ligeiramente e encaixa** | **Pop-in com "peso" para ícones, vitrais e decorações** |

- **`key 85` (`Easing Rate`):** controla a agressividade da curva em `EaseIn`/`EaseOut`/`EaseInOut` (padrão `2.0`; valores maiores como `3.0–5.0` deixam a curva mais fechada e impactante).

---

## 3. Referência Raw Completa dos Triggers Principais (Chaves Verificadas)

No formato raw (`key,value,...;`), lembre-se: **`1`** = Object ID, **`2`** = X, **`3`** = Y, **`57`** = grupos aos quais o próprio trigger pertence (ex.: `57,300`), **`62,1`** = Spawn Triggered, **`87,1`** = Multi-Trigger, **`36,1`** = flag interna de trigger.

| Trigger | ID | Chaves Principais Verificadas | Exemplo `raw` Mínimo |
| :--- | :---: | :--- | :--- |
| **Move Trigger** | `901` | `51` Target Group · `28` Offset X (units) · `29` Offset Y (units) · `10` Duration (s) · `30` Easing · `85` Easing Rate · `58` Lock Player X (`1`) · `59` Lock Player Y (`1`) · `100` Use Target (`1`) · `71` Target Pos Group · `101` Target Mode (`1`=X, `2`=Y) | `1,901,2,300,3,-60,36,1,51,10,28,0,29,60,10,0.4,30,12,85,2` |
| **Pulse Trigger** | `1006` | `51` Target Channel ou Group · `52` Target Type (`0`=Color Channel, `1`=Group ID) · `7/8/9` RGB · `45` Fade In (s) · `46` Hold (s) · `47` Fade Out (s) · `48` Pulse Mode (`0`=Color, `1`=HSV) · `49` HSV (`{h}a{s}a{v}a{s_chk}a{v_chk}`) · `65` Main Only · `66` Detail Only · `86` Exclusive | `1,1006,2,600,3,-60,36,1,51,11,52,0,7,255,8,150,9,40,45,0.08,46,0.05,47,0.25` |
| **Color Trigger** | `899` | `23` Target Color Channel (`1000`=BG, `1001`=Ground 1, `1002`=Line, `1004`=Obj, `1–999`=custom) · `7/8/9` RGB · `10` Duration · `17` Blending (`1`) · `35` Opacity · `50` Copy Color ID · `60` Copy Opacity | `1,899,2,0,3,-60,36,1,23,11,7,115,8,42,9,8,10,0,17,1,35,1` |
| **Alpha Trigger** | `1007` | `51` Target Group · `10` Duration · `35` Opacity (`0.0–1.0`) | `1,1007,2,0,3,-90,36,1,51,200,10,0,35,0` |
| **Toggle Trigger** | `1049` | `51` Target Group · `56` Activate Group (`1`=ON, `0` ou omitido=OFF) | `1,1049,2,2400,3,-60,36,1,51,401,56,0` |
| **Rotate Trigger** | `1346` | `51` Target Group · `71` Center Group (**1 objeto!**) · `68` Degrees · `69` Times 360 · `70` Lock Object Rotation (`1`=orbita sem girar sprite) · `10` Duration · `30` Easing · `85` Easing Rate | `1,1346,2,0,3,-120,36,1,51,201,71,202,68,360,69,10,10,20,30,0` |
| **Scale Trigger (2.2)** | `2067` | `51` Target Group · `71` Center Group (**1 objeto!**) · `150` Scale X · `151` Scale Y · `10` Duration · `30` Easing · `85` Easing Rate | `1,2067,2,600,3,-90,36,1,51,203,71,204,150,1.08,151,0.92,10,0.12,30,12,85,2` |
| **Follow Trigger** | `1347` | `51` Target Group · `71` Follow Group · `72` X Mod · `73` Y Mod · `10` Duration | `1,1347,2,0,3,-150,36,1,51,101,71,100,72,0.85,73,0,10,999` |
| **Spawn Trigger** | `1268` | `51` Target Group · `63` Spawn Delay (s) · *(triggers dentro do grupo precisam de `57,<g>,62,1,87,1`)* | `1,1268,2,0,3,-180,36,1,51,300,63,0` |
| **Stop Trigger** | `1616` | `51` Target Group (interrompe triggers e loops ativos desse grupo) | `1,1616,2,2400,3,-90,36,1,51,300` |
| **Shake Trigger** | `1520` | `75` Strength · `84` Interval · `10` Duration | `1,1520,2,600,3,-120,36,1,75,0.5,84,0.03,10,0.22` |
| **Animate Trigger** | `1585` | `51` Target Group · `76` Animation ID (estado de criaturas/monstros animados) | `1,1585,2,900,3,-60,36,1,51,210,76,0` |
| **Zoom Camera (2.2)** | `1913` | `371` Zoom factor · `10` Duration · `30` Easing · `85` Easing Rate | `1,1913,2,0,3,-210,36,1,371,0.8,10,0.6,30,1,85,2` |
| **Static Camera (2.2)** | `1914` | `71` Target Group (**1 objeto!**) · `10` Duration · `30` Easing · `85` Easing Rate · `101` Axis (`1`=X, `2`=Y) | `1,1914,2,1200,3,-210,36,1,71,105,10,0.8,30,1,85,2` |
| **Offset Camera (2.2)** | `1916` | `28` Offset X · `29` Offset Y · `10` Duration · `30` Easing · `85` Easing Rate · `101` Axis (`1`=X, `2`=Y) · *(NÃO use `1915` — é `No Enter Effect`!)* | `1,1916,2,0,3,-240,36,1,28,0,29,60,10,0.6,30,1,85,2` |

### Keyframe Animation (GD 2.2 — `3032` + `3033`)
Tática muito usada em *WANNACRY* (**871** ocorrências de `3033`) para animações articuladas complexas sem criar centenas de `Move Triggers` soltos:
- **`3032` (Keyframe Object):** define poses em sequência compartilhando um Keyframe Group `57`, ordenadas pelo índice **`374`**, duração **`10`**, easing **`30`/`85`** e loop **`524,1`**.
- **`3033` (Keyframe Animation Trigger):** dispara a animação (`51` Target Group do rig/arte, `76` Animation/Keyframe Group ID, `520`/`521` modificadores de posição/escala).

### Area Triggers (GD 2.2 — `3006` a `3010`)
Animação ambiental automática por proximidade do player/centro (sem precisar programar um trigger por objeto):
- **`3006` Area Move**, **`3007` Area Rotate**, **`3008` Area Scale**, **`3009` Area Fade**, **`3010` Area Tint**.
- Chaves principais observadas em *Aperture* e *WANNACRY*: `51` Target Group, `71` Center/Reference Group, `222` Length/Radius, `10` Duration e `49` HSV (no `3010` Area Tint — ex.: `0a1a-0.45a0a1` para escurecer blocos distantes suavemente!).

---

## 4. Receitas Prontas de Animação (Strings `raw` Copiáveis)

### Receita 1 — Animação Nativa Orgânica (Anti-Clone Robótico)
Em props animados como fogo (`920`, `923`, `924`), fumaça (`2041`, `2042`) e brilhos giratórios (`1019–1021`), **SEMPRE** ative **`106,1` (`Randomize Start`)** e varie **`107` (`Animation Speed`)** entre `0.85` e `1.25` para que todas as tochas não queimem exatamente no mesmo frame. Em serras, engrenagens e halos giratórios, use **`97` (`Custom Rotation Speed`)** (em graus/s; `98,1` congela a rotação quando desejado):

```text
1,924,2,375,3,118,21,7,22,8,24,3,25,15,64,1,67,1,106,1,107,0.92;
1,923,2,375,3,122,21,8,22,7,24,3,25,16,64,1,67,1,106,1,107,1.14;
1,1020,2,525,3,150,21,12,24,5,25,2,64,1,67,1,97,45;
```

### Receita 2 — Spawn Loop de Cintilação de Tocha / Luz Viva (Torch Flicker)
Usa o **Grupo `300`** com um `Pulse Trigger` (`1006`) suave no canal quente das tochas (`11`) + um `Spawn Trigger` (`1268`) recursivo. Iniciado em `x = 0` e encerrado limpo com `Stop Trigger` (`1616`) ao sair da área:

```text
1,1268,2,0,3,-180,36,1,51,300,63,0;
1,1006,2,-60,3,-90,36,1,57,300,62,1,87,1,51,11,52,0,7,145,8,62,9,14,45,0.12,46,0.05,47,0.22;
1,1268,2,-60,3,-120,36,1,57,300,62,1,87,1,51,300,63,0.42;
1,1616,2,2400,3,-90,36,1,51,300;
```

### Receita 3 — Oscilação / Flutuação Orgânica (Bandeiras, Lustres, Plataformas)
Loop no **Grupo `301`** alternando subidas e descidas com `Easing 13` (`SineInOut`) — ou rotação de pêndulo (`1346`) ao redor de um **pivô único (`71,202`)** no topo do mastro:

```text
# Flutuação vertical (Grupo 205, loop 301)
1,1268,2,0,3,-210,36,1,51,301,63,0;
1,901,2,-90,3,-90,36,1,57,301,62,1,87,1,51,205,28,0,29,12,10,0.8,30,13;
1,1268,2,-90,3,-120,36,1,57,301,62,1,87,1,51,302,63,0.8;
1,901,2,-120,3,-90,36,1,57,302,62,1,87,1,51,205,28,0,29,-12,10,0.8,30,13;
1,1268,2,-120,3,-150,36,1,57,302,62,1,87,1,51,301,63,0.8;

# Alternativa pêndulo/bandeira (pivô único no Grupo 202!)
1,1346,2,-90,3,-180,36,1,57,301,62,1,87,1,51,201,71,202,68,6,10,0.8,30,13;
1,1346,2,-120,3,-180,36,1,57,302,62,1,87,1,51,201,71,202,68,-6,10,0.8,30,13;
```

### Receita 4 — Parallax Multi-Camada Real (Céu, Torres e Foreground 3D)
1 objeto âncora invisível no **Grupo `100`** seguindo o player no eixo X (`901` com `58,1`), acompanhado por `Follow Triggers` (`1347`) em `x = 0`:
- **Céu / Lua (`-5` B5, Grupo `101`):** `72,0.85,73,0` (move quase junto da câmera → parece muito distante).
- **Torres Distantes (`-3` B4, Grupo `102`):** `72,0.55,73,0`.
- **Mid-ground (`-1` B3, Grupo `103`):** `72,0.25,73,0`.
- **Foreground Silhuetas (`9` T3, Grupo `104`):** `72,-0.25,73,0` (move ao contrário → sensação forte de velocidade e proximidade!).

```text
# Âncora invisível (Grupo 100) + Alpha 0 + Lock Player X + Follows
1,1764,2,0,3,0,57,100,64,1,67,1;
1,1007,2,0,3,-60,36,1,51,100,10,0,35,0;
1,901,2,0,3,-90,36,1,51,100,28,0,29,0,10,999,58,1;
1,1347,2,0,3,-120,36,1,51,101,71,100,72,0.85,73,0,10,999;
1,1347,2,0,3,-150,36,1,51,102,71,100,72,0.55,73,0,10,999;
1,1347,2,0,3,-180,36,1,51,103,71,100,72,0.25,73,0,10,999;
1,1347,2,0,3,-210,36,1,51,104,71,100,72,-0.25,73,0,10,999;
```

*(Obrigatório: adicione `64,1,67,1` em TODOS os objetos dos grupos parallax e estenda o tiling horizontal o suficiente para a camada nunca acabar durante o percurso!)*

### Receita 5 — Sync Musical & Entradas de Impacto
Combine slide-in legível de plataforma (`30,12` ExponentialOut) + pulso no beat (`1006`) + micro-shake (`1520`) + squash/stretch (`2067`):

```text
# Plataforma Grupo 10 chega 0.35s-0.50s ANTES do pulo do player!
1,901,2,420,3,-60,36,1,51,10,28,0,29,90,10,0.35,30,12,85,2;
1,1006,2,600,3,-60,36,1,51,12,52,0,7,180,8,120,9,45,45,0.03,46,0.04,47,0.22;
1,1520,2,600,3,-90,36,1,75,0.5,84,0.03,10,0.22;
1,2067,2,600,3,-120,36,1,51,203,71,204,150,1.08,151,0.92,10,0.1,30,12,85,2;
1,2067,2,660,3,-120,36,1,51,203,71,204,150,1.0,151,1.0,10,0.18,30,18,85,2;
```

### Receita 6 — Troca de Cena & Otimização com `Toggle (1049)`
Técnica padrão de *Change of Scene* e *The Towerverse*: desligue cenas/salas que já ficaram para trás (`56,0`) e ligue a próxima cena (`56,1`) antes de entrar no viewport, junto com `Stop (1616)` nos loops antigos:

```text
1,1049,2,2400,3,-60,36,1,51,401,56,0;
1,1616,2,2400,3,-90,36,1,51,300;
1,1049,2,2400,3,-120,36,1,51,402,56,1;
```

---

## 5. Checklist & Armadilhas Críticas

- [ ] **Leitura justa (Sightreading):** Qualquer plataforma/obstáculo móvel atinge sua posição final pelo menos **`0.35–0.50 s` (~120–200 units)** antes do player precisar pular nela — e foi **validado com `gd_test`**.
- [ ] **Spawn Loops corretos:** **100%** dos triggers dentro de um loop possuem **`62,1,87,1`** (`Spawn Triggered` + `Multi-Trigger`) e um **`Stop (1616)`** ao sair da zona.
- [ ] **Pivô único (`71`):** Todo grupo usado como centro em `Rotate (1346)`, `Scale (2067)` ou alvo de `Static Camera (1914)` possui **exatamente 1 objeto**.
- [ ] **Zero animação robótica:** Fogos (`920`/`923`/`924`), fumaças (`2041`/`2042`) e brilhos possuem **`106,1`** (`Randomize Start`) e velocidades (`107`) ligeiramente variadas.
- [ ] **Parallax sem corte:** Camadas parallax têm **`64,1,67,1`**, `scale <= 4.0` e tiling amplo para nunca acabarem nem sofrerem culling.
- [ ] **Otimização:** Salas passadas são desligadas via **`Toggle (1049)` (`56,0`)** e `Offset Camera` usa **`1916`** (nunca `1915`).
