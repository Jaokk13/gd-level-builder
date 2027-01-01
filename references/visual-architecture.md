# Arquitetura Visual em Geometry Dash — Guia de Engenharia

> Referência técnica para construção de níveis com padrão visual **Epic / Legendary / Mythic**, fundamentada em análise empírica de **12 níveis de referência** (*The Towerverse*, *Astralith*, *Aperture*, *Rage Quit*, *WANNACRY*, *BER ZER KER*, *CITYFADE*, *And Ever*, *Coaster Mountain*, *CastleMania*, *Change of Scene* e *White Space* — **1.428.564 objetos analisados** em `mythic_analysis.json`).
>
> Este documento resolve de forma determinística os **6 modos de falha estruturais** mais comuns em níveis construídos por IA.

---

## 1. Princípio "O que o Player Realmente Enxerga" (Camera-First Framing & Viewport Budgeting)

O erro nº 1 ao construir no editor do Geometry Dash é compor a cena usando a visualização afastada do editor (*zoomed-out editor view*) e assumir que o jogador verá a composição inteira. O jogador **nunca** vê o mapa inteiro — ele vê apenas uma janela estrita de câmera.

### 1.1 Matemática Exata do Viewport (16:9)

No Geometry Dash, `1 bloco = 30 units` (centros da grade em `15, 45, 75...`). Em tela padrão **16:9** com `zoom = 1.0`:

| Parâmetro | Valor em Units | Valor em Blocos (`÷ 30`) |
| --- | --- | --- |
| **Largura visível (`zoom = 1.0`)** | **~570 units** | **~19,0 blocos** |
| **Altura visível (`zoom = 1.0`)** | **~320 units** | **~10,67 blocos** |
| **Faixa vertical útil do Cube no chão (`y = 0`)** | **`y = 0 .. 295`** | **~9,8 blocos acima do chão** |
| **Zona cega padrão (sem trigger de câmera)** | **`y > 310`** | **100% invisível em gameplay normal** |

Para qualquer zoom `Z` aplicado pelo **Zoom Camera Trigger (`1913`)**:

```text
Largura_visivel(Z) ≈ 570 / Z   (≈ 19.0 / Z blocos)
Altura_visivel(Z)  ≈ 320 / Z   (≈ 10.67 / Z blocos)
```

| Zoom (`1913`) | Largura Visível | Altura Visível | Uso Típico |
| --- | --- | --- | --- |
| `1.25` | ~456 units (~15,2 blocos) | ~256 units (~8,5 blocos) | Claustrofobia, foco íntimo, corredores fechados |
| `1.00` | ~570 units (~19,0 blocos) | ~320 units (~10,7 blocos) | Gameplay padrão Classic |
| `0.80` | ~712 units (~23,8 blocos) | ~400 units (~13,3 blocos) | Arquitetura média, vitrais e arcos altos |
| `0.65` | ~877 units (~29,2 blocos) | ~492 units (~16,4 blocos) | Catedrais, vistas panorâmicas, bosses monumentais |

### 1.2 Armadilha da "Arquitetura Invisível"

Em gameplay padrão de Cube sobre o chão (`y = 0`, primeira fileira com centro em `y = 15`), o piso e a margem inferior consomem a base da tela, deixando visível apenas a banda **`y = 0 .. 295`**.

- **Consequência fatal:** Luas, estrelas, topos de torres, telhados góticos ou lustres colocados em `y = 380 .. 440` ficam **completamente fora da tela** durante o playtest normal.
- **Solução binária obrigatória:** Para cada elemento focal alto, você DEVE escolher explicitamente um dos dois caminhos:
  1. **Compactar a composição** para caber integralmente dentro de **`y = 0 .. 290`** (ex.: lua em `y = 225`, topo de arco em `y = 270`); **OU**
  2. **Programar a câmera explicitamente** com os triggers do GD 2.2 (amplamente usados no corpus analisado: **`1913`** aparece **497 vezes** e **`1914`** aparece **270 vezes** nos 12 níveis):
     - **`1913` (Zoom Camera Trigger):** reduz o zoom (ex.: `0.70–0.85`) para ampliar a altura visível.
     - **`1916` (Offset Camera Trigger):** desloca a câmera para cima (`offset_y > 0`, ex.: `+60` a `+120` units) para revelar céu/torres mantendo o zoom legível. *(Atenção: `1915` é `No Enter Effect Trigger`, NÃO Offset Camera!)*
     - **`1914` (Static Camera Trigger):** trava a câmera em um Target Group para salas arquiteturais, apresentações de cenário ou chefes.

