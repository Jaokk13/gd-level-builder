---
name: gd-level-builder
description: >-
  Builds, decorates, lights, and validates Geometry Dash 2.2 levels through the
  GD AI Bridge MCP (`geometry-dash`). Use whenever the user asks to create,
  decorate, fix, light, or playtest a Geometry Dash level, build themed
  structures (castles, cities, forests, sci-fi, neon, platformers), add
  volumetric lighting or animated effects, or audit visual quality in the GD editor.
---

# Geometry Dash 2.2 Level Builder (Padrão Mythic / Legendary)

Skill operacional para construção e decoração de níveis no Geometry Dash 2.2 via MCP `geometry-dash`, fundamentada na análise de **12 níveis Mythic, Legendary e Epic** (**1.428.564 objetos reais** analisados) e no catálogo verificado de objetos do GD 2.2.

## Referências Modulares (Leia Sob Demanda)

- **Arquitetura Visual, Câmera, Anti-Culling, Camadas e Iluminação:** [visual-architecture.md](./references/visual-architecture.md)
- **Catálogo Verificado de Object IDs, Tilesets, Props, Glows, Triggers e Raw Keys:** [object-catalog.md](./references/object-catalog.md)
- **Triggers, Animações, Loops, Parallax e Sync Musical:** [triggers-and-animations.md](./references/triggers-and-animations.md)
- **Análise Quantitativa de 12 Níveis Mythic / Legendary / Epic (Top IDs por mapa):** [mythic-analysis.md](./references/mythic-analysis.md)

---

## Princípios Inegociáveis (O que Diferencia um Mapa Mythic de um Mapa Amador)

### 1. Princípio "O que o Player Realmente Enxerga" (Camera-First Framing)
Antes de colocar o primeiro bloco decorativo, defina o **Camera Plan** por seção:
- Em **16:9 com `zoom = 1.0`**, o jogador enxerga apenas **~570 units de largura (~19 blocos)** por **~320 units de altura (~10,7 blocos)**.
- No modo Cube sobre o chão (`y = 0`), a faixa realmente visível é **`y = 0 .. 295`** (~9,8 blocos). Qualquer detalhe acima de `y = 310` (lua, estrelas, topos de torre) fica **100% invisível no gameplay**!
- **Escolha explícita obrigatória:** ou compacte todos os pontos focais dentro de **`y = 0 .. 290`**, **OU** programe explicitamente a câmera com **`1913` (Zoom Camera Trigger)**, **`1916` (Offset Camera Trigger)** e/ou **`1914` (Static Camera Trigger)** — e valide no enquadramento real do player, nunca apenas no editor com zoom afastado.

### 2. Anti-Culling & Persistência no Save & Play
Para impedir que objetos desapareçam antes de sair da tela no **Save & Play**:
- **Flags obrigatórias:** anexe **`64,1,67,1`** (`Don't Fade` + `Don't Enter`) em **todos** os objetos de fundo, arquitetura, luz e decoração contínua em níveis Classic (nos Mythics/Epics Classic analisados, o uso chega a **72%–99,9%**).
- **Limite rígido de escala estrutural:** **NUNCA** estique uma parede ou fundo único com `scale_x > 4` ou `scale_y > 4` (ex.: `scale_x = 20` faz a parede inteira sofrer frustum culling assim que o pivô central sai da câmera!). Tessele superfícies largas em **módulos de 1 a 4 blocos** (`scale <= 3.0–4.0`).

### 3. Estratificação Rígida de Camadas (Z-Layer `24` + Spritesheet Batching)
Use a convenção exata de **Z-Layers do GD 2.2** (player fica entre `B1` e `T1`):
- **`-5` (B5):** Céu profundo, lua/sol, montanhas de parallax distante.
- **`-3` (B4):** Silhuetas distantes, torres secundárias, névoa profunda.
- **`-1` (B3):** Mid-ground arquitetural traseiro (muralhas de fundo, pilares traseiros).
- **`1` (B2):** Detalhes próximos ao fundo, sombras de contato, arquitetura secundária.
- **`3` (B1 — logo atrás do player):** Props frontais traseiros, **fogo animado (`FireSheet_01`: `920`, `923`, `924`)**, estandartes, preenchimento interno dos blocos de gameplay.
- **`5` (T1 — logo à frente do player):** **Legibilidade soberana do gameplay** — outlines (`507`, `579`, `508`, `1767`), hazards, trim de blocos e luzes volumétricas sutis (`1888` em Blending).
- **`7` / `9` (T2 / T3):** Partículas atmosféricas (`3802`, `2065`), feixes frontais sutis e **silhuetas escuras de foreground** enquadrando as bordas (como em *And Ever*, *Astralith* e *Rage Quit*).
- **`11` (T4):** Vinhetas extremas, UI diegética ou flashes de tela.

