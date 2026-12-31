# Audio y micrófonos en la HP 15-ef2xxx (Ryzen 7 5700U), macOS Tahoe

[English](AUDIO.md) | **Español** | [Guía de gráficos](README.es.md)

Son mis notas con un solo portátil, probadas en macOS 26.7.5 el 30 de diciembre de 2026. Aquí no hay drivers: descárgalos de sus autores.

## Respuesta corta

| Parte | Qué uso | Resultado |
|---|---|---|
| Altavoces y auriculares | AppleALC 1.9.9, `layout-id` 69 | Funcionan |
| Micrófono de los auriculares (3,5 mm) | AppleALC 1.9.9, `layout-id` 69 | Funciona |
| Micrófono interno | AMDMicrophone-Continuity 1.0.0, Generic | Funciona, solo en una prueba corta |

## Por qué son dos arreglos

El portátil tiene dos chips de audio. Los altavoces y el conector de auriculares usan el Realtek ALC236 (`10EC:0236`, subsistema `103C:887A`). El micrófono interno usa el coprocesador de audio de AMD (`1022:15E2`, revisión `0x01`), así que cambiar el `layout-id` no puede activarlo.

## Micrófono de los auriculares

Con el `layout-id` 99 tenía sonido, pero macOS no detectaba el micrófono de los auriculares. Con el 69 sí. Pruébalo primero desde un USB y guarda una copia de tu `config.plist`.

En `DeviceProperties` → `Add` puse `layout-id` en `69` para `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)`. La ruta puede ser distinta en tu portátil.

El layout 69 también añade una entrada llamada «Micrófono interno». En este portátil no es el de verdad.

## Micrófono interno

Es un **driver de kernel experimental**. Si falla, macOS podría no arrancar, así que asegúrate antes de que puedes entrar en Recuperación.

1. Comprueba que tu chip es `1022:15E2`, revisión `0x01`. El driver no admite otros.
2. Descarga el paquete **Generic** de la [versión oficial](https://github.com/hrx114514x/AMDMicrophone-Continuity/releases/tag/continuity-v1.0.0) y compruébalo con `shasum -a 256`:
   `ed675d39a45f259679f83937aff07cb0b9b70f25b60db1b3c9e0d2adb450aa28`
3. Sigue las instrucciones del autor. El driver va en `/Library/Extensions`, **no en la EFI**. macOS debe permitir kexts sin firma de confianza; mi `csr-active-config` es `030A0000`.
4. Reinicia y elige **AMD Digital Microphone (Continuity Generic)** en Ajustes del Sistema → Sonido → Entrada.

**Si macOS no arranca:** abre Terminal en Recuperación y ejecuta esto con el nombre de tu disco. Desactiva los kexts de terceros instalados en macOS, no los de la EFI.

```sh
kmutil trigger-panic-medic --volume-root "/Volumes/TU DISCO"
```

**Límites:** solo he hecho una grabación corta. No he probado llamadas ni un uso largo. Por lo que vi en el código, el driver podría colgar el sistema si el chip no se inicia bien; a mí no me ha pasado.

Gracias a Huy Duong ([AMDMicrophone](https://github.com/qhuyduong/AMDMicrophone)), hrx114514x y el equipo de Acidanthera.