### 1.3 Regra de Ouro: Camera Plan Antes do Primeiro Bloco

**NUNCA** posicione o primeiro bloco de decoração antes de definir um **Camera Plan** por seção/beat:

```markdown
| Seção / Beat | Faixa X (units) | Zoom (`1913`) | Offset Y (`1916`) | Banda Y Visível | Ponto Focal Principal |
| --- | --- | --- | --- | --- | --- |
| Intro (0–4s) | 0 .. 1200 | 0.80 | +50 | y = 0 .. 420 | Portal + lua em y=330 |
| Drop A (4–12s) | 1200 .. 3800 | 1.00 | 0 | y = 0 .. 295 | Arcos compactos (topo y=270) |
```

- **Validação obrigatória:** O enquadramento só é considerado aprovado após inspeção em **Playtest real** ou visualização simulando o recorte exato do viewport (`570/Z × 320/Z`). A visão afastada do editor serve apenas para checar continuidade macro, jamais composição final.

---

## 2. Anti-Culling & Persistência no Save & Play

Objetos que aparecem perfeitamente no editor, mas **piscam, desaparecem antes de sair da tela ou somem metade do caminho no Save & Play**, decorrem de duas mecânicas internas do motor do GD.

### 2.1 Causa Raiz #1 — Fade / Enter Automáticos nas Bordas da Tela

Por padrão, o GD aplica efeitos de entrada (*Enter*) e transparência progressiva (*Fade*) em qualquer objeto próximo às margens esquerda e direita do viewport. Em paredes contínuas, céus, feixes de luz e arquitetura modular, isso faz blocos "derreterem" antes de deixarem a tela.

**Evidência empírica nos níveis de referência (`mythic_analysis.json`):**

| Nível | Tier | Total de Objetos | `Don't Fade` (`64,1`) | `Don't Enter` (`67,1`) |
| --- | --- | ---: | ---: | ---: |
| *Change of Scene* | Epic | 69.191 | **99,9%** | **99,9%** |
| *And Ever* | Legendary | 29.852 | **99,7%** | **99,7%** |
| *Astralith* | Mythic | 163.526 | **96,8%** | **94,4%** |
| *CastleMania* | Epic | 415.722 | **92,7%** | **67,1%** |
| *White Space* | Epic | 246.582 | **84,5%** | **77,4%** |
| *CITYFADE* | Mythic | 138.399 | **72,4%** | **72,4%** |

*(Nota: exceções baixas como *The Towerverse* `1,2%` e *Coaster Mountain* `0,2%` são níveis **Platformer** controlados por câmeras estáticas/salas, onde o scroll horizontal contínuo não dispara o enter/fade clássico da mesma forma. Em qualquer nível Classic ou cena contínua, `Don't Fade` + `Don't Enter` é obrigatório.)*

### 2.2 Causa Raiz #2 — Frustum Culling por Pivô/Bounding Base (O Perigo da Escala Extrema)

O frustum culling do GD decide se um objeto deve ser desenhado avaliando a posição do **pivô (centro)** e a caixa delimitadora base do objeto — **não** expandindo adequadamente a margem de culling para objetos drasticamente esticados.

- **Exemplo clássico de falha:** Um único bloco `211` com `scale_x = 20` mede `600 units` de largura (mais largo que a tela inteira!), mas tem um único pivô no centro. Assim que esse pivô cruza a margem lateral da câmera, **toda a parede desaparece instantaneamente (*pop-out*)** enquanto metade dela ainda está no meio da tela.
- **Evidência empírica (`scale_gt4_pct` em `mythic_analysis.json`):**
  - *CastleMania* (415.722 objs): apenas **0,8%** dos objetos possuem escala `> 4` (e apenas **1,6%** `> 2`). Praticamente toda a arquitetura de castelo é tesselada em peças compactas.
  - *Coaster Mountain* (70.502 objs): apenas **1,6%** com escala `> 4`.
  - *CITYFADE* (138.399 objs): apenas **4,2%** com escala `> 4`.
  - *White Space* (246.582 objs): apenas **4,8%** com escala `> 4`.

### 2.3 Regras Inegociáveis de Persistência