> **Armadilha de Spritesheet Batching:** **NUNCA** confie em `Z-Order (25)` para colocar objetos de spritesheets diferentes na frente uns dos outros dentro do mesmo Z-Layer (ex.: fogo `FireSheet_01` vs. parede `211`). Coloque o prop/fogo em um **Z-Layer (`24`) estritamente superior** ao da parede!

### 4. Proibido Construir Tudo com Retângulos `211` Chapados
Nos 12 mapas Mythic/Legendary analisados, `211` é apenas a massa interna (5–12%). Construa silhuetas ricas e junções limpas combinando:
- **Curvas e arcos:** Quarter Circles (`1830`, `1835–1838`) e Círculos 2.2 (`3621`, `3622`).
- **Diagonais e volumes:** Slopes decorativos (`693`, `694`), 3D Lines (`507`, `508`, `579`, `514`, `614–622`), Micro-shapes (`1764–1767`, `916`, `917`, `1753`).
- **Materiais tileáveis com peças de junção corretas (Square / Top / Outer Corner / Inner Corner / Inner Fill / Connectors):** Tijolos (`116–122`, `269–275`), Pedras/Rochas (`722–731`, `1861–1868`, `1769–1790`), Madeira (`1873`, `1878–1881`, `1843`), Grama (`752–775`, `952–977`, `1471–1472`), Industrial (`807–833`), Neon (`1162–1201`), Gradiente (`1903–1911`).
- **Ligação de materiais (Joinery):** Toda emenda entre dois materiais diferentes DEVE ter **trim de transição** (`1767`, `507`/`579`, `1753`, `1472`) e/ou **sombra de contato** (`503`/`1011` escuro **sem** Blending `17,0`) encostada rente à junção.

### 5. Continuidade Modular (Zero Drift Visual)
- Antes de decorar, defina **Prefabs canônicos** (ex.: `PREFAB_BANNER`, `PREFAB_TORCH`, `PREFAB_WINDOW`, `PREFAB_PILLAR`) com offsets `(dx, dy)`, escalas, canais de cor, Z-layer e `64,1,67,1` fixos.
- **NUNCA** reescreva um prop repetitivo de memória no meio do nível (isso gera bugs como uma bandeira com cruz no início virar apenas uma listra no meio do mapa). Gere todas as instâncias a partir da mesma especificação/script.

### 6. Iluminação Volumétrica com Blending sem Estourar
- Em canais com **Blending ON (`17,1`)**, controle a intensidade pelo **RGB baixo (Dark-RGB)**, e não apenas pela opacidade `key 35`:
  - **God rays / névoa ampla:** pico RGB **`20–45`** (ex.: luar `22, 38, 72`).
  - **Brilho de janelas / arcos:** pico RGB **`60–90`** (ex.: âmbar `80, 54, 14`).
  - **Halos quentes de tochas:** pico RGB **`70–120`** (ex.: fogo `115, 42, 8`).
- **Geometria de Glow:** Use **`1888`/`1886`/`1887` (`Glow Orb`)** alongado para feixes diagonais no ar (fade suave em 360°). **NUNCA** rotacione `1011`/`503` flutuando no ar — eles têm borda inferior reta dura e devem ficar **sempre ancorados rente** a chão, parede ou plataforma (ou espelhados base-com-base).

### 7. Contraste e Hierarquia de Cor (Lições dos Prints Mythic/Legendary)
- **Perspectiva aérea (*Coaster Mountain*, *The Towerverse*):** quanto mais distante o plano (`-5`, `-3`), menor o contraste e mais próxima a cor fica do céu.
- **Contraste Quente vs. Frio (*Astralith*, *And Ever*):** céu/fundo frio (roxo/azul escuro) contrastado com fontes de luz e pontos focais quentes (ouro/âmbar/rosa).
- **Legibilidade soberana do gameplay:** em escala de cinza, plataformas sólidas, espinhos, pads e orbs ainda precisam saltar imediatamente sobre o fundo. Use silhuetas escuras de foreground (`Z = 7/9`) apenas enquadrando bordas sem obstruir saltos.

