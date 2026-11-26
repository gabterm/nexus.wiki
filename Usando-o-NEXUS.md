
<p align="center"><img src="https://raw.githubusercontent.com/gabterm/nexus/main/docs/screenshots/nexus-tron.png" width="100%" alt="NEXUS no tema Tron"></p>

## Abertura

Ao iniciar, a tela liga como um monitor CRT, o ícone se desenha, o nome é decodificado e o log enche a barra (cerca
de 3 segundos). **Qualquer tecla ou clique pula**, e essa tecla não vai para o shell. O shell abre por trás da
abertura, então já está pronto quando os painéis aparecem. Com *reduzir movimento* ligado no sistema, o logo aparece
parado por meio segundo.

Rodar `nexus` com ele já aberto traz a janela existente para a frente.

## Painéis

**Sistema (esquerda)**

| Bloco | Mostra | Cores |
|---|---|---|
| Relógio | Hora, data, uptime, energia (% da bateria ou "Tomada") | |
| CPU | Uso atual, frequência, temperatura, gráfico de 60 s, barra por núcleo, médias de 1, 5 e 15 min | Uso: amarelo ≥ 70%, vermelho ≥ 90%. Temperatura: amarelo ≥ 70 °C, vermelho ≥ 85 °C. Barra do núcleo vermelha ≥ 90% |
| Memória | % de uso, grade de pontos, usada, disponível, total, swap | Amarelo ≥ 75%, vermelho ≥ 90% |
| Armazenamento | Cada disco real (usado/total), modelo e VRAM da GPU | Disco: amarelo ≥ 80%, vermelho ≥ 95% |

As médias de 1/5/15 min mostram `~` até passar esse tempo. Passe o mouse para ver o load average do Linux.

**Rede (direita)**

| Bloco | Mostra |
|---|---|
| Status da rede | Conexão (velocidade da Ethernet ou nome do Wi-Fi), interface, IPv4 e IPv6 completos, gateway, DNS, latência e perda de pacotes até o gateway (perda: amarelo ≥ 1%, vermelho ≥ 10%) |
| Top processos | Os 6 que mais usam CPU e o total de tarefas |
| Visão global | Globo decorativo (some em telas com menos de ~940 px de altura) |
| Tráfego de rede | Download/upload agora e picos, gráfico de 90 s, totais desde o boot |

**Alertas:** quando a CPU chega a 90%, a temperatura a 85 °C ou a memória a 90%, o painel fica vermelho, toca um aviso
e aparece uma notificação (no máximo uma por minuto de cada tipo). Também aparece aviso quando a rede cai ou volta.

## Arquivos

O painel segue a pasta atual do shell (percebe cada `cd`). Clique numa pasta para entrar; num arquivo, o nome entre
aspas é colado no prompt. Arquivos ocultos não aparecem, e pastas muito grandes mostram os primeiros 80 itens.

## Botões do rodapé

| Botão | Ação |
|---|---|
| **Som** | Liga ou desliga os sons (fica salvo) |
| **Web** | Mostra ou esconde o mini navegador |
| **Música** | Mostra ou esconde a janela do YouTube Music |
| **Tema** | Alterna Tron → Cyberpunk → Âmbar (fica salvo) |

## Mini navegador

Abre como janela flutuante: arraste pela barra e redimensione pelo canto. Digite um endereço ou uma busca (DuckDuckGo).
Só abre http/https, roda em sandbox sem acesso ao app, guarda cookies só na memória e nega permissões (câmera,
microfone, localização, notificações) e downloads. **Web** esconde e mantém a página; **✕** fecha a página.

## Música

**Música** abre o site oficial do YouTube Music numa janela flutuante própria. Entre na sua conta normalmente; o login
fica numa sessão separada, usada só por essa janela (o mini navegador não enxerga). A janela só navega no YouTube e no
login do Google; outros links não abrem.

- **–** esconde a janela e a música continua.
- **⏻** desliga o player (para a música e mantém o login).
- **Sair da conta** apaga a sessão da música (login, cookies e dados do site).

Enquanto algo toca, um mini player aparece no painel de arquivos com capa, faixa, artista e progresso, além de
anterior, tocar/pausar, próxima e um botão que traz a janela de volta. Ele lê o que o site publica sobre a faixa atual
e aperta os botões do próprio site; se o YouTube Music mudar o layout, anterior/próxima podem parar até o NEXUS ser
atualizado.

## Teclado

O teclado na tela (ABNT2) acende enquanto você digita no teclado físico e também digita no clique.

## Atalhos

| Tecla | Ação |
|---|---|
| `F11` | Tela cheia |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copiar / colar |
| `Ctrl+Shift+F12` | DevTools |
| `exit` ou `Alt+F4` | Fechar |
