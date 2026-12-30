# OpenSUA

Alternativa abierta al Sistema Único de Autodeterminación (SUA) del IMSS: captura de patrones, trabajadores y movimientos, cálculo de cuotas y lectura y comprobación de archivos de pago `.SUA`.

**No sustituye al SUA oficial del IMSS:** no genera el archivo de pago ni la línea de captura. Los cálculos se comprobaron contra archivos de pago reales de 2006 a 2008; las reglas de años posteriores aún no se han confirmado con casos reales. Revisa siempre el resultado antes de usarlo.

## Descargas

En [Releases](../../releases) hay paquetes para:

| Sistema | Archivo |
|---|---|
| Windows 10/11 x64 | `OpenSUA-<versión>.msi` (instalador) o `OpenSUA-Portable-<versión>.zip` |
| macOS Apple Silicon | `OpenSUA-<versión>-macos-arm64.dmg` |
| macOS Intel | `OpenSUA-<versión>-macos-x86_64.dmg` |
| Linux x64 | `OpenSUA-Portable-<versión>-linux-x86_64.tar.gz` |

Los ejecutables no están firmados. En Windows puede aparecer «Windows protegió su PC»: elige *Más información* → *Ejecutar de todas formas*. En macOS, la primera vez abre la app con clic derecho → *Abrir*, o ejecuta `xattr -dr com.apple.quarantine /Applications/OpenSUA.app`.

## Estructura

- `app/` — aplicación (Rust + Slint): `nucleo` (datos y cálculo), `sua` (línea de comandos), `ui` (interfaz). Ver `app/README.md`.
- `herramientas/` — empaquetado (`empaquetar.ps1` para Windows, `empaquetar.sh` para macOS/Linux) y utilidades.
- `sua_test_data/` — archivos `.SUA` sintéticos y resultados esperados.
- `app/crates/nucleo/semilla/` — catálogos CSV que el programa incluye (UMA, salarios mínimos, INPC, primas, municipios…).
## Publicar una versión

```
git tag v0.2.0
git push origin v0.2.0
```

GitHub Actions (`.github/workflows/publicar.yml`) compila en Windows, macOS y Linux y crea la versión con los paquetes y `SHA256SUMS.txt`.

## Solicitar cambios

Este repositorio no acepta pull requests. Cualquier cambio, corrección o mejora debe solicitarse mediante un *issue*: [Abrir un issue](https://github.com/vgarcias/OpenSUA/issues/new).

## Licencia

El código de OpenSUA se publica bajo la licencia [MIT](LICENSE). Las dependencias, como Slint, conservan sus propias licencias; los paquetes incluyen `LICENCIAS-DE-TERCEROS.txt`.
