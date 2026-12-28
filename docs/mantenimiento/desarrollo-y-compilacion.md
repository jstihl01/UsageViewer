# Desarrollo y Compilación


Requiere Windows 11 x64, PowerShell 7 y **un clon de Git** (el ZIP de fuentes no tiene la procedencia requerida). Ejecuta:

    ./build.ps1

El script prepara en la caché local el SDK .NET **10.0.404**, los runtimes **10.0.15**, Inno Setup **6.7.4** y Codex **0.167.0**. Las URL, hashes y proveedores se fijan en el manifiesto de dependencias. La restauración NuGet usa únicamente nuget.org y archivos de bloqueo.

La compilación ejecuta xUnit (núcleo, Windows e integración con el binario oficial), audita NuGet, publica en una carpeta nueva, verifica el inventario y genera en **dist** el instalador, SHA-256, inventario y SBOM CycloneDX. Las pruebas de credenciales utilizan perfiles temporales y valores ficticios, nunca tu cuenta.

Esas pruebas usan el Administrador de credenciales del usuario que compila y retiran exclusivamente las claves de los perfiles temporales que crean. Se recomienda un runner desechable. Una interrupción forzosa de la máquina puede dejar restos de prueba; no son pruebas de OAuth ni de renovación real de ChatGPT.

La publicación oficial se realiza desde **Windows release**: compila y prueba con permisos de lectura, ejecuta el instalador en un runner efímero y transfiere la entrega a un trabajo separado. Ese trabajo crea las atestaciones, comprueba el borrador y publica **como preliminar por defecto**. Promover a estable exige revisar expresamente los resultados manuales. El botón superior conserva la última estable. Los binarios propios siguen sin Authenticode.

Para comprobar las once regresiones críticas del calendario, cuotas, RPC, concurrencia, avisos, firma, Job, límites y permisos:

    ./tools/Test-Mutations.ps1

El generador del logo es una herramienta de autoría independiente; el build no reescribe los recursos versionados. El parámetro local **-Sign** requiere una identidad y SignTool ya configurados. La firma del flujo oficial de Actions todavía **no está implementada**; no se han contratado servicios ni creado certificados.

[Comprobaciones manuales](comprobaciones-manuales.md) · [Matriz del informe](auditorias/auditoria.md) · [Mantenimiento y publicación](mantenimiento-y-publicacion.md)

[Correcciones del segundo informe, 17/11/2026](auditorias/revision-2026-11-17.md). La entrega 1.1.3 permanece preliminar hasta validar con una cuenta real el acceso y la renovación.
