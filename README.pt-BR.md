<div align="center">

# Zoom Webcam

**Recorte a imagem da webcam no Linux, veja a prévia no mpv ou envie o vídeo pelo PipeWire.**

<a href="https://github.com/oyogi/zoom-webcam/actions/workflows/ci.yml"><img src="https://github.com/oyogi/zoom-webcam/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" align="middle"></a>
`Linux · Bash`
[`MIT`](LICENSE)

[Requisitos](#requisitos) · [Primeiros passos](#primeiros-passos) · [Enquadramento](#ajustar-o-enquadramento) · [English](README.md)

<img src="docs/crop.svg" width="808" alt="Imagem de 1280 × 720 com 440 pixels removidos de cada lado e 160 acima e abaixo. O quadrado central de 400 × 400 é ampliado para 720 × 720.">

</div>

Os dois scripts Bash usam o mesmo recorte central de **400 × 400** pixels. A ampliação aumenta o tamanho do quadro sem acrescentar detalhes.

| Script | Uso | Saída |
| --- | --- | --- |
| [`webcam_mpv.sh`](webcam_mpv.sh) | Conferir o enquadramento com baixa latência | Janela do mpv sem bordas de até 360 × 360 |
| [`webcam_zoom.sh`](webcam_zoom.sh) | Disponibilizar uma câmera no PipeWire | Vídeo YUY2 de 720 × 720 com o nome `Zoom_Cam` |

> [!IMPORTANT]
> Os dois scripts ligam a câmera `/dev/video0` e tentam ajustar o brilho para `150`. O ajuste permanece após o encerramento. Confira o valor atual antes de começar. Se a câmera recusar a mudança, o script avisa e continua.

## Requisitos

- Linux com Bash, acesso à câmera V4L2 e suporte a MJPEG em 1280 × 720 a 30 quadros por segundo.
- `v4l2-ctl`, do pacote `v4l-utils`.
- Para a prévia, Flatpak e [mpv do Flathub](https://flathub.org/en/apps/io.mpv.Mpv).
- Para compartilhar o vídeo, uma sessão PipeWire ativa e os elementos `v4l2src`, `jpegdec`, `videocrop`, `videoscale`, `videoconvert`, `queue` e `pipewiresink` do GStreamer.

### Instalar dependências

#### Ubuntu e Debian

```bash
sudo apt update
sudo apt install git v4l-utils flatpak gstreamer1.0-tools \
    gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
    gstreamer1.0-pipewire
```

O pacote [gstreamer1.0-pipewire](https://packages.debian.org/stable/gstreamer1.0-pipewire) fornece o elemento `pipewiresink`.

#### Fedora com DNF

```bash
sudo dnf install git v4l-utils flatpak gstreamer1 \
    gstreamer1-plugins-base gstreamer1-plugins-good pipewire-gstreamer
```

No Fedora, o pacote [pipewire-gstreamer](https://packages.fedoraproject.org/pkgs/pipewire/pipewire-gstreamer/) fornece o elemento `pipewiresink`. A sessão do desktop precisa estar com o PipeWire ativo.

#### mpv via Flatpak

Para a prévia em qualquer uma das distribuições, adicione o Flathub se necessário e instale o mpv com o [Flatpak](https://docs.flatpak.org/en/latest/using-flatpak.html).

```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub io.mpv.Mpv
```

## Primeiros passos

```bash
git clone https://github.com/oyogi/zoom-webcam.git
cd zoom-webcam
v4l2-ctl --list-devices
```

Confira o caminho da câmera, substitua `/dev/video0` se necessário e anote o brilho atual para poder restaurá-lo depois.

```bash
v4l2-ctl -d /dev/video0 --list-formats-ext
v4l2-ctl -d /dev/video0 --list-ctrls
v4l2-ctl -d /dev/video0 --get-ctrl=brightness
```

Se o dispositivo ou o formato de captura for diferente, [ajuste os dois scripts](#ajustar-o-enquadramento). Use um por vez se a câmera aceitar apenas um aplicativo.

### Conferir a prévia

```bash
bash webcam_mpv.sh
```

O mpv pede uma janela a 20 pixels do canto inferior direito. A posição final depende do compositor. Os controles na tela e os atalhos padrão ficam desativados. Encerre com **Ctrl+C** no terminal.

### Iniciar a câmera no PipeWire

Rode `gst-inspect-1.0 pipewiresink` para conferir o plugin antes de ligar a câmera. Se o GStreamer não o encontrar, confira o pacote da sua distribuição em [Instalar dependências](#instalar-dependências).

```bash
bash webcam_zoom.sh
```

Deixe o terminal aberto e escolha `Zoom_Cam` no aplicativo de vídeo. Use **Ctrl+C** para encerrar. O script cria uma fonte PipeWire. O Zoom e outros aplicativos precisam reconhecer esse tipo de fonte. Aplicativos que só listam dispositivos V4L2 em `/dev/video*` podem não encontrar a câmera.

## Ajustar o enquadramento

Edite os valores diretamente nos scripts. Eles não recebem parâmetros pela linha de comando.

| Ajuste | Onde editar |
| --- | --- |
| Dispositivo | Todas as ocorrências de `/dev/video0` nos dois scripts, inclusive no comando de brilho |
| Brilho | `--set-ctrl=brightness=150` nos dois scripts. Escolha um valor compatível ou remova o comando junto com o aviso. |
| Captura | `video_size`, `framerate` e `input_format` no mpv e `image/jpeg` no GStreamer |
| Recorte da prévia | `--vf=crop=400:400` em `webcam_mpv.sh` |
| Tamanho e posição da prévia | `--autofit=360x360` e `--geometry=-20-20` em `webcam_mpv.sh` |
| Recorte do PipeWire | `videocrop top=160 bottom=160 left=440 right=440` em `webcam_zoom.sh` |
| Tamanho da saída | `video/x-raw,width=720,height=720` em `webcam_zoom.sh` |
| Nome da câmera | `node.description=Zoom_Cam` em `webcam_zoom.sh` |

Para centralizar um quadrado de lado `S`, retire `(largura - S) / 2` pixels de cada lateral e `(altura - S) / 2` acima e abaixo. Use valores inteiros e mantenha as dimensões positivas. No recorte padrão, as duas contas chegam ao mesmo resultado.

```text
1280 - 440 - 440 = 400
 720 - 160 - 160 = 400
```

Quanto menor o quadrado, mais fechado o enquadramento. Se mudar a resolução de entrada, recalcule o recorte. Consulte os manuais do [GStreamer](https://gstreamer.freedesktop.org/documentation/videocrop/videocrop.html) e do [mpv](https://mpv.io/manual/stable/).

Para restaurar o brilho após encerrar o script, substitua `VALOR` pelo número anotado e use o mesmo dispositivo em `v4l2-ctl -d /dev/video0 --set-ctrl=brightness=VALOR`.

## Diagnóstico

| Sintoma | O que verificar |
| --- | --- |
| Câmera errada ou ausente | Rode `v4l2-ctl --list-devices` e ajuste todas as referências ao dispositivo. |
| Câmera ocupada | Feche outros aplicativos de câmera e encerre o outro script. |
| Acesso negado | Confira as permissões do dispositivo, do desktop e do Flatpak do mpv. |
| Falha no brilho | Consulte `--list-ctrls`. Ajuste ou retire o comando se o controle não existir ou usar outra escala. |
| Erro de formato | Confira `--list-formats-ext`. Ao trocar MJPEG por outro formato, adapte também o decodificador do GStreamer. |
| Falta de `pipewiresink` | Confira `gst-inspect-1.0 pipewiresink` e instale o pacote de integração correspondente. |
| mpv ausente | Instale `io.mpv.Mpv` pelo Flatpak. O script usa `flatpak run`. |
| `Zoom_Cam` ausente | Confira se o script e o PipeWire estão ativos. Reabra o seletor e confirme o suporte a fontes de vídeo PipeWire no aplicativo. |

Ao relatar um problema, informe o script, a mensagem de erro, a distribuição Linux e os modos de captura da câmera.

[Como contribuir](CONTRIBUTING.md) · [Relatar um problema](https://github.com/oyogi/zoom-webcam/issues/new?template=bug.yml) · [Segurança](SECURITY.md)
