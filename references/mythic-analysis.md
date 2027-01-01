# Análise Quantitativa de Níveis Mythic, Legendary e Epic (Geometry Dash)

Referência técnica baseada na extração de **12 níveis de referência** (**7 Mythic**, **2 Legendary** e **3 Epic**), totalizando **1.428.564 objetos analisados** (`mythic_analysis.json`). Os dados fundamentam decisões de composição, escolha de Object IDs, arquitetura de triggers, distribuição de Z-layers e práticas de anti-culling na criação de níveis de alto nível no Geometry Dash 2.2.

---

## 1. Tabela Comparativa Geral dos 12 Níveis

| Nível | Tier / Rating | Level ID | Total de Objetos | `Don't Fade` | `Don't Enter` | `Scale > 4` | Blending / Color Triggers | Top 3 Object IDs |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **The Towerverse** | Mythic | `102814497` | 63.946 | 1,2% | 1,2% | 9,9% | 21 / 182 (11,5%) | `1011`, `1`, `914` |
| **Astralith** | Mythic | `106517747` | 163.526 | 96,8% | 94,4% | 8,4% | 244 / 1.758 (13,9%) | `3802`, `211`, `1767` |
| **Aperture** | Mythic | `116284799` | 92.151 | 45,6% | 45,6% | 8,2% | 85 / 383 (22,2%) | `211`, `1830`, `3621` |
| **Rage Quit** | Mythic | `110044659` | 31.938 | 46,7% | 46,8% | 10,9% | 40 / 294 (13,6%) | `211`, `1888`, `579` |
| **WANNACRY** | Mythic | `110774330` | 69.997 | 79,2% | 0,6% | 7,2% | 59 / 167 (35,3%) | `211`, `917`, `693` |
| **BER ZER KER** | Mythic | `110774313` | 36.758 | 40,4% | 40,4% | 9,0% | 44 / 96 (45,8%) | `1888`, `1179`, `1764` |
| **CITYFADE** | Mythic | `104529377` | 138.399 | 72,4% | 72,4% | 4,2% | 19 / 146 (13,0%) | `1837`, `211`, `507` |
| **And Ever** | Legendary | `97493518` | 29.852 | 99,7% | 99,7% | 21,3% | 36 / 77 (46,8%) | `1472`, `1888`, `901` |
| **Coaster Mountain** | Legendary | `98170000` | 70.502 | 0,2% | 0,1% | 1,6% | 8 / 35 (22,9%) | `694`, `1873`, `917` |
| **CastleMania** | Epic Castle | `65044525` | 415.722 | 92,7% | 67,1% | 0,8% | 1.711 / 6.131 (27,9%) | `211`, `1767`, `507` |
| **Change of Scene** | Epic | `90475473` | 69.191 | 99,9% | 99,9% | 6,6% | 170 / 503 (33,8%) | `1006`, `211`, `579` |
| **White Space** | Epic | `77292103` | 246.582 | 84,5% | 77,4% | 4,8% | 1.721 / 6.787 (25,4%) | `579`, `507`, `1767` |
| **Total / Média** | **12 Níveis** | — | **1.428.564** | **63,3%*** | **53,8%*** | **7,7%*** | **4.158 / 16.559 (25,1%)** | `211`, `507`, `1767` (Deco) |

*\*Médias simples entre os 12 níveis. Em média ponderada pelo total de objetos: `Don't Fade` = **75,5%**, `Don't Enter` = **62,7%**, `Scale > 4` = **5,1%**, `Scale > 2` = **8,9%** e `High Detail` = **13,5%** (média simples de `High Detail` = **12,3%**; `Scale > 2` = **13,0%**).*

---

## 2. Anatomia por Nível: Top 10 Objetos, Triggers e Técnicas Visuais

### 2.1 The Towerverse (Mythic) — ID `102814497`
- **Resumo:** 63.946 objetos | `Don't Fade`: 1,2% | `Don't Enter`: 1,2% | `High Detail`: 0,9% | `Scale > 2`: 8,6% | `Scale > 4`: 9,9% | Blending: 21 / 182 (11,5%)

