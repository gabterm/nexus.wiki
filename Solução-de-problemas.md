# Solução de problemas

### `The SUID sandbox helper binary was found, but is not configured correctly`

O Ubuntu 24.04+ restringe os user namespaces que o sandbox do Chromium usa.

- **Instalado pelo `.deb`:** o pacote já instala um perfil AppArmor. Reinstale se o erro aparecer.
- **Rodando pelo código-fonte:** rode uma vez `sudo bash scripts/apparmor-dev.sh`. Ele libera só o Electron deste
  projeto; `sudo bash scripts/apparmor-dev.sh remove` desfaz.
- **AppImage:** no Ubuntu, prefira o `.deb`.

Evite `--no-sandbox`: ele tira uma proteção real, inclusive o isolamento do mini navegador.

### `AppImages require FUSE to run`

Instale o FUSE 2 (`sudo apt install libfuse2t64` no Ubuntu) ou use o `.deb`.

### `[ node-pty não instalado ]` no terminal (código-fonte)

O `node-pty` precisa ser compilado para o Electron:

```bash
sudo apt install -y build-essential
npm run setup-pty
```

### Os ícones do prompt aparecem como quadrados

Instale uma [Nerd Font](https://www.nerdfonts.com/) (`MesloLGS NF` ou a Nerd Font da `JetBrains Mono`) e reabra o NEXUS.

### A temperatura aparece como `--°C`

O NEXUS lê a temperatura da CPU pelos sensores do kernel. Algumas máquinas e máquinas virtuais não informam;
instalar o `lm-sensors` e rodar `sudo sensors-detect` pode ajudar.

### A GPU mostra `uso n/d`

Drivers da Intel e da AMD não informam o uso da GPU sem root. Modelo e VRAM continuam aparecendo; uso e temperatura
aparecem nos drivers que informam isso (como NVIDIA).

### Latência ou perda aparecem como `—`

São medidas com 4 pings no gateway padrão a cada 10 segundos. Sem gateway, ou sem o comando `ping`, ficam vazias.
O NEXUS nunca faz ping na internet.

### Tudo está enorme e o terminal tem poucas colunas

Versões antigas podiam herdar um zoom de 2× salvo no perfil. As versões atuais sempre abrem em 100% e ignoram
`Ctrl`+roda do mouse. Atualize para a versão mais recente.

### Rodar `nexus` de novo não faz nada

É o esperado: o NEXUS mantém uma janela só e traz a que está aberta para a frente. Confira as outras áreas de trabalho.

### Ainda com problema?

Abra uma [issue](https://github.com/gabterm/nexus/issues) com a sua distro, como instalou o NEXUS e a saída ao rodá-lo
por um terminal (`npm start` ou o comando do AppImage/`nexus`).
