# Plan de compilación y validación

## Identificación confirmada
- Modelo: `SM-J727P`
- Codename: `j7popltespr`
- Firmware confirmado por el usuario: `J727PVPU2AQI3` (letra I)
- Android: 7.0
- Plataforma del árbol: Qualcomm `msm8953`, GPU Adreno 506

## Datos comprobados del árbol `android-9.0`
- `TARGET_OTA_ASSERT_DEVICE := j7popltespr,SM-J727P,J727P`
- Arquitectura ARM64 principal y ARM secundaria
- `TARGET_KERNEL_CONFIG := j7popltespr_defconfig`
- `BOARD_KERNEL_IMAGE_NAME := Image.gz-dtb`
- Page size 2048; kernel base `0x80000000`
- Partición recovery declarada: 33,554,432 bytes
- Producto: `omni_j7popltespr`

## Fuentes fijadas
- Device tree TeamWin: rama `android-9.0`
- Kernel J727P: rama `master`

## Verificación pendiente del firmware
El usuario confirmó el identificador `J727PVPU2AQI3`. Falta obtener el paquete stock exacto de Sprint para extraer y comparar boot image, kernel, DTB, ramdisk y parámetros de arranque. El kernel comunitario documenta un boot image de `J727PVPU1AQF5`, por lo que su compatibilidad exacta con AQI3 todavía no está demostrada.

No asumir que un kernel de otra revisión de firmware es intercambiable sin comparación binaria y pruebas.

## Entorno y primer intento de build
Usar Linux (Ubuntu recomendado) o WSL2 configurado. Windows 11 sin entorno Linux no es un entorno nativo adecuado para compilar Android Recovery.

Inicializar el manifest legacy de Omni/TWRP en la rama `twrp-9.0`, copiar este repositorio a `.repo/local_manifests/local_manifest.xml` y sincronizar. Después de sincronizar:

```bash
source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true
lunch omni_j7popltespr-eng
mka recoveryimage
```

Es una ruta inicial propuesta, no una compilación ya confirmada. Si el manifest no resuelve o el target no aparece, detenerse y corregir las dependencias; no cambiar a una rama moderna a ciegas.

## Verificaciones obligatorias antes de flashear
1. Obtener firmware stock exacto `J727PVPU2AQI3` o boot/recovery stock verificado.
2. Comparar kernel, DTB, cmdline, board ID, offsets y page size.
3. Confirmar tabla de particiones real y capacidad de recovery en el teléfono.
4. Revisar fstab, cifrado, almacenamiento, USB, táctil, pantalla y brillo.
5. Confirmar que la imagen no supera la capacidad verificada (el árbol declara 32 MiB).
6. Inspeccionar cabecera y ramdisk, generar SHA-256 y conservar logs.
7. Probar arranque sin escribir la partición, solo si existe un método temporal seguro para esta variante Samsung.
8. Documentar método de restauración antes de considerar instalación permanente.

## Sobre TWRP 3.7.1
TWRP 3.7.1 corresponde a la línea Android 12.1. El árbol disponible para el J727P es legacy Omni/Android 9.0. Un cambio directo de versión no constituye un port válido. Primero se necesita una build reproducible de la base legacy y pruebas reales del hardware; la migración a 3.7.1 sería una fase posterior.
