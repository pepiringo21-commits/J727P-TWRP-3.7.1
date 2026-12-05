# Plan de compilación y validación

## Datos comprobados del árbol `android-9.0`
- `TARGET_OTA_ASSERT_DEVICE := j7popltespr,SM-J727P,J727P`
- Arquitectura ARM64 principal y ARM secundaria
- Plataforma Qualcomm `msm8953`, GPU Adreno 506
- `TARGET_KERNEL_CONFIG := j7popltespr_defconfig`
- `BOARD_KERNEL_IMAGE_NAME := Image.gz-dtb`
- Page size 2048; kernel base `0x80000000`
- Partición recovery declarada: 33,554,432 bytes
- Producto: `omni_j7popltespr`

## Fuentes fijadas
- Device tree TeamWin: rama `android-9.0`
- Kernel J727P: rama `master`

El README del kernel describe el SM-J727P y Android 7.0, pero el boot image que documenta es de `J727PVPU1AQF5`, no del firmware indicado `J727PVPU2AQ13`. La compatibilidad exacta con AQ13 sigue pendiente.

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
1. Obtener firmware stock exacto `J727PVPU2AQ13` o boot/recovery stock verificado de ese build.
2. Comparar kernel, DTB, cmdline, board ID, offsets y page size.
3. Confirmar tabla de particiones real y capacidad de recovery en el teléfono.
4. Revisar fstab, cifrado, almacenamiento, USB, táctil, pantalla y brillo.
5. Confirmar que la imagen no supera la capacidad verificada (el árbol declara 32 MiB).
6. Inspeccionar cabecera y ramdisk, generar SHA-256 y conservar logs.
7. Probar arranque sin escribir la partición, solo si existe un método temporal seguro para esta variante Samsung.
8. Documentar método de restauración antes de considerar instalación permanente.

## Sobre TWRP 3.7.1
TWRP 3.7.1 corresponde a la línea Android 12.1. El árbol disponible para el J727P es legacy Omni/Android 9.0. Un cambio directo de versión no constituye un port válido. Primero se necesita una build reproducible de la base legacy y pruebas reales del hardware; la migración a 3.7.1 sería una fase posterior.