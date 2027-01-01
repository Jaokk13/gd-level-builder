# Catálogo Verificado de Objetos — Geometry Dash 2.2

> **Regra de Ouro:** **NUNCA** construa um nível inteiro empilhando apenas retângulos `211` (`Colored Inner Square`). Em níveis **Mythic** e **Legendary** reais (*Astralith*, *Aperture*, *CITYFADE*, *WANNACRY*, *The Towerverse*, *BER ZER KER*, *Coaster Mountain*, *And Ever*), o `211` é apenas o **preenchimento interno** (5–12% do nível) — a silhueta, o volume e a leitura profissional vêm da combinação de **Quarter Circles (`1830–1838`)**, **3D Lines (`507`, `508`, `579`)**, **Micro-shapes (`1764–1767`, `917`, `3621`)**, **Slopes (`693`, `694`)**, **materiais tileáveis sem emenda** e **camadas de Glow (`1888`, `1011`, `1754`)**.
>
> Todos os IDs e nomes em inglês abaixo foram verificados diretamente contra `objects.csv` (GD 2.2) e cruzados com a telemetria real de 12 níveis Mythic/Legendary/Epic (`mythic_analysis.json`).

---

## 1. Shapes Avançados & Art Building (Staples de Mythic/Legendary)

Estes são os blocos de construção geométricos que dominam o Top 30 global dos níveis Mythic/Legendary. Use-os com escala livre (`32`, `128`, `129`) e rotação (`6`) para criar curvas, chanfros, arquitetura orgânica e detalhes de alta definição.

### 1.1 Blocos Coloríveis, Micro-Blocks, Slopes e Formas Limpas (2.2)

