# ROADMAP

Registro único de problemas conocidos y mejoras pendientes. Lo ya hecho que falta comprobar a
mano está en `TESTING.md`.

La auditoría externa del 2026-08-29 (antiguo `CHATGPT.md`) dio lugar a varias mejoras en 0.3.0 y
versiones posteriores. Se comprueba el resultado de `writePassword`, se detectan las cuentas por
índice, se validan los datos del servidor, se escribe la configuración de forma atómica y se
ejecutan pruebas en CI. El sondeo admite cancelación y reintentos de red, y el cliente Nextcloud
se cierra antes de configurar la cuenta.

## Publicación

v0.3.0 publicada el 2026-09-30: repo público, release con binario y paquetes AUR
`educamadrid-nextcloud` y `educamadrid-nextcloud-bin`. Instalación desde AUR comprobada el 2026-10-12.

## Robustez

### Cancelar durante la configuración

El botón **Cancelar** sigue activo después de recibir las credenciales del navegador. Si se pulsa
mientras se cierra Nextcloud, el cliente puede quedar cerrado. Si se pulsa una vez iniciada la
configuración, la interfaz vuelve al inicio mientras el alta sigue en marcha y permite iniciar
otra. Queda pendiente separar ambas fases y desactivar la cancelación antes de cerrar el cliente.

### Marcador de Dolphin para cuentas existentes

Al repetir el alta de una cuenta que ya sincroniza en otra carpeta, la aplicación conserva la
ruta de `nextcloud.cfg`, pero crea `~/Cloud - <usuario>` y añade un marcador hacia esa carpeta.
Además, si leer o escribir los marcadores falla, Nextcloud se queda sin arrancar pese a que la
cuenta y la contraseña ya se guardaron. Queda pendiente usar la ruta de sincronización configurada
y mostrar los fallos del marcador como aviso, dejando que Nextcloud arranque.

### El alta no es transaccional
- **Qué:** el orden es carpeta, `nextcloud.cfg`, KWallet, marcador de Dolphin y arranque. Si falla
  un paso intermedio, los anteriores quedan aplicados y la interfaz solo muestra un error general.
- **Por qué importa:** puede quedar una cuenta en el cfg sin contraseña en KWallet. Reintentar es
  idempotente (no duplica cuenta ni marcador), así que el daño práctico es pequeño.
- **Estado:** baja prioridad, por decidir (revertir lo creado o dejarlo como está).

### Formato frágil de `nextcloud.cfg`
- **Qué:** se edita a mano un formato interno del cliente (`version=13`, carpeta `version=2`) y
  el parseo es propio, sin cubrir comentarios ni escapes Qt INI.
- **Por qué importa:** una versión futura del cliente podría cambiar el esquema y dejar una
  configuración inválida. No se conoce una API o CLI soportada para dar de alta cuentas.
- **Estado:** vigilar al actualizar `nextcloud-client` (la prueba de `TESTING.md` lo cubre).

### Contraseña en memoria
- **Qué:** `app_password` vive en varios `String` durante el alta y no se sobrescribe al liberarse.
- **Cómo:** `zeroize`, que añade una dependencia por una ganancia pequeña.
- **Estado:** baja prioridad, por decidir.

## Descartado por ahora

- **Soporte de GNOME / libsecret:** descartado por ahora, uso solo en Plasma.
- **Rama `fix/nextcloud-34-compat`** (16 commits del 2026-09-18, PR #1): revisada commit a commit
  el 2026-10-12 y borrada; su último commit era `5fd5910`. Trece commits ya estaban cubiertos por
  0.3.0 o habían quedado obsoletos. Lo único que `main` no tiene, y no se adoptó:
  - Ampliar la espera del inicio de sesión de 5 a 10 minutos.
  - Reconocer una cuenta existente que solo tenga `webflow_user`, sin `dav_user`.
  - Rechazar la carpeta `~/Cloud - <usuario>` si ya contiene archivos. Se reutiliza a propósito:
    el caso normal es volver a dar de alta la propia cuenta con su carpeta de siempre.
