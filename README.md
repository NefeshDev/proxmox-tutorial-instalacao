# 🖥️ Proxmox VE: do download à primeira VM

Guia passo a passo para baixar, instalar e configurar o **Proxmox VE** e subir sua **primeira máquina virtual**.

> Proxmox VE é uma plataforma open source de virtualização baseada em Debian que une **KVM** (máquinas virtuais) e **LXC** (containers) com uma interface web de gerenciamento.

---

## 📑 Índice

1. [Requisitos](#-1-requisitos)
2. [Downloads necessários](#-2-downloads-necessários)
3. [Criando o pendrive de instalação](#-3-criando-o-pendrive-de-instalação)
4. [Preparando a BIOS/UEFI](#-4-preparando-a-biosuefi)
5. [Instalando o Proxmox VE](#-5-instalando-o-proxmox-ve)
6. [Primeiro acesso à interface web](#-6-primeiro-acesso-à-interface-web)
7. [Configurações pós-instalação](#-7-configurações-pós-instalação)
8. [Enviando uma ISO para o Proxmox](#-8-enviando-uma-iso-para-o-proxmox)
9. [Criando a primeira VM](#-9-criando-a-primeira-vm)
   - [Opção A: pela interface gráfica (GUI)](#️-opção-a-pela-interface-gráfica-gui)
   - [Opção B: pelo terminal (para os nerds)](#-opção-b-pelo-terminal-para-os-nerds)
   - [Bônus: template com Cloud-Init](#-bônus-template-com-cloud-init)
10. [Instalando o sistema na VM](#-10-instalando-o-sistema-na-vm)
11. [Dicas e solução de problemas](#-11-dicas-e-solução-de-problemas)
12. [Links úteis](#-12-links-úteis)

---

## ✅ 1. Requisitos

### Hardware mínimo

| Item | Mínimo | Recomendado |
|------|--------|-------------|
| CPU | 64 bits com virtualização (Intel VT-x / AMD-V) | 4+ núcleos |
| RAM | 2 GB (1 GB para o host + o resto para as VMs) | 16 GB ou mais |
| Disco | 32 GB | SSD/NVMe de 256 GB+ |
| Rede | 1 placa de rede (cabo) | 1 Gbps |
| Pendrive | 2 GB ou mais | — |

> 💡 **Dica:** use rede **cabeada**. O Proxmox usa uma bridge de rede e **não funciona bem com Wi-Fi**.

> ⚠️ **Atenção:** a instalação **apaga todo o disco** escolhido. Faça backup antes.

### Antes de começar, anote

- IP fixo que o Proxmox vai usar (ex.: `192.168.0.50`)
- Máscara de rede (ex.: `255.255.255.0` ou `/24`)
- Gateway, normalmente o IP do roteador (ex.: `192.168.0.1`)
- DNS (ex.: `1.1.1.1` ou `8.8.8.8`)

Escolha um IP **fora da faixa de DHCP** do roteador para evitar conflito.

---

## 📥 2. Downloads necessários

| O que | Para que serve | Link |
|-------|----------------|------|
| **Proxmox VE (ISO)** | Instalador do Proxmox | https://www.proxmox.com/en/downloads |
| **balenaEtcher** | Gravar a ISO no pendrive (Windows/Mac/Linux) | https://etcher.balena.io/ |
| **Rufus** | Alternativa para Windows | https://rufus.ie/ |
| **Ventoy** | Pendrive multi-ISO (opcional) | https://www.ventoy.net/ |
| **Ubuntu Server (ISO)** | Sistema para a primeira VM | https://ubuntu.com/download/server |
| **Debian (ISO)** | Alternativa leve para a VM | https://www.debian.org/distrib/ |
| **Windows 11 (ISO)** | Se quiser uma VM Windows | https://www.microsoft.com/software-download/windows11 |
| **Drivers VirtIO (Windows)** | Necessário para VM Windows | https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers |

> Baixe sempre a versão **mais recente** do Proxmox VE na página oficial e, se possível, confira o **checksum SHA256** que fica ao lado do download.

### Conferindo o checksum (opcional, recomendado)

**Linux/macOS:**
```bash
sha256sum proxmox-ve_*.iso
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\proxmox-ve_*.iso -Algorithm SHA256
```

Compare o resultado com o hash publicado no site.

---

## 💾 3. Criando o pendrive de instalação

### Opção A: balenaEtcher (mais simples)

1. Baixe e instale o [balenaEtcher](https://etcher.balena.io/).
2. Clique em **Flash from file** e selecione a ISO do Proxmox.
3. Clique em **Select target** e escolha o pendrive.
4. Clique em **Flash!** e aguarde.

### Opção B: Rufus (Windows)

1. Abra o [Rufus](https://rufus.ie/).
2. Selecione o pendrive e a ISO do Proxmox.
3. Clique em **Iniciar**.
4. Quando perguntar o modo de gravação, escolha **Gravar no modo Imagem DD**.

### Opção C: Linux pelo terminal

```bash
# Descubra o dispositivo do pendrive (ex.: /dev/sdb)
lsblk

# Grave a ISO (CUIDADO: confira o dispositivo!)
sudo dd bs=1M conv=fdatasync if=./proxmox-ve_*.iso of=/dev/sdX status=progress
```

---

## ⚙️ 4. Preparando a BIOS/UEFI

1. Reinicie o computador/servidor e entre na BIOS (geralmente `F2`, `F10`, `F12`, `DEL` ou `ESC`).
2. **Ative a virtualização:**
   - Intel: `Intel Virtualization Technology (VT-x)` e, se existir, `VT-d`
   - AMD: `SVM Mode` ou `AMD-V`
3. Desative o **Secure Boot** (se der problema no boot).
4. Configure o boot para iniciar pelo **pendrive USB**.
5. Salve e reinicie.

---

## 🚀 5. Instalando o Proxmox VE

1. No menu inicial, escolha **Install Proxmox VE (Graphical)**.
2. Leia e aceite o **EULA** (*I agree*).
3. **Disco de destino:**
   - Escolha o disco onde o Proxmox será instalado.
   - Em **Options**, o sistema de arquivos padrão (`ext4`) funciona bem. Use `ZFS` se tiver mais de um disco e quiser redundância.
4. **Localização:**
   - País: `Brazil`
   - Fuso horário: `America/Sao_Paulo` (ou o seu)
   - Teclado: `Portuguese (Brazil)`
5. **Senha e e-mail:**
   - Defina uma **senha forte** para o usuário `root`.
   - Informe um e-mail (usado para alertas do sistema).
6. **Rede de gerenciamento:**
   - Interface: sua placa de rede cabeada
   - Hostname (FQDN): ex.: `pve.home.lab`
   - IP: o IP fixo que você anotou (ex.: `192.168.0.50/24`)
   - Gateway e DNS conforme anotado
7. Revise o resumo e clique em **Install**.
8. Ao terminar, **remova o pendrive** e reinicie.

Quando o servidor ligar, ele exibirá no console uma mensagem parecida com:

```
Please use a web browser on another computer to access:
https://192.168.0.50:8006/
```

---

## 🌐 6. Primeiro acesso à interface web

1. Em outro computador da mesma rede, abra o navegador e acesse:

   ```
   https://IP-DO-SEU-PROXMOX:8006
   ```

   Exemplo: `https://192.168.0.50:8006`

2. O navegador vai avisar sobre certificado não confiável. É normal (o certificado é autoassinado). Clique em **Avançado** e **Continuar**.
3. Faça login:
   - **Usuário:** `root`
   - **Senha:** a definida na instalação
   - **Realm:** `Linux PAM standard authentication`
4. Aparecerá um aviso de "No valid subscription". É normal na versão gratuita; clique em **OK**.

---

## 🔧 7. Configurações pós-instalação

### 7.1 Ajustar os repositórios (versão gratuita)

Por padrão, o Proxmox vem com o repositório **Enterprise** (exige assinatura paga). Para atualizar sem assinatura, troque pelo repositório **No-Subscription**:

1. Clique no seu **node** (ex.: `pve`) → **Updates** → **Repositories**.
2. Selecione o repositório **enterprise** (e o `ceph` enterprise, se existir) e clique em **Disable**.
3. Clique em **Add**, escolha **No-Subscription** e confirme.

📖 Documentação oficial: https://pve.proxmox.com/wiki/Package_Repositories

### 7.2 Atualizar o sistema

1. No node, vá em **Updates** → clique em **Refresh**.
2. Depois clique em **Upgrade** e confirme no console que abrir.
3. Reinicie o servidor se houver atualização de kernel.

Ou pelo shell do node (**>_ Shell**):

```bash
apt update && apt full-upgrade -y
```

### 7.3 (Opcional) Scripts da comunidade

O projeto **Proxmox VE Helper-Scripts** automatiza pós-instalação e criação de containers. Leia o código antes de executar qualquer script de terceiros.

🔗 https://community-scripts.github.io/ProxmoxVE/

---

## 📦 8. Enviando uma ISO para o Proxmox

1. Baixe a ISO do sistema que quer instalar (ex.: [Ubuntu Server](https://ubuntu.com/download/server)).
2. No painel esquerdo, expanda o node e clique em **local (pve)**.
3. Vá em **ISO Images**.
4. Clique em **Upload**, selecione o arquivo `.iso` e confirme.

**Alternativa:** clique em **Download from URL**, cole o link direto da ISO e o Proxmox baixa por conta própria (bem mais rápido que subir pelo navegador).

**Pelo terminal (shell do node ou SSH):**

```bash
cd /var/lib/vz/template/iso/
wget URL-DIRETA-DA-ISO

# Confira se apareceu no storage
pvesm list local --content iso
```

---

## 🧱 9. Criando a primeira VM

Escolha o seu caminho: pela **interface gráfica** (Opção A) ou pelo **terminal** (Opção B). O resultado é o mesmo.

### 🖱️ Opção A: pela interface gráfica (GUI)

Clique em **Create VM** (botão azul no canto superior direito) e siga as abas:

#### General
- **Node:** o seu node
- **VM ID:** `100` (padrão)
- **Name:** ex.: `ubuntu-server`

#### OS
- **Use CD/DVD disc image file (iso)**
- **Storage:** `local`
- **ISO image:** selecione a ISO enviada
- **Guest OS Type:** `Linux` (ou `Microsoft Windows` se for o caso)

#### System
- **Graphic card:** `Default`
- **Machine:** `q35`
- **BIOS:** `Default (SeaBIOS)` ou `OVMF (UEFI)`
- **SCSI Controller:** `VirtIO SCSI single`
- ✅ Marque **Qemu Agent**

#### Disks
- **Bus/Device:** `SCSI`
- **Storage:** `local-lvm`
- **Disk size:** `20 GB` ou mais
- ✅ Marque **Discard** se o disco for SSD

#### CPU
- **Cores:** `2`
- **Type:** `host` (melhor desempenho)

#### Memory
- **Memory (MiB):** `2048` (2 GB) ou mais

#### Network
- **Bridge:** `vmbr0`
- **Model:** `VirtIO (paravirtualized)`

#### Confirm
- Revise tudo.
- ✅ Marque **Start after created**.
- Clique em **Finish**.

---

### 💻 Opção B: pelo terminal (para os nerds)

Tudo isso é feito no **shell do node** (`>_ Shell` na interface ou via SSH como `root`). A ferramenta é o `qm`, a CLI de VMs do Proxmox.

#### 1. Confirme a ISO e o storage

```bash
# ISOs disponíveis
pvesm list local --content iso

# Storages disponíveis (anote o nome do que guarda discos de VM, ex.: local-lvm)
pvesm status
```

#### 2. Veja qual VM ID está livre

```bash
qm list
pvesh get /cluster/nextid
```

#### 3. Crie a VM

Ajuste o nome da ISO para o arquivo que você enviou.

```bash
qm create 100 \
  --name ubuntu-server \
  --ostype l26 \
  --machine q35 \
  --bios seabios \
  --cpu host \
  --cores 2 \
  --memory 2048 \
  --scsihw virtio-scsi-single \
  --scsi0 local-lvm:20,discard=on,ssd=1 \
  --net0 virtio,bridge=vmbr0 \
  --ide2 local:iso/NOME-DA-ISO.iso,media=cdrom \
  --boot 'order=ide2;scsi0' \
  --agent enabled=1
```

O que cada opção faz:

| Opção | Significado |
|-------|-------------|
| `100` | VM ID |
| `--ostype l26` | Linux kernel 2.6 ou superior (use `win11` para Windows 11) |
| `--machine q35` | Chipset moderno (PCIe) |
| `--cpu host` | Expõe a CPU real do host para a VM |
| `--memory 2048` | RAM em MiB |
| `--scsihw virtio-scsi-single` | Controlador de disco VirtIO |
| `--scsi0 local-lvm:20` | Disco de 20 GB no storage `local-lvm` |
| `--net0 virtio,bridge=vmbr0` | Placa de rede VirtIO ligada à bridge `vmbr0` |
| `--ide2 ...,media=cdrom` | Anexa a ISO como CD-ROM |
| `--boot 'order=ide2;scsi0'` | Ordem de boot: CD primeiro, depois disco |
| `--agent enabled=1` | Habilita o QEMU Guest Agent |

> Para **UEFI**, use `--bios ovmf --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=1`.

#### 4. Confira a configuração e ligue

```bash
qm config 100     # mostra a configuração completa
qm start 100      # liga a VM
qm status 100     # status atual
```

Para instalar o sistema, abra a VM no navegador (**VM → Console**) e siga o [passo 10](#-10-instalando-o-sistema-na-vm).

#### 5. Depois de instalar o sistema: remova a ISO

```bash
qm set 100 --ide2 none,media=cdrom
qm set 100 --boot 'order=scsi0'
qm reboot 100
```

#### 6. Comandos do dia a dia

```bash
qm list                                    # lista as VMs
qm shutdown 100                            # desliga com segurança (via ACPI/agent)
qm stop 100                                # força o desligamento
qm reset 100                               # reinicia na marra
qm snapshot 100 antes-do-update            # cria snapshot
qm listsnapshot 100                        # lista snapshots
qm rollback 100 antes-do-update            # volta para o snapshot
qm resize 100 scsi0 +10G                   # aumenta o disco em 10 GB
qm guest cmd 100 network-get-interfaces    # IPs da VM (exige guest agent)
qm destroy 100 --purge                     # apaga a VM e seus discos
```

> 📖 Referência completa: `man qm` ou https://pve.proxmox.com/pve-docs/qm.1.html

---

### ☁️ Bônus: template com Cloud-Init

Para nerds de verdade: crie **uma vez** um template e clone VMs prontas em segundos, já com usuário, senha/chave SSH e IP configurados. Requer Proxmox VE 8 ou superior (usa `import-from`).

```bash
# 1. Baixe a imagem cloud do Ubuntu
cd /root
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

# 2. Crie a VM base
qm create 9000 --name ubuntu-cloud-template --memory 2048 --cores 2 \
  --cpu host --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single

# 3. Importe o disco da imagem
qm set 9000 --scsi0 local-lvm:0,import-from=/root/noble-server-cloudimg-amd64.img,discard=on

# 4. Adicione o drive Cloud-Init, ajuste o boot e o console serial
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --boot 'order=scsi0'
qm set 9000 --serial0 socket --vga serial0
qm set 9000 --agent enabled=1

# 5. Defina usuário, chave SSH e rede
qm set 9000 --ciuser ubuntu
qm set 9000 --sshkeys ~/.ssh/authorized_keys
qm set 9000 --ipconfig0 ip=dhcp

# 6. (Opcional) aumente o disco
qm resize 9000 scsi0 20G

# 7. Transforme em template
qm template 9000

# 8. Clone quantas VMs quiser
qm clone 9000 101 --name vm-teste --full
qm set 101 --ipconfig0 ip=192.168.0.60/24,gw=192.168.0.1
qm start 101
```

Depois de ligar, acesse por SSH com a sua chave:

```bash
ssh ubuntu@192.168.0.60
```

> Antes do passo 5, adicione sua chave pública ao arquivo `~/.ssh/authorized_keys` do node, ou use `--sshkeys /caminho/da/sua-chave.pub`.
> Documentação: https://pve.proxmox.com/wiki/Cloud-Init_Support

---

## 🐧 10. Instalando o sistema na VM

1. Selecione a VM no painel esquerdo e clique em **Console** (vale tanto para VM criada pela GUI quanto pelo terminal).
2. Siga o instalador normalmente (idioma, teclado, rede, usuário, disco).
3. No Ubuntu Server, marque **Install OpenSSH server** para acessar por SSH depois.
4. Ao finalizar, clique em **Reboot Now**.
5. Quando pedir para remover a mídia, vá em **Hardware** → **CD/DVD Drive** → **Do not use any media**, ou apenas pressione Enter.

### Instalar o QEMU Guest Agent (dentro da VM)

Permite ao Proxmox ver o IP da VM e desligá-la corretamente.

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install qemu-guest-agent -y
sudo systemctl enable --now qemu-guest-agent
```

Depois, no Proxmox: **VM** → **Options** → **QEMU Guest Agent** → **Enabled**.

> Em VMs **Windows**, instale também os [drivers VirtIO](https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers).

🎉 **Pronto! Sua primeira VM está no ar.**

---

## 🛠️ 11. Dicas e solução de problemas

| Problema | Solução |
|----------|---------|
| Não consigo acessar `https://IP:8006` | Confira se usou **https** e a porta **8006**, e se o PC está na mesma rede. |
| Erro "KVM virtualisation not available" | Ative VT-x/AMD-V na BIOS. |
| VM não tem internet | Verifique se a rede da VM usa a bridge `vmbr0` e se o gateway está correto. |
| Pendrive não inicia | Desative o Secure Boot ou grave novamente em modo DD. |
| Tela preta no instalador | Tente o modo **Install Proxmox VE (Terminal UI)** no menu inicial. |
| Erro de repositório ao atualizar | Desative o repositório Enterprise e use o No-Subscription ([passo 7.1](#71-ajustar-os-repositórios-versão-gratuita)). |
| Mudar o IP depois | Edite `/etc/network/interfaces` e `/etc/hosts` e reinicie a rede. |

### Boas práticas

- 🔐 Use senhas fortes e, depois, crie um usuário não-root.
- 💾 Configure **backups** (Datacenter → Backup).
- 📸 Use **snapshots** antes de mudanças grandes na VM.
- 🧩 Prefira **VirtIO** para disco e rede (melhor desempenho).
- 🔄 Mantenha o sistema atualizado.

---

## 🔗 12. Links úteis

- 🌐 Site oficial: https://www.proxmox.com/
- 📥 Downloads: https://www.proxmox.com/en/downloads
- 📖 Documentação oficial: https://pve.proxmox.com/pve-docs/
- 📚 Wiki oficial: https://pve.proxmox.com/wiki/Main_Page
- 🧭 Guia de instalação: https://pve.proxmox.com/wiki/Installation
- 📦 Repositórios de pacotes: https://pve.proxmox.com/wiki/Package_Repositories
- 💬 Fórum oficial: https://forum.proxmox.com/
- 🧰 Helper-Scripts da comunidade: https://community-scripts.github.io/ProxmoxVE/
- 🪟 Drivers VirtIO para Windows: https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers

---

## 🤝 Contribuindo

Encontrou um erro ou quer melhorar o guia? Abra uma **issue** ou envie um **pull request**.

## 📄 Licença

Este guia é distribuído sob a licença [MIT](LICENSE). Proxmox® é marca registrada da Proxmox Server Solutions GmbH; este repositório não é afiliado oficialmente a ela.
