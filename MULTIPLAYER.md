# Multiplayer local (Wi-Fi / hotspot, sem internet)

Co-op de 2 a 4 jogadores em celulares Android na **mesma rede Wi-Fi ou no hotspot de um deles**. Sem servidor externo, sem login, sem internet.

## Por que precisou de um plugin nativo
O jogo roda numa WebView (HTML/JS). Navegador e WebView **não conseguem** abrir sockets UDP/TCP nem enviar broadcast (só HTTP/WebSocket/WebRTC, que exigem servidor ou internet). Alternativa técnica adotada: um plugin Capacitor em Java (`LocalSocketsPlugin`) que expõe só sockets ao JavaScript. **Todo o protocolo e o gameplay ficam em JS.**

> A versão publicada no navegador mostra a tela de Multiplayer, mas avisa que só funciona no app Android.

## Etapas e arquivos
| Etapa | Arquivo | O que faz |
|---|---|---|
| 1. Ponte nativa | `android-plugin/LocalSocketsPlugin.java` (novo) | UDP (abrir/enviar/broadcast em todas as interfaces, inclusive hotspot), TCP servidor/cliente com mensagens em linhas JSON (limite 8 KB/linha), IPs/máscaras/gateway/SSID, `MulticastLock`, `closeAll`. |
| 1. Registro | `scripts/patch-android.js` (alterado) | Copia o plugin, registra em `MainActivity` e adiciona permissões: `INTERNET`, `ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE`, `CHANGE_WIFI_MULTICAST_STATE`. |
| 2. Protocolo | `src/net/net.js` (novo; embutido no jogo) | Descoberta, salas, join/rejoin, heartbeat/ping, timeouts, validação, limite de taxa, snapshots, eventos confiáveis, limpeza. Independe do transporte. |
| 3. Jogo | `src/index.html` (alterado) | Tela **Multiplayer**, lobby, avatares dos jogadores, inimigos/itens sincronizados, dano, morte/espectador, fim de partida. Não alterou o modo de um jogador. |
| 4. Testes | `tests/net.test.js`, `tests/e2e.js`, `android-plugin/test/` | Ver “Como foi testado”. |

## Como jogar
1. Um celular liga o **hotspot** (ou todos entram no mesmo Wi-Fi).
2. Os outros conectam nessa rede. Não precisa ter internet.
3. Anfitrião: **Multiplayer → Criar partida** (modo e dificuldade vêm da tela inicial). A tela do lobby mostra o **IP** dele para conexão manual.
4. Demais: **Procurar partidas** (aparece sozinha, com nome da sala, anfitrião e n/máx) ou **Conectar por IP**.
5. O anfitrião toca **Iniciar partida**. Depois que começa, ninguém novo entra (quem caiu pode **reconectar**).

## Arquitetura de rede
- **Estrela**: todos falam só com o anfitrião. Funciona mesmo se o roteador isolar clientes entre si (AP isolation entre celulares). Se o anfitrião é um cliente de um roteador com isolamento, ele fica inalcançável: use o hotspot de um celular.
- **UDP 45678 — descoberta**: o anfitrião transmite um *beacon* por segundo (broadcast em cada interface). O cliente também envia *probes* (broadcast + unicast ao gateway, que é o anfitrião quando ele é o hotspot) e o anfitrião responde — isso cobre redes que bloqueiam broadcast. Salas somem em ~4,5 s sem beacon. Beacons de **outra sub-rede** são ignorados.
- **TCP 45679 — confiável**: entrada/saída, lobby, início/fim, eventos (dano, mortes, itens, ruído, arremessos), `ping`/`pong`.
- **UDP 45680 — tempo real**: estado do jogador (15 Hz) e *snapshots* do mundo (12 Hz). Pacotes numerados: só o mais novo vale; perda não quebra nada porque cada snapshot é completo.
- **Autoridade**: o anfitrião roda IA, ondas e itens. Os clientes mostram “marionetes” dos inimigos (interpoladas), atiram localmente para o efeito e **enviam o acerto** ao anfitrião, que valida (arma, distância, vivo) e aplica. Inimigos escolhem o jogador mais próximo; dano em clientes volta por evento.
- **Robustez**: heartbeat 1 s, timeout 6 s, vaga reservada 20 s para reconexão automática (token de sessão), rejeição de versão diferente, nome inválido, sala cheia e partida iniciada, token+IP+sequência no UDP, JSON inválido/grande ou excesso de mensagens derrubam a conexão, `join` obrigatório em 3 s, exceções de rede isoladas, `closeAll` ao sair.

## Mensagens de erro e dicas
Mostradas em português na tela (ex.: IP inválido, sala cheia, versão diferente, “nenhuma partida encontrada — confira Wi-Fi/hotspot e isolamento de clientes; use Conectar por IP”).

## Anfitrião sai
A simulação roda no aparelho do anfitrião, então **não há migração de anfitrião**: se ele sair, a sala é encerrada e os clientes voltam ao menu com aviso (queda sem aviso: eles tentam reconectar por 15 s e depois encerram). Migrar exigiria replicar toda a IA em todos os aparelhos.

## Como foi testado (neste ambiente)
- **Plugin Java**: compilado contra stubs do Capacitor e testado com sockets reais em loopback (`android-plugin/test/run-test.sh`).
- **Protocolo** (`npm run test:net`, 39 verificações): descoberta, sub-rede diferente, entrar por lista/IP, 4 jogadores, sala cheia, versão, início, UDP com 40% de perda, spoof/replay/lixo/flood, eventos TCP, heartbeat, reconexão, saída, host que some.
- **Ponta a ponta** (31 verificações): 3 cópias do jogo completo, em contextos separados, ligadas por sockets reais (lobby → partida → inimigos como marionetes → tiros validados no anfitrião → loot → arremessáveis → morte/espectador → fim → reconexão → anfitrião sai).

**Não foi testado em aparelhos Android reais nem no APK** (não há SDK/rede aqui). O que só um teste real confirma: comportamento de broadcast em cada fabricante/hotspot, nome da rede (SSID), e economia de bateria.

## Limitações
- 2 a 4 jogadores; um mapa por partida (o do modo escolhido pelo anfitrião).
- Pausa desativada em multiplayer; o app do anfitrião precisa ficar em primeiro plano (o Android pode suspender o JS em segundo plano).
- Itens do inventário são individuais; coletas simultâneas do mesmo item podem, raramente, duplicar o ganho.
- Mira/inimigos têm ~100 ms de suavização; tiros dos clientes são validados, mas não há compensação de latência avançada.
- O SSID só aparece se o Android permitir (exige permissão de localização), senão fica oculto.