| ID | Nome Oficial (GD) | Função / Uso Recomendado |
|---:|---|---|
| `207` | `Colored Square` | Bloco sólido 1×1 com borda integrada (6,5% em *CITYFADE*) |
| `208` | `Colored Top Square` | Borda superior colorível (teto/chão de plataforma) |
| `209` | `Colored Outer Corner Square` | Canto externo 90° colorível |
| `210` | `Colored Inner Corner Square` | Canto interno 90° colorível |
| `211` | `Colored Inner Square` | Quadrado chapado **sem borda** — preenchimento base, retângulos com `128`/`129` (#1 global deco) |
| `212` | `Colored Top Pillar Square` | Topo de pilar 1×1 com 3 bordas |
| `213` | `Colored Pillar Square` | Corpo de pilar 1×1 com 2 bordas laterais |
| `215` | `Colored Slab` | Meia-laje horizontal colorível |
| `219` | `Colored Small Slab` | Mini-laje colorível |
| `220` | `Colored Small Square` | Mini-quadrado sólido colorível |
| `916` | `Quarter Colored Block` | Bloco 1/4 (15×15u) sem borda — detalhamento fino e pixels grandes |
| `917` | `One-Sixteenth Colored Block` | Micro-bloco 1/16 (7,5×7,5u) — arte detalhada e chanfros (#11 global; 9,5% em *Coaster Mountain*) |
| `1927` | `One-Ninth Block Colored Square` | Micro-bloco 1/9 (10×10u) — subdivisões em terços |
| `693` | `Decorative Colored Slope` | Triângulo retângulo 1×1 (45°) decorativo/sem hitbox — chanfros, telhados, sombras (#29 global) |
| `694` | `Decorative Colored Wide Slope` | Triângulo 2×1 (26,5°) decorativo — rampas suaves, raios diagonais, montanhas (#12 global; 20,5% em *Coaster Mountain*) |
| `1753` | `Thin Line` | Linha vetorial fina 1 bloco — filetes arquitetônicos, cabos, grades (#14 global) |
| `1757` | `Thin Line Half` | Meia linha fina — fechamento de detalhes curtos (#27 global) |
| `1764` | `Tiny Circle` | Micro-círculo chapado — rebites, estrelas, pontas arredondadas, folhagem (#8 global) |
| `1765` | `Tiny Cross` | Micro-cruz — brilhos pontuais, parafusos, detalhes HUD |
| `1766` | `Tiny Triangle` | Micro-triângulo — dentes, serrilhados, fragmentos, arte poligonal (#24 global) |
| `1767` | `Tiny Rectangle` | Micro-retângulo — linhas espessas variáveis, janelas, tijolinhos, hachuras (#3 global) |
| `1768` | `Tiny Arrow` | Micro-seta — sinalização, runas, direcionamento visual |
| `3621` | `Circle` | Círculo vetorial grande e limpo (GD 2.2) — esferas, luas, arcos, bokeh (5,7% em *Aperture*) |
| `3622` | `Hollow Circle` | Anel vetorial limpo (GD 2.2) — aros, portais custom, engrenagens |
| `3623` | `Heart` | Coração limpo (GD 2.2) |
| `3624` | `Diamond` | Losango limpo (GD 2.2) — gemas, vitrais, brilhos geométricos |
| `3625` | `Star` | Estrela limpa (GD 2.2) |
| `3626` | `Music Notes` | Notas musicais limpas (GD 2.2) |
| `3627` | `Square` | Quadrado decorativo limpo sem hitbox (GD 2.2) |
| `3628` | `Triangle` | Triângulo equilátero limpo sem hitbox (GD 2.2) |
| `914` | `Text` | Objeto de texto customizável (usado também para tipografia, letreiros e formas ASCII) |

> **Atenção ao ID `1` (`Black Gradient Square`):** seu interior é **preto fixo na textura**; apenas a borda fina recebe cor (`21`). Excelente para blocos escuros clássicos e silhuetas sólidas, mas **não** serve como preenchimento colorido plano (use `211`).

---

### 1.2 Quarter Circles & Curvas (Segredo das Silhuetas Orgânicas)

Quarter Circles permitem esculpir arcos góticos, bordas arredondadas, nuvens, engrenagens, copas de árvores e estruturas sci-fi sem aspecto "quadradão". Em *CITYFADE*, apenas `1837` + `1830` representam **16% de todo o nível**.

| ID | Nome Oficial (GD) | Função / Uso Recomendado |
|---:|---|---|
| `1830` | `Thin Quarter Circle` | Arco fino de 90° — molduras curvas, anéis, arcos góticos (#15 global) |
| `1831` | `Large Rotating Hollow Quarter Circle` | Arco grande oco com rotação nativa |
| `1832` | `Small Rotating Hollow Quarter Circle` | Arco pequeno oco com rotação nativa |
| `1833` | `Large Rotating Quarter Circle` | Quarto de círculo grande preenchido com rotação nativa |
| `1834` | `Small Rotating Quarter Circle` | Quarto de círculo pequeno preenchido com rotação nativa |
| `1835` | `Large Quarter Circle Outline` | Contorno externo curvo grande — acabamento de curvas e cantos arredondados (#23 global) |
| `1836` | `Small Quarter Circle Outline` | Contorno externo curvo pequeno — filetes arredondados em micro-detalhes (#22 global) |
| `1837` | `Large Quarter Circle` | Quarto de círculo grande preenchido — principal peça de curvas, arcos e sombras redondas (#10 global) |
| `1838` | `Small Quarter Circle` | Quarto de círculo pequeno preenchido — cantos suaves, gotas, detalhes orgânicos (#19 global) |

---

### 1.3 3D Lines (3DL) & Structural Outlines (Contornos e Profundidade)

As **3D Lines (`507`, `508`, `579`)** são o **#2, #4 e #5 objetos decorativos mais usados** em níveis Mythic/Epic. Além de dar extrusão 3D a estruturas, são usadas como linhas de contorno limpas, rachaduras, vigas, persianas e acabamento de arestas.

#### 3D Lines Padrão (1 cor — `506–514`) & Coloríveis (`578–586`)

| Peça / Posição | 3DL Padrão (branco/linha) | Colored 3DL (colorível) | Uso |
|---|---:|---:|---|
| Top Left | `506` (`3DL Top Left`) | `578` (`Colored 3DL Top Left`) | Extremidade esquerda de aresta 3D |
| Top Middle | `507` (`3DL Top Middle`) | `579` (`Colored 3DL Top Middle`) | Segmento reto 1 bloco (#2 e #4 globais!) |
| Half Top Middle | `508` (`3DL Half Top Middle`) | `580` (`Colored 3DL Half Top Middle`) | Segmento reto 1/2 bloco (#5 global!) |
| Top Right | `509` (`3DL Top Right`) | `581` (`Colored 3DL Top Right`) | Extremidade direita de aresta 3D |
| Inner Corner | `510` (`3DL Inner Corner`) | `582` (`Colored 3DL Inner Corner`) | Canto interno 3D |
| Outer Corner | `511` (`3DL Outer Corner`) | `583` (`Colored 3DL Outer Corner`) | Canto externo 3D |
| Half Top Left | `512` (`3DL Half Top Left`) | `584` (`Colored 3DL Half Top Left`) | Extremidade curta 1/2 bloco |
| Wide Slope | `513` (`3DL Wide Slope`) | `585` (`Colored 3DL Wide Slope`) | Extrusão/linha para rampa 2×1 |
| Slope | `514` (`3DL Slope`) | `586` (`Colored 3DL Slope`) | Extrusão/linha para rampa 1×1 (5,6% em *Aperture*) |

> **Outras variantes 3DL para tijolos:** veja `551–559` (`Bricks 3DL`) e `614–622` (`Colored Bricks 3DL`) na Seção 2.1.

#### Structural Outlines (Contornos de Bloco & Micro-Contornos)

| Peça | Outline Padrão (1×1) | Small Outline (0,5×0,5) |
|---|---:|---:|
| Square (4 lados) | `467` (`Outline Square`) | — |
| Top (1 lado) | `468` (`Outline Top`) | `1154` (`Small Outline Top`) |
| Outer Corner (2 lados adjacentes) | `469` (`Outline Outer Corner`) | `1155` (`Small Outline Outer Corner`) |
| Top Pillar (3 lados) | `470` (`Outline Top Pillar`) | `1156` (`Small Outline Top Pillar`) |
| Pillar (2 lados opostos) | `471` (`Outline Pillar`) | `1157` (`Small Outline Pillar`) |
| Inner Corner (ponto interno) | `472` (`Outline Inner Corner`) | `1158` (`Small Outline Inner Corner`) |
| Slope / Wide Slope | `1338` (`Outline Slope`), `1339` (`Outline Wide Slope`) | — |
| Slope Corners / Side | `473` (`Outline Slope Corner`), `474` (`Outline Wide Slope Corner`), `475` (`Outline Slope Side`) | — |

---

## 2. Conjuntos Completos de Materiais Tileáveis (Seam-Free Tiling)

Para construir estruturas sem linhas de junção quebradas ("seams"), escolha a peça exata conforme a vizinhança da célula:
- **Square** = bloco isolado (4 bordas)
- **Top** = borda reta externa (rotacione `0°` topo, `90°` direita, `180°` base, `270°` esquerda)
- **Outer Corner** = quina externa (rotacione para os 4 cantos)
- **Inner Corner** = encontro côncavo em formato "L"
- **Inner / Center / Base** = preenchimento interno sem borda
- **Pillar Top / Pillar** = coluna com largura de 1 bloco

### 2.1 Tijolos & Castelo (Bricks / Stone)

#### Sets Principais Tileáveis (Sólidos e Coloríveis)

| Função na Estrutura | Brick Clássico | Colored Bricks (Colorível) |
|---|---:|---:|
| Square (isolado) | `116` (`Brick Square`) | `269` (`Colored Bricks Square`) |
| Top (borda reta) | `117` (`Brick Top Square`) | `270` (`Colored Bricks Top`) |
| Outer Corner (quina externa) | `118` (`Brick Outer Corner Square`) | `271` (`Colored Bricks Outer Corner`) |
| Inner Corner (quina interna) | `119` (`Brick Inner Corner Square`) | `272` (`Colored Bricks Inner Corner`) |
| Inner Fill (miolo) | `120` (`Brick Inner Square`) | `273` (`Non-Solid Colored Bricks`) |
| Pillar Top (topo de coluna) | `121` (`Brick Top Pillar Square`) | `274` (`Colored Bricks Pillar Top`) |
| Pillar (corpo de coluna) | `122` (`Brick Pillar Square`) | `275` (`Colored Bricks Pillar`) |
| Slope 1×1 (45°) | `1749` (`Brick Slope`) / `689` (`Decorative Brick Slope`) | `701` (`Decorative Colored Brick Slope`) |
| Wide Slope 2×1 (26,5°) | `1750` (`Brick Wide Slope`) / `690` (`Decorative Brick Wide Slope`) | `702` (`Decorative Colored Brick Wide Slope`) |

#### Quebra de Silhueta & Overlays de Tijolo (Essenciais para Castelos)

| ID | Nome Oficial (GD) | Uso |
|---:|---|---|
| `113` | `Large Decorative Bricks` | Textura de tijolos grande para sobrepor em paredes lisas |
| `114` | `Medium Decorative Bricks` | Textura de tijolos média |
| `115` | `Small Decorative Bricks` | Textura de tijolos pequena |
| `233` | `Decorative Light Bricks` | Tijolos claros decorativos (alvenaria iluminada) |
| `234` | `Decorative Light Bricks Slab` | Faixa horizontal de tijolos claros |
| `235` | `Decorative Light Brick Edge` | Borda irregular de tijolos claros (quebra de borda reta) |
| `245` | `Decorative Black Bricks` | Tijolos escuros/sombra para desgaste e profundidade |
| `246` | `Decorative Black Brick Edge` | Borda irregular escura (efeito ruína/pedra quebrada) |
| `277` | `Decorative Colored Brick` | Tijolo solto colorível — saliências e relevo em muros |
| `278` | `Decorative Colored Half-Brick` | Meio-tijolo solto colorível — arremate de cantos |

#### 3D Lines de Tijolo (Extrusão 3D de Paredes e Torres)

| Peça | Bricks 3DL | Colored Bricks 3DL |
|---|---:|---:|
| Top Left | `551` (`Bricks 3DL Top Left`) | `614` (`Colored Bricks 3DL Top Left`) |
| Top Middle | `552` (`Bricks 3DL Top Middle`) | `615` (`Colored Bricks 3DL Top Middle`) |
| Half Top Middle | `553` (`Bricks 3DL Half Top Middle`) | `616` (`Colored Bricks 3DL Half Top Middle`) |
| Top Right | `554` (`Bricks 3DL Top Right`) | `617` (`Colored Bricks 3DL Top Right`) |
| Inner Corner | `555` (`Bricks 3DL Inner Corner`) | `618` (`Colored Bricks 3DL Inner Corner`) |
| Outer Corner | `556` (`Bricks 3DL Outer Corner`) | `619` (`Colored Bricks 3DL Outer Corner`) |
| Half Top Left | `557` (`Bricks 3DL Half Top Left`) | `620` (`Colored Bricks 3DL Half Top Left`) |
| Wide Slope | `558` (`Bricks 3DL Wide Slope`) | `621` (`Colored Bricks 3DL Wide Slope`) |
| Slope | `559` (`Bricks 3DL Slope`) | `622` (`Colored Bricks 3DL Slope`) |

---

### 2.2 Pedra / Rocha / Tile

#### Tiles Geométricos (Chão/Paredes de Pedra Polida e Masmorras)

| ID | Nome Oficial (GD) | Família / Uso |
|---:|---|---|
| `722` | `Light Grey Tile` | Bloco de pedra/azulejo cinza claro 1×1 |
| `723` | `Light Grey Tile Slab` | Laje cinza claro |
| `724` | `Small Light Grey Tile` | Mini-tile cinza claro |
| `730` | `Light Grey Tile Slope` | Rampa 1×1 cinza claro |
| `731` | `Light Grey Tile Wide Slope` | Rampa 2×1 cinza claro |
| `734` / `735` / `736` | `Black Tile` / `Black Tile Slab` / `Small Black Tile` | Equivalentes escuros (slopes: `732` `Black Tile Slope`, `733` `Black Tile Wide Slope`) |
| `713` / `714` | `White Tile Slope` / `White Tile Wide Slope` | Slopes de tile branco |
| `715` / `716` | `Dark Grey Tile Slope` / `Dark Grey Tile Wide Slope` | Slopes de tile cinza escuro |
| `738` | `Grey Patterned Tile ` | Bloco texturizado cinza |
| `1737–1742` | `Colored Patterned Tile` (`1737` Edge, `1738` Inner Corner, `1739` Outer Corner, `1740` Pipe, `1741` Pipe Base, `1742` Tile) | Tile estilizado colorível completo (Top 12 em *Change of Scene*) |

#### Rochas Tileáveis 4-Variações (Sem Padrão Repetitivo!)

Alterne os 4 IDs de cada família em grade 2×2 (ou aleatoriamente) para eliminar o efeito de textura repetida:

| Família | IDs Verificados | Nomes Oficiais (GD) |
|---|---|---|
| Gradient Rocks | `1861`, `1862`, `1863`, `1864` | `Tiled Gradient Rocks 1` a `4` |
| Stone Wall | `1865`, `1866`, `1867`, `1868` | `Tiled Stone Wall 1` a `4` |
| Cracked Rocks | `1869–1872`, `1882–1885` | `Tiled Cracked Rocks 1` a `8` |
| Rock Holes | `1874`, `1875`, `1876`, `1877` | `Tiled Rock Holes 1` a `4` |
| Jagged Rocks (miolo) | `1461`, `1462`, `1463`, `1464` | `Tiled Jagged Rocks 1` a `4` |

#### Jagged Rocks & Floating Rocks — Slopes e Fillers (`1769–1790`)

Conjunto completo para encostas rochosas e ilhas flutuantes (combinado com bordas `1625–1684`, base estética de *And Ever*):

| ID | Nome Oficial (GD) |
|---:|---|
| `1769` | `Jagged Rocks 1 Bottom-Right Slope` |
| `1770` | `Jagged Rocks 3 Bottom-Left Slope` |
| `1771` | `Jagged Rocks 2 Bottom-Left Slope` |
| `1772` | `Jagged Rocks 4 Bottom-Right Slope` |
| `1773` | `Jagged Rocks 1-2 Bottom-Right Wide Slope` |
| `1774` | `Jagged Rocks 3-4 Bottom-Right Wide Slope` |
| `1775` | `Jagged Rocks 1-2 Bottom-Left Wide Slope` |
| `1776` | `Jagged Rocks 3-4 Bottom-Left Wide Slope` |
| `1777` | `Bottom Right Floating Rocks Bottom-Left Slope` |
| `1778` | `Bottom Left Floating Rocks Bottom-Right Slope` |
| `1779` | `Top Right Floating Rocks Bottom-Right Slope` |
| `1780` | `Top Left Floating Rocks Bottom-Left Slope` |
| `1781` | `Bottom Right Floating Rocks Bottom-Left Slope Filler` |
| `1782` | `Bottom Left Floating Rocks Bottom-Right Slope Filler` |
| `1783` | `Top Right Floating Rocks Bottom-Right Slope Filler` |
| `1784` | `Top Left Floating Rocks Bottom-Left Slope Filler` |
| `1785` | `Bottom Right-Bottom Left Floating Rocks Bottom-Right Wide Slope` |
| `1786` | `Top Left-Top Right Floating Rocks Bottom-Right Wide Slope` |
| `1787` | `Bottom Right-Bottom Left Floating Rocks Bottom-Left Wide Slope` |
| `1788` | `Top Left-Top Right Floating Rocks Bottom-Left Wide Slope` |
| `1789` | `Bottom Right-Bottom Left Floating Rocks Bottom-Right Wide Slope Filler` |
| `1790` | `Top Left-Top Right Floating Rocks Bottom-Right Wide Slope Filler` |

> **Dica de cavernas/montanhas:** use `1625–1652` (`Jagged Rocks 1–4` bordas/cantos preenchidos) + `1653–1684` (`Jagged Rocks 1–4 Outline`) para contornos orgânicos de penhascos (Top 4–7 em *And Ever*).

---

### 2.3 Natureza / Grama / Folhagem

#### Blocos e Plataformas de Grama (1 Cor vs Two-Color)

| Função na Estrutura | Grass Block Clássico (`752–775`) | Two-Color Grass (`952–977`) |
|---|---:|---:|
| Square (isolado) | `759` (`Grass Block Square`) | `959` (`Two-Color Grass Block Square`) |
| Top (borda superior) | `752` (`Grass Block Top`) | `952` (`Two-Color Grass Block Top`) |
| Outer Corner | `753` (`Grass Block Outer Corner`) | `953` (`Two-Color Grass Block Outer Corner`) |
| Inner Corner | `754` (`Grass Block Inner Corner`) | `954` (`Two-Color Grass Block Inner Corner`) |
| Inner Fill / Base | `755` (`Grass Block Center`) | `955` (`Two-Color Grass Block Base`) |
| Pillar Top | `756` (`Grass Block Pillar Top`) | `956` (`Two-Color Grass Block Pillar Top`) |
| Pillar | `757` (`Grass Block Pillar`) | `957` (`Two-Color Grass Block Pillar`) |
| Two Adjacent Corners | `758` (`Grass Block Two Adjacent Corners`) | `958` (`Two-Color Grass Block Two Adjacent Corners`) |
| Slope 1×1 | `762` (`Grass Block Slope`) | `960` (`Two-Color Grass Block Slope`) |
| Wide Slope 2×1 | `763` (`Grass Block Wide Slope`) | `961` (`Two-Color Grass Block Wide Slope`) |
| Slope Connector | `764` (`Grass Block Slope Connector`) | `964` (`Two-Color Grass Block Slope Connector`) |
| Wide Slope Connectors | `765` (`...Connector 1`), `766` (`...Connector 2`) | `965` (`...Connector 1`), `966` (`...Connector 2`) |
| Platform Middle | `769` (`Grass Platform Middle`) | `967` (`Two-Color Textured Grass Platform Middle`) |
| Platform Side | `770` (`Grass Platform Side`) | `968` (`Two-Color Textured Grass Platform Side`) |
| Platform Slope / Wide | `771` (`...Slope`), `772` (`...Wide Slope`) | `969` (`...Slope`), `970` (`...Wide Slope`) |
| Platform Connectors | `773`, `774` (`Wide 1`), `775` (`Wide 2`) | `971`, `972` (`Wide 1`), `973` (`Wide 2`) |

#### Textured Grass Extras, Toppers, Arbustos & Vegetação

| ID | Nome Oficial (GD) | Função / Uso |
|---:|---|---|
| `903` / `904` | `Textured Grass Block Platform Side` / `Textured Grass Block Single Platform` | Plataformas finas de grama texturizada (1 cor) |
| `905` / `911` | `Textured Grass Base` / `Textured Grass Block Base Side` | Miolo e lateral de terreno texturizado (1 cor) |
| `974` / `975` | `Two-Color Textured Grass Block Platform Side` / `...Single Platform` | Plataformas finas Two-Color (grama + terra com 2 canais) |
| `976` / `977` | `Two-Color Textured Grass Block Base` / `...Base Side` | Miolo e lateral Two-Color |
| `1294` / `1295` | `Textured Grass Block Side` / `Textured Grass Block Top Corner` | Complementos laterais/cantos (Two-Color: `1296` / `1297`) |
| `1033–1040` | `Textured Grass Slope` (`1033–1036`) & `Two-Color Textured Grass Slope` (`1037–1040`) | Slopes, Wide Slopes e Connectors texturizados |
| `1471` | `Grass Block Topper` | Relva pendente para topo de qualquer bloco (terra, pedra, madeira) |
| `1472` | `Grass Block Topper Edge` | Extremidade da relva pendente (**#1 em *And Ever*** — 7,8% do nível!) |
| `1473` / `1496` | `Large Rock Pile` / `Small Rock Pile` | Pilhas de pedras naturais para base de plataformas |
| `907` / `908` / `909` / `910` | `Large Bush` / `Medium Bush` / `Small Bush` / `Tiny Bush` | Arbustos em 4 escalas para silhuetas orgânicas e fundo |
| `406–408`, `414`, `906`, `940–942` | `Patch of Grass` (1 a 8) | Tufos de grama variados para quebrar linhas retas |
| `939` | `Flower` | Flor decorativa |

---

### 2.4 Madeira / Industrial / Neon / Gradiente

#### Madeira (`1843`, `1873`, `1878–1881`)

| ID | Nome Oficial (GD) | Função / Uso |
|---:|---|---|
| `1873` | `Tiled Wooden Planks 1` | Tábuas tileáveis #1 (#17 global deco — **20,5% de *Coaster Mountain***!) |
| `1878` | `Tiled Wooden Planks 2` | Tábuas tileáveis #2 (alternar com `1873` para variedade natural) |
| `1879` | `Tiled Wooden Planks 3` | Tábuas tileáveis #3 |
| `1880` | `Tiled Wooden Planks 4` | Tábuas tileáveis #4 |
| `1881` | `Tiled Wooden Planks 5` | Tábuas tileáveis #5 |
| `1843` | `Wood Plank` | Tábua individual solta — pontes, vigas, trilhos, andaimes (5,1% em *Coaster Mountain*) |
| `1600` / `1601` | `Wooden Sign` / `Wooden Post` | Placa de madeira e poste vertical |

#### Industrial (`807–833` — Sets Light e Dark Completos)

| Função na Estrutura | Light Industrial | Dark Industrial |
|---|---:|---:|
| Top | `807` (`Light Industrial Block Top`) | `808` (`Dark Industrial Block Top`) |
| Corner | `809` (`Light Industrial Block Corner`) | `810` (`Dark Industrial Block Corner`) |
| Pillar | `811` (`Light Industrial Block Pillar`) | `812` (`Dark Industrial Block Pillar`) |
| Pillar Top | `813` (`Light Industrial Block Pillar Top`) | `814` (`Dark Industrial Block Pillar Top`) |
| Square | `815` (`Light Industrial Block Square`) | `816` (`Dark Industrial Block Square`) |
| Inner Square (miolo) | `823` (`Light Industrial Block Inner Square`) | `824` (`Dark Industrial Block Inner Square`) |
| Detalhes (Bolts / Hatch / Doors) | `817` (`...with Bolts`), `819` (`...with Hatch`), `821` (`...with Doors`) | `818` (`...with Bolts`), `820` (`...with Hatch`), `822` (`...with Doors`) |
| Colored Center (miolo colorível) | `825` (`Colored Center Industrial Block`) | *(serve para ambos)* |
| Slope 1×1 | `826` (`Light Industrial Block Slope`) | `827` (`Dark Industrial Block Slope`) |
| Wide Slope 2×1 | `828` (`Light Industrial Block Wide Slope`) | `829` (`Dark Industrial Block Wide Slope`) |
| Slope Connector | `830` (`Light Industrial Block Slope Connector`) | `831` (`Dark Industrial Block Slope Connector`) |
| Wide Slope Connector | `832` (`Light Industrial Block Wide Slope Connector`) | `833` (`Dark Industrial Block Wide Slope Connector`) |

#### Neon (`1162–1201` — Blocos e Outlines Luminosos)

| Função na Estrutura | Neon Block (`1162–1190`) | Neon Outline (`1191–1201`) |
|---|---:|---:|
| Square (isolado) | `1170` (`Neon Block Square`) | `1196` (`Neon Outline Square`) |
| Top / Side | `1162` (`Neon Block Top`), `1167` (`Neon Block Left`) | `1191` (`Neon Outline Top`) |
| Outer Corner | `1163` (`Neon Block Top Left Outer Corner`) | `1192` (`Neon Outline Outer Corner`) |
| Inner Corner | `1168` (`Neon Block Top-Left Inner Corner`) | `1194` (`Neon Outline Inner Corner`) |
| Inner / Center Fill | `1166` (`Neon Block Center Square`), `1186` (`Neon Block Inner Square`) | `1195` (`Neon Outline Center Square`) |
| Pillars (Vert./Horiz.) | `1164` (`...Vertical Pillar Top`), `1165` (`...Vertical Pillar`), `1175` (`...Bottom`), `1174` (`...Horizontal Pillar`), `1176` (`...Horizontal Pillar Left`) | `1193` (`Neon Outline Pillar Top`), `1197` (`Neon Outline Pillar`) |
| Cantos Combinados | `1179` (`Neon Block Four Corners` — **5,9% em *BER ZER KER***!), `1169` (`Two Top`), `1177` (`Two Opposite`), `1178` (`Three Bottom`), `1180` (`Two Left`), `1171–1173`, `1181–1185` | — |
| Slope / Wide Slope | `1187` (`Neon Block Slope`), `1188` (`Neon Block Wide Slope`) | `1198` (`Neon Outline Slope`), `1199` (`Neon Outline Wide Slope`) |
| Slope Connectors | `1189` (`...Slope Connector`), `1190` (`...Wide Slope Connector`) | `1200` (`...Slope Connector`), `1201` (`...Wide Slope Connector`) |

#### Colored Gradient (`1903–1911` — Lajes e Rampas com Degradê Embutido)

| ID | Nome Oficial (GD) | Função |
|---:|---|---|
| `1903` | `Colored Gradient Single Slab` | Laje única com gradiente suave |
| `1904` | `Colored Gradient Slab Middle` | Meio de laje contínua com gradiente |
| `1905` | `Colored Gradient Slab Side` | Extremidade lateral da laje |
| `1906` | `Colored Gradient Slope` | Rampa 1×1 com gradiente |
| `1907` | `Colored Gradient Wide Slope` | Rampa 2×1 com gradiente |
| `1908` | `Colored Gradient Slope Connector` | Conector para rampa 1×1 |
| `1909` | `Colored Gradient Wide Slope Connector` | Conector para rampa 2×1 |
| `1910` | `Colored Gradient Small Block` | Mini-bloco com gradiente |
| `1911` | `Colored Gradient Small Slab` | Mini-laje com gradiente |

---

## 3. Props Arquitetônicos, Pixel Art 2.2 e Animações

### 3.1 Correntes (`41`, `106`, `107`, `110`, `498`, `499`)

| ID | Nome Oficial (GD) | Uso |
|---:|---|---|
| `41` | `Tall Chain` | Corrente vertical longa (sustentar plataformas e gaiolas) |
| `106` | `Large Wide Chain` | Corrente larga pesada (castelos, dungeons, pontes) |
| `107` | `Small Wide Chain` | Corrente larga curta |
| `110` | `Small Chain` | Corrente fina curta |
| `498` | `Chain Link` | Elo individual (monte correntes curvas ou inclinadas) |
| `499` | `Chain Base` | Argola/ancoragem de parede ou teto para fixar a corrente |

### 3.2 Pilares, Bandeiras, Caixas e Crânios (Pixel Art 2.2)

| Categoria | ID | Nome Oficial (GD) | Uso |
|---|---:|---|---|
| **Pilares** | `2360` | `Pillar Top Pixel Art` | Capitel/topo do pilar |
| | `2361` | `Pillar Center Pixel Art` | Fuste repetível do pilar |
| | `2362` | `Pillar Bottom Pixel Art` | Base intacta do pilar |
| | `2363` | `Broken Pillar Bottom Pixel Art` | Base de pilar quebrado (ruínas) |
| | `2364` | `Pillar Head Pixel Art` | Cabeça/topo isolado |
| **Bandeiras** | `3381` | `Small Banner Pixel Art Short` | Estandarte estreito curto |
| | `3382` | `Small Banner Pixel Art Long` | Estandarte estreito longo |
| | `3383` | `Large Banner Pixel Art Short` | Estandarte largo curto |
| | `3384` | `Large Banner Pixel Art Long` | Estandarte largo longo (salões e torres) |
| **Caixas / Props** | `2416` | `Wooden Crate Pixel Art 1` | Caixa de madeira #1 |
| | `2417` | `Wooden Crate Pixel Art 2` | Caixa de madeira #2 |
| | `2418` | `Wooden Crate Pixel Art 3` | Caixa de madeira #3 |
| | `2133` | `Pot Pixel Art` | Vaso/jarro decorativo |
| **Crânios** | `2136` | `Detailed Skull Pixel Art` | Crânio detalhado |
| | `2338` | `Skull Pixel Art` | Crânio simples |
| | `2340` | `Shaded Skull Pixel Art` | Crânio sombreado |

### 3.3 Fogo Animado, Brilhos & Fumaça Animada

| Categoria | ID | Nome Oficial (GD) | Uso |
|---|---:|---|---|
| **Fogo Vetorial** | `920` | `Large Fire Animation` | Chama grande (braseiros, lava, fogueiras) |
| | `921` | `Thin Fire Burst Animation` | Labareda fina explosiva |
| | `923` | `Thin Fire 1 Animation` | Chama fina vertical #1 (tochas) |
| | `924` | `Thin Fire 2 Animation` | Chama fina vertical #2 (alternar com `923`) |
| | `2023` / `2034` | `Small Animated Fireball` / `Small Flame Animation` | Bola de fogo / chama pequena (2.2) |
| **Fogo Pixel Art 2.2** | `2629` / `3484` | `Large Animated Fire Pixel Art 1` / `Large Animated Fire Pixel Art 2` | Fogueiras e tochas grandes em estilo pixel |
| | `3482` / `3483` | `Small Animated Fire Pixel Art` / `Medium Animated Fire Pixel Art` | Chamas pequena e média em estilo pixel |
| | `3303` / `2630` / `3304` | `Tiny Animated Fire Pixel Art 1` / `2` / `3` | Velas, brasas e micro-tochas pixel |
| **Brilho & Sparkle** | `1019` / `1020` / `1021` | `Large` / `Medium` / `Small Rotating Shine` | Brilho estrelado giratório (gemas, magia, tochas) |
| | `1519` | `Tiny Sparkle Animation` | Cintilação delicada (usada em *Coaster Mountain*) |
| | `2024` | `Shine Animation` | Pulso de brilho animado (2.2) |
| **Fumaça Animada** | `2041` | `Gradient Smoke Animation` | Fumaça suave subindo verticalmente (chaminés, tochas, lava) |
| | `2042` | `Angled Gradient Smoke Animation` | Fumaça suave inclinada (vento, névoa direcional) |

### 3.4 Partículas & Formas de Atmosfera (`3801–3990` + `2065`)

Objetos leves de atmosfera (sem hitbox) ideais para poeira suspensa, névoa, nuvens, faíscas e arte abstrata. Em *Astralith*, o `3802` sozinho soma **9,5% do nível**.

| Categoria | ID | Nome Oficial (GD) | Uso |
|---|---:|---|---|
| **Emissor 2.2** | `2065` | `Custom Particles` | Sistema de partículas nativo configurável (poeira, neve, brasas — muito usado em *The Towerverse* e *BER ZER KER*) |
| **Geométricas** | `3801` / `3806` | `Hexagon Particle` / `Hollow Hexagon Particle` | Padrões sci-fi, colmeias, bokeh (7,4% somados em *Coaster Mountain*) |
| | `3802` / `3807` | `Circle Particle` / `Hollow Circle Particle` | Poeira, orbes, bokeh, micro-detalhes (**#1 em *Astralith***!) |
| | `3803` / `3804` | `Triangle Particle` / `Star Particle` | Estilhas, céu estrelado, confete |
| | `3833` / `3904` / `3936` / `3946` | `Line` / `Crescent` / `Simple Diamond` / `Leaf Particle` | Linhas de velocidade, luas, brilhos losangulares, folhas (4.480× `3946` em *CITYFADE*!) |
| **Brilho & Fogo** | `3825` | `Glow Ball Particle` | Esfera de brilho leve (vagalumes, poeira mágica) |
| | `3826` | `Flame Particle` | Faísca/língua de fogo estática |
| | `3827` / `3828` | `Glow Star Particle` / `Glow Point Particle` | Estrela brilhante / ponto de luz |
| | `3831` / `3832` | `Gradient Line Particle` / `Bidirectional Glow Line Particle` | Raios suaves uni e bidirecionais |
| **Fumaça & Nuvens** | `3829` | `Smoke Ball Particle` | Esfera de fumaça macia |
| | `3845` | `Cartoon Smoke Puff Particle` | Nuvem/fumaça estilizada |
| | `3846` | `Smoke Particle` | Pluma orgânica de fumaça |
| | `3981` / `3982` / `3983` | `Smoke Cloud Particle 1` / `2` / `3` | Bancos de névoa e nuvens volumétricas (2,6% `3982` em *Aperture*!) |
| | `3984` | `Cloud Particle 2` | Nuvem atmosférica ampla |
| **Halos & Coroas 2.2** | `3958` / `3959` / `3960` | `Glow Particle` / `Thick Glow Particle` / `Very Thick Glow Particle` | Halos radiais com 3 níveis de densidade no núcleo |
| | `3961` | `Inverted Glow Circle Particle` | Vinheta/anel de brilho invertido (borda brilhante, centro vazado) |
| | `3962` | `Hollow Glow Oval Particle` | Halo oval oco (portais, halos celestes) |
| | `3963` | `Radial Glow Oval Particle` | Brilho oval radial (feixes achatados, reflexos no chão/água) |
| | `3964` | `Sun Corona Particle` | Coroa solar / explosão de luz radiante |

---

## 4. Glows, Gradientes e Iluminação Volumétrica

### Regra Crítica de Direção & Falloff (NÃO Confunda Radial vs. Direcional!)

1. **Radial 360° (`1886`, `1887`, `1888` — `Glow Orb`):**
   - **Falloff:** centro luminoso que desaparece suavemente para `0%` de alfa em **todas as bordas (360°)** — **zero arestas secas**.
   - **Onde usar:** flutuando livremente no espaço! Luz de tochas, olhos, lâmpadas, neblina atmosférica gigante (`scale 4–12`, Blending `17=1`, opacidade baixa `0.10–0.30`), ambient occlusion escuro (cor preta **sem** blending, opacidade `0.25–0.45`).
2. **Gradiente Linear Direcional (`503`, `1011`, `1291–1293` — `Straight Glow`):**
   - **Falloff:** começa em intensidade máxima numa **borda reta dura (hard bottom edge)** e dissipa suavemente em **uma única direção** (para cima na rotação `0°`).
   - **Onde usar:** **SEMPRE encostado exatamente em uma superfície** (chão, teto, parede, borda de bloco, borda da tela) ou em **pares espelhados (`5=1`) base-com-base** para formar um feixe suave para os dois lados. **Nunca** deixe `1011` ou `503` flutuando solto no meio do ar — a borda reta dura cria uma "cicatriz" visível!
3. **Linha Simétrica (`1754` — `Thin Line Glow`):**
   - **Falloff:** dissipa suavemente para **ambos os lados** de uma linha fina central. Ideal para lasers, filetes neon, raios de luz finos e rim light em contornos.

### 4.1 Glows Orbs & Gradientes Lineares

| ID | Nome Oficial (GD) | Tipo de Falloff / Uso Principal |
|---:|---|---|
| `1888` | `Large Glow Orb` | **Radial 360° grande** — iluminação volumétrica, névoa, bloom principal (#6 global deco!) |
| `1886` | `Medium Glow Orb` | **Radial 360° médio** — luzes médias, halo de tochas/orbs (#21 global) |
| `1887` | `Small Glow Orb` | **Radial 360° pequeno** — pontos de luz, faíscas, brilho de joias (#13 global) |
| `1011` | `Straight Large Glow` | **Linear largo (hard bottom edge)** — sombras profundas em blocos, luz de fundo, feixes largos (#7 global) |
| `1012` / `1013` | `Large Glow Outer Corner` / `Large Glow Inner Corner` | Cantos externo e interno largos para fechar `1011` sem sobreposição (#28 global) |
| `503` | `Straight Medium Glow` | **Linear médio (hard bottom edge)** — shading de plataformas e blocos (#20 global) |
| `504` / `505` | `Outer Corner Medium Glow` / `Inner Corner Medium Glow` | Cantos externo e interno médios para fechar `503` |
| `1292` | `Straight Small Glow` | **Linear curto (hard bottom edge)** — rim light fino, sombra de contato (#16 global) |
| `1009` / `1010` | `Small Glow Outer Corner` / `Small Glow Inner Corner` | Cantos externo e interno curtos para fechar `1292` |
| `1291` / `1293` | `Half Medium Glow` / `Half Large Glow` | Metade da largura (15u) para plataformas curtas/encaixes estreitos |
| `1754` | `Thin Line Glow` | **Simétrico dos 2 lados** — brilho de contorno, neon, lasers (#9 global) |

### 4.2 Glows para Rampas (Slopes & Slope Corners)

| Tamanho | Slope 1×1 Glow | Slope 2×1 Glow | Corner Slope 1×1 | Corner Slope 2×1 |
|---|---:|---:|---:|---:|
| **Small** | `1760` (`Small One Block Slope Glow`) | `1761` (`Small Two Block Slope Glow`) | `1271` (`Small One Block Slope Corner Glow`) | `1272` (`Small Two Block Slope Corner Glow`) |
| **Medium** | `1758` (`Medium One Block Slope Glow`) | `1759` (`Medium Two Block Slope Glow`) | `1273` (`Medium One Block Slope Corner Glow`) | `1274` (`Medium Two Block Slope Corner Glow`) |
| **Large** | `1762` (`Large One Block Slope Glow`) | `1763` (`Large Two Block Slope Glow`) | `1269` (`Large One Block Slope Corner Glow`) | `1270` (`Large Two Block Slope Corner Glow`) |

### 4.3 Shiny Block Bases & Gradientes Internos 2.2 (`2950–2960`)

Excelentes para dar **shading contido dentro do bloco** (sem vazar luz para fora da silhueta):

| ID | Nome Oficial (GD) | Uso |
|---:|---|---|
| `2950` | `Shiny Block Base Gradient Halves` | Bloco 1×1 dividido em 2 metades com gradiente interno |
| `2951` | `Shiny Block Base Gradient Quarters` | Bloco 1×1 em 4 quadrantes com gradiente interno |
| `2952` | `Small Shiny Block Base` | Base pequena (0,5×0,5) lisa com brilho |
| `2953` | `Small Shiny Block Base Vertical Halves` | Base pequena dividida verticalmente |
| `2954` | `Small Shiny Block Base Checkered` | Base pequena xadrez (Top 8 em *WANNACRY*!) |
| `2955` | `Small Shiny Block Base One Quarter` | 1 quadrante pequeno |
| `2956` | `Small Shiny Block Base Diagonal Quarters` | 4 quadrantes diagonais pequenos |
| `2957` | `Small Shiny Block Base Diagonal Halves` | 2 metades diagonais pequenas |
| `2958` | `Small Shiny Block Base One Diagonal Quarter` | 1 quarto diagonal pequeno |
| `2959` | `Small Shiny Block Base Gradient Halves` | Base pequena em 2 metades com gradiente |
| `2960` | `Small Shiny Block Base Gradient Quarters` | Base pequena em 4 quadrantes com gradiente |

---

## 5. Triggers Essenciais do GD 2.2 & Tabela de Raw Keys

### 5.1 Triggers Verificados (`objects.csv`)

| Categoria | ID | Nome Oficial (GD) | Função |
|---|---:|---|---|
| **Cor & Visibilidade** | `899` | `Color Trigger` | Altera cor RGB, opacidade (`35`) e blending (`17`) de um canal (`23`) (#3 global) |
| | `1006` | `Pulse Trigger` | Pulsa cor/HSV temporariamente em canal ou grupo (#2 global) |
| | `1007` | `Alpha Trigger` | Controla opacidade (`35`) de um Group ID ao longo do tempo (#5 global) |
| | `1049` | `Toggle Trigger` | Liga/desliga completamente um Group ID (#4 global) |
| | `2903` | `Gradient Trigger` | Cria degradês fullscreen/por camada em tempo real (GD 2.2 — #8 global!) |
| **Movimento & Animação** | `901` | `Move Trigger` | Move Group ID em X/Y com easing ou segue alvo/player (#1 global!) |
| | `1346` | `Rotate Trigger` | Rotaciona Group ID em torno de centro/pivô (#6 global) |
| | `1347` | `Follow Trigger` | Faz um grupo copiar movimento de outro grupo (parallax!) |
| | `2067` | `Scale Trigger` | Escala dinâmica em X/Y de um grupo (GD 2.2 — #9 global) |
| | `1585` | `Animate Trigger` | Troca estado de animação de monstros/props animados |
| | `3033` | `Keyframe Animation Trigger` | Animação por keyframes 2.2 (muito usada em *WANNACRY*) |
| **Fluxo & Lógica** | `1268` | `Spawn Trigger` | Dispara outros triggers (loops, reutilização, atrasos — #7 global) |
| | `1616` | `Stop Trigger` | Interrompe triggers ativos em um Group ID |
| | `1912` | `Random Trigger` | Escolhe aleatoriamente entre dois Group IDs |
| | `3602` | `SFX Trigger` | Dispara efeitos sonoros nativos 2.2 |
| **Câmera (GD 2.2)** | `1913` | `Zoom Camera Trigger` | Ajusta o zoom da câmera (enquadramento cinematográfico) |
| | `1914` | `Static Camera Trigger` | Trava a câmera em um objeto/ponto fixo |
| | `1916` | `Offset Camera Trigger` | Desloca o centro da câmera em X/Y *(Atenção: `1915` é `No Enter Effect Trigger`, NÃO Offset Camera!)* |
| | `2015` | `Rotate Camera Trigger` | Inclina/rotaciona a câmera |
| | `2062` | `Edge Camera Trigger` | Define limites (paredes) para a câmera |
| | `1520` | `Shake Trigger` | Tremor de câmera em impactos e batidas |
| **Area Triggers (GD 2.2)** | `3006` | `Area Move Trigger` | Move objetos automaticamente pela proximidade de um centro/player |
| | `3007` | `Area Rotate Trigger` | Rotaciona objetos pela proximidade |
| | `3008` | `Area Scale Trigger` | Escala objetos pela proximidade |
| | `3009` | `Area Fade Trigger` | Altera opacidade pela proximidade |
| | `3010` | `Area Tint Trigger` | Tinge objetos pela proximidade (iluminação reativa!) |
| | `3011–3015` | `Edit Area Move` / `Rotate` / `Scale` / `Fade` / `Tint Trigger` | Modifica em tempo real um Area Trigger ativo |
| | `3016` | `Advanced Follow Trigger` | Perseguição com física/inércia/rotação automática |
| | `3024` | `Area Stop Trigger` | Interrompe Area Triggers ativos |
| **Shaders (GD 2.2)** | `2904` | `Shader Trigger` | Define quais Z-Layers recebem shaders |
| | `2914` | `Radial Blur Shader Trigger` | Desfoque radial cinematográfico |
| | `2923` | `Edit Color Shader Trigger` | Color grading global (brilho, contraste, saturação) |

---

### 5.2 Tabela de GD Raw Object Property Keys

Formato raw da string de objeto: `key1,val1,key2,val2,...;` (1 bloco = `30` unidades; primeiro bloco da grade centrado em `x = 15, y = 15`).

| Key | Propriedade | Tipo / Valores | Notas Práticas |
|---:|---|---|---|
| `1` | **Object ID** | Inteiro | ID verificado neste catálogo |
| `2` | **Posição X** | Float (unidades GD) | `15, 45, 75...` = centros da grade |
| `3` | **Posição Y** | Float (unidades GD) | `15` = 1ª linha acima do chão |
| `4` | **Flip Horizontal** | `0` ou `1` | `1` espelha no eixo X |
| `5` | **Flip Vertical** | `0` ou `1` | `1` espelha no eixo Y (útil para espelhar `1011`/`503`) |
| `6` | **Rotação** | Float (graus) | Sentido horário (`0`, `90`, `180`, `270` ou ângulo livre) |
| `7` | **Red (R)** | `0–255` | Canal vermelho em Color/Pulse Triggers (`899`, `1006`) |
| `8` | **Green (G)** | `0–255` | Canal verde em Color/Pulse Triggers |
| `9` | **Blue (B)** | `0–255` | Canal azul em Color/Pulse Triggers |
| `10` | **Duration** | Float (segundos) | Tempo de transição em Color, Move, Alpha, Rotate, Scale |
| `17` | **Blending** | `0` ou `1` | `1` ativa **Additive Blending** no Color Trigger (`899`) — obrigatório para glows brilhantes! |
| `21` | **Main Color Channel** | Inteiro (`1–999` ou especial) | Canal de cor principal do objeto (`1004` = White/Obj) |
| `22` | **Detail Color Channel** | Inteiro (`1–999` ou especial) | Canal de cor secundária/detalhe (essencial em Two-Color blocks) |
| `23` | **Target Color Channel** | Inteiro | Canal alvo do Color Trigger (`899`): `1000`=BG, `1001`=Ground 1, `1002`=Line, `1004`=Obj, `1009`=Ground 2, `1–999`=custom |
| `24` | **Z-Layer** | Inteiro ímpar (`-5` a `11`) | Camada de profundidade relativa ao player (ver tabela abaixo) |
| `25` | **Z-Order** | Inteiro (ex.: `-100` a `100`) | Ordenação fina **dentro** da mesma Z-Layer (maior = na frente) |
| `32` | **Scale (Uniforme)** | Float (padrão `1`) | Escala proporcional X e Y (`> 2.0` muito usado para macro-silhuetas e névoa!) |
| `35` | **Opacity** | Float (`0.0–1.0`) | Opacidade em Color Trigger (`899`) e Alpha Trigger (`1007`) |
| `57` | **Group IDs** | String separada por `.` | Ex.: `1.5.12` (um objeto pode pertencer a vários grupos) |
| `64` | **Don't Fade** | `0` ou `1` | `1` desativa fade nas bordas da tela (**padrão em 72–99% dos objetos de Mythics!**) |
| `67` | **Don't Enter** | `0` ou `1` | `1` desativa efeito de entrada na borda da tela (use junto com `64=1` em deco/BG!) |
| `103` | **High Detail** | `0` ou `1` | `1` marca objeto como LDM-ocutável (partículas extras, detalhes finos) |
| `128` | **Scale X** | Float (GD 2.2) | Escala horizontal independente (estica retângulos, feixes, nuvens) |
| `129` | **Scale Y** | Float (GD 2.2) | Escala vertical independente (colunas, cortinas de luz, sombras) |

#### Mapa de Z-Layers (Key `24`)

| Valor da Key `24` | Camada no Editor | Posição em Relação ao Player | Uso Típico em Mythics |
|---:|---|---|---|
| `-5` | **B5** | Fundo profundo (atrás de tudo) | Céu, lua, montanhas distantes, BG parallax |
| `-3` | **B4** | Fundo distante | Arquitetura de fundo, silhuetas secundárias |
| `-1` | **B3** | Fundo médio | Pilares de fundo, névoa traseira, paredes de caverna |
| `1` | **B2** | Fundo próximo | Detalhes atrás dos blocos jogáveis, glow traseiro |
| `3` | **B1** | Plano principal (atrás do player) | Preenchimento dos blocos jogáveis e texturas base |
| `5` | **T1** | Frente do player (plano 1) | Overlays de blocos, 3DL, vegetação, iluminação sobre estruturas |
| `7` | **T2** | Primeiro plano (plano 2) | Partículas de atmosfera, fumaça, feixes de luz |
| `9` | **T3** | Primeiro plano próximo | Glows volumétricos frontais, molduras de primeiro plano |
| `11` | **T4** | Frente absoluta | Vinheta, silhuetas de foreground extremo, efeitos de tela |
