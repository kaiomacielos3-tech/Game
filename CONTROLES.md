# Controles — The Cube of Us

Sistema de entrada **data-driven**, inspirado em *The Last of Us Part II*. Como o jogo é em HTML/JavaScript (Three.js), a implementação é em JS em vez de Unity Input System / Enhanced Input, mas segue a mesma separação de camadas.

## Arquitetura (camadas)
1. **Dados** — tabelas `ACT` (ações), `PRE` (esquemas padrão / mão esquerda / mão direita) e `SDEF` (sensibilidades). Equivalem a ScriptableObjects/Data Assets. Podem ser exportados e importados como JSON (botão *Exportar JSON* no mapeamento; arquivo de referência: `src/input-actions.json`).
2. **Dispositivos** — teclado, mouse (botões, roda, delta), gamepad (Gamepad API, layout padrão PlayStation/DualSense/DualShock) e toque (botões da tela). Teclado/mouse e controle funcionam **ao mesmo tempo**; o dispositivo "ativo" (para dicas na tela) é o último usado e muda sozinho.
3. **`IN` (PlayerInputHandler)** — avalia, a cada quadro, cada ligação (`binding`) com seu **tipo** e **contexto**, e emite eventos por ação.
4. **Gameplay** — só se inscreve nos eventos (`IN.on`). Nenhum sistema lê tecla ou botão diretamente.

## Ligação (binding)
`{ i: 'Pad:7', t: 'press|hold|tap|double|tapHold', c: 'any|aim|free', h: ms }`
- **i**: entrada bruta (`Key:KeyW`, `Mouse:2`, `Wheel:Up`, `Pad:6` …).
- **t** (tipo): `press` = ativo enquanto pressionado (eventos `down`/`up`); `hold` = ativa após `h` ms (eventos `hold`/`holdEnd`); `tap` = toque curto (evento `tap`); `double` = toque duplo (evento `double`); `tapHold` = toque curto (`tap`) **ou** segurar (`hold`).
- **c** (contexto): `any`, `aim` (só mirando) ou `free` (só sem mirar). O contexto é checado ao pressionar e, em `press`, também enquanto segura (soltar a mira cancela o disparo).
- Toques mais rápidos que um quadro não se perdem (latch), importante em celulares com poucos FPS.

## Comportamentos contextuais (como no TLOU2)
- **Mirando (L2 / botão direito):** R2 = atirar · □ = trocar de ombro · ✕ = luneta do rifle · L3 = prender a respiração (precisão máxima por até 3 s) · no teclado, Shift passa a ser *prender respiração*.
- **Sem mirar:** R2 toque = recarregar · R2 segurar = arremesso rápido · □ = corpo a corpo · ✕ = pular/escalar · L3 = olhar para a bancada (assistência de câmera).
- **L1 (controle):** toque = esquivar (i-frames curtos, recarga de 0,9 s) · segurar = correr. Os dois não se sobrepõem (toque < 250 ms, correr ≥ 250 ms).
- **○:** toque = agachar · segurar (450 ms) = deitar.
- **R1:** toque = trocar arma · segurar = modo de escuta (inimigos aparecem como silhuetas através das paredes até 28 m; atirar fica bloqueado e o movimento fica mais lento).
- **Furtividade integrada:** deitado/agachado reduz a visibilidade; correr aumenta; lanterna ligada aumenta a detecção; escuta e passos geram menos/mais ruído conforme a velocidade; esquiva e corpo a corpo respeitam o inventário e a durabilidade.

## Mapeamento padrão
| Ação | Teclado / Mouse | Controle (PlayStation) |
|---|---|---|
| **Movimento** | | |
| Mover para frente (`moveF`) | `W` pressionar | — |
| Mover para trás (`moveB`) | `S` pressionar | — |
| Mover à esquerda (`moveL`) | `A` pressionar | — |
| Mover à direita (`moveR`) | `D` pressionar | — |
| **Câmera** | | |
| Câmera ← (teclas) (`lookL`) | — | — |
| Câmera → (teclas) (`lookR`) | — | — |
| Câmera ↑ (teclas) (`lookU`) | — | — |
| Câmera ↓ (teclas) (`lookD`) | — | — |
| **Combate** | | |
| Mirar (`aim`) | `Mouse dir.` pressionar | `L2` pressionar |
| Atirar (`fire`) | `Mouse esq.` pressionar | `R2` pressionar (só mirando) |
| Recarregar (`reload`) | `R` pressionar | `R2` toque (sem mirar) |
| Corpo a corpo (`melee`) | `F` pressionar | `□` toque (sem mirar) |
| Arremessar (rápido) (`throw`) | `G` pressionar | `R2` segurar (sem mirar) |
| Trocar ombro (mirando) (`swapShoulder`) | `Q` pressionar | `□` toque (só mirando) |
| Luneta do rifle (mirando) (`scope`) | `X` pressionar (só mirando) | `✕` toque (só mirando) |
| Prender a respiração (mirando) (`holdBreath`) | `ShiftEsq.` pressionar (só mirando) | `L3` pressionar (só mirando) |
| **Movimento** | | |
| Correr (`sprint`) | `ShiftEsq.` pressionar (sem mirar) | `L1` segurar |
| Esquivar (`dodge`) | `AltEsq.` pressionar | `L1` toque |
| Agachar (`crouch`) | `C` pressionar | `○` toque |
| Deitar (`prone`) | `Z` pressionar | `○` segurar |
| Pular / Escalar (`jump`) | `Espaço` pressionar (sem mirar) | `✕` toque (sem mirar) |
| **Interação** | | |
| Interagir / Abate furtivo (`interact`) | `E` pressionar | `△` toque |
| Modo de escuta (`listen`) | `T` pressionar | `R1` segurar |
| Lanterna (`flashlight`) | `L` pressionar | `R3` toque |
| Olhar para a bancada (`lookAt`) | `V` pressionar (sem mirar) | `L3` toque (sem mirar) |
| **Armas** | | |
| Trocar arma (`swapWeapon`) | `Tab` pressionar<br>`Roda ↑` toque<br>`Roda ↓` toque | `R1` toque |
| Arma 1 (pistola) (`weapon1`) | `1` pressionar | — |
| Arma 2 (rifle) (`weapon2`) | `2` pressionar | — |
| Arma 3 (escopeta) (`weapon3`) | `3` pressionar | — |
| Arma 4 (revolver) (`weapon4`) | `4` pressionar | — |
| **Cruz de seleção** | | |
| Cruz ▲ (kit) · segurar: mochila (`dpadU`) | `Seta Up` toque / segurar | `D-pad ↑` toque / segurar |
| Cruz ◀ (longas) (`dpadL`) | `Seta Esq.` toque / segurar | `D-pad ←` toque / segurar |
| Cruz ▶ (secundárias) (`dpadR`) | `Seta Dir.` toque / segurar | `D-pad →` toque / segurar |
| Cruz ▼ (arremessáveis) (`dpadD`) | `Seta Down` toque / segurar | `D-pad ↓` toque / segurar |
| **Menus** | | |
| Mochila / Criação (`backpack`) | `B` pressionar | `Touchpad` toque<br>`Select` toque |
| Pausar (`pause`) | `Esc` pressionar | `Options` toque |

