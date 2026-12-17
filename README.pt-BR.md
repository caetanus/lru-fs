<p align="center">
  <img src="assets/icon.svg" width="160" alt="ícone do lru-fs: um pente de RAM sobre um disco, setas entre eles e um relógio">
</p>

<h1 align="center">lru-fs</h1>

<p align="center">
  <b>Muitos agentes de IA enchem o <code>/tmp</code> até a RAM acabar,<br>ou enchem o disco se você os manda para lá.</b><br>
  O lru-fs é uma pasta de scratch que controla os dois sozinha.
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="https://github.com/caetanus/lru-fs/releases">Releases</a> ·
  <a href="#instalar">Instalar</a>
</p>

---

## O problema

**Rode muitos agentes de IA ao mesmo tempo e eles enchem a máquina de arquivos temporários.**

Todo agente de programação (Claude Code, Codex, Cursor, …) cria arquivos de
rascunho enquanto trabalha: repositórios clonados para testar algo, builds
descartáveis, downloads, logs, saídas intermediárias. Quase nunca apaga
depois. Um agente faz pouca bagunça. Dez agentes rodando por alguns dias
acumulam gigabytes.

Onde quer que esses arquivos fiquem, alguma coisa acaba:

| os agentes gravam em… | é rápido, mas… | o que acontece |
|---|---|---|
| `/tmp` | na maioria das distros Linux o `/tmp` é **RAM** | a memória acaba, a máquina trava ou o OOM killer começa a matar programas |
| uma pasta no disco (`~/.cache`, a pasta do projeto) | ninguém nunca limpa | o **disco enche**, e aí quebram builds, navegador e o próprio sistema |

Ou seja: você escolhe entre perder a RAM ou perder o disco. Pedir a cada
agente "lembre de limpar e escolha o lugar certo" não funciona; eles esquecem.

## A solução

O lru-fs é uma pasta, `~/scratch`, que limpa a bagunça dos agentes sozinha:

- o que está em uso **agora** fica na **RAM**, mas nunca passa de um limite
  (por exemplo 10% da memória livre), então a RAM não acaba;
- o resto vai para o **disco** automaticamente;
- o que **ninguém toca há 5 dias é apagado** automaticamente;
- se o scratch crescer demais, ou o disco ficar apertado, os **arquivos mais
  antigos saem primeiro**, então o disco não enche.

Aponte seus agentes para `~/scratch` e esqueça o assunto.

## Instalação rápida

```sh
# Arch / Manjaro / Omarchy (pacote no AUR em breve)
git clone https://github.com/caetanus/lru-fs
cd lru-fs/packaging/aur && makepkg -si

# Debian / Ubuntu: .deb da página de Releases
sudo apt install ./lru-fs_0.1.0_amd64.deb

# Fedora: .rpm da página de Releases
sudo dnf install ./lru-fs-0.1.0-1.fc*.x86_64.rpm
```

Depois ligue e confira que está montado:

```sh
systemctl --user enable --now lru-fs
df -h ~/scratch
```

O `enable` faz ele montar sozinho depois de todo reboot, assim que você faz
login. Se os agentes rodam sem você logado (sessões tmux abertas no boot, SSH,
um servidor sem tela), deixe seus serviços de usuário subirem já no boot:

```sh
sudo loginctl enable-linger $USER
```

**No WSL** (Windows): só WSL2, porque o WSL1 não tem FUSE. Instale o `.deb`
dentro da sua distro Ubuntu/Debian como acima, e depois:

1. Ligue o systemd, para o serviço subir sozinho. Em `/etc/wsl.conf`:

   ```ini
   [boot]
   systemd=true
   ```

   Rode `wsl --shutdown` no PowerShell e abra a distro de novo.

2. Ponha a parte da RAM numa pasta que é RAM de verdade. No WSL o `/tmp` fica
   no disco virtual, não na RAM, então aponte o `ram_dir` para o `/dev/shm`:

   ```sh
   echo 'LRUFS_ARGS=-o ram_dir=/dev/shm/lru-fs,ram_limit=10%' > ~/.config/lru-fs.conf
   ```

