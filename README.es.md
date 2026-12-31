# Gráficos del Ryzen 7 5700U en macOS Tahoe (hackintosh): lo que me funcionó

[English](README.md) | **Español**

Son mis notas con un solo portátil. No es un proyecto oficial de NootedRed y aquí no hay drivers: descárgalos de sus autores.

Sonido y micrófonos: mira la [guía de audio](AUDIO.es.md).

## Respuesta corta

Ahora uso **NootedRed 1.0.0-pre-release.4**, de steve12311, con `-NRedDisplayFix -NRedVideoFix`. Es una **versión preliminar** y solo la he usado unas horas, así que guarda una forma de volver a la v0.8.10.

- Descarga: [versión oficial v1.0.0-pre-release.4](https://github.com/steve12311/NootedRed/releases/tag/v1.0.0-pre-release.4)
- Proyecto original: [NootedRed de ChefKiss](https://git.chefkiss.dev/AppleHax/NootedRed)

## Mi portátil

| | |
|---|---|
| Modelo | HP Laptop 15-ef2xxx, 32 GB de RAM |
| CPU / GPU | Ryzen 7 5700U, Radeon integrada, ID `0x164C` |
| macOS | Tahoe 26.7.5 (25G450) |
| SMBIOS | MacBookPro16,2 |
| Lilu | 1.7.3 |

## Resultados

| | v0.8.10 | 1.0.0-pre-release.4 |
|---|---|---|
| Aceleración gráfica | Sí | Sí (Metal 3) |
| Informes `.gpuRestart` | 34 entre el 22 y el 25 de diciembre de 2026; ninguno tras los dos ajustes de abajo | Ninguno hasta ahora |
| Congelamientos | 2 el 26 de diciembre, causa desconocida | Ninguno hasta ahora |
| Rayas o parpadeos | Pantalla pixelada antes de los ajustes | No he visto |
| Despierta del reposo S3 | No (falló 2 de 2) | No (falló 1 de 1) |

**Límites:** el 27 de diciembre de 2026 llevaba unas 4 horas con la versión nueva, cerca de la mitad con la tapa cerrada. La v0.8.10 también aguantó horas sin congelarse, así que esto no demuestra que la nueva arregle los congelamientos. Mantuve los dos ajustes de abajo, por lo que no sé si siguen haciendo falta.

## Instalación

Haz una copia de tu EFI y pruébalo primero desde un USB.

1. Descarga `NootedRed-1.0.0-RELEASE.zip` de la versión oficial y compruébalo con `shasum -a 256`:
   `efb85ec78b41e25cffed840eb607683f970c2346740ec96a397fd4fe98577824`
2. Guarda una copia de tu `NootedRed.kext` y tu `config.plist` actuales.
3. Reemplaza `EFI/OC/Kexts/NootedRed.kext`. En `config.plist` debe cargarse después de `Lilu.kext`.
4. Añade `-NRedDisplayFix -NRedVideoFix` a `boot-args`.
5. Reinicia y comprueba la versión cargada: `kmutil showloaded | grep NootedRed`

El autor también sugiere `csr-active-config` `430A0000` y la opción experimental `-NRedUMA`. Yo seguí con `030A0000` y no usé `-NRedUMA`.

**Para volver atrás:** restaura el kext y el `config.plist` que guardaste.

## Dos ajustes que sigo usando

**1. Cuelgues con video, Memoji y Clima** ([#235](https://github.com/ChefKissInc/NootedRed/issues/235)). Ejecuta esto y reinicia:

```sh
sudo defaults write /Library/Preferences/com.apple.coremedia allowMetalTransferSession -bool NO
sudo chmod 644 /Library/Preferences/com.apple.coremedia.plist
```

Para deshacerlo: `sudo defaults delete /Library/Preferences/com.apple.coremedia allowMetalTransferSession` y reinicia.

**2. Chrome:** Configuración → Sistema → desactiva la **aceleración gráfica** y vuelve a abrirlo.

## El reposo no funciona

El firmware de HP oculta S3. Con un cambio ACPI que lo activa, el portátil se duerme pero no despierta y tengo que forzar el apagado. Lo intenté 3 veces y lo dejé desactivado. Sin ese cambio, cerrar la tapa no pone la Mac en reposo.

## Comprueba tu equipo

```sh
ls -lt /Library/Logs/DiagnosticReports/*.gpuRestart
```

Gracias a ChefKiss, steve12311 y el equipo de Acidanthera.