Câmera: mouse e analógico direito (`R-stick`), analógico esquerdo = movimento. Câmera por teclas (`lookL/R/U/D`) fica livre no esquema padrão e é usada pelos presets de uma mão.

## Esquemas
- **Padrão (TLOU2)** — somente leitura.
- **Só mão esquerda** — tudo no lado esquerdo do teclado, câmera por teclas (Q/E/T/G), sem mouse.
- **Só mão direita** — movimento em IJKL, câmera nas setas, ações no lado direito e teclado numérico.
- **Personalizado 1/2/3** — slots editáveis (cópia do padrão na primeira vez), salvos automaticamente no aparelho (`localStorage`, chave `sv_input_v1`). Dá para copiar do Padrão/Mão esq./Mão dir. para um slot e exportar/importar em JSON.
- Nos presets de uma mão, os botões do **controle** permanecem os do padrão (use *Trocar analógicos* nas opções se precisar).

## Sensibilidade e resposta
Câmera X/Y e Mira X/Y separadas (mira padrão 0,6×), inverter X e Y, zona morta radial do analógico (padrão 0,18), curva de resposta (expoente, padrão 1,6), velocidade do analógico e trocar analógicos. Tudo na tela *Controles → Mapear controles*.

## Como outro sistema se inscreve
```js
// ação contínua (press): 'down' ao pressionar, 'up' ao soltar
IN.on('fire', e => { if (e.type === 'down') down = true; if (e.type === 'up') down = false; });

// toque curto
IN.on('reload', e => { if (e.type === 'tap' || e.type === 'down') reload(); });

// ação que depende de segurar (sprint no L1 / escuta no R1)
IN.on('listen', e => { if (e.type === 'hold' || e.type === 'down') listenOn = true;
                       if (e.type === 'holdEnd' || e.type === 'up')  listenOn = false; });

// estado e eixos (consulta, sem inscrição)
IN.held('aim');          // true enquanto a ação estiver ativa
IN.mv.f, IN.mv.s;        // movimento: frente(+)/trás(−) e direita(+)/esquerda(−), teclado + analógico
IN.onDevice(d => ...);   // 'kbm' | 'pad' — troca automática de dispositivo
```
Os eventos só chegam durante o jogo (exceto `pause`).

## Integração
| Sistema | Ações |
|---|---|
| Movimento / postura | `moveF/B/L/R`, `sprint`, `dodge`, `crouch`, `prone`, `jump` |
| Câmera | mouse, analógico direito, `lookL/R/U/D`, `swapShoulder`, `scope`, `lookAt` |
| Combate | `aim`, `fire`, `reload`, `melee`, `throw`, `holdBreath` |
| Furtividade | `listen`, `flashlight`, `interact` (abate furtivo em inimigo desatento), postura e velocidade |
| Inventário / cruz | `dpadU/L/R/D` (toque seleciona, segurar abre a mochila), `swapWeapon`, `weapon1-4`, `backpack` |
| Menus | `pause` (no controle, Options também retoma) |

## Limitações conhecidas
- **Pular/escalar** está mapeado, mas o mapa não tem obstáculos para escalar; a ação só avisa.
- **Olhar para** (L3) vira a câmera para a bancada mais próxima em vez de objetivos de missão.
- Os presets de uma mão cobrem **teclado**; no controle valem os botões padrão (com a opção de trocar analógicos).
- Navegar os menus apenas com o controle (sem toque/mouse) ainda não existe; o remapeamento é feito por mouse/toque.
- Os botões de toque da tela continuam fora deste sistema e têm o editor de HUD próprio.