3. Ligue o serviço e deixe ele subir junto com a distro, mesmo antes de você
   abrir um terminal:

   ```sh
   systemctl --user enable --now lru-fs
   sudo loginctl enable-linger $USER
   ```

Sem systemd, monte pelo `~/.bashrc`, antes das linhas do `TMPDIR` abaixo
(ele roda em segundo plano e só monta uma vez):

```sh
mountpoint -q ~/scratch || { mkdir -p ~/scratch; lru-fs -o ram_dir=/dev/shm/lru-fs,ram_limit=10% ~/scratch; }
```

Agora faça os harnesses dos agentes (Claude Code, Codex, Cursor, Aider, …)
usarem o lru-fs como pasta temporária. Eles, e toda ferramenta que rodam,
gravam temporários em `$TMPDIR`; sem ele, caem no `/tmp`, que é RAM.
Coloque isto no `~/.zshrc` ou `~/.bashrc`, para todo terminal que abre um
agente já sair configurado:

```sh
# temporários vão para o lru-fs, não para o /tmp (RAM)
if mountpoint -q ~/scratch; then
  export TMPDIR=~/scratch/tmp
  mkdir -p "$TMPDIR"
fi
```

Abra um terminal novo e inicie os agentes a partir dele (`echo $TMPDIR` deve
mostrar `…/scratch/tmp`). O Claude Code, por exemplo, passa a guardar o
scratchpad da sessão em `~/scratch/tmp`. O teste com `mountpoint` mantém o
`/tmp` como reserva se o lru-fs não estiver rodando.

