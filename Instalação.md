# Instalação

## Baixar (recomendado)

Pegue os arquivos mais recentes em [Releases](https://github.com/gabterm/nexus/releases/latest).

| Pacote | Melhor para | Instalar |
|---|---|---|
| `nexus-*-amd64.deb` | Debian, Ubuntu e derivados | `sudo apt install ./nexus-*-amd64.deb` |
| `nexus-*-x86_64.AppImage` | Qualquer distro | `chmod +x nexus-*.AppImage && ./nexus-*.AppImage` |

- O `.deb` instala o comando `nexus`, o atalho no menu e o perfil AppArmor que o sandbox do Chromium precisa no
  **Ubuntu 24.04+**. No Ubuntu, prefira ele.
- O AppImage precisa do **FUSE 2** (`sudo apt install libfuse2t64` no Ubuntu) e pode ser bloqueado pela mesma
  restrição do AppArmor; veja [[Solução de problemas|Solução-de-problemas]].
- Confira os arquivos: `sha256sum -c SHA256SUMS`.

Para os ícones do prompt, instale uma [Nerd Font](https://www.nerdfonts.com/). O NEXUS procura `MesloLGS NF` e
depois `JetBrains Mono`.

## Pelo código-fonte

Pré-requisitos: Linux, Node.js 20+ e um compilador C/C++ (para o `node-pty`).

```bash
sudo apt install -y build-essential          # Debian/Ubuntu
git clone https://github.com/gabterm/nexus.git && cd nexus
npm install
npm run setup-pty                            # compila o node-pty para o Electron
npm start
```

No **Ubuntu 24.04+**, libere o sandbox para o Electron do projeto uma vez (em vez de desligá-lo):

```bash
sudo bash scripts/apparmor-dev.sh            # desfazer: sudo bash scripts/apparmor-dev.sh remove
```

## Comandos úteis

| Comando | O que faz |
|---|---|
| `npm start` | Abre o NEXUS |
| `npm run dist` | Gera o AppImage e o `.deb` em `dist/` |
| `npm run screenshots` | Regera as capturas e os recortes do README (modo demo) |
| `npm run demo` | Grava a demo animada e a abertura |

## Desinstalar

- `.deb`: `sudo apt remove nexus-term`
- AppImage: apague o arquivo.
- Preferências (tema, som): `~/.config/nexus-term` no código-fonte, `~/.config/NEXUS` nos pacotes.
