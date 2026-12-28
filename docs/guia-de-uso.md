# Guía de Uso


### Abre el panel desde la bandeja

El anillo junto al reloj representa la cuota de **5 horas**. Si aparece entre los iconos ocultos, búscalo bajo la flecha **^** de la bandeja de Windows. Haz clic en el anillo o pulsa **Ctrl+Alt+U** para abrir el panel. Otro clic en el icono, un clic fuera o **Esc** lo pliegan.

<img src="images/tray-guide.png" width="300" alt="Recorte del icono de 5 horas en la bandeja y ejemplo ampliado. Una flecha señala la raya blanca de la marca de tiempo accesible.">

A la izquierda se ve el icono de la bandeja recortado. A la derecha, un ejemplo ampliado señala la **Marca de tiempo accesible**. Actívala con el botón derecho sobre el icono para ver una raya blanca en su borde interior. Indica el avance del tiempo del ciclo. A las dos horas y media queda a las seis.

### Lee la cuota y el ritmo

Las dos vistas del panel se han generado con datos simulados para mostrar ambos ritmos. Cada ciclo se calcula por separado, así que puedes ver rojo en uno y verde en el otro.

| Por delante del tiempo | Por detrás del tiempo |
| --- | --- |
| <img src="images/pace-ahead.png" width="430" alt="Panel con ambas cuotas por delante del tiempo. Una flecha señala el tramo rojo y otras apuntan a la leyenda, la cuota, el reinicio y el ritmo."> | <img src="images/pace-behind.png" width="430" alt="Panel de ejemplo con ambas cuotas por detrás del tiempo. Una flecha señala el margen verde, con un 80 % restante en 5 horas y un 76 % en 7 días."> |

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

<img src="images/tray-menu.png" width="246" alt="Menú de Usage Viewer con Actualizar ahora, Marca de tiempo accesible, Abrir carpeta de registros, Buscar nuevas versiones y Salir.">

Haz clic derecho para **Actualizar ahora**, activar la **Marca de tiempo accesible**, **Abrir carpeta de registros**, configurar **Buscar nuevas versiones** o **Salir**. El panel permite iniciar o cerrar sesión. La marca viene desactivada por defecto. La búsqueda de versiones viene activada y la app recuerda ambas preferencias.

Las imágenes muestran Usage Viewer 1.1.3. La opción **Buscar nuevas versiones** aparece en el menú desde esa versión.


## Actualización y Recuperación


La consulta normal se realiza cada 60 segundos. Abrir el panel, reanudar Windows, recibir cambios o llegar un reinicio puede adelantarla. **Actualizar ahora**, en el menú del icono, permite solicitar una lectura.

Ante un fallo se conserva la última lectura con un aviso. Los fallos iniciales se reintentan con esperas de 5, 15, 45, 135 y 300 segundos. Los fallos repetidos de consulta usan esperas de 1, 2, 5 y 15 minutos. Tras un reinicio pendiente se consulta cada 5 segundos durante un minuto y después cada 60 segundos.

La etiqueta al pasar el cursor es **UsageViewer**. Las cuotas y el ritmo se leen en el detalle. Codex puede redondear los porcentajes, así que al comparar con su visor conviene tener en cuenta la hora de ambas lecturas.

## Actualizar y desinstalar

Con **Buscar nuevas versiones** activado, la aplicación consulta la última estable de GitHub al arrancar o al abrir el panel cuando corresponde. Tras una consulta correcta espera 24 horas. Tras un fallo, permite otro intento a partir de una hora. El aviso de una nueva versión abre la página oficial para que decidas cuándo instalarla.

Ejecuta el nuevo instalador sobre la instalación existente. Conserva la ubicación y la elección de inicio con Windows. Si la app estaba funcionando, la actualización la cierra y puede reabrirla como icono. Una actualización silenciosa la reabre solo si estaba en marcha.

**La versión 1.1.1 corrige el error de inicio de sesión persist_failed de 1.1.0.** Los tokens de ChatGPT pueden superar los 2.560 caracteres admitidos por una entrada de Windows. Ahora el backend oficial de Codex los guarda cifrados con age y conserva únicamente una clave aleatoria pequeña en el almacén de Windows.

Al actualizar desde 1.0.15 o 1.1.0 puede ser necesario iniciar sesión una vez más. El archivo antiguo solo se retira tras confirmar el guardado protegido. No se copian tokens antiguos en claro ni se recurre silenciosamente a ese formato si falla el almacén seguro.

Para desinstalar usa Configuración → Aplicaciones instaladas. El desinstalador cierra la app y su servidor y limpia sus datos y credenciales. Puedes cerrar sesión antes desde el panel. La limpieza local no revoca todas tus sesiones de ChatGPT: gestiona esa revocación desde la configuración de tu cuenta.

Si falta el ejecutable o falla la limpieza, la desinstalación interactiva permite continuar con una advertencia; pueden quedar credenciales en Windows. La vía silenciosa aborta y deja instrucciones en el log. Reinstalar en la misma carpeta y volver a desinstalar es la forma preferida de completar la limpieza. [Limpieza manual de credenciales](privacidad.md#limpieza-manual).