1. **Teto rígido de escala estrutural:** **NUNCA** estique paredes, fundos, pisos ou placas estruturais acima de **`scale_x <= 4.0` e `scale_y <= 4.0`** (faixa ideal: **`1.0 .. 3.0`**). Exceções só são toleradas em overlays travados ao eixo X da câmera (*Lock to Player X* via Move Trigger `901`), cujo pivô permanece sempre centralizado na tela.
2. **Tiling modular:** Construa superfícies largas em **chunks modulares de 1 a 4 blocos** (`30` a `120 units` por módulo). Além de eliminar o pop-out, o tiling permite variar matiz, desgaste e textura entre módulos.
3. **Flags obrigatórias de objeto:**
   - **Todos os objetos de fundo, arquitetura, iluminação e props cênicos:** anexar **SEMPRE** `64,1,67,1` (`"props": {"64": 1, "67": 1}`).
   - **Gameplay e decoração persistente:** anexar no mínimo **`64,1`** (e preferencialmente **`64,1,67,1`** para visual limpo sem pop-in lateral).

---

## 3. Estratificação Rígida de Camadas (Z-Layer `24`, Z-Order `25` & Spritesheet Batching)

Níveis profissionais **não** empilham tudo em 1 ou 2 camadas. No corpus analisado, todos os níveis Mythic/Legendary/Epic distribuem seus objetos sistematicamente ao longo de **7 a 9 Z-Layers ativos** (convenção exata do GD 2.2: `-5`=B5, `-3`=B4, `-1`=B3, `1`=B2, `3`=B1, `5`=T1, `7`=T2, `9`=T3, `11`=T4):

| Nível | `-5` (B5) | `-3` (B4) | `-1` (B3) | `1` (B2) | `3` (B1) | `5` (T1) | `7` (T2) | `9` (T3) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| *Astralith* | — | 13.075 | 20.839 | 23.143 | 15.345 | **23.447** | 19.148 | 14.968 |
| *CITYFADE* | 5.995 | 11.002 | 19.816 | 12.216 | 23.242 | **30.080** | 14.004 | 2.729 |
| *Aperture* | 8.975 | 8.062 | 6.153 | 12.023 | **16.705** | 9.950 | 4.522 | 4.621 |
| *CastleMania* | — | 29.053 | 43.299 | 42.068 | 63.637 | **81.814** | 53.520 | 38.653 |
| *Change of Scene* | — | 4.136 | 5.860 | 6.167 | 12.075 | **13.054** | 6.591 | 6.125 |
| *And Ever* | — | 524 | 935 | 2.961 | 4.371 | **9.937** | 3.642 | 2.515 |

Observe o padrão consistente: o pico absoluto de densidade ocorre quase sempre em **`Z = 5` (T1)** e **`Z = 3` (B1)** (legibilidade do gameplay, outlines e iluminação ao redor do player), sustentado por fundo profundo (`-5..-1`) e enquadramento em foreground (`7..9`).

### 3.1 Contrato de Tiers de Z-Layer (`key 24` — Convenção Exata GD 2.2)

Adote este contrato fixo em todos os projetos:

| `key 24` | Nome no Editor | Papel Arquitetural | Exemplos de Objetos |
| :---: | :---: | :--- | :--- |
| **`-5`** | **B5** | Céu profundo & horizonte distante | Gradientes de céu, lua/sol, nuvens distantes, montanhas de parallax lento |
| **`-3`** | **B4** | Silhuetas distantes & névoa de fundo | Torres secundárias, skyline distante, neblina atmosférica (`1888`/`1011`) |
| **`-1`** | **B3** | Mid-ground arquitetural traseiro | Paredes de fundo (`211`), pilares traseiros, janelas/vitrais, arcos de fundo |
| **`1`** | **B2** | Detalhes traseiros & preenchimentos internos | Sombras de contato, camadas secundárias de arquitetura, detalhes atrás do gameplay |
| **`3`** | **B1** | Plano principal logo atrás do player | **`FireSheet_01` (`920`/`923`/`924`)**, tochas, estandartes, preenchimentos internos de blocos de gameplay |
| **`5`** | **T1** | **Logo à frente do player — legibilidade soberana** | Outlines sólidos (`507`, `579`, `508`, `1767`), hazards, trim de blocos e iluminação volumétrica sutil (`1888` em Blending) |
| **`7` / `9`** | **T2 / T3** | Foreground cinematográfico & atmosfera | Partículas atmosféricas (`3802`, `2065`), feixes frontais, silhuetas escuras de primeiro plano e molduras de parallax rápido (`> 1.0x`) |
| **`11`** | **T4** | Frente absoluta | Vinhetas, UI diegética extrema e flashes de corte de tela inteira |

