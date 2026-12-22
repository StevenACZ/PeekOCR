<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Icono de PeekOCR">
</p>
<h1 align="center">PeekOCR</h1>
<p align="center">Copia texto de cualquier cosa en la pantalla de tu Mac.</p>
<p align="center"><a href="README.md">English</a> &nbsp; <strong>Español</strong></p>
<p align="center">
  <a href="https://github.com/StevenACZ/PeekOCR/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/PeekOCR?label=versi%C3%B3n&color=2563eb" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/macOS-15%2B-4b5563?logo=apple&logoColor=white" alt="macOS 15 o posterior">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-16a34a" alt="Licencia MIT"></a>
  <a href="https://github.com/StevenACZ/PeekOCR"><img src="https://img.shields.io/github/stars/StevenACZ/PeekOCR?label=estrellas&color=f59e0b" alt="Estrellas en GitHub"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/PeekOCR/releases/latest"><img src="https://img.shields.io/badge/Descargar_para_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Descargar para Mac"></a>
  <a href="https://peekocr.stevenacz.com/es/"><img src="https://img.shields.io/badge/Sitio_web-4b5563?style=for-the-badge" alt="Sitio web"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="760" alt="Selección de un párrafo dentro de una imagen con PeekOCR y su texto pegado">
</p>

## Funciones

- **Copia texto de cualquier cosa:** selecciona un área de la pantalla y su texto va al portapapeles. También lee códigos QR.
- **Capturas de pantalla:** elige el formato, la calidad, la escala y la carpeta.
- **Anota antes de guardar:** flechas, texto, resaltados y lápiz a mano alzada, con deshacer y rehacer.
- **Clips en GIF y MP4:** graba un área, recórtala, guarda cuadros sueltos y exporta.
- **Los menús siguen abiertos:** la selección oscurece la pantalla sin cerrar ventanas emergentes ni menús.
- **Capturas recientes:** las últimas están siempre en el panel de la barra de menús.
- **Pausa los atajos** desde el panel cuando otra app los necesite.
- **Inglés y español:** sigue el idioma del sistema, o eliges uno en Configuración.

### Atajos de fábrica

| Acción | Atajo |
| --- | --- |
| Copiar texto | `Shift + Espacio` |
| Captura de pantalla | `Command + Shift + 4` |
| Captura con anotaciones | `Command + Shift + 5` |
| Grabar un clip | `Command + Shift + 6` |

Puedes cambiarlos todos en Configuración.

## Instalación

Necesitas una Mac con Apple Silicon (M1 o posterior) y macOS 15 o posterior.

**Descarga:** baja el DMG de la [última versión](https://github.com/StevenACZ/PeekOCR/releases/latest), ábrelo y arrastra PeekOCR a Aplicaciones. Está firmado y notarizado.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask peekocr
```

PeekOCR busca versiones nuevas en GitHub cada 30 minutos y cuando tu Mac despierta. Las instalas con un clic y puedes apagar la búsqueda en Configuración.

## Permisos

- **Grabación de pantalla:** para capturar el área que seleccionas.
- **Accesibilidad:** para los atajos globales.

PeekOCR no los pide de golpe al abrir: una guía dentro de la app te lleva a cada permiso. Si macOS tarda en aplicar la grabación de pantalla, vuelve a abrir la app.

## Privacidad

El reconocimiento de texto corre en tu Mac. Tus capturas y su texto nunca salen de ahí, y no hay analíticas ni cuentas. La única conexión es la búsqueda de versiones en GitHub.

## Compilar desde el código

Necesitas Xcode con sus herramientas de línea de comandos.

```sh
git clone https://github.com/StevenACZ/PeekOCR.git
cd PeekOCR
make tools
make ci-check
```

Después abre `PeekOCR.xcodeproj` y ejecuta el esquema `PeekOCR`.

## Más información

- [Guía de desarrollo](docs/development.md) (en inglés)
- [Cambios](CHANGELOG.md), [contribuir](CONTRIBUTING.md) y [seguridad](SECURITY.md) (en inglés)

## Licencia

[MIT](LICENSE)
