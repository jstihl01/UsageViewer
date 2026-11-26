# Usage Viewer

[![Descargar el instalador para Windows](.github/assets/download-windows.svg)](https://github.com/jstihl01/UsageViewer/releases/latest/download/UsageViewer-Setup-x64.exe)

Windows 11 · **x64 (Intel/AMD; no ARM64)** · [Versiones, SHA-256 y componentes](https://github.com/jstihl01/UsageViewer/releases/latest)

Usage Viewer muestra la cuota de Codex que te queda y compara tu ritmo de consumo con el tiempo transcurrido de cada ciclo.

[Guía ilustrada](#guía-de-uso) · [Instalar y verificar](#instalar-y-verificar) · [Privacidad](PRIVACIDAD.md)

## Guía de uso

### Abre el panel desde la bandeja

El anillo junto al reloj representa la cuota de **5 horas**. Si aparece entre los iconos ocultos, búscalo bajo la flecha **^** de la bandeja de Windows. Haz clic en el anillo o pulsa **Ctrl+Alt+U** para abrir el panel. Otro clic en el icono, un clic fuera o **Esc** lo pliegan.

<img src="docs/images/tray-guide.png" width="300" alt="Recorte del icono de 5 horas en la bandeja y ejemplo ampliado. Una flecha señala la raya blanca de la marca de tiempo accesible.">

A la izquierda se ve el icono de la bandeja recortado. A la derecha, un ejemplo ampliado señala la **Marca de tiempo accesible**. Actívala con el botón derecho sobre el icono para ver una raya blanca en su borde interior. Indica el avance del tiempo del ciclo. A las dos horas y media queda a las seis.

### Lee la cuota y el ritmo

Las dos vistas del panel se han generado con datos simulados para mostrar ambos ritmos. Cada ciclo se calcula por separado, así que puedes ver rojo en uno y verde en el otro.

| Por delante del tiempo | Por detrás del tiempo |
| --- | --- |
| <img src="docs/images/pace-ahead.png" width="430" alt="Panel con ambas cuotas por delante del tiempo. Una flecha señala el tramo rojo y otras apuntan a la leyenda, la cuota, el reinicio y el ritmo."> | <img src="docs/images/pace-behind.png" width="430" alt="Panel de ejemplo con ambas cuotas por detrás del tiempo. Una flecha señala el margen verde, con un 80 % restante en 5 horas y un 76 % en 7 días."> |

1. **Anillos.** El interior corresponde a **5 horas** y el exterior a **7 días**. Cada uno se lee desde las doce, en sentido horario.
2. **Cuota restante.** Es el porcentaje disponible hasta el siguiente reinicio del ciclo.
3. **Reinicio.** Muestra la fecha y la hora local en que se renueva esa cuota.
4. **Ritmo.** «Por delante del tiempo» indica que has gastado más cuota que la proporción de tiempo transcurrida. «Por detrás del tiempo» indica que has gastado menos. Si coinciden, desaparece la etiqueta de ritmo.

### Interpreta los colores

| Tramo | Qué indica |
| --- | --- |
| **Blanco** | La parte de la cuota consumida que queda dentro del tiempo ya transcurrido. |
| **Rojo** | Consumo que se adelanta al tiempo. **Blanco + rojo** es la cuota total gastada cuando vas por delante. |
| **Verde** | Margen sin gastar dentro del tiempo que ya pasó. **Verde + gris** es la cuota disponible cuando vas por detrás. |
| **Gris** | Cuota disponible fuera del margen verde. Cuando vas por delante, el gris abarca toda la cuota restante. |

Si pasó el **40 %** del ciclo y gastaste el **60 %** de la cuota, verás 40 puntos de blanco, 20 de rojo y 40 de gris. Con ese mismo tiempo y un **20 %** gastado, verás 20 puntos de blanco, 20 de verde y 60 de gris. En ambos casos el color de diferencia compara lo gastado con el tiempo.

A medida que pasa el tiempo sin gastar cuota, el tramo rojo puede reducirse y el margen verde puede crecer.

Un anillo también puede verse gris cuando faltan datos. Consulta el texto de su tarjeta. Si falta la fecha, verás «Reinicio no disponible» junto a la cuota que Codex haya devuelto. Cuando el ciclo vence y Codex aún no confirma el nuevo periodo, aparece «Esperando actualización».

### Usa el menú del icono

<img src="docs/images/tray-menu.png" width="246" alt="Menú de Usage Viewer con Actualizar ahora, Marca de tiempo accesible, Abrir carpeta de registros, Buscar nuevas versiones y Salir.">

Haz clic derecho para **Actualizar ahora**, activar la **Marca de tiempo accesible**, **Abrir carpeta de registros**, configurar **Buscar nuevas versiones** o **Salir**. El panel permite iniciar o cerrar sesión. La marca viene desactivada por defecto. La búsqueda de versiones viene activada y la app recuerda ambas preferencias.

Las imágenes muestran Usage Viewer 1.1.3. La opción **Buscar nuevas versiones** aparece en el menú desde esa versión.

## Instalar y verificar

1. Descarga **UsageViewer-Setup-x64.exe** desde el botón superior.
2. Puedes comprobarlo con el archivo SHA-256 de esa misma versión:

       Get-FileHash .\UsageViewer-Setup-x64.exe -Algorithm SHA256

3. Ejecuta el instalador. Instala para tu usuario, incluye .NET y Codex y permite elegir el inicio automático con Windows. No necesitas instalar .NET por separado.
4. En la primera apertura manual aparece el panel para iniciar sesión con ChatGPT en tu navegador. Los siguientes arranques quedan como icono.

**Firma:** los artefactos propios todavía no están firmados con Authenticode. Windows puede mostrar advertencias de editor desconocido. El SHA-256 detecta corrupción de la descarga, pero no acredita por sí solo la identidad del editor. La procedencia de compilación publicada en GitHub es un control separado. No es necesario desactivar el antivirus ni añadir exclusiones generales para usar la aplicación.

Para verificar esa procedencia con [GitHub CLI](https://cli.github.com/):

    gh attestation verify .\UsageViewer-Setup-x64.exe --repo jstihl01/UsageViewer --signer-workflow jstihl01/UsageViewer/.github/workflows/release.yml

También puedes verificar el ZIP de pruebas descargado con el mismo comando, cambiando el nombre del archivo. Comprueba que el commit y la etiqueta coinciden con la publicación elegida. Los archivos `*.sigstore.json` son los paquetes de atestación; la CLI puede consultar las atestaciones públicas directamente o recibir el paquete con `--bundle`.

Windows puede colocar un icono nuevo bajo la flecha de iconos ocultos. Puedes hacerlo visible desde las opciones de la bandeja de la barra de tareas. Ctrl+Alt+U abre el panel; si otra aplicación ocupa el atajo, Usage Viewer lo indica.

## Actualización de cuotas y recuperación

La consulta normal se realiza cada 60 segundos. Abrir el panel, reanudar Windows, recibir cambios o llegar un reinicio puede adelantarla. **Actualizar ahora**, en el menú del icono, permite solicitar una lectura.

Ante un fallo se conserva la última lectura con un aviso. Los fallos iniciales se reintentan con esperas de 5, 15, 45, 135 y 300 segundos. Los fallos repetidos de consulta usan esperas de 1, 2, 5 y 15 minutos. Tras un reinicio pendiente se consulta cada 5 segundos durante un minuto y después cada 60 segundos.

La etiqueta al pasar el cursor es **UsageViewer**. Las cuotas y el ritmo se leen en el detalle. Codex puede redondear los porcentajes, así que al comparar con su visor conviene tener en cuenta la hora de ambas lecturas.

## Actualizar y desinstalar

Con **Buscar nuevas versiones** activado, la aplicación consulta la última estable de GitHub al arrancar o al abrir el panel cuando corresponde. Tras una consulta correcta espera 24 horas. Tras un fallo, permite otro intento a partir de una hora. El aviso de una nueva versión abre la página oficial para que decidas cuándo instalarla.

Ejecuta el nuevo instalador sobre la instalación existente. Conserva la ubicación y la elección de inicio con Windows. Si la app estaba funcionando, la actualización la cierra y puede reabrirla como icono. Una actualización silenciosa la reabre solo si estaba en marcha.

**La versión 1.1.1 corrige el error de inicio de sesión persist_failed de 1.1.0.** Los tokens de ChatGPT pueden superar los 2.560 caracteres admitidos por una entrada de Windows. Ahora el backend oficial de Codex los guarda cifrados con age y conserva únicamente una clave aleatoria pequeña en el almacén de Windows.

Al actualizar desde 1.0.15 o 1.1.0 puede ser necesario iniciar sesión una vez más. El archivo antiguo solo se retira tras confirmar el guardado protegido. No se copian tokens antiguos en claro ni se recurre silenciosamente a ese formato si falla el almacén seguro.

Para desinstalar usa Configuración → Aplicaciones instaladas. El desinstalador cierra la app y su servidor y limpia sus datos y credenciales. Puedes cerrar sesión antes desde el panel. La limpieza local no revoca todas tus sesiones de ChatGPT: gestiona esa revocación desde la configuración de tu cuenta.

Si falta el ejecutable o falla la limpieza, la desinstalación interactiva permite continuar con una advertencia; pueden quedar credenciales en Windows. La vía silenciosa aborta y deja instrucciones en el log. Reinstalar en la misma carpeta y volver a desinstalar es la forma preferida de completar la limpieza. [Limpieza manual de credenciales](PRIVACIDAD.md#limpieza-manual).

## Datos, privacidad y diagnóstico

Los datos de Usage Viewer están en **%LocalAppData%\UsageViewer**. El perfil de Codex está aislado de otras instalaciones. La sesión se cifra en **codex-profile\secrets\codex_auth.age** y su clave permanece en el almacén seguro de Windows.

Los registros locales rotan en tres archivos de hasta 1 MB. No guardan tokens, correo, cuerpos JSON ni URLs de autenticación. Usa **Abrir carpeta de registros** en el menú del icono para localizarlos; no adjuntes auth.json ni otras credenciales. [Detalles de privacidad](PRIVACIDAD.md).

Si falta el servidor, comprueba si Windows lo ha puesto en cuarentena y reinstala desde la publicación oficial. Si falla la conexión, usa **Reintentar conexión**. Si la cuenta ha caducado, vuelve a iniciar sesión. Un fallo del comprobador de versiones no interrumpe la consulta de cuotas.

## Compilar y comprobar

Requiere Windows 11 x64, PowerShell 7 y **un clon de Git** (el ZIP de fuentes no tiene la procedencia requerida). Ejecuta:

    ./build.ps1

El script prepara en la caché local el SDK .NET **10.0.404**, los runtimes **10.0.15**, Inno Setup **6.7.4** y Codex **0.167.0**. Las URL, hashes y proveedores se fijan en el manifiesto de dependencias. La restauración NuGet usa únicamente nuget.org y archivos de bloqueo.

La compilación ejecuta xUnit (núcleo, Windows e integración con el binario oficial), audita NuGet, publica en una carpeta nueva, verifica el inventario y genera en **dist** el instalador, SHA-256, inventario y SBOM CycloneDX. Las pruebas de credenciales utilizan perfiles temporales y valores ficticios, nunca tu cuenta.

Esas pruebas usan el Administrador de credenciales del usuario que compila y retiran exclusivamente las claves de los perfiles temporales que crean. Se recomienda un runner desechable. Una interrupción forzosa de la máquina puede dejar restos de prueba; no son pruebas de OAuth ni de renovación real de ChatGPT.

La publicación oficial se realiza desde **Windows release**: compila y prueba con permisos de lectura, ejecuta el instalador en un runner efímero y transfiere la entrega a un trabajo separado. Ese trabajo crea las atestaciones, comprueba el borrador y publica **como preliminar por defecto**. Promover a estable exige revisar expresamente los resultados manuales. El botón superior conserva la última estable. Los binarios propios siguen sin Authenticode.

Para comprobar las once regresiones críticas del calendario, cuotas, RPC, concurrencia, avisos, firma, Job, límites y permisos:

    ./tools/Test-Mutations.ps1

El generador del logo es una herramienta de autoría independiente; el build no reescribe los recursos versionados. El parámetro local **-Sign** requiere una identidad y SignTool ya configurados. La firma del flujo oficial de Actions todavía **no está implementada**; no se han contratado servicios ni creado certificados.

[Comprobaciones manuales](COMPROBACIONES.md) · [Matriz del informe](AUDITORIA.md) · [Mantenimiento y publicación](MANTENIMIENTO.md)

[Correcciones del segundo informe, 17/11/2026](REVISION_2026-11-17.md). La entrega 1.1.3 permanece preliminar hasta validar con una cuenta real el acceso y la renovación.

## Licencia

El código y los recursos propios se distribuyen bajo [MIT](LICENSE), © 2026 jstihl01. Codex, .NET y sus componentes conservan sus licencias y avisos, incluidos en el instalador. El inventario describe los componentes distribuidos; no constituye una auditoría exhaustiva del código de todos los componentes nativos de terceros.
