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

## Identificación del firmware: discrepancia pendiente
El usuario comunicó inicialmente `J727PVPU2AQ13`. Los historiales públicos del SM-J727P muestran un firmware `J727PVPU2AQI3` (la tercera posición del sufijo es la letra I, no el número 1), Android 7.0, con fecha de septiembre de 2017. La cadena comunicada y la cadena publicada no deben tratarse como equivalentes sin comprobar el teléfono o el paquete original. El kernel comunitario documenta un boot image de `J727PVPU1AQF5`, no de AQI3/AQ13; la compatibilidad exacta del kernel con el firmware instalado sigue sin verificarse.

Antes de compilar una imagen destinada al dispositivo, confirmar el número exacto en Ajustes > Acerca del dispositivo > Información de software o mediante el paquete stock correspondiente.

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
1. Obtener firmware stock exacto del build confirmado o boot/recovery stock verificado.
2. Comparar kernel, DTB, cmdline, board ID, offsets y page size.
3. Confirmar tabla de particiones real y capacidad de recovery en el teléfono.
4. Revisar fstab, cifrado, almacenamiento, USB, táctil, pantalla y brillo.
5. Confirmar que la imagen no supera la capacidad verificada (el árbol declara 32 MiB).
6. Inspeccionar cabecera y ramdisk, generar SHA-256 y conservar logs.
7. Probar arranque sin escribir la partición, solo si existe un método temporal seguro para esta variante Samsung.
8. Documentar método de restauración antes de considerar instalación permanente.

## Sobre TWRP 3.7.1
TWRP 3.7.1 corresponde a la línea Android 12.1. El árbol disponible para el J727P es legacy Omni/Android 9.0. Un cambio directo de versión no constituye un port válido. Primero se necesita una build reproducible de la base legacy y pruebas reales del hardware; la migración a 3.7.1 sería una fase posterior.