### 8. Animação, Triggers e Vida Ambiental
Consulte [triggers-and-animations.md](./references/triggers-and-animations.md) para as chaves raw e receitas prontas:
- **Animação nativa orgânica:** em fogos (`920`/`923`/`924`), fumaças (`2041`/`2042`) e brilhos (`1019–1021`), ative **SEMPRE** `106,1` (`Randomize Start`) e varie `107` (`Animation Speed`) entre `0.85–1.25` para evitar aspecto robótico/clonado.
- **Cenas vivas:** combine **Parallax real** (`901` com `58,1` Lock Player X + `1347` Follow com `72` mods), **Spawn Loops** (`1268` + `62,1,87,1` para cintilação de tochas, bandeiras oscilando e flutuação), **Easing correto (`key 30`)** (`13` SineInOut para movimento orgânico, `12` ExponentialOut para impactos) e **`Toggle (1049)` / `Stop (1616)`** para otimizar salas antigas.
- **Pivô único (`71`):** qualquer grupo usado como centro em `Rotate (1346)`, `Scale (2067)` ou alvo de `Static Camera (1914)` DEVE ter **exatamente 1 objeto**.
- **Leitura justa:** blocos móveis de gameplay precisam chegar à posição final **`>= 0.35s`** (~120–200 units) antes da chegada do player e ser revalidados com **`gd_test`**.

---

## Workflow Obrigatório de Construção (6 Fases)

1. **Alinhar Câmera & Referência:** Chame `gd_status` e `gd_reference`. Defina o **Camera Plan** (zoom, offset, faixa `Y` visível), paleta de canais de cor (incluindo canais Dark-RGB com Blending) e a lista de **Prefabs modulares**.
2. **Gameplay Primeiro (Layout First):** Construa 100% do gameplay jogável (blocos, spikes, pads, orbs, portais) e valide com **`gd_test`** até obter `result: "passed"` (100% passável) antes de decorar.
3. **Configurar Atmosfera & Triggers Base:** Configure `gd_set_level_settings` e posicione os Color Triggers (`899` com `17,1` Dark-RGB), Camera Triggers (`1913`, `1916`, `1914`) e âncora/Follows de Parallax em `x = 0` (escondidos em `y = -60..-240`).
4. **Decorar & Animar em Camadas (Trás → Frente):** Consulte [object-catalog.md](./references/object-catalog.md) e [triggers-and-animations.md](./references/triggers-and-animations.md). Construa por ordem de Z-Layer (`-5` → `-3` → `-1` → `1` → `3` → `5` → `7/9`), usando prefabs consistentes, `64,1,67,1`, `scale <= 4`, `106,1` nos objetos animados e Spawn Loops (`1268` + `62,1,87,1`) / Pulsos (`1006`).
5. **Auditoria Visual no Enquadramento Real + Playtest:**
   - Tire screenshots com `gd_screenshot` (cobrindo a faixa real de gameplay, não só panorâmica).
   - Inspecione visualmente: algum objeto estourou pro branco? Algum fogo/prop sumiu atrás de parede? Há cortes retos em `1011`/`503`? Algum detalhe importante ficou acima de `y = 295` fora da câmera? Há inconsistência entre prefabs repetidos?
   - Rode **`gd_test`** novamente para garantir que nenhuma decoração ou plataforma móvel/trigger quebrou a jogabilidade.
6. **Limpeza & Entrega:** Remova quaisquer objetos temporários/de teste e entregue com resumo claro do que foi construído e verificado.

## Armadilhas Comuns do MCP `geometry-dash`

- **Keys numéricas em `gd_set_level_settings` / `gd_add_objects`:** ao passar propriedades raw (`21`, `22`, `24`, `25`, `64`, `67`, `128`, `129`), prefira o parâmetro **`raw`** do `gd_add_objects` (`"1,211,2,90,3,45,21,2,24,-1,25,0,64,1,67,1,128,2,129,2;..."`) — é mais compacto, suporta lotes grandes em um único undo step e evita problemas de serialização de chaves numéricas.
- **ID `1915` vs `1916`:** `1916` é `Offset Camera Trigger`; `1915` é `No Enter Effect Trigger` (não confunda!).
- **Verificação obrigatória:** Nunca declare uma decoração ou correção concluída sem inspecionar o resultado real via `gd_screenshot` e revalidar com `gd_test`.