### 3.2 Armadilha Crítica: Cross-Spritesheet Draw-Order (Por que Chamas Somem Atrás da Parede)

O motor de renderização do Geometry Dash agrupa draw calls por **Z-Layer (`key 24`)** e, **dentro do mesmo Z-Layer**, faz *batching* por **spritesheet/atlas** (`GJ_GameSheet`, `GJ_GameSheet02`, `GJ_GameSheetGlow`, `FireSheet_01`, `PixelSheet_01`, partículas customizadas).

- **O Bug Invisível:** Se você coloca uma parede de pedra (`211`, atlas principal) e uma chama animada (`920`, `923` ou `924`, atlas **`FireSheet_01`**) no **MESMO Z-Layer** (por exemplo, ambos em `24 = -1` B3), a chama pode renderizar **ATRÁS** da parede **mesmo que você defina `Z-Order (25) = +50` na chama e `25 = -50` na parede**! O mesmo vale para partículas e pixel sprites misturados com blocos sólidos no mesmo Z-Layer.
- **Regra Rígida Anti-Batching Trap:**
  1. **NUNCA** confie em `Z-Order (25)` para resolver profundidade entre objetos de **spritesheets diferentes** (blocos vs. fogo animado vs. partículas vs. pixel art).
  2. Separe **SEMPRE** props de spritesheets diferentes em **Z-Layers (`24`) estritamente distintos** — ex.: paredes de pedra em `24 = -1` (B3); suportes e chamas `FireSheet_01` em `24 = 3` (B1); halos de luz em `24 = 5` (T1).
  3. Use **`Z-Order (25)`** apenas para micro-ordenação determinística **dentro do mesmo Z-Layer e da mesma spritesheet** (ex.: fundo `211` em `25 = -10`, textura interna em `25 = 0`, trim `1767` em `25 = +10`).

---

## 4. Ligação de Materiais sem Emendas & Silhuetas Ricas (Anti-Bloco Chapado)

Um nível com aparência amadora ("bloco chapado / MS Paint") surge quando superfícies `211` são apenas encostadas umas nas outras sem moldura, sem transição de material e sem quebra de silhueta.