**Top 10 Objetos (40,77% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `1011` | Straight Large Glow | 4.749 | 7,43% |
| 2 | `1` | Black Gradient Square | 4.573 | 7,15% |
| 3 | `914` | Text | 3.071 | 4,80% |
| 4 | `211` | Colored Inner Square | 3.063 | 4,79% |
| 5 | `2012` | Spiked Round Monster Hazard | 2.233 | 3,49% |
| 6 | `1012` | Large Glow Outer Corner | 1.998 | 3,12% |
| 7 | `1888` | Large Glow Orb | 1.861 | 2,91% |
| 8 | `1049` | Toggle Trigger | 1.756 | 2,75% |
| 9 | `901` | Move Trigger | 1.426 | 2,23% |
| 10 | `2065` | Custom Particles | 1.338 | 2,09% |

**Top Triggers:** `1049` Toggle Trigger (1.756), `901` Move Trigger (1.426), `3602` SFX Trigger (1.305), `1007` Alpha Trigger (1.073), `1268` Spawn Trigger (780), `1006` Pulse Trigger (670), `2067` Scale Trigger (345), `1817` Pickup Trigger (209).

**O que os dados revelam:**
- **Arquitetura Platformer 2.2:** Os percentuais mínimos de `Don't Fade` (1,2%) e `Don't Enter` (1,2%) refletem o modo Platformer com salas/câmera controlada, onde o jogador não sofre o scroll contínuo de fade nas bordas clássicas.
- **Atmosfera por Glow + Pixel Art + Áudio:** O topo é dominado por iluminação atmosférica (`1011`, `1012`, `1888`) sobre bases escuras (`1` Black Gradient Square, 4.573) e `Custom Particles` (`2065`, 1.338). Logo após o Top 10 aparecem blocos de pixel art (`2549` Pixel Art 449: 1.274; `2466` Pixel Art 366: 1.238; `3224` Pixel Art 724: 1.065) e um volume expressivo de `Text` (`914`, 3.071).
- **Lógica de jogo e sound design:** `Toggle Trigger` (1.756) supera `Move Trigger` (1.426), acompanhado por `SFX Trigger` (1.305), `Spawn Trigger` (780) e `Pickup Trigger` (209) — assinatura clara de progressão interativa, checkpoints e feedback sonoro denso.

---

### 2.2 Astralith (Mythic) — ID `106517747`
- **Resumo:** 163.526 objetos | `Don't Fade`: 96,8% | `Don't Enter`: 94,4% | `High Detail`: 20,2% | `Scale > 2`: 13,9% | `Scale > 4`: 8,4% | Blending: 244 / 1.758 (13,9%)

**Top 10 Objetos (47,31% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `3802` | Circle Particle | 15.587 | 9,53% |
| 2 | `211` | Colored Inner Square | 9.933 | 6,07% |
| 3 | `1767` | Tiny Rectangle | 9.333 | 5,71% |
| 4 | `1764` | Tiny Circle | 7.835 | 4,79% |
| 5 | `497` | Large Pulsing Circle | 6.980 | 4,27% |
| 6 | `508` | 3DL Half Top Middle | 6.458 | 3,95% |
| 7 | `1838` | Small Quarter Circle | 5.753 | 3,52% |
| 8 | `507` | 3DL Top Middle | 5.505 | 3,37% |
| 9 | `1835` | Large Quarter Circle Outline | 5.289 | 3,23% |
| 10 | `3936` | Simple Diamond Particle | 4.697 | 2,87% |

**Top Triggers:** `901` Move Trigger (2.325), `899` Color Trigger (1.758), `1007` Alpha Trigger (984), `1049` Toggle Trigger (477), `1006` Pulse Trigger (468), `1346` Rotate Trigger (467), `1268` Spawn Trigger (225), `2067` Scale Trigger (171).

**O que os dados revelam:**
- **Pintura atmosférica por partículas:** `Circle Particle` (`3802`) lidera isoladamente com **15.587 instâncias** (9,53% de todo o nível), somando-se a `Simple Diamond Particle` (`3936`, 4.697) e `Large Pulsing Circle` (`497`, 6.980). Isso cria céus, nebulosas, brilhos suaves e texturas pontilhadas sem depender apenas de glows pesados.
- **Anti-culling rigoroso:** `96,8% Don't Fade` e `94,4% Don't Enter` garantem que composições largas de céu, cenários e parallax nunca pisquem ou desapareçam nas bordas da tela.
- **Escultura mista (curvas + 3DL + microprimitivas):** A estrutura combina `211`, `1767` e `1764` com arcos (`1838`, `1835` — além de `1836`: 4.059 e `1837`: 3.520 no top 15) e barras 3DL (`508`, `507`), tudo distribuído uniformemente em 8 Z-layers (incluindo 9.993 objetos em `Z=11` / T4).

---

### 2.3 Aperture (Mythic) — ID `116284799`
- **Resumo:** 92.151 objetos | `Don't Fade`: 45,6% | `Don't Enter`: 45,6% | `High Detail`: 6,6% | `Scale > 2`: 10,5% | `Scale > 4`: 8,2% | Blending: 85 / 383 (22,2%)

**Top 10 Objetos (48,22% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `211` | Colored Inner Square | 11.625 | 12,62% |
| 2 | `1830` | Thin Quarter Circle | 5.739 | 6,23% |
| 3 | `3621` | Circle | 5.250 | 5,70% |
| 4 | `514` | 3DL Slope | 5.125 | 5,56% |
| 5 | `508` | 3DL Half Top Middle | 4.137 | 4,49% |
| 6 | `1888` | Large Glow Orb | 3.251 | 3,53% |
| 7 | `1753` | Thin Line | 2.472 | 2,68% |
| 8 | `3982` | Smoke Cloud Particle 2 | 2.425 | 2,63% |
| 9 | `1012` | Large Glow Outer Corner | 2.270 | 2,46% |
| 10 | `901` | Move Trigger | 2.141 | 2,32% |

**Top Triggers:** `901` Move Trigger (2.141), `1006` Pulse Trigger (1.536), `1007` Alpha Trigger (1.349), `2067` Scale Trigger (1.178), `1049` Toggle Trigger (1.027), `1346` Rotate Trigger (841), `2903` Gradient Trigger (722), `1268` Spawn Trigger (706).

**O que os dados revelam:**
- **Geometria 3D/vetorial limpa de 2.2:** A combinação de `211` (12,62%), `1830` Thin Quarter Circle (6,23%), `3621` Circle 2.2 (5,70%) e **5.125 `3DL Slope` (`514`)** + `508` + `1753` revela superfícies mecânicas/geométricas precisas com linhas inclinadas e arcos finos.
- **Transformações dinâmicas e iluminação moderna:** O nível faz uso intensivo de `Scale Trigger` (1.178 — maior contagem entre os 12 níveis no top triggers), `Rotate Trigger` (841) e `Gradient Trigger` (722), além de `Smoke Cloud Particle 2` (`3982`, 2.425) para fumaça/neblina volumétrica.
- **Profundidade de fundo:** É o nível que mais utiliza `Z=-5` (B5) em toda a amostra (**8.975 objetos**), criando planos de fundo extremamente recuados.

---

### 2.4 Rage Quit (Mythic) — ID `110044659`
- **Resumo:** 31.938 objetos | `Don't Fade`: 46,7% | `Don't Enter`: 46,8% | `High Detail`: 0,0% | `Scale > 2`: 13,8% | `Scale > 4`: 10,9% | Blending: 40 / 294 (13,6%)

**Top 10 Objetos (38,01% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `211` | Colored Inner Square | 3.156 | 9,88% |
| 2 | `1888` | Large Glow Orb | 1.945 | 6,09% |
| 3 | `579` | Colored 3DL Top Middle | 1.028 | 3,22% |
| 4 | `1011` | Straight Large Glow | 976 | 3,06% |
| 5 | `5` | Grid Patterned Inner Square | 956 | 2,99% |
| 6 | `508` | 3DL Half Top Middle | 896 | 2,81% |
| 7 | `901` | Move Trigger | 880 | 2,76% |
| 8 | `1764` | Tiny Circle | 855 | 2,68% |
| 9 | `3801` | Hexagon Particle | 728 | 2,28% |
| 10 | `1049` | Toggle Trigger | 719 | 2,25% |

**Top Triggers:** `901` Move Trigger (880), `1049` Toggle Trigger (719), `1007` Alpha Trigger (362), `899` Color Trigger (294), `1006` Pulse Trigger (249), `1346` Rotate Trigger (207), `2067` Scale Trigger (172), `1520` Shake Trigger (158).

**O que os dados revelam:**
- **Eficiência extrema com estética clássica reimaginada:** Com apenas 31.938 objetos e `0,0% High Detail`, alcança qualidade Mythic misturando o bloco clássico de GD (`5` Grid Patterned Inner Square, 956) com o combo versátil de `211` + `1888` Large Glow Orb + barras 3DL (`579`: 1.028, `508`: 896, além de `507`: 541 no top 15).
- **Alto uso de escala e sobreposição de primeiro plano:** `10,9% Scale > 4` (2º maior da amostra) e 3.120 objetos em `Z=11` (T4 — 13,7% dos seus Z-layers mapeados) refletem telas, distorções, efeitos de quebra de interface e composições grandes de primeiro plano.
- **Coreografia enxuta:** `Move` (880) e `Toggle` (719) lideram as trocas rápidas de estado visual, complementados por `Shake Trigger` (158).

---

### 2.5 WANNACRY (Mythic) — ID `110774330`
- **Resumo:** 69.997 objetos | `Don't Fade`: 79,2% | `Don't Enter`: 0,6% | `High Detail`: 19,7% | `Scale > 2`: 15,6% | `Scale > 4`: 7,2% | Blending: 59 / 167 (35,3%)

**Top 10 Objetos (41,92% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `211` | Colored Inner Square | 5.275 | 7,54% |
| 2 | `917` | One-Sixteenth Colored Block | 4.195 | 5,99% |
| 3 | `693` | Decorative Colored Slope | 4.113 | 5,88% |
| 4 | `1766` | Tiny Triangle | 3.706 | 5,29% |
| 5 | `3803` | Triangle Particle | 3.139 | 4,48% |
| 6 | `916` | Quarter Colored Block | 2.426 | 3,47% |
| 7 | `3904` | Crescent Particle | 2.023 | 2,89% |
| 8 | `2954` | Small Shiny Block Base Checkered | 1.668 | 2,38% |
| 9 | `1753` | Thin Line | 1.452 | 2,07% |
| 10 | `578` | Colored 3DL Top Left | 1.343 | 1,92% |

**Top Triggers:** `1049` Toggle Trigger (1.039), `3033` Keyframe Animation Trigger (871), `1006` Pulse Trigger (447), `901` Move Trigger (426), `1268` Spawn Trigger (333), `899` Color Trigger (167), `1007` Alpha Trigger (121), `2067` Scale Trigger (111).

**O que os dados revelam:**
- **Estética facetada, poligonal e glitch/pixel:** Diferente dos níveis curvos, o Top 10 é dominado por formas angulares e fracionadas — `917` (1/16 de bloco: 4.195), `693` (slope 45°: 4.113), `1766` Tiny Triangle (3.706), `3803` Triangle Particle (3.139), `916` Quarter Colored Block (2.426) e `2954` Checkered Block (1.668).
- **Animação por Keyframes 2.2:** Possui **871 `Keyframe Animation Triggers` (`3033`)** — 2º trigger mais usado do nível (e 78,3% de todos os 1.113 Keyframe Triggers no Top 20 global!) — substituindo milhares de `Move Triggers` manuais (apenas 426).
- **Assimetria proposital de anti-culling:** `79,2% Don't Fade` contra apenas `0,6% Don't Enter` indica controle deliberado para manter efeitos de entrada na tela enquanto evita o desaparecimento prematuro na saída.

---

### 2.6 BER ZER KER (Mythic) — ID `110774313`
- **Resumo:** 36.758 objetos | `Don't Fade`: 40,4% | `Don't Enter`: 40,4% | `High Detail`: 0,8% | `Scale > 2`: 15,2% | `Scale > 4`: 9,0% | Blending: 44 / 96 (45,8%)

**Top 10 Objetos (45,71% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `1888` | Large Glow Orb | 2.412 | 6,56% |
| 2 | `1179` | Neon Block Four Corners | 2.151 | 5,85% |
| 3 | `1764` | Tiny Circle | 2.051 | 5,58% |
| 4 | `211` | Colored Inner Square | 1.948 | 5,30% |
| 5 | `1837` | Large Quarter Circle | 1.848 | 5,03% |
| 6 | `2065` | Custom Particles | 1.755 | 4,77% |
| 7 | `917` | One-Sixteenth Colored Block | 1.344 | 3,66% |
| 8 | `916` | Quarter Colored Block | 1.111 | 3,02% |
| 9 | `901` | Move Trigger | 1.097 | 2,98% |
| 10 | `1006` | Pulse Trigger | 1.084 | 2,95% |

**Top Triggers:** `901` Move Trigger (1.097), `1006` Pulse Trigger (1.084), `1007` Alpha Trigger (898), `2067` Scale Trigger (591), `1346` Rotate Trigger (359), `1268` Spawn Trigger (223), `1049` Toggle Trigger (193), `899` Color Trigger (96).

**O que os dados revelam:**
- **Alto impacto visual com contagem baixa de objetos:** Apenas 36.758 objetos, porém com **45,8% dos Color Triggers em `Blending`** (44/96) e liderança absoluta de `1888` Large Glow Orb (6,56%) + `1179` Neon Block Four Corners (5,85%) + `2065` Custom Particles (4,77%).
- **Formas orgânicas/arredondadas com movimento agressivo:** O uso conjunto de `1764` Tiny Circle (2.051) e `1837` Large Quarter Circle (1.848) somado a proporções elevadas de triggers (`Move` 1.097, `Pulse` 1.084, `Alpha` 898, `Scale` 591, `Rotate` 359) entrega dinamismo intenso com menos de 40k objetos.
- **Baixíssimo `Color Trigger`, altíssimo `Pulse Trigger`:** Apenas 96 `Color Triggers` contra 1.084 `Pulse Triggers` (razão de 11,3:1), priorizando flashes sincronizados à música em vez de trocas permanentes de paleta.

---

### 2.7 CITYFADE (Mythic) — ID `104529377`
- **Resumo:** 138.399 objetos | `Don't Fade`: 72,4% | `Don't Enter`: 72,4% | `High Detail`: 20,2% | `Scale > 2`: 15,0% | `Scale > 4`: 4,2% | Blending: 19 / 146 (13,0%)

**Top 10 Objetos (53,05% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `1837` | Large Quarter Circle | 15.092 | 10,90% |
| 2 | `211` | Colored Inner Square | 12.113 | 8,75% |
| 3 | `507` | 3DL Top Middle | 11.292 | 8,16% |
| 4 | `207` | Colored Square | 9.058 | 6,54% |
| 5 | `1830` | Thin Quarter Circle | 7.104 | 5,13% |
| 6 | `3946` | Leaf Particle | 4.480 | 3,24% |
| 7 | `3877` | Claw Mark Particle 7 | 4.150 | 3,00% |
| 8 | `1006` | Pulse Trigger | 3.548 | 2,56% |
| 9 | `1133` | Outline Pipe Thin Shine 1 | 3.528 | 2,55% |
| 10 | `1835` | Large Quarter Circle Outline | 3.052 | 2,21% |

**Top Triggers:** `1006` Pulse Trigger (3.548), `901` Move Trigger (2.361), `2903` Gradient Trigger (1.675), `1007` Alpha Trigger (866), `1049` Toggle Trigger (697), `1346` Rotate Trigger (696), `1268` Spawn Trigger (227), `899` Color Trigger (146).

**O que os dados revelam:**
- **Domínio da família Quarter Circle + barras 3DL:** **15.092 `Large Quarter Circle` (`1837`, 10,90%)** + `1830` Thin Quarter Circle (7.104) + `1835` Large Quarter Circle Outline (3.052) — além de `1836` Small Quarter Circle Outline (3.018) e `1838` Small Quarter Circle (2.712) no top 15 — totalizam **30.978 objetos só da família de arcos 1/4 de círculo** (22,4% do nível inteiro!), combinados com **11.292 `3DL Top Middle` (`507`)** e `211`/`207`. Essa combinação constrói bordas arredondadas, silhuetas urbanas limpas, perspectivas arquitetônicas e tipografia/sinalização com suavidade vetorial.
- **Gradientes 2.2 em vez de excesso de glow blending:** Apenas 19 `Color Triggers` com Blending (13,0% de 146), mas **1.675 `Gradient Triggers` (`2903`)** — maior número da amostra (62,8% de todo o Top 20 global) — somados a `3.548 Pulse Triggers` para iluminação atmosférica limpa e moderna.
- **Textura orgânica sobre arquitetura urbana:** `Leaf Particle` (`3946`, 4.480), `Claw Mark Particle 7` (`3877`, 4.150) e `Outline Pipe Thin Shine 1` (`1133`, 3.528) quebram a rigidez dos prédios com vegetação, pinceladas e reflexos sutis, mantendo `Scale > 4` em apenas 4,2%.

---

### 2.8 And Ever (Legendary) — ID `97493518`
- **Resumo:** 29.852 objetos | `Don't Fade`: 99,7% | `Don't Enter`: 99,7% | `High Detail`: 42,2% | `Scale > 2`: 21,8% | `Scale > 4`: 21,3% | Blending: 36 / 77 (46,8%)

**Top 10 Objetos (36,52% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `1472` | Grass Block Topper Edge | 2.322 | 7,78% |
| 2 | `1888` | Large Glow Orb | 2.213 | 7,41% |
| 3 | `901` | Move Trigger | 1.320 | 4,42% |
| 4 | `1679` | Jagged Rocks 3 Bottom-Left Outline | 1.191 | 3,99% |
| 5 | `1645` | Jagged Rocks 3 Top-Left | 907 | 3,04% |
| 6 | `1609` | Group of Dots 2 | 776 | 2,60% |
| 7 | `1665` | Jagged Rocks 1 Bottom Outline | 605 | 2,03% |
| 8 | `907` | Large Bush | 545 | 1,83% |
| 9 | `914` | Text | 540 | 1,81% |
| 10 | `1007` | Alpha Trigger | 484 | 1,62% |

**Top Triggers:** `901` Move Trigger (1.320), `1007` Alpha Trigger (484), `1006` Pulse Trigger (397), `1346` Rotate Trigger (284), `1049` Toggle Trigger (85), `899` Color Trigger (77), `1520` Shake Trigger (63), `1268` Spawn Trigger (27).

**O que os dados revelam:**
- **Máxima eficiência com assets orgânicos escalonados:** Menor contagem de objetos da amostra (**29.852**), porém registra os maiores índices de `Scale > 4` (**21,3%**), `Scale > 2` (**21,8%**), `High Detail` (**42,2%**) e proporção de `Blending` (**46,8%**). Em vez de esculpir cada pedra com `211` e `1767`, aproveita silhuetas naturais nativas (`1472` Grass Block Topper Edge, `1679`/`1645`/`1665` Jagged Rocks, `907` Large Bush) em grandes escalas, banhadas por `1888` Large Glow Orb (7,41%).
- **Anti-culling obrigatório para escala extrema:** Como 43,1% dos objetos têm escala > 2 (e 21,3% > 4), `99,7% Don't Fade` e `99,7% Don't Enter` são indispensáveis para evitar popping brusco nas bordas da tela.
- **Hierarquia concentrada em camadas positivas:** 94,2% dos objetos com Z-layer mapeado estão entre `Z=1` e `Z=11` (com pico em `Z=5` / T1: 9.937 objetos).

---

### 2.9 Coaster Mountain (Legendary) — ID `98170000`
- **Resumo:** 70.502 objetos | `Don't Fade`: 0,2% | `Don't Enter`: 0,1% | `High Detail`: 0,5% | `Scale > 2`: 17,8% | `Scale > 4`: 1,6% | Blending: 8 / 35 (22,9%)

**Top 10 Objetos (78,02% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `694` | Decorative Colored Wide Slope | 14.446 | 20,49% |
| 2 | `1873` | Tiled Wooden Planks 1 | 14.422 | 20,46% |
| 3 | `917` | One-Sixteenth Colored Block | 6.696 | 9,50% |
| 4 | `211` | Colored Inner Square | 5.233 | 7,42% |
| 5 | `1843` | Wood Plank | 3.566 | 5,06% |
| 6 | `3801` | Hexagon Particle | 2.826 | 4,01% |
| 7 | `3806` | Hollow Hexagon Particle | 2.387 | 3,39% |
| 8 | `1754` | Thin Line Glow | 1.938 | 2,75% |
| 9 | `503` | Straight Medium Glow | 1.797 | 2,55% |
| 10 | `1292` | Straight Small Glow | 1.698 | 2,41% |

**Top Triggers:** `1268` Spawn Trigger (170), `1049` Toggle Trigger (146), `3602` SFX Trigger (103), `1007` Alpha Trigger (71), `901` Move Trigger (63), `3640` Collision State Block (50), `1347` Follow Trigger (35), `899` Color Trigger (35).

**O que os dados revelam:**
- **Hiperespecialização modular (78,02% no Top 10):** Apenas dois objetos respondem por **40,95%** de todo o nível: **14.446 `Decorative Colored Wide Slope` (`694`, 20,49%)** para relevo montanhoso/encostas suaves e **14.422 `Tiled Wooden Planks 1` (`1873`, 20,46%)** (+ 3.566 `1843` Wood Plank) para trilhos, plataformas, cabanas e estruturas alpinas em madeira.
- **Paleta estática, foco em gameplay Platformer:** É o nível com menos triggers da amostra (`Move`: 63, `Color`: 35, `Spawn`: 170, `Collision State Block`: 50), praticamente sem `Don't Fade` (0,2%) ou `Don't Enter` (0,1%) e com disciplina rígida de escala (`1,6% Scale > 4`, evitando distorção das tábuas e encostas modulares).
- **Atmosfera nevada/geométrica:** `Hexagon Particle` (`3801`, 2.826) e `Hollow Hexagon Particle` (`3806`, 2.387) constroem a ambiência de flocos/neve, apoiados por glows lineares (`1754`, `503`, `1292`).

---

### 2.10 CastleMania (Epic Castle) — ID `65044525`
- **Resumo:** 415.722 objetos | `Don't Fade`: 92,7% | `Don't Enter`: 67,1% | `High Detail`: 16,2% | `Scale > 2`: 1,6% | `Scale > 4`: 0,8% | Blending: 1.711 / 6.131 (27,9%)

**Top 10 Objetos (41,77% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `211` | Colored Inner Square | 30.415 | 7,32% |
| 2 | `1767` | Tiny Rectangle | 22.008 | 5,29% |
| 3 | `507` | 3DL Top Middle | 19.891 | 4,78% |
| 4 | `1011` | Straight Large Glow | 18.329 | 4,41% |
| 5 | `508` | 3DL Half Top Middle | 16.570 | 3,99% |
| 6 | `579` | Colored 3DL Top Middle | 15.377 | 3,70% |
| 7 | `1292` | Straight Small Glow | 14.781 | 3,56% |
| 8 | `1754` | Thin Line Glow | 13.790 | 3,32% |
| 9 | `503` | Straight Medium Glow | 11.374 | 2,74% |
| 10 | `1753` | Thin Line | 11.100 | 2,67% |

**Top Triggers:** `1006` Pulse Trigger (7.818), `899` Color Trigger (6.131), `901` Move Trigger (4.515), `1007` Alpha Trigger (2.084), `1049` Toggle Trigger (1.367), `1346` Rotate Trigger (748), `1616` Stop Trigger (376), `1520` Shake Trigger (170).

**O que os dados revelam:**
- **Por que 415.722 objetos com apenas 0,8% `Scale > 4` e 92,7% `Don't Fade`:** Representa o ápice da engenharia de arte da era 2.1 com múltiplos caminhos/salas e sem os limites expandidos de escala ou shaders/gradientes nativos da 2.2. Quase tudo (`Scale > 2` é só 1,6%) é construído em escala padrão (1x–2x) tijolo a tijolo usando `211` (30.415) e `1767` Tiny Rectangle (22.008), contornado por um arsenal de barras 3DL (`507`, `508`, `579` = 51.838 objetos) e linhas finas (`1753` = 11.100; `1757` = 9.145 no top 15).
- **Iluminação artesanal em camadas de glow reto:** Quatro objetos do Top 10 são glows lineares (`1011`, `1292`, `1754`, `503` = 58.274 objetos), além de `1888` Large Glow Orb (10.095 no top 15), orquestrados por **7.818 `Pulse Triggers`** e **6.131 `Color Triggers`** (1.711 com Blending = 27,9%).
- **Anti-culling defensivo (`92,7% Don't Fade`):** Essencial em megaprojetos com composições arquitetônicas densas e caminhos alternativos para impedir que paredes e fachadas sumam durante o scroll.

---

### 2.11 Change of Scene (Epic) — ID `90475473`
- **Resumo:** 69.191 objetos | `Don't Fade`: 99,9% | `Don't Enter`: 99,9% | `High Detail`: 10,7% | `Scale > 2`: 18,0% | `Scale > 4`: 6,6% | Blending: 170 / 503 (33,8%)

**Top 10 Objetos (33,07% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `1006` | Pulse Trigger | 3.795 | 5,48% |
| 2 | `211` | Colored Inner Square | 3.247 | 4,69% |
| 3 | `579` | Colored 3DL Top Middle | 2.709 | 3,92% |
| 4 | `901` | Move Trigger | 2.643 | 3,82% |
| 5 | `1764` | Tiny Circle | 2.208 | 3,19% |
| 6 | `1888` | Large Glow Orb | 2.029 | 2,93% |
| 7 | `1754` | Thin Line Glow | 1.639 | 2,37% |
| 8 | `507` | 3DL Top Middle | 1.638 | 2,37% |
| 9 | `1049` | Toggle Trigger | 1.486 | 2,15% |
| 10 | `1293` | Half Large Glow | 1.485 | 2,15% |

**Top Triggers:** `1006` Pulse Trigger (3.795), `901` Move Trigger (2.643), `1049` Toggle Trigger (1.486), `1346` Rotate Trigger (726), `899` Color Trigger (503), `1520` Shake Trigger (370), `1007` Alpha Trigger (181), `1612` Hide Player Trigger (46).

**O que os dados revelam:**
- **Coreografia de triggers como motor visual:** É o **único nível** da amostra em que um trigger (`1006` Pulse Trigger, 3.795) é o objeto #1 mais usado, com **três triggers dentro do Top 10** (`Pulse`, `Move`, `Toggle` = 7.924 triggers, ou 11,45% de todos os objetos). Isso explica como entrega múltiplos temas/cenários teatrais em menos de 70k objetos.
- **Kit enxuto de arte limpa:** Depende do mesmo núcleo econômico que `White Space` e `Rage Quit` — `211` + barras 3DL (`579`: 2.709, `507`: 1.638, `580`: 1.276 no top 15) + microformas (`1764` Tiny Circle: 2.208, `1767` Tiny Rectangle: 1.214 no top 15) + glow pontual/fino (`1888`, `1754`, `1293`).
- **Anti-culling absoluto (99,9% / 99,9%):** Garante transições de cena teatrais sem nenhum artefato de fade padrão do motor.

---

### 2.12 White Space (Epic) — ID `77292103`
- **Resumo:** 246.582 objetos | `Don't Fade`: 84,5% | `Don't Enter`: 77,4% | `High Detail`: 9,3% | `Scale > 2`: 3,7% | `Scale > 4`: 4,8% | Blending: 1.721 / 6.787 (25,4%)

**Top 10 Objetos (62,45% do nível):**

| # | ID | Objeto | Qtd. | % do Nível |
| :-: | :-: | :--- | ---: | ---: |
| 1 | `579` | Colored 3DL Top Middle | 32.688 | 13,26% |
| 2 | `507` | 3DL Top Middle | 24.545 | 9,95% |
| 3 | `1767` | Tiny Rectangle | 23.530 | 9,54% |
| 4 | `211` | Colored Inner Square | 23.199 | 9,41% |
| 5 | `1887` | Small Glow Orb | 13.901 | 5,64% |
| 6 | `901` | Move Trigger | 8.349 | 3,39% |
| 7 | `508` | 3DL Half Top Middle | 7.460 | 3,03% |
| 8 | `1888` | Large Glow Orb | 7.300 | 2,96% |
| 9 | `899` | Color Trigger | 6.787 | 2,75% |
| 10 | `1764` | Tiny Circle | 6.227 | 2,53% |

**Top Triggers:** `901` Move Trigger (8.349), `899` Color Trigger (6.787), `1006` Pulse Trigger (3.857), `1049` Toggle Trigger (1.736), `1007` Alpha Trigger (692), `1346` Rotate Trigger (663), `1520` Shake Trigger (176), `1612` Hide Player Trigger (55).

**O que os dados revelam:**
- **Assinatura "3DL + Tiny Rectangle + Glow Orb":** Os quatro primeiros objetos somam **103.962 instâncias (42,16% do nível!)**: barras 3DL (`579`: 32.688; `507`: 24.545; `508`: 7.460; mais `580`: 4.894 no top 15 = **69.587 barras 3DL**), `1767` Tiny Rectangle (23.530) e `211` (23.199). Essa técnica permite desenhar ilustrações complexas, traços artísticos, rachaduras, personagens e objetos narrativos com precisão quase vetorial.
- **Iluminação por tríade de Glow Orbs:** Combina `1887` Small Glow Orb (13.901), `1888` Large Glow Orb (7.300) e `1886` Medium Glow Orb (5.602 no top 15) = **26.803 orbs de glow**, criando sombreamento suave e atmosfera cinematográfica.
- **Animação quadro-a-quadro / narrativa:** Registra os maiores totais individuais de `Move Trigger` (**8.349**) e `Color Trigger` (**6.787**, sendo **1.721** com Blending) entre todos os 12 níveis analisados.

> **Padrão transversal (`White Space`, `Rage Quit`, `Change of Scene`, `CastleMania`):** Quando o objetivo é ilustração detalhada, design arquitetônico ou storytelling limpo, o núcleo universal é formado por **barras 3DL (`579`/`507`/`508`) + `211` Colored Inner Square + microprimitivas (`1767` Tiny Rectangle / `1764` Tiny Circle) + Glow Orbs (`1888`/`1887`)**.

---

## 3. Global Top 30 Objetos de Decoração e Top 20 Triggers

Sobre o universo de **1.428.564 objetos**, apenas os **30 objetos de decoração mais usados** somam **814.401 instâncias (57,01% de tudo)**, e os **20 triggers mais usados** somam **108.098 instâncias (7,57% do total)**.

### 3.1 Global Top 30 Decoration Objects (agrupados por função)

#### A. Construção de Formas, Blocos Base e Geometria Orgânica (12 IDs — 363.363 objetos | 44,62% do Top 30)

| Rank Global | ID | Objeto | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #1 | `211` | Colored Inner Square | 109.430 | Preenchimento sólido base sem borda; pilar nº 1 de qualquer arte/estrutura |
| #3 | `1767` | Tiny Rectangle | 61.802 | Microdetalhes, janelas, traços, preenchimentos finos e sombreamento recortado |
| #8 | `1764` | Tiny Circle | 33.461 | Pontos, rebites, estrelas, juntas arredondadas e arte orgânica pontilhada |
| #10 | `1837` | Large Quarter Circle | 26.587 | Curvas grandes, cantos arredondados, silhuetas orgânicas e arcos vetoriais |
| #11 | `917` | One-Sixteenth Colored Block | 26.342 | Subdivisões geométricas, pixel/voxel art, estruturas modulares finas |
| #12 | `694` | Decorative Colored Wide Slope | 24.858 | Terreno suave, montanhas, telhados e rampas decorativas (2:1) |
| #15 | `1830` | Thin Quarter Circle | 19.131 | Arcos finos, anéis, acabamentos curvos leves e geometria limpa |
| #19 | `1838` | Small Quarter Circle | 16.572 | Curvas médias/pequenas complementando `1837` em detalhes orgânicos |
| #24 | `1766` | Tiny Triangle | 13.092 | Facetas low-poly, espinhos decorativos, pontas e recortes angulares |
| #26 | `916` | Quarter Colored Block | 12.341 | Blocos 1/4 para grade limpa, tijolos e bases modulares |
| #29 | `693` | Decorative Colored Slope | 10.034 | Diagonais 45°, preenchimento triangular e estruturas chanfradas |
| #30 | `207` | Colored Square | 9.713 | Bloco sólido colorido clássico (alternativa/complemento ao `211`) |

#### B. Contornos, Barras 3DL e Linhas de Acabamento (7 IDs — 224.371 objetos | 27,55% do Top 30)

| Rank Global | ID | Objeto | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #2 | `507` | 3DL Top Middle | 67.074 | Barra reta universal para lineart, contornos nítidos e arestas 3D |
| #4 | `579` | Colored 3DL Top Middle | 55.357 | Versão colorível da barra 3DL — essencial para traços estilizados e ilustrações |
| #5 | `508` | 3DL Half Top Middle | 41.632 | Meia barra 3DL para traços curtos, junções e precisão sem overflow |
| #14 | `1753` | Thin Line | 19.458 | Fios, grades, detalhes arquitetônicos delicados e divisórias finas |
| #22 | `1836` | Small Quarter Circle Outline | 14.473 | Contorno curvo pequeno para bordas arredondadas e acabamentos vetoriais |
| #23 | `1835` | Large Quarter Circle Outline | 14.218 | Contorno curvo grande casado com `1837` Large Quarter Circle |
| #27 | `1757` | Thin Line Half | 12.159 | Complemento curto da `1753` Thin Line para microtraços |

#### C. Iluminação e Glow (8 IDs — 178.447 objetos | 21,91% do Top 30)

| Rank Global | ID | Objeto | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #6 | `1888` | Large Glow Orb | 35.635 | Luz ambiente radial, blooms, profundidade atmosférica e iluminação global |
| #7 | `1011` | Straight Large Glow | 33.501 | Gradientes de borda, sombreamento suave em paredes, luz direcional ampla |
| #9 | `1754` | Thin Line Glow | 26.760 | Rim light (luz de recorte), neon de arestas e highlights lineares precisos |
| #13 | `1887` | Small Glow Orb | 22.638 | Pontos de luz focais, sombreamento localizado e brilho detalhado |
| #16 | `1292` | Straight Small Glow | 18.547 | Sombreamento sutil em blocos, bevels e transições curtas de luz |
| #20 | `503` | Straight Medium Glow | 15.731 | Gradiente intermediário entre `1292` e `1011` para volumes de estrutura |
| #21 | `1886` | Medium Glow Orb | 14.527 | Luz pontual intermediária fechando a tríade com `1887` e `1888` |
| #28 | `1012` | Large Glow Outer Corner | 11.108 | Fechamento contínuo de cantos externos do `1011` sem marcas de sobreposição |

#### D. Texturas, Materiais e Tiling (2 IDs — 30.574 objetos | 3,75% do Top 30)

| Rank Global | ID | Objeto | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #17 | `1873` | Tiled Wooden Planks 1 | 17.677 | Revestimento modular de madeira (impulsionado por `Coaster Mountain`: 14.422) |
| #25 | `1` | Black Gradient Square | 12.897 | Base escura de alto contraste e preenchimento de blocos clássicos/sombreados |

#### E. Partículas e Atmosfera (1 ID no Top 30 Global — 17.646 objetos | 2,17% do Top 30)

| Rank Global | ID | Objeto | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #18 | `3802` | Circle Particle | 17.646 | Poeira, brilho estelar, bokeh e atmosfera (impulsionado por `Astralith`: 15.587) |

> **Nota sobre diversidade de partículas 2.2:** Como cada nível escolhe partículas temáticas próprias, elas se diluem no ranking global, mas dominam níveis individuais — ex.: `3936` Simple Diamond Particle (4.697 em `Astralith`), `3946` Leaf Particle (4.480 em `CITYFADE`), `3877` Claw Mark Particle 7 (4.150 em `CITYFADE`), `3803` Triangle Particle (3.139 em `WANNACRY`), `3801` Hexagon Particle (2.826 em `Coaster Mountain`, 728 em `Rage Quit`), `3982` Smoke Cloud Particle 2 (2.425 em `Aperture`), `3806` Hollow Hexagon Particle (2.387 em `Coaster Mountain`), `3904` Crescent Particle (2.023 em `WANNACRY`) e `2065` Custom Particles (1.755 em `BER ZER KER`, 1.338 em `The Towerverse`).

---

### 3.2 Global Top 20 Triggers (agrupados por função)

#### A. Cor, Iluminação, Opacidade e Gradientes (4 IDs — 52.294 triggers | 48,38% do Top 20)

| Rank Global | ID | Trigger | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #2 | `1006` | Pulse Trigger | 23.903 | Flashes musicais, acentos rítmicos e variação temporária de brilho/matiz |
| #3 | `899` | Color Trigger | 16.559 | Trocas de paleta, transições de cena e controle de Blending (25,1% com Blending) |
| #5 | `1007` | Alpha Trigger | 9.165 | Fade-in/fade-out controlado, profundidade atmosférica e camadas fantasma |
| #8 | `2903` | Gradient Trigger | 2.667 | Iluminação 2.2 em tela/região (substitui centenas de glows estáticos) |

#### B. Movimento, Transformação e Animação (6 IDs — 37.209 triggers | 34,42% do Top 20)

| Rank Global | ID | Trigger | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #1 | `901` | Move Trigger | 27.546 | Espinha dorsal do movimento, parallax customizado e coreografia de estruturas |
| #6 | `1346` | Rotate Trigger | 5.223 | Rotações mecânicas, pêndulos, partículas orbitais e transições dinâmicas |
| #9 | `2067` | Scale Trigger | 2.606 | Squash-and-stretch, zoom de objetos, pulsações de impacto (2.2) |
| #12 | `3033` | Keyframe Animation Trigger | 1.113 | Animações complexas por keyframes (2.2), reduzindo volume de Move Triggers |
| #15 | `1347` | Follow Trigger | 418 | Vinculação relativa de objetos/elementos a grupos móveis |
| #18 | `1585` | Animate Trigger | 303 | Controle de ciclos de animação em sprites/monstros nativos |

#### C. Lógica, Visibilidade, Controle de Fluxo e Áudio (5 IDs — 16.030 triggers | 14,83% do Top 20)

| Rank Global | ID | Trigger | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #4 | `1049` | Toggle Trigger | 10.728 | Otimização de performance (ativar/desativar grupos), trocas de cena e lógica |
| #7 | `1268` | Spawn Trigger | 2.795 | Loops, macros de triggers, spawn condicional e reutilização de animações |
| #10 | `3602` | SFX Trigger | 1.632 | Sound design 2.2 para impactos, interações e imersão cinematográfica |
| #13 | `1616` | Stop Trigger | 642 | Interrupção limpa de loops e movimentos em curso |
| #20 | `1817` | Pickup Trigger | 233 | Contadores de itens, estados lógicos e mecânicas Platformer |

#### D. Câmera e Shaders 2.2 (5 IDs — 2.565 triggers | 2,37% do Top 20)

| Rank Global | ID | Trigger | Total (12 níveis) | Papel Técnico |
| :-: | :-: | :--- | ---: | :--- |
| #11 | `1520` | Shake Trigger | 1.172 | Impacto tátil em drops, colisões e transições |
| #14 | `1913` | Zoom Camera Trigger | 497 | Enquadramento cinematográfico e leitura de espaço (2.2) |
| #16 | `2923` | Edit Color Shader Trigger | 320 | Pós-processamento de cor/contraste global em tempo real (2.2) |
| #17 | `2914` | Radial Blur Shader Trigger | 306 | Foco de velocidade, impacto de câmera e transições suaves (2.2) |
| #19 | `1914` | Static Camera Trigger | 270 | Travamento de enquadramento em salas, cutscenes e Platformer (2.2) |

---

## 4. Diretrizes Quantitativas: Z-Layers e Anti-Culling

### 4.1 Distribuição de Z-Layers nos 12 Níveis

No conjunto analisado, **1.198.356 objetos** (83,9% do total de 1.428.564) aparecem distribuídos no dicionário `zlayers` entre as camadas padrão de profundidade do Geometry Dash (`-5` = B5 até `11` = T4):

| Nível | `-5` (B5) | `-3` (B4) | `-1` (B3) | `1` (B2) | `3` (B1) | `5` (T1) | `7` (T2) | `9` (T3) | `11` (T4) | Neg. (`<0`) | Pos. (`>0`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **The Towerverse** | 0 | 3.556 | 8.783 | 9.397 | 8.148 | 3.025 | 4.660 | 4.954 | 1.746 | 27,9% | 72,1% |
| **Astralith** | 0 | 13.075 | 20.839 | 23.143 | 15.345 | 23.447 | 19.148 | 14.968 | 9.993 | 24,2% | 75,8% |
| **Aperture** | 8.975 | 8.062 | 6.153 | 12.023 | 16.705 | 9.950 | 4.522 | 4.621 | 0 | 32,7% | 67,3% |
| **Rage Quit** | 1.572 | 0 | 2.430 | 3.794 | 4.449 | 2.284 | 2.655 | 2.529 | 3.120 | 17,5% | 82,5% |
| **WANNACRY** | 1.938 | 7.861 | 8.672 | 9.064 | 12.314 | 10.231 | 4.714 | 3.823 | 0 | 31,5% | 68,5% |
| **BER ZER KER** | 1.945 | 3.622 | 4.285 | 7.350 | 4.563 | 3.131 | 2.492 | 1.086 | 0 | 34,6% | 65,4% |
| **CITYFADE** | 5.995 | 11.002 | 19.816 | 12.216 | 23.242 | 30.080 | 14.004 | 2.729 | 0 | 30,9% | 69,1% |
| **And Ever** | 0 | 524 | 935 | 2.961 | 4.371 | 9.937 | 3.642 | 2.515 | 80 | 5,8% | 94,2% |
| **Coaster Mountain** | 0 | 335 | 15.160 | 7.961 | 12.916 | 4.123 | 21.576 | 1.524 | 1.081 | 24,0% | 76,0% |
| **CastleMania** | 0 | 29.053 | 43.299 | 42.068 | 63.637 | 81.814 | 53.520 | 38.653 | 0 | 20,6% | 79,4% |
| **Change of Scene** | 0 | 4.136 | 5.860 | 6.167 | 12.075 | 13.054 | 6.591 | 6.125 | 1 | 18,5% | 81,5% |
| **White Space** | 0 | 23.906 | 25.457 | 33.289 | 41.072 | 38.811 | 35.860 | 20.021 | 0 | 22,6% | 77,4% |
| **Total Global** | **20.425** | **105.132** | **161.689** | **169.433** | **218.837** | **229.887** | **173.384** | **103.548** | **16.021** | **23,97%** | **76,03%** |
| **% dos Z-Layers** | **1,70%** | **8,77%** | **13,49%** | **14,14%** | **18,26%** | **19,18%** | **14,47%** | **8,64%** | **1,34%** | **287.246** | **911.110** |

**Conclusões práticas sobre Z-Layers:**
1. **Núcleo de profundidade em `B1` (`3`) e `T1` (`5`):** Juntas, as camadas `3` (18,26%) e `5` (19,18%) concentram **37,44%** (448.724 objetos) de todo o volume mapeado. Expandindo para o miolo `1`–`7` (`B2`, `B1`, `T1`, `T2`), obtém-se **66,05%** (791.541 objetos). É nessa faixa ao redor do plano do jogador que vive a maior parte do block design, detalhes estruturais e iluminação direta.
2. **Proporção Fundo vs. Primeiro Plano (1 : 3):** Globalmente, **23,97%** dos objetos ficam nas camadas negativas (`-5`, `-3`, `-1` — background profundo e parallax) e **76,03%** nas camadas positivas (`1` a `11`). Nos níveis 2.2 com parallax urbano/3D forte (`Aperture`, `BER ZER KER`, `WANNACRY`, `CITYFADE`), a fatia negativa sobe consistentemente para **30,9%–34,6%**.
3. **Adoção das camadas extremas da 2.2 (`-5` / B5 e `11` / T4):** Níveis da era 2.1 (`CastleMania`, `White Space`) ficam totalmente contidos entre `-3` e `9`. Já os Mythics de 2.2 exploram `-5` (B5) para fundos ultrarrecuados (`Aperture`: 8.975; `CITYFADE`: 5.995) e `11` (T4) para overlays, partículas de câmera e elementos de UI acima de tudo (`Astralith`: 9.993; `Rage Quit`: 3.120; `The Towerverse`: 1.746).
4. **Uso disciplinado de camadas extremas:** Mesmo nos níveis que utilizam `-5` e `11`, elas representam apenas **1,70%** e **1,34%** do total global — devem ser reservadas para céu/parallax distante (`-5`) e vinhetas/foreground cinematográfico (`11`), mantendo o gameplay legível no eixo central.

---

### 4.2 Anti-Culling: `Don't Fade`, `Don't Enter`, Escala e `Blending`

1. **`Don't Fade` e `Don't Enter` são padrão quase obrigatório em níveis Classic (scroll contínuo):**
   - Entre os 10 níveis não-Platformer, a média de `Don't Fade` dispara — chegando a **99,9%** (`Change of Scene`), **99,7%** (`And Ever`), **96,8%** (`Astralith`), **92,7%** (`CastleMania`), **84,5%** (`White Space`), **79,2%** (`WANNACRY`) e **72,4%** (`CITYFADE`).
   - Em contrapartida, nos dois níveis **Platformer** (`The Towerverse`: 1,2% / 1,2% e `Coaster Mountain`: 0,2% / 0,1%), as flags quase não são ativadas porque a câmera livre/por sala reduz o problema clássico de objetos desaparecendo nas bordas da tela.
   - **Uso assimétrico intencional:** `WANNACRY` (`79,2% Don't Fade` vs. `0,6% Don't Enter`) e `CastleMania` (`92,7%` vs. `67,1%`) provam que desativar apenas `Don't Fade` enquanto se preserva `Don't Enter` (ou aplicá-lo seletivamente) pode ser usado como recurso estilístico de entrada sem comprometer a permanência da arte na tela.

2. **Controle rigoroso de escala (`Scale > 2` e `Scale > 4`) contra culling e borramento:**
   - Em toda a amostra, apenas **5,1%** dos objetos (média ponderada; **7,7%** média simples) ultrapassam `Scale > 4`, e **8,9%** (ponderada; **13,0%** simples) ficam em `Scale > 2`.
   - **Correlação direta entre escala e anti-culling:** O único nível que passa de 20% em `Scale > 4` (`And Ever`, **21,3%**) compensa ativando **`99,7% Don't Fade` e `99,7% Don't Enter`**. Já projetos de microdetalhamento denso (`CastleMania`: 0,8% `Scale > 4`; `Coaster Mountain`: 1,6%; `CITYFADE`: 4,2%; `White Space`: 4,8%) mantêm escalas baixas para preservar nitidez de textura e evitar que o frustum culling do GD corte objetos grandes cujo centro saiu da tela.
   - **Regra prática para o builder:** Mantenha >85% dos objetos estruturais com escala `≤ 2`. Sempre que usar objetos com `Scale > 2` (especialmente `Scale > 4` para glows, céus ou silhuetas de fundo), ative obrigatoriamente `Don't Fade` + `Don't Enter` e prefira subdividir superfícies gigantes em peças menores para evitar popping de culling.

3. **Proporção de `Blending` e `High Detail` (LDM):**
   - **Blending nos Color Triggers:** Globalmente, **25,1%** dos `Color Triggers` (4.158 / 16.559) usam `Blending`, com dois perfis claros: níveis de iluminação aditiva/neon/orgânica chegam a **33,8%–46,8%** (`And Ever`: 46,8%, `BER ZER KER`: 45,8%, `WANNACRY`: 35,3%, `Change of Scene`: 33,8%), enquanto níveis que usam `Gradient Triggers` ou cores sólidas/pixel art ficam em **11,5%–22,2%** (`The Towerverse`: 11,5%, `CITYFADE`: 13,0%, `Rage Quit`: 13,6%, `Astralith`: 13,9%).
   - **High Detail (LDM):** Em níveis acima de 65k objetos com partículas e camadas extras, a marcação de `High Detail` fica tipicamente entre **9,3% e 20,2%** (`White Space`: 9,3%, `Change of Scene`: 10,7%, `CastleMania`: 16,2%, `WANNACRY`: 19,7%, `Astralith`: 20,2%, `CITYFADE`: 20,2%), chegando a **42,2%** em `And Ever`. Reservar **15%–20%** de objetos puramente atmosféricos (partículas, glows secundários e microdetalhes) como `High Detail` garante um Low Detail Mode eficaz sem descaracterizar o nível.
