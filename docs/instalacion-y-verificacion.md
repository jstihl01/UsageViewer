# Instalación y Verificación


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
