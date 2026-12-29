# T3 Capi Theme

Tema oscuro en tonos avellana y crema para T3 Code con una capibara en pixel art. Ovillo duerme encima del campo de escritura.

![Demo del tema con Ovillo sobre el campo de escritura](rcr-t3-capi-vista.png)

Respira y sueña en un ciclo de 6 segundos, sin transiciones ni cambios de figura. Con la preferencia del sistema para reducir el movimiento se queda quieta.

## Probar sin instalar

[Descarga el repositorio en ZIP](https://github.com/RaulCDev/T3-Capi-Theme/archive/refs/heads/main.zip), descomprímelo y abre [rcr-t3-capi-demo.html](rcr-t3-capi-demo.html) en un navegador moderno. La demo usa el PNG y el CSS del tema sobre una interfaz simplificada.

## Instalación en T3 Code

### Importar un solo archivo

En **Settings → Appearance → Add theme**, elige [rcr-t3-capi-importar.json](rcr-t3-capi-importar.json) o pega su contenido. Ya lleva el dibujo dentro.

### Copiar los archivos al servidor

1. Copia [rcr-t3-capi.json](rcr-t3-capi.json) y [rcr-t3-capi.png](rcr-t3-capi.png) juntos en el directorio de temas del servidor de T3 Code. Conserva los dos nombres.
2. En **Settings → Appearance**, selecciona **RCR T3 Capi Theme** en modo oscuro. Si utilizas la CLI de T3 Code también puedes ejecutar `t3 theme set rcr-t3-capi`.
3. Para volver al tema anterior, selecciónalo de nuevo en **Appearance**.

En Windows, la carpeta habitual es `%USERPROFILE%\.t3\userdata\themes`. En macOS y Linux es `~/.t3/userdata/themes/`. Si personalizaste el directorio de estado, usa su subcarpeta `themes`.

Importar únicamente `rcr-t3-capi.json` deja fuera el dibujo. Consulta la [guía de apariencia de T3 Code](https://github.com/pingdotgg/t3code/blob/main/docs/user/appearance.md) para comprobar la compatibilidad con tu versión. La aplicación móvil utiliza su propio sistema de temas.

## Colores

| Uso | Color |
| --- | --- |
| Acento, foco, avisos y halo activo (Crema) | `#EDD2B4` |
| Fondo de la conversación | `#1B1B1E` |
| Barra lateral y cabecera | `#101011` |
| Campo de escritura y cabecera `Settled` | `#28292D` |
| Tarjetas y mensajes enviados | `#27272A` |
| Conversación activa, paneles y detalles (Avellana) | `#2D2520` |
| Botón de enviar (Castaño tostado) | `#5C4538` / `#F5E2CC` |

## Compatibilidad

Las tarjetas, la cabecera `Settled`, los controles de cabecera y la posición de Ovillo dependen de atributos internos de la aplicación (`data-testid="sidebar-row-card"`, `data-testid="sidebar-settled-header"`, `data-panel-layout-controls` y `data-chat-composer-main-surface`), que pueden cambiar entre versiones.

## Archivos de desarrollo

- [rcr-t3-capi.css](rcr-t3-capi.css) contiene las reglas del tema. Edita este archivo para cambiar el diseño.
- [rcr-t3-capi.mjs](rcr-t3-capi.mjs) contiene los dibujos, los fotogramas y la paleta. Con Node.js 22 o superior, `node rcr-t3-capi.mjs` regenera el JSON y el PNG. No instala ni activa el tema.
- [rcr-t3-capi-importar.mjs](rcr-t3-capi-importar.mjs) genera el JSON con el dibujo incluido. Ejecútalo después del anterior.

La hoja PNG conserva las seis capibaras del proyecto. El tema usa una y las otras cinco quedan disponibles para futuras variantes.
