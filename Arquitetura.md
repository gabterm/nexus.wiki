
O NEXUS é um app Electron com três tipos de processo:

| Processo | Arquivo | Papel |
|---|---|---|
| Principal (Node.js) | `src/main.js` | Janela, shell via `node-pty`, métricas via `systeminformation`, modos de captura |
| Interface (em sandbox) | `src/renderer/*` | Painéis, terminal (xterm.js), teclado, sons, animações |
| View do mini navegador | `src/web.js` | `WebContentsView` isolada para as páginas web |
| View da música | `src/music.js` | YouTube Music numa `WebContentsView` isolada, com sessão salva própria |

A interface roda com `sandbox` e `contextIsolation`, sem `nodeIntegration`, sob uma CSP rígida. Ela só fala com o
processo principal pela ponte de `src/preload.js` (`window.nexus`).

## Canais IPC

| Canal | Direção | Para quê |
|---|---|---|
| `pty:spawn`, `pty:write`, `pty:resize` | interface → principal | Abrir o shell, mandar teclas, redimensionar |
| `pty:data` | principal → interface | Saída do shell |
| `sys:static` | interface → principal (invoke) | Modelo da CPU, núcleos, distro, kernel, máquina, GPUs, versão do app |
| `sys:tick` | principal → interface, a cada 1 s | CPU por núcleo, carga, frequência, memória, swap, taxas de rede, bateria |
| `sys:slow` | principal → interface, a cada 3 s | Processos, detalhes de rede, discos, uso da GPU |
| `fs:list` | principal → interface | Arquivos da pasta atual do shell |
| `web:open`, `web:bounds`, `web:nav`, `web:close` | interface → principal | Controle do mini navegador |
| `web:state` | principal → interface | URL, título, carregando, voltar/avançar |
| `music:open`, `music:bounds`, `music:front`, `music:control`, `music:nav`, `music:quit` | interface → principal | Janela de música e botões do player |
| `music:forget` | interface → principal (invoke) | Sair da conta: apaga a sessão da música |
| `music:state` | principal → interface, a cada 1 s | Faixa, artista, álbum, capa, tocando, posição |

Todo canal valida o que recebe no processo principal.

## Ritmo da coleta

| Dado | A cada |
|---|---|
| CPU, memória, taxas de rede, frequência | 1 s |
| Processos | 3 s |
| Temperatura, bateria, uso da GPU | 5 s |
| Ping e perda de pacotes (só o gateway) | 10 s |
| Interfaces, gateway, DNS, Wi-Fi | 30 s |
| Discos | 30 s |
| Pasta atual do shell | 0,8 s |

Nada é coletado com a janela minimizada. O globo desenha em lote a 20 fps (10 sem foco) e para com a janela escondida.

## Modos de captura

Usados por `npm run screenshots` e `npm run demo`. Renderizam fora da tela, em tamanho fixo, com dados fictícios e
perfil temporário, para nada pessoal ir parar numa imagem.

| Variável | Significado |
|---|---|
| `NEXUS_DEMO=1` | Usuário, máquina, rede, processos, memória e temperatura fictícios |
| `NEXUS_DEMO_HOME` | Pasta usada como home fictícia |
| `NEXUS_THEME` | `tron`, `cyberpunk` ou `ambar` |
| `NEXUS_SNAPSHOT=arquivo.png` | Tira uma captura e fecha |
| `NEXUS_SNAPSHOT_DELAY`, `NEXUS_SNAPSHOT_JS` | Espera antes de capturar; script para rodar antes |
| `NEXUS_SNAPSHOT_SCALE`, `NEXUS_SNAPSHOT_SIZE` | Escala de pixels (padrão 2) e tamanho do layout (padrão `1600x900`) |
| `NEXUS_RECORD=pasta` | Grava quadros JPEG em vez disso (`NEXUS_RECORD_FPS`, `NEXUS_RECORD_SECONDS`) |

## Estrutura do projeto

```
src/
├── main.js          janela, shell, métricas, modos de captura
├── web.js           view do mini navegador
├── music.js         view do YouTube Music
├── preload.js       ponte IPC (window.nexus)
└── renderer/
    ├── index.html   layout
    ├── style.css    tokens de design, temas, grade de HUD
    ├── app.js       terminal, painéis, alertas, avisos, abertura
    ├── graphs.js    gráficos em canvas
    ├── globe.js     globo wireframe
    ├── keyboard.js  teclado ABNT2 na tela
    ├── sound.js     sons sintetizados
    ├── floatwin.js  moldura das janelas flutuantes
    ├── web.js       janela do mini navegador
    └── music.js     janela de música e mini player
scripts/
├── screenshots.sh   capturas do README (+ details.py para os recortes)
├── demo.sh          demo animada e abertura
├── demo-home.sh     pasta pessoal fictícia das duas
└── apparmor-dev.sh  perfil do sandbox para o código-fonte no Ubuntu 24.04+
```
