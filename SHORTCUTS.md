# Atajos de Neovim

**`<Space>` es la tecla líder**: donde pone `<Space> f` significa pulsar espacio y después `f`.

## Ventanas y pestañas

| Atajo | Acción |
|---|---|
| `ss` / `sv` | Dividir la ventana en horizontal / vertical |
| `sh` `sj` `sk` `sl` | Moverte a la ventana de la izquierda / abajo / arriba / derecha |
| `te` | Nueva pestaña |
| `Tab` / `Shift+Tab` | Pestaña siguiente / anterior |

## Buscar y navegar

| Atajo | Acción |
|---|---|
| `;f` | Buscar archivos |
| `;r` | Buscar texto en todo el proyecto |
| `\\` | Lista de buffers abiertos |
| `;;` | Reabrir la última búsqueda |
| `;e` | Lista de errores y avisos |
| `;n` | Historial de notificaciones |
| `sf` | Explorador de archivos (oil) flotante. Ahí `h` sube de carpeta y `q` cierra |
| `<Space> j` | Abrir `package.json` en una ventana flotante |
| `<Space> m` | Activar o desactivar la vista bonita de Markdown |

## Código (LSP)

| Atajo | Acción |
|---|---|
| `gd` | Ir a la definición |
| `gr` | Ver referencias |
| `gD` / `gy` / `gI` | Ir a la declaración / al tipo / a la implementación |
| `K` | Documentación del símbolo |
| `gK` (o `Ctrl+k` en modo insertar) | Ayuda de la firma de la función |
| `Ctrl+j` | Saltar al siguiente error o aviso |
| `]]` / `[[` | Siguiente / anterior aparición de la palabra bajo el cursor |
| `;c` | Ver quién llama a esta función |
| `<Space> ca` | Acciones de código |
| `<Space> cr` | Renombrar símbolo |
| `<Space> cR` | Renombrar el archivo |
| `<Space> f` | Formatear el código (también se formatea al guardar) |
| `<Space> cl` | Información de los servidores LSP |

## Git

| Atajo | Acción |
|---|---|
| `;g` | Abrir lazygit |
| `;h` | Ver los fragmentos cambiados (hunks) |
| `<Space> gb` / `<Space> gB` | Blame de la línea / del archivo entero |
| `<Space> go` | Abrir el archivo tal como estaba en el commit de esa línea |
| `<Space> gs` / `<Space> gh` | Añadir al stage o quitar del stage el archivo / el hunk |
| `<Space> gd` | Mostrar u ocultar los cambios dentro del propio buffer |
| `]c` / `[c` | Cambio siguiente / anterior |
| `<Space> dv` | Diff lado a lado (CodeDiff) |
| `<Space> dh` / `<Space> dH` | Historial del archivo / del repositorio |

## IA (Copilot y prompts para agentes)

| Atajo | Acción |
|---|---|
| `Ctrl+l` | Aceptar la sugerencia de Copilot |
| `Alt+l` / `Alt+Shift+l` | Aceptar sólo una palabra / una línea |
| `Alt+]` / `Alt+[` | Sugerencia siguiente / anterior |
| `Ctrl+]` | Descartar la sugerencia |
| `<Space> yf` | Copiar la ruta relativa con el número de línea (`archivo#L42`) |
| `<Space> yp` | Copiar la ruta absoluta con el número de línea |
| `<Space> cc` (en modo visual) | Copiar la selección como bloque de código Markdown con nombre de archivo y línea |

## Edición

| Atajo | Acción |
|---|---|
| `x` | Borrar un carácter sin guardarlo en el portapapeles |
| `<Space> d` / `<Space> c` | Borrar / cambiar sin guardarlo en el portapapeles |
| `<Space> p` | Pegar lo último que copiaste, no lo último que borraste |
| `dw` | Borrar la palabra hacia atrás |
| `+` / `-` | Sumar / restar 1 al número bajo el cursor |
| `Ctrl+a` | Seleccionar todo |
| `<Space> o` / `<Space> O` | Nueva línea debajo / encima, sin continuar el comentario |
| `<Space> bd` | Cerrar los buffers que no se ven en ninguna ventana |
| `Ctrl+m` | Avanzar en la lista de saltos (lo contrario de `Ctrl+o`) |

## Comandos útiles

- `:ToggleFormatter` desactiva o reactiva el formateo al guardar en el buffer actual.
- `:Mason` gestiona servidores de lenguaje y formateadores.
- `:restart` reinicia Neovim después de cambiar la configuración.

> **Nota:** `<Space> d` y `<Space> c` también son el principio de otros atajos (`<Space> dv`, `<Space> ca`…). Por eso, al pulsar sólo `<Space> d`, Neovim espera medio segundo antes de ejecutarlo.
