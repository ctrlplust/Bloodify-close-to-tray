# Bloodify para Windows con cierre a la bandeja del sistema

Este repositorio parte de la etiqueta oficial [`v0.2.3-windows-beta.1`](https://github.com/awesamarth/bloodify/tree/v0.2.3-windows-beta.1) de [awesamarth/bloodify](https://github.com/awesamarth/bloodify) y añade una única función: **al pulsar la X, Bloodify se oculta en la bandeja del sistema y sigue reproduciendo**.

> Bloodify es un proyecto no oficial y no está firmado digitalmente. Úsalo bajo tu propia responsabilidad. Conserva la licencia y los avisos originales del proyecto.

## Comportamiento

- **X** o **Alt+F4**: oculta la ventana en la bandeja del sistema. La reproducción continúa.
- **Clic izquierdo** en el icono de Bloodify de la bandeja: vuelve a mostrar la ventana.
- **Clic derecho** en el icono: menú con **Show Bloodify** y **Quit Bloodify**.
  - `Show Bloodify` restaura la ventana.
  - `Quit Bloodify` cierra Bloodify de verdad.
- **Abrir Bloodify de nuevo** mientras está oculto: restaura la ventana existente en lugar de abrir otra copia.
- **Apagar o reiniciar Windows**: Bloodify se cierra con normalidad.
- Si el Explorador de Windows se reinicia, el icono de la bandeja se vuelve a crear.

En Windows 11 el icono puede aparecer dentro del desplegable de iconos ocultos (`^`). Para tenerlo siempre visible, ábrelo desde `^` y arrástralo a la barra de tareas, o actívalo en **Configuración > Personalización > Barra de tareas > Iconos de la bandeja del sistema**.

El menú de la bandeja está en inglés porque el resto de la interfaz de Bloodify también lo está.

## Descargar y usar

### Opción A: ejecutable ya compilado

La carpeta [`dist/Bloodify`](dist/Bloodify) contiene la aplicación completa lista para usar:

- `Bloodify.exe` (compilado con este cambio)
- `icon.ico`
- `fonts/`
- `NOTICES.txt`

Para actualizar una instalación existente:

1. Cierra Bloodify por completo (clic derecho en el icono de la bandeja > **Quit Bloodify**).
2. Copia `dist/Bloodify/Bloodify.exe` dentro de tu carpeta de Bloodify, sustituyendo el ejecutable anterior.
3. Abre Bloodify.

También puedes usar la carpeta `dist/Bloodify` como una copia portable.

SHA-256 de `dist/Bloodify/Bloodify.exe`:

```text
bef978827cc2dd2c05ec3e7a5e5dde9b054e19927fc7a55a1eb8ea36448e99af
```

Comprobación en PowerShell:

```powershell
Get-FileHash .\dist\Bloodify\Bloodify.exe -Algorithm SHA256
```

### Opción B: código fuente

- El cambio completo está en [`app/bloodify/win/bloodify.c`](app/bloodify/win/bloodify.c).
- El parche aislado contra la versión oficial está en [`close-to-tray.patch`](close-to-tray.patch).

Para aplicar solo el parche sobre una copia limpia de `v0.2.3-windows-beta.1`:

```powershell
git apply close-to-tray.patch
```

## Compilar

Requisitos (los mismos que documenta el proyecto original para Windows):

- Windows 11 x86-64 con AVX2
- [Blood 0.0.23](https://github.com/blood-lang/blood)
- LLVM 19 (`clang` y `lld-link`)
- Visual Studio C++ Build Tools
- Windows SDK 10.0.26100.0
- Git (para que Blood descargue las dependencias)

Desde la raíz del repositorio:

```powershell
$env:BLOOD_GIT = "$env:LOCALAPPDATA\Programs\MinGit\cmd\git.exe"
$env:PATH = "$env:LOCALAPPDATA\Programs\MinGit\cmd;$env:PATH"
powershell -NoProfile -ExecutionPolicy Bypass -File app\bloodify\build.ps1
```

El resultado queda en `out\Bloodify\` (no se versiona en Git; la copia lista para usar está en `dist\Bloodify\`).

## Qué cambia exactamente

Todos los cambios están en `app/bloodify/win/bloodify.c`:

- Registro del icono de la bandeja con `Shell_NotifyIconW` y su menú contextual.
- Interceptación de `WM_CLOSE` para ocultar la ventana en lugar de cerrarla.
- Restauración con clic izquierdo, desde el menú o al abrir una segunda instancia.
- Cierre real desde **Quit Bloodify**, al apagar Windows o al destruirse la ventana.
- Recreación del icono cuando el Explorador se reinicia.

## Créditos y licencia

- Proyecto original: [awesamarth/bloodify](https://github.com/awesamarth/bloodify)
- Base: etiqueta `v0.2.3-windows-beta.1` (commit `c743b65813291abd9b24bdb9902c9cce4f043fc4`)
- Licencia y avisos de terceros: consulta `LICENSE`, `NOTICE` y `NOTICES.txt`.
