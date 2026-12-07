# HELD — Guardião da Floresta

Jogo de ação e plataforma 2D (side-scroller no plano X–Z) desenvolvido na **Unreal Engine 4.27.2**, com **Paper2D** (PaperSprite, PaperFlipbook) e **todo o gameplay em Blueprints**.

Você controla **Held**, o guardião da floresta, atravessando fases com inimigos e armadilhas. Cada fase termina em uma **arena de boss multiestágio**, com plataformas em alturas diferentes e padrões de ataque que mudam conforme a vida do chefe diminui. O ritmo das lutas é inspirado em jogos de chefes como Cuphead, sem copiar arte, personagens ou cenários oficiais.

## Feito por

- Leonardo Castro
- Renan Zorzal Berger
- Samuel Moura dos Santos

## Controles

| Tecla / botão | Ação |
|---|---|
| **A / D** ou **setas** | Mover |
| **Espaço** | Pular |
| **Shift esquerdo** | Dash |
| **Botão esquerdo do mouse** | Espada (segure para carregar) |
| **Botão direito do mouse** | Parry |
| **F** | Arremessar fruta |
| **E** | Interagir |
| **Esc** | Pausar |

## Conteúdo do jogo

### Fases (mapas)

| Mapa | Fase |
|---|---|
| `L_MainMenu` | Menu principal |
| `L_01_Floresta` | Floresta |
| `L_02_Industrial` | Industrial |
| `L_03_Cidade` | Cidade |
| `L_04_Nucleo` | Núcleo |
| `L_05_Coracao` | Coração |
| `L_Ending` | Final |
| `L_TestMechanics` | Mapa de testes de mecânicas |

### Mecânicas do jogador

- Movimento, pulo e dash.
- Ataque de espada com carga e parry (defesa que rebate ataques parryáveis).
- Arremesso de frutas como ataque à distância.
- Interação com terminais de lore, checkpoints, saídas e portões.
- Vida, dano e sistema de salvamento e preferências.

### Inimigos

Walker Guard, Runner Bot, Jumper Bot, Shooter Bot e Flying Bot, todos derivados de uma base comum de inimigo.

### Armadilhas e elementos de cenário

Serras, espinhos, lasers, ventiladores, esteiras, esmagadores, plataformas móveis, plataformas que caem, plataformas unidirecionais e feixes de arena.

### Bosses

Cinco chefes, um por fase final, com identidade visual própria e padrões de ataque que mudam por etapas: **Forest**, **Forge**, **City**, **FUMEC** e **Core**. Os projéteis são parryáveis ou não, o que exige ler os telegraphs de cada ataque.

## Tecnologia e arquitetura

- Unreal Engine **4.27.2** (Paper2D).
- Gameplay em **Blueprints**: `BP_HeldPlayer` com componentes reutilizáveis (`AC_HeldCombat`, `AC_HeldHealth`), `BP_EnemyBase`, `BP_BossBase`, `BP_HazardBase`, interfaces (`BPI_Damageable`, `BPI_Parryable`), GameMode, GameInstance e SaveGame.
- Interface em UMG, com menu, HUD e pausa.
- Mapa inicial: `L_MainMenu`.

## Como abrir o projeto

1. Instale a Unreal Engine **4.27.2**.
2. Clone o repositório:
   ```
   git clone https://github.com/RenanZorzal/HELD.git
   ```
3. Abra `HELD_Guardiao_da_Floresta.uproject` com a Unreal 4.27.2. Se o editor pedir, aceite compilar os módulos.
4. Pressione **Play** (o mapa inicial é o menu principal).

## Estrutura

```
Config/    Configurações do projeto (Engine, Game, Input, Editor)
Content/   Assets do jogo (Blueprints, mapas, arte, animações, UI)
HELD_Guardiao_da_Floresta.uproject
```
