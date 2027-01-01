# gd-level-builder

Agent Skill para **construir, decorar, iluminar e validar níveis do Geometry Dash 2.2** ao vivo no editor via [GD AI Bridge](https://github.com/RibomX/GD-AI-bridge) (`gd-ai-bridge-mcp`), fundamentada na análise empírica de **1.428.564 objetos** extraídos de **12 níveis Mythic, Legendary e Epic**.

Compatível com o padrão universal de skills (`SKILL.md` + `references/`): **Antigravity**, **Claude Code**, **Cursor**, **Codex** e qualquer agente MCP compatível.

---

## O que esta skill resolve

Em vez de deixar a IA improvisar tudo com blocos `211` chapados, perder objetos fora da câmera ou quebrar camadas/iluminação, a skill impõe 6 pilares de engenharia visual:

1. **Camera-First Framing ("O que o player realmente enxerga"):** Orçamento exato do viewport `16:9` em `zoom = 1.0` (`~570 × 320 units`, onde apenas `y = 0 .. 295` fica visível no Cube sobre o chão). Obriga definir um *Camera Plan* ou programar triggers explícitos de câmera (`1913` Zoom, `1916` Offset, `1914` Static — alertando que `1915` é *No Enter Effect*).
2. **Anti-Culling no Save & Play:** Flags obrigatórias `64,1,67,1` (`Don't Fade` + `Don't Enter`) em fundos/arquitetura/luz de níveis Classic e limite rígido **`scale_x/y <= 4.0`** com tiling modular de 1–4 blocos para evitar *pop-out* por frustum culling de pivô.
3. **Estratificação de Z-Layers & Spritesheet Batching:** Uso correto das camadas GD 2.2 (`-5` B5 até `11` T4) e proteção contra bugs de *cross-spritesheet batching* (ex.: objetos animados de `FireSheet_01` como `920`/`923`/`924` nunca ficam no mesmo Z-Layer de paredes `211`).
4. **Catálogo verificado de Object IDs do GD 2.2:** Mapeamento conferido diretamente contra `objects.csv` — Quarter Circles (`1830–1838`), 3D Lines (`507`, `508`, `579`, `514`, `614–622`), Slopes (`693`, `694`), Micro-shapes (`1764–1767`, `916`, `917`), tilesets sem emenda (tijolos, pedras/rochas, madeira, grama, industrial, neon, gradiente), props Pixel Art 2.2, fogo animado, partículas, glows e triggers.
5. **Continuidade Modular & Ligação de Materiais (Joinery):** Uso obrigatório de *Prefabs canônicos* reutilizados sem drift entre seções (evitando props repetidos inconsistentes) e trims de transição (`1767`, `507`/`579`, `1753`, `1472`) + sombras de contato (`503`/`1011` escuro sem Blending `17,0`) em toda junção entre materiais.
6. **Iluminação Volumétrica Fílmica (Dark-RGB Additive Blending):** Controle de brilho com valores RGB baixos em canais com `17,1` (`20–45` god rays/névoa, `60–90` janelas/arcos, `70–120` halos quentes) para evitar clipping branco, usando `1888` alongado no ar e reservando `1011`/`503` apenas ancorados rente a bordas sólidas.
7. **Animação & Triggers 2.2:** Tabela oficial de `EasingType` (`0..18`), chaves raw verificadas (`Move 901`, `Pulse 1006`, `Rotate 1346`, `Scale 2067`, `Follow 1347`, `Spawn 1268`, `Stop 1616`, `Toggle 1049`, `Camera 1913/1914/1916`, `Keyframes 3032/3033`, `Area Triggers 3006–3010`) e receitas prontas de `Randomize Start (106,1)`, Spawn Loops (`62,1,87,1`), Parallax multi-camada e sync musical.

---

## Base de Dados Empírica (12 Níveis — 1.428.564 Objetos)

| Nível | Tier / Rating | Level ID | Objetos | `Don't Fade` | `Scale > 4` | Destaques (Top IDs) |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| **The Towerverse** | Mythic | `102814497` | 63.946 | 1,2% | 9,9% | `1011`, `1`, `914` |
| **Astralith** | Mythic | `106517747` | 163.526 | 96,8% | 8,4% | `3802` (15.587!), `211`, `1767` |
| **Aperture** | Mythic | `116284799` | 92.151 | 45,6% | 8,2% | `211`, `1830`, `3621` |
| **Rage Quit** | Mythic | `110044659` | 31.938 | 46,7% | 10,9% | `211`, `1888`, `579` |
| **WANNACRY** | Mythic | `110774330` | 69.997 | 79,2% | 7,2% | `211`, `917`, `693` |
| **BER ZER KER** | Mythic | `110774313` | 36.758 | 40,4% | 9,0% | `1888`, `1179`, `1764` |
| **CITYFADE** | Mythic | `104529377` | 138.399 | 72,4% | 4,2% | `1837` (15.092!), `211`, `507` |
| **And Ever** | Legendary | `97493518` | 29.852 | 99,7% | 21,3% | `1472`, `1888`, `901` |
| **Coaster Mountain** | Legendary | `98170000` | 70.502 | 0,2% | 1,6% | `694` (14.446!), `1873` (14.422!), `917` |
| **CastleMania** | Epic Castle | `65044525` | 415.722 | 92,7% | 0,8% | `211`, `1767`, `507` |
| **Change of Scene** | Epic | `90475473` | 69.191 | 99,9% | 6,6% | `1006`, `211`, `579` |
| **White Space** | Epic | `77292103` | 246.582 | 84,5% | 4,8% | `579`, `507`, `1767` |

---

## Estrutura do Repositório

```text
gd-level-builder/
├── SKILL.md                           # Entrada principal da skill (workflow em 6 fases e regras)
├── references/
│   ├── visual-architecture.md         # Câmera, anti-culling, Z-layers, joinery, prefabs e Blending
│   ├── object-catalog.md              # Catálogo verificado de IDs do GD 2.2, triggers e raw keys
│   ├── triggers-and-animations.md     # Triggers 2.2, EasingType, Spawn Loops, Parallax e Keyframes
│   └── mythic-analysis.md             # Telemetria completa dos 12 níveis (Top 10/mapa + Top 30/20 global)
├── README.md
├── LICENSE
└── .gitignore
```

---

## Pré-requisitos

- **Geometry Dash 2.2** com **Geode** instalado
- Mod **[GD AI Bridge](https://github.com/RibomX/GD-AI-bridge)** na pasta `geode/mods/`
- **Node.js 18+** para rodar o servidor MCP `gd-ai-bridge-mcp`

Exemplo de configuração MCP (`mcp_config.json`):

```json
{
  "mcpServers": {
    "geometry-dash": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "gd-ai-bridge-mcp"]
    }
  }
}
```

*(No macOS/Linux, use `"command": "npx"` e `"args": ["-y", "gd-ai-bridge-mcp"]`.)*

---

## Como Instalar

### Antigravity (Global)

```powershell
# Windows (PowerShell)
git clone https://github.com/Jaokk13/gd-level-builder.git "$env:USERPROFILE\.gemini\config\skills\gd-level-builder"
```

```bash
# macOS / Linux
git clone https://github.com/Jaokk13/gd-level-builder.git ~/.gemini/config/skills/gd-level-builder
```

### Claude Code / Cursor / Codex / CLI Universal

```bash
# Global (Claude Code)
git clone https://github.com/Jaokk13/gd-level-builder.git ~/.claude/skills/gd-level-builder

# Ou por projeto (universal)
git clone https://github.com/Jaokk13/gd-level-builder.git .agents/skills/gd-level-builder
```

---

## Licença

Distribuído sob a licença [MIT](./LICENSE).