Por último, avise os próprios agentes: cole o
[trecho de Scratch](#apontar-as-ferramentas-para-lá) no seu `CLAUDE.md` /
`AGENTS.md`, para que os arquivos que eles criam de propósito (clones, builds,
downloads) também vão para o `~/scratch`. Os pacotes estão em
[Releases](https://github.com/caetanus/lru-fs/releases); compilar do código e
as opções estão em [Instalar](#instalar).

## Como funciona

O lru-fs é um sistema de arquivos FUSE sobre duas pastas comuns:

| nível | padrão              | guarda |
|-------|---------------------|--------|
| RAM   | `/tmp/lru-fs`       | arquivos usados recentemente, até `ram_limit` |
| disco | `~/.cache/lru-fs`   | todo o resto |

Não há formato próprio. Cada arquivo regular fica inteiro em **uma** das duas
pastas, no mesmo caminho relativo. Com o daemon parado, dá para ler tudo
direto.

- **Arquivo novo** nasce na RAM.
- **RAM cheia** → o arquivo usado há mais tempo é copiado para o disco até a
  escrita nova caber. Arquivos abertos também podem ser movidos: o lru-fs
  reabre os descritores na cópia nova, e o programa nem percebe.
- **Arquivo maior que `max_file`** vai para o disco assim que passa desse
  tamanho, para um log gigante não expulsar todo o resto.
- **Volta para a RAM**: um arquivo do disco volta quando é aberto para
  escrita, ou quando é usado de novo dentro de `promote_window`. Uma varredura
  única (`grep -r`) não embaralha a RAM.
- **Wipe**: o que não foi aberto, lido, escrito ou recebeu `touch` há mais de
  `wipe` (5 dias) é apagado, assim como diretórios vazios. Arquivos abertos
  nunca são apagados.
- **Teto**: acima de `max_size` (RAM + disco), ou abaixo de `min_free` de
  espaço livre no disco, os arquivos usados há mais tempo são apagados antes
  do prazo, até 5% abaixo do limite. Se nada puder ser liberado (tudo o que
  sobrou está aberto), a escrita recebe `ENOSPC`. O `df` mostra `max_size`
  como tamanho do sistema de arquivos.
- **Ao desmontar** (ou desligar), a RAM é copiada para o disco, então um
  reboot não perde nada que ainda estava dentro do prazo do `wipe`.

<a id="instalar"></a>
## Instalar

Os pacotes instalam o binário e uma unit de **usuário** do systemd que monta
`~/scratch`. Cada usuário liga para si.

**Arch Linux / Manjaro**: o pacote no AUR sai em breve. Até lá, compile com o
PKGBUILD deste repositório (precisa de `base-devel` e `git`):

```sh
git clone https://github.com/caetanus/lru-fs
cd lru-fs/packaging/aur && makepkg -si
```

Quando estiver no AUR: `yay -S lru-fs` (ou `paru -S lru-fs`).

**Omarchy**: o Omarchy é Arch por baixo, então os passos acima valem. Hoje,
no terminal:

```sh
git clone https://github.com/caetanus/lru-fs
cd lru-fs/packaging/aur && makepkg -si
systemctl --user enable --now lru-fs
```

Quando estiver no AUR, instale pelo menu do Omarchy
(`Super + Alt + Space` → *Install → AUR* → `lru-fs`) ou com `yay -S lru-fs`,
e ligue a unit como acima. Depois aponte seus agentes para lá (veja
[Apontar as ferramentas para lá](#apontar-as-ferramentas-para-lá)).

**Debian / Ubuntu** (Ubuntu 22.04+, Debian 12): baixe o `.deb` em
[Releases](https://github.com/caetanus/lru-fs/releases) e rode

```sh
sudo apt install ./lru-fs_0.1.0_amd64.deb
```

**Fedora**: baixe o `.rpm` em
[Releases](https://github.com/caetanus/lru-fs/releases) e rode

```sh
sudo dnf install ./lru-fs-0.1.0-1.fc*.x86_64.rpm
```

**Do código-fonte**: precisa de compilador C, `make`, `pkg-config` e libfuse 3
(`fuse3` no Arch, `libfuse3-dev` + `fuse3` no Debian/Ubuntu, `fuse3-devel` +
`fuse3` no Fedora).

```sh
make
sudo make install        # /usr/local/bin + /usr/local/lib/systemd/user
# ou, sem root:
make install-user        # ~/.local/bin + ~/.config/systemd/user
```

As receitas dos pacotes ficam em [`packaging/aur`](packaging/aur),
[`debian/`](debian) e [`packaging/rpm`](packaging/rpm).

### Ligar

```sh
systemctl --user enable --now lru-fs      # monta ~/scratch
df -h ~/scratch
```

As opções ficam em `~/.config/lru-fs.conf`, lido pela unit:

```sh
echo 'LRUFS_ARGS=-o wipe=5d,max_size=50G,min_free=10%,ram_limit=10%' > ~/.config/lru-fs.conf
systemctl --user restart lru-fs
```

### Apontar as ferramentas para lá

```sh
mkdir -p ~/scratch/meuprojeto/tmp
export TMPDIR=~/scratch/meuprojeto/tmp    # para o que respeita TMPDIR
```

Para agentes de IA, coloque algo assim no `CLAUDE.md` / `AGENTS.md`:

```markdown
## Scratch
Arquivos temporários (builds descartáveis, clones de teste, downloads
temporários, saídas intermediárias) vão em ~/scratch/<projeto>/, não em /tmp
nem em ~/.cache. Use TMPDIR=~/scratch/<projeto>/tmp nas ferramentas que o
respeitam. É descartável: o que fica 5 dias sem uso é apagado, e os menos
usados saem primeiro quando enche. Nada que precise durar vai para lá.
Se ~/scratch não estiver montado: systemctl --user start lru-fs
```

## Opções

Passadas com `-o nome=valor,...` (linha de comando, `~/.config/lru-fs.conf` ou fstab).

| opção            | padrão             | o que faz |
|------------------|--------------------|-----------|
| `wipe`           | `5d`               | apaga o que ficou esse tempo sem uso; `never` desliga (`ttl` é sinônimo) |
| `max_size`       | ilimitado          | teto de RAM + disco; acima dele, os menos usados saem primeiro |
| `min_free`       | `0`                | espaço livre a manter no disco que guarda `disk_dir` |
| `ram_limit`      | `2G`               | quanto de RAM usar; `0` = só disco |
| `max_file`       | `256M`             | arquivos maiores ficam no disco |
| `ram_dir`        | `/tmp/lru-fs`      | pasta do nível RAM (deve ser um tmpfs) |
| `disk_dir`       | `~/.cache/lru-fs`  | pasta do nível disco |
| `promote_window` | `10m`              | arquivo do disco usado de novo dentro disso volta para a RAM |
| `scan_interval`  | `10m`              | de quanto em quanto tempo procura o que expirou |
| `noflush`        |                    | não copia a RAM para o disco ao desmontar |
| `verbose`        |                    | registra migrações, expirações e cortes no stderr (`journalctl --user -u lru-fs`) |

Tamanhos: `512`, `64K`, `2G`, `1.5T`, `off`. Durações: `90s`, `30m`, `12h`,
`5d`, `2w`, `never`.

`max_size`, `min_free` e `ram_limit` aceitam também porcentagem (`10%`). A base
nunca é o tamanho bruto do disco ou da RAM: é o espaço que o scratch de fato
tem, o que está livre agora mais o que o próprio scratch já ocupa (para
`ram_limit`, o `MemAvailable` mais o conteúdo do tmpfs). É recalculada a cada
poucos segundos: quando outro programa enche o disco ou a RAM, os limites
encolhem junto e os arquivos da RAM descem para o disco na hora.

## Montar na mão, ou pelo fstab

```sh
lru-fs ~/scratch
lru-fs -o wipe=2d,max_size=40G,min_free=10% ~/scratch
fusermount3 -u ~/scratch
```

O `mount.fuse3` é suportado, então o fstab também funciona (o `lru-fs`
precisa estar no `PATH` do root):

```
lru-fs  /home/USUARIO/scratch  fuse.lru-fs  setuid=USUARIO,disk_dir=/home/USUARIO/.cache/lru-fs,wipe=5d,max_size=50G,nofail  0 0
```

Use caminhos absolutos ali; `~` e `$HOME` não valem no fstab.

## Limitações

- **Hard links** são recusados (`EPERM`): os arquivos mudam de nível pelo
  caminho, e um inode com dois nomes não sobrevive a isso. `cp -al`,
  `git clone` local e afins caem para cópia sozinhos.
- `rename` com `RENAME_EXCHANGE` não é suportado (`EINVAL`); `RENAME_NOREPLACE` é.
- Sem atributos estendidos (xattrs).
- **O atime é o relógio de "último uso" do lru-fs.** Ao mudar as datas de um
  arquivo (`touch -d`, `cp -p`, `tar`, `rsync -a`), o mtime pedido é mantido,
  mas o atime vira *agora*: uma cópia feita há um segundo com as datas antigas
  da origem não pode parecer expirada.
- Arquivo apagado enquanto aberto some do diretório na hora (o `rmdir` do pai
  funciona) e continua legível e gravável pelo descritor até fechar. Só o
  `fstat()` nesse descritor falha (`ESTALE`) se o **diretório** dele também
  tiver sido removido.
- Não escreva direto em `/tmp/lru-fs` ou `~/.cache/lru-fs` com o daemon rodando.
- O teto de RAM vale para o tmpfs. O cache de páginas do kernel pode guardar
  uma segunda cópia do que é lido pelo mount, mas essa cópia o kernel libera;
  a do tmpfs ele não libera (sem swap).
- Operações de metadados ficam ~3× mais lentas que no disco nativo (é FUSE);
  leitura e escrita sequenciais ficam perto da velocidade nativa.

## Testes

```sh
make check     # = make && python3 tests/test.py
```

Monta instâncias descartáveis com limites pequenos e verifica despejo,
promoção, migração de arquivos abertos, rename de diretório entre níveis,
unlink de arquivo aberto, 3000 operações aleatórias comparadas com uma pasta
comum, 8 escritores concorrentes, flush ao desmontar (mesmo sob SIGTERM),
expiração, `max_size`, `min_free`, limites em porcentagem com pressão de
memória simulada, `wipe=never` e montagem via `mount.fuse3`.

## Licença

[MIT](LICENSE)
