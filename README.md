# xsie2

Nueva versión de `xsie` en Bash (sin tocar el original) con:

- Nombre del saver.
- Autor/creador del saver.
- Favoritos persistentes.
- Modo `favorites` estricto y modo `mixed` separado.
- Overlay interno opcional.
- Título de ventana opcional.
- Controles de teclado y mouse opcionales.
- Control en caliente por comandos (`ctl`).
- Resize dinámico en runtime.

## Archivos

- Script: `/home/chema/xsie2.sh`
- Comando: `/home/chema/.local/bin/xsie2`
- Favoritos: `~/.config/xsie2/favorites.txt`
- Estado de sesiones: `~/.local/state/xsie2/sessions/`

## Uso rápido

```bash
xsie2 run
```

También funciona sin `run`:

```bash
xsie2
```

Con controles opcionales:

```bash
xsie2 run --keybinds on --mouse-controls on
```

Solo favoritos:

```bash
xsie2 fav add glmatrix
xsie2 run --mode favorites
```

Modo mixto separado:

```bash
xsie2 run --mode mixed --mixed-weight 70
```

## Diseño de overlay (rápido)

```bash
xsie2 run \
  --overlay on \
  --overlay-tool dzen2 \
  --overlay-position bottom-right \
  --overlay-bg '#101010' \
  --overlay-fg '#f2f2f2' \
  --overlay-font 'monospace-11' \
  --overlay-width 680 \
  --overlay-height 30
```

## Control en caliente

```bash
xsie2 ctl next
xsie2 ctl "favorite toggle current"
xsie2 ctl "resize 420x320"
xsie2 ctl "duration +1"
xsie2 ctl "mode favorites"
xsie2 ctl quit
```

## Atajos (si `--keybinds on`)

- `n`: next
- `p`: prev
- `f`: favorite toggle current
- `i`: info
- `space`: pause/resume
- `+`: duración +1
- `-`: duración -1
- `q`: quit

## Mouse (si `--mouse-controls on`)

- Click izquierdo: next
- Click medio: favorite toggle current
- Click derecho: pause/resume
- Rueda arriba: duración +1
- Rueda abajo: duración -1

## Licencia

GPL-3.0-or-later.

Autor: JOSE MARIA RADILLO VILLEGAS.
Aliases: SARDACH / TELTIATZIN.
