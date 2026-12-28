# UsageViewer

<p align="center">
  <img src="src/Assets/UsageViewer.png" width="220" alt="Logo de UsageViewer">
</p>

<p align="center">
  <a href="https://github.com/jstihl01/UsageViewer/releases/latest/download/UsageViewer-Setup-x64.exe"><img src="assets/descargar.svg" width="220" alt="Descargar UsageViewer"></a>
</p>

Aplicación de escritorio para Windows que muestra la cuota de Codex disponible y compara el ritmo de consumo con el tiempo transcurrido de cada ciclo.

## Instalación

Descarga el instalador para Windows 11 x64 y ejecútalo. El instalador incluye los componentes necesarios. Windows puede advertir que el archivo no tiene firma Authenticode.

[Instalación y Verificación](docs/instalacion-y-verificacion.md)

## Uso

Abre el panel desde el icono de la bandeja o con **Ctrl+Alt+U** e inicia sesión con tu cuenta de ChatGPT. Después podrás consultar las cuotas de cinco horas y siete días y su ritmo de consumo.

[Guía de Uso](docs/guia-de-uso.md)

## Desarrollo y Pruebas

UsageViewer utiliza C# y .NET. Incluye pruebas automatizadas y comprobaciones manuales; estas últimas no sustituyen la validación con una cuenta real.

[Desarrollo y Compilación](docs/mantenimiento/desarrollo-y-compilacion.md)

## Privacidad y Datos

La aplicación usa un perfil de Codex aislado y guarda la sesión cifrada. Consulta cómo trata los datos, los registros y la desinstalación en [Privacidad](docs/privacidad.md).

## Licencia

El código y los recursos propios se distribuyen bajo [MIT](LICENSE). Los componentes de terceros conservan sus propios [avisos y licencias](docs/terceros.md).
