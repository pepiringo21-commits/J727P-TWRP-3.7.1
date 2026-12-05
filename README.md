# Samsung Galaxy J7 Perx (SM-J727P) — TWRP

Proyecto comunitario para preparar y validar un recovery TWRP para el Samsung Galaxy J7 Perx de Sprint.

## Identificación
- Modelo: `SM-J727P`
- Codename: `j7popltespr`
- Plataforma: Qualcomm MSM8953 / Adreno 506
- Firmware comunicado inicialmente: `J727PVPU2AQ13` (pendiente de confirmar)
- Firmware que aparece en los historiales consultados: `J727PVPU2AQI3` (letra I), Android 7.0, septiembre de 2017
- Tamaño de recovery declarado por el árbol: 33,554,432 bytes (32 MiB)

## Estado de versión
El árbol existente de Team Win para este modelo tiene una rama `android-9.0` y el producto `omni_j7popltespr`. TWRP 3.7.1 pertenece a la línea de fuentes Android 12.1; no es correcto afirmar que el árbol antiguo del J727P compila directamente con esa rama. La línea legacy Android 9.0 corresponde a TWRP 3.7.0.

La primera meta reproducible es compilar y validar la base `3.7.0_9` del dispositivo. Migrar a 3.7.1 es una tarea separada que requiere adaptar el árbol y sus dependencias, no solo cambiar el número de versión.

**No existe todavía una imagen compilada ni probada en hardware. No flashear archivos de este proyecto hasta validar un artefacto para el SM-J727P.**

## Fuentes
- Árbol Team Win: https://github.com/TeamWin/android_device_samsung_j7popltespr/tree/android-9.0
- Kernel comunitario: https://github.com/animania260/android_kernel_samsung_j7poplte_usa_spr
- Descargas oficiales: https://eu.dl.twrp.me/j7popltespr/
- Firmware e historial SM-J727P: https://www.sammobile.com/samsung/galaxy-j7-perx/firmware/
- Guía Team Win: https://twrp.me/faq/howtocompiletwrp.html

## Seguridad
No desbloquear, borrar ni flashear particiones automáticamente. Antes de cualquier prueba hay que confirmar variante, estado del bootloader, firmware real y método de restauración completo.