Os dados globais do corpus (`global_top30_deco` nos 12 níveis) comprovam que `211` (*Colored Inner Square*, #1 com **109.430** ocorrências) é apenas a **massa interna** — o visual profissional vem dos objetos de **borda, chanfro, curva e micro-detalhe** que dominam imediatamente atrás dele:

| Rank Global | Object ID | Nome | Ocorrências (12 níveis) | Papel na Arquitetura |
| :---: | :---: | :--- | ---: | :--- |
| **#2** | `507` | *3DL Top Middle* | **67.074** | Contorno principal e volume 3D de blocos |
| **#3** | `1767` | *Tiny Rectangle* | **61.802** | Filetes, cornijas, chanfros, molduras e trims |
| **#4** | `579` | *Colored 3DL Top Middle* | **55.357** | Contorno colorido de blocos e profundidade |
| **#5** | `508` | *3DL Half Top Middle* | **41.632** | Segmentos curtos de moldura e acabamento |
| **#10** | `1837` | *Large Quarter Circle* | **26.587** | Arcos, cúpulas, curvas orgânicas e cantos |
| **#11** | `917` | *One-Sixteenth Colored Block* | **26.342** | Micro-reentrâncias, ameias, dentes, pixel detail |
| **#12** | `694` | *Decorative Colored Wide Slope* | **24.858** | Rampas 2:1, telhados, rochas e contrafortes |
| **#14** | `1753` | *Thin Line* | **19.458** | Linhas de junção, vitrais, grades, fios |
| **#15** | `1830` | *Thin Quarter Circle* | **19.131** | Frisos curvos, molduras de arco |
| **#19–#23** | `1838` / `1836` / `1835` | *Quarter Circles & Outlines* | **45.263** (soma) | Acabamento curvo de alta precisão |
| **#29** | `693` | *Decorative Colored Slope* | **10.034** | Chanfros 45°, pontas, telhados íngremes |

### 4.1 Regras de Ligação de Materiais (Material Joinery)

**Regra:** Nunca encoste um `211` plano diretamente contra outro `211` plano de cor/material diferente com uma costura seca. Toda fronteira entre dois materiais exige pelo menos **dois** dos recursos abaixo:

1. **Transition Trims (Molduras de Transição):**
   - **Arquiteturais:** cornijas, rodapés e vigas horizontais com `1767` (*Tiny Rectangle*), `1753` (*Thin Line*) e outlines `507` / `508` / `579`.
   - **Orgânicos / Terreno:** toppers sobrepostos como `1472` (*Grass Block Topper Edge* — o objeto **#1** em *And Ever*, com 2.322 instâncias / 7,78% do nível!), rochas recortadas (`1631–1679`) ou bordas de madeira (`1873`, `1843`).
   - **Cantos de Tileset:** peças dedicadas de canto interno/externo (`269–275`, `116–122`, `1738` *Colored Patterned Tile Inner Corner*) para evitar que padrões fiquem "cortados no meio".
2. **Oclusão de Contato (Contact Shadows):**
   - Aplique `503` (*Straight Medium Glow*) ou `1011` (*Straight Large Glow*) em cor **preta ou muito escura**, **SEM Blending (`17,0`)**, opacidade baixa (`0.35–0.65`), encostado **rente (flush)** à linha de contato (pilar encontrando teto, parede encontrando chão, sob cornijas e beirais). Essa sombra de 10–30 units "solda" visualmente os planos.

### 4.2 Quebrando a Monotonia Retangular (Silhuetas Ricas)

- **Substitua caixas por geometria composta:** Combine `693` / `694` (slopes), `1830–1838` (arcos e quartos de círculo — *CITYFADE* emprega 15.092× `1837` e 7.104× `1830`), `507` / `579` (3DL) e `917` / `916` (micro-blocos para quebras de silhueta e erosão).
- **Regra dos 3 Planos de Silhueta (Depth Framing):** Crie contraste de profundidade colocando **silhuetas escuras de foreground (`Z = 7/9` T2/T3)** enquadrando as bordas superior/inferior da tela diante de um **mid-ground iluminado e legível (`Z = 3..5` B1/T1)** — técnica assinatura de *And Ever*, *Astralith*, *The Towerverse*, *CITYFADE* e *Change of Scene*.

---

## 5. Continuidade Modular & Design Tokens (Evitando Inconsistências)

Um modo de falha recorrente em construções geradas incrementalmente é o **drift visual**: um estandarte com cruz bordada em `x = 90` vira uma faixa vertical genérica em `x = 450`; uma janela perde a moldura na segunda torre; uma tocha troca de paleta ou altura sem motivo.

### 5.1 Contrato de Prefabs Reutilizáveis (Single Source of Truth)

Antes de construir o cenário, declare uma **Spec de Prefabs** imutável contendo a receita exata de cada elemento repetitivo (`Banner`, `Torch`, `Window`, `Pillar`, `Arch`, `Battlement`, `PlatformCap`).

Cada entrada de prefab DEVE fixar:
- Lista exata de sub-objetos com offsets relativos `(dx, dy)` a partir da âncora `(x0, y0)`;
- `id`, `scale_x`, `scale_y`, `rotation`, `flip_x`, `flip_y`;
- `color_channel` (`21` main / `22` detail);
- `z_layer` (`24`) e `z_order` (`25`);
- Flags obrigatórias (`64,1,67,1`).

```python
# Exemplo de Prefab canônico — NUNCA redigitar de memória no meio do nível
PREFAB_WALL_TORCH = [
    # Suporte metálico (B1, z=3 — estritamente acima da parede de pedra em B3 z=-1!)
    {"id": 1767, "dx": 0, "dy": -8,  "sx": 0.45, "sy": 1.10, "c1": 12, "z": 3, "zo": 0},
    {"id": 1767, "dx": 0, "dy": 4,   "sx": 0.90, "sy": 0.35, "c1": 12, "z": 3, "zo": 2},
    # Chama animada (FireSheet_01 em B1, z=3 — estritamente acima da parede B3 z=-1!)
    {"id": 924,  "dx": 0, "dy": 16,  "sx": 0.75, "sy": 0.75, "c1": 20, "z": 3, "zo": 5},
    {"id": 923,  "dx": 0, "dy": 20,  "sx": 0.85, "sy": 0.85, "c1": 20, "z": 3, "zo": 6},
    # Halo volumétrico em Dark-RGB Blending (T1, z=5)
    {"id": 1888, "dx": 0, "dy": 16,  "sx": 2.40, "sy": 2.40, "c1": 21, "z": 5, "zo": 0},
]
# Todas as instâncias recebem automaticamente props {"64": 1, "67": 1}.
```

- **Regra anti-drift:** **NUNCA** reconstrua manualmente um prop repetitivo a partir da memória ao avançar no eixo X. Gere todas as repetições **programaticamente** a partir da mesma função/definição de prefab (ou copie o bloco exato), variando apenas parâmetros declarados explicitamente (ex.: `flip_x`, escala leve `±10%` ou estado de desgaste).

### 5.2 Design Tokens & Contrato de Hierarquia de Cor (Color Hierarchy Contract)

Defina seus **Color Channels** no início do nível respeitando uma escada estrita de **valor (luminância) e contraste**, garantindo que o jogador leia saltos e perigos em `< 100 ms`:

| Camada Visual | Z-Layer | Luminância / Valor | Saturação & Contraste | Função de Leitura |
| :--- | :---: | :--- | :--- | :--- |
| **1. Sky / Void** | `-5` (B5) | Mais escuro ou atmosfera suave | Baixa saturação, sem ruído | Fundo calmo, descanso ocular |
| **2. Far BG** | `-3` (B4) | Próximo ao céu (pouco contraste) | Dessaturado (perspectiva aérea) | Escala e profundidade sem distrair |
| **3. Mid BG** | `-1` (B3) / `1` (B2) | Valor intermediário | Contraste moderado | Contexto arquitetural rico |
| **4. Gameplay & Hazards** | `3` (B1) / `5` (T1) | **Máximo contraste contra o BG** | **Outline nítido obrigatório (`507`/`579`)** | Leitura instantânea de plataformas, spikes e orbs |
| **5. Foreground Frame** | `7` (T2) / `9` (T3) | Muito escuro (quase preto) | Alto contraste de borda, interior limpo | Moldura cinematográfica (nunca cruzar a linha de salto) |

- **Teste de Silhueta em Escala de Cinza:** Se você remover toda a saturação da tela, plataformas sólidas e hazards ainda precisam se destacar nitidamente do fundo apenas pela diferença de luminância + contorno.

---

## 6. Iluminação Volumétrica com Blending sem Estourar (Filmic Additive Lighting)

Glows estão entre os objetos mais usados do GD de alto nível (`1888` *Large Glow Orb* = **35.635**, `1011` *Straight Large Glow* = **33.501**, `1754` = **26.760**, `1887` = **22.638**, `1292` = **18.547**, `503` = **15.731** no corpus), e Blending é onipresente (*CastleMania*: **1.711** triggers com blending; *White Space*: **1.721**; *Astralith*: **244**). Porém, mal calibrado, o blending destrói o contraste e transforma a cena em uma mancha branca lavada.

### 6.1 Por que `key 35` Sozinha Não Basta & Como Ocorre o Clipping Branco

Quando um canal está com **Blending ON (`17,1`)**, o motor executa soma aditiva de luz:

```text
C_final = min(255, C_fundo + C_glow_1 + C_glow_2 + ... + C_glow_N)
```

- Confiar apenas em `key 35` (opacidade) com um RGB alto (ex.: `255, 190, 100`) causa diferenças sutis entre editor/playtest e **estoura rapidamente para `#FFFFFF` (branco puro)** assim que 3 ou mais glows se sobrepõem — eliminando a matiz e criando artefatos leitosos.

### 6.2 Fórmula de Blending Aditivo Fílmico (Dark-RGB Additive Blending)

Em canais com **`17,1` (Blending ON)**, **controle a intensidade diretamente com valores baixos de RGB**, preservando a proporção `R:G:B` da matiz desejada:

| Tipo de Luz (`17,1` Blending ON) | Pico RGB Recomendado | Exemplo de Cor (R, G, B) | Comportamento em Sobreposição (3–4 camadas) |
| :--- | :---: | :--- | :--- |
| **God rays largos / névoa volumétrica** | **`20 – 45`** | Luar: `(18, 28, 42)` / Solar: `(42, 30, 16)` | Soma máxima ~`168` → permanece atmosférico, nunca clippa branco |
| **Brilho de janelas / arcos / luz indireta** | **`60 – 90`** | Vitral âmbar: `(85, 55, 22)` / Ciano: `(20, 72, 88)` | Núcleo luminoso e saturado, halo suave ao redor |
| **Halos quentes de tochas / fontes pontuais** | **`70 – 120`** | Fogo: `(115, 62, 18)` / Mágico: `(95, 40, 115)` | Calor intenso no foco sem estourar o entorno |

**Regra matemática de segurança contra clipping:** Para `N` glows sobrepostos sobre um fundo de luminância `B`, mantenha:

```text
B + (N × RGB_camada) < 235    (em pelo menos 2 dos 3 canais R, G, B)
```

Isso garante que a luz permaneça **rica em matiz e cinematográfica** mesmo nos cruzamentos de múltiplos feixes.

### 6.3 Regra de Geometria de Glow (Anti-Corte Retangular)

Nem todo objeto de glow tem bordas suaves em todos os lados:

| Objeto | Perfil de Alpha | Uso Permitido | Uso PROIBIDO |
| :--- | :--- | :--- | :--- |
| **`1888` / `1886` / `1887`** (*Glow Orbs*) | Fade radial suave em **360°** (todas as bordas chegam a 0% alpha) | **God rays diagonais no ar** (esticar assimetricamente, ex.: `sx=1.5..2.5`, `sy=3.5..4.0` e rotacionar), halos de tochas, névoa flutuante, luzes volumétricas soltas | — |
| **`1011` / `503` / `1292`** (*Straight Glows*) | Gradiente linear com **base plana dura** (corte abrupto na aresta reta) | **EXCLUSIVAMENTE ancorados rente (*flush*) a uma borda sólida**: névoa de chão em `y = 0`, rim light colado à borda de plataforma, vazamento de luz em batente de janela, sombra de contato (`17,0`) em junções | **NUNCA rotacionar flutuando no meio do ar!** A base plana gera cortes retangulares artificiais imediatamente visíveis |

---

## 7. Checklist de Auditoria Visual (Pré-Build & Validação)

Antes de considerar qualquer seção pronta, valide os 6 portões abaixo:

- [ ] **1. Camera-First:** Existe um Camera Plan (`zoom 1913`, `offset 1916`, banda `Y` visível)? Todos os pontos focais (lua, topos de torre, vitrais) estão dentro de `y = 0 .. 290` **ou** enquadrados por triggers de câmera verificados em **Playtest**?
- [ ] **2. Anti-Culling:** **100%** dos objetos de fundo, arquitetura e luz possuem `64,1,67,1`? Nenhum bloco estrutural excede `scale_x <= 4.0` / `scale_y <= 4.0`? Superfícies largas estão tesseladas em módulos de 1–4 blocos?
- [ ] **3. Camadas & Spritesheets:** A cena usa a estratificação `-5` (B5) / `-3` (B4) / `-1` (B3) / `1` (B2) / `3` (B1) / `5` (T1) / `7–9` (T2–T3)? Todo objeto de `FireSheet_01` (`920`/`923`/`924`), partícula ou pixel sheet está em um **Z-Layer (`24`) estritamente superior** às paredes de fundo (`211`), sem depender apenas de `Z-Order (25)`?
- [ ] **4. Junções & Silhuetas:** Todas as emendas entre materiais têm trims (`1767`/`507`/`579`/`1472`) e/ou sombras de contato (`503`/`1011` escuro sem blending)? A silhueta quebra a caixa usando slopes (`693`/`694`), curvas (`1830–1838`), micro-blocos (`917`) e enquadramento de foreground (`Z=7/9` T2/T3)?
- [ ] **5. Continuidade Modular:** Todos os props repetidos (tochas, janelas, estandartes, pilares) foram instanciados a partir da mesma definição canônica de Prefab (zero drift manual)? O gameplay tem contraste superior ao fundo em escala de cinza?
- [ ] **6. Iluminação Fílmica:** Canais de luz usam `17,1` (Blending ON) com **Dark-RGB** (`20–45` god rays, `60–90` janelas, `70–120` tochas) sem clippar `#FFFFFF`? Feixes no ar usam `1888` alongado, e `1011`/`503` estão **100% ancorados** a bordas sólidas?
