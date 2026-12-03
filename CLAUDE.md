# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Máquina escolar (Feria de Robótica 2026, Guayaquil, 3 de diciembre) que convierte tiras de botellas PET en filamento de 1.75 mm. Un Arduino Uno controla un NEMA 17 (driver A4988, medio paso) que mueve un tambor de 74 mm a través de un reductor impreso 60:1. La pistola de silicón se enchufa directo a 110 V y se calienta sola con su PTC. El repo es mayormente documentación y modelos 3D; el único código es un sketch de Arduino.

Todo el repo (comentarios, identificadores del firmware, docs, mensajes de commit) está **en español**. Mantén ese idioma y las tildes.

## Comandos

No hay tests ni linter. La única verificación automática es que el sketch compile. Requiere `arduino-cli`, el core `arduino:avr` y la librería `AccelStepper`.

```bash
# Compilar la versión base
arduino-cli compile --fqbn arduino:avr:uno firmware/PetFilamento

# Compilar con la mejora opcional sin editar el .ino
arduino-cli compile --fqbn arduino:avr:uno \
  --build-property "build.extra_flags=-DUSAR_TOPE_TEMPERATURA" firmware/PetFilamento

# Subir y ver el Serial (115200 baudios)
arduino-cli upload  --fqbn arduino:avr:uno -p /dev/ttyACM0 firmware/PetFilamento
arduino-cli monitor -p /dev/ttyACM0 -c baudrate=115200
```

Al cambiar el firmware, compila **las dos variantes** (base y con tope): el código de cada una vive bajo `#ifdef`, así que un error en una no aparece al compilar la otra. Usa `--build-path` en un directorio temporal para no ensuciar el repo (`build/`, `*.hex` y `*.elf` ya están en `.gitignore`).

## Arquitectura del firmware

Todo está en `firmware/PetFilamento/PetFilamento.ino` (un solo archivo, sin `delay()`). El `loop()` es cooperativo: llama a `motor.runSpeed()` en cada vuelta y ejecuta tareas periódicas con temporizadores de `millis()` (ADC 25 ms, rampa 10 ms, Serial 500 ms, y con la mejora, temperatura 250 ms). Cualquier código nuevo debe ser no bloqueante, o los pasos del motor se pierden.

Cadena de control del motor: potenciómetro (A0) → filtro EMA → mapeo lineal con zona muerta → rpm del tambor → pasos/s (`rpmCarreteAPasosS`, usa `RELACION_REDUCCION`, 200 pasos y `MICROPASOS`) → rampa propia (`actualizarRampa`) → `motor.setSpeed()`. La aceleración de AccelStepper **no** se usa: la rampa es propia y el motor solo ejecuta `runSpeed()`.

Compilación condicional:

- `USAR_TOPE_TEMPERATURA` (desactivada por defecto) activa el termistor en A1, el relé en D5, `evaluarTemperatura()` y el estado de falla. Sin ella, esas constantes y variables ni siquiera existen. `enFalla` existe siempre pero solo puede pasar a `true` con la mejora.
- `DEBUG_SERIAL` (activa) imprime la línea de estado. Su formato cambia según la variante.
- `USAR_WATCHDOG` (desactivada) no se ha probado en banco.

Invariantes que no hay que romper sin una razón de seguridad explícita:

- **El firmware nunca enciende la pistola ni regula su temperatura** (no hay PID). Solo la corta con el relé.
- **El relé va por COM/NC**: relé inactivo = pistola funciona normal; relé activo = pistola cortada. Si el Uno se cuelga, la pistola queda como una normal. Por eso `setup()` fija el nivel inactivo *antes* de `pinMode(OUTPUT)`.
- La **FALLA es enclavada**: solo se sale reiniciando el Uno. Corta la pistola, frena el motor y deshabilita el driver.
- El corte por temperatura es inmediato; los 10 s mínimos y la histéresis solo aplican a reactivar.
- `ENABLE` del A4988 es activo en bajo con pull-up externo: se pone `HIGH` antes de `pinMode(OUTPUT)` y el driver solo se habilita si hay velocidad objetivo > 0.
- `setMaxSpeed()` se llama una sola vez en `setup()` y nunca con 0.
- `leerAdc()` descarta la primera lectura al cambiar de canal; hazlo siempre por esa función.
- Los pines (D2 STEP, D3 DIR, D4 ENABLE, D5 relé, A0 pot, A1 NTC) están fijos por hardware.

## Datos duplicados entre archivos

Los mismos números aparecen en varios documentos y no hay nada que los sincronice. Si cambias uno, busca los demás con `grep`:

- **Relación 60:1** (8→32, 12→36, 11→55), diámetro de tambor 74 mm, medio paso: firmware (`RELACION_REDUCCION`, `MICROPASOS`), `README.md` (tablas de mecánica y velocidades), `docs/puesta-en-marcha.md`, `cad/README.md` (conteo de dientes verificado en los STL) y `informe/`.
- **Tabla de pines y cableado:** `README.md` (tabla y diagrama ASCII), `docs/cableado.md` y los comentarios del `.ino`.
- **Constantes de calibración y valores por defecto** (rpm mín/máx, aceleración, `TEMP_TOPE_C`): tablas del `README.md`, `docs/puesta-en-marcha.md` y el `.ino`.
- **Texto de las líneas de Serial** (`Modo: solo motor (version base).`, `driver=ON`, `rele=normal`, …): citado literalmente en `docs/puesta-en-marcha.md` y el `README.md`.
- **Límite de 5 rpm** (2000 pasos/s a 60:1 en medio paso): comentario de `rpmCarreteAPasosS`, README y puesta en marcha.
- **Cadena de alimentación** (cargador de laptop ≈ 19 V → fusible de 3 A → buck LM2596 ajustado a 12.0 V → VIN del Uno y VMOT del A4988; no se usa el jack): `README.md` (componentes, pines, diagrama), `docs/cableado.md`, `docs/puesta-en-marcha.md` (paso 0) e `informe/` (diagrama, costos y sección 4.4).

## Otras partes del repo

- `cad/`: los STL de `cad/stl/` (`G46`–`G56`) y el `.3mf` de `cad/proyecto/` **no son del equipo**: son de 3DRODV (CC BY 4.0, [Creality Cloud](https://www.crealitycloud.com/model-details/69b4bb67f6b153ff3e33209c)) y están sin modificar. No los describas como diseño propio ni los edites. `cad/README.md` tiene el análisis del equipo sobre esas mallas. El `.3mf` se laminó para otra impresora (Creality K2): hay que re-laminarlo para la Ender-3 V3 SE antes de imprimir, y no hay que enviar el G-code que trae dentro. `cad/fuente/` es lo propio del equipo (MIT) y es un requisito del reglamento. `cad/fuente/caja/` tiene la caja de la electrónica: `generar_caja.py` (Blender, parámetros en el diccionario `P`), `caja_electronica.blend` y 3 STL; se regenera con `blender -b -P cad/fuente/caja/generar_caja.py`, que sobrescribe los archivos junto al script. Blender no está instalado en esta máquina, así que el script no se ha vuelto a ejecutar aquí; los STL del repo son los que se revisaron por cortes de malla. Faltan, si hacen falta, el piñón corregido y el soporte de la pistola (también en Blender). Si se corrige una pieza de 3DRODV, la versión modificada sigue bajo CC BY 4.0, no MIT.
- `informe/`: `informe-tecnico.html` es la fuente y `informe-tecnico.pdf` es su salida, ambos versionados. No hay script de generación en el repo: si editas el HTML, hay que regenerar el PDF a mano. El reglamento limita el informe a **5 páginas**. Los marcadores `.pend` (resaltado amarillo) son datos pendientes de medir.
- `docs/feria-2026.md`: requisitos del reglamento, rúbrica y su estado. Actualízalo cuando cambie algo que lo afecte.

## Estado y contexto

- El firmware **no se ha probado en hardware**; los avisos de "sin probar" del `.ino` y del README son deliberados. No los quites ni afirmes que algo funciona sin una prueba real.
- La versión que se presenta en la feria es la **base** (solo motor). El tope de temperatura es una mejora opcional documentada, desactivada en el firmware. Tras la homologación de la feria no se permiten cambios en el prototipo, así que el firmware debe quedar calibrado y grabado antes.
- La caja está diseñada y verificada por cortes de malla, pero **no se ha impreso ni probado con las piezas reales**. No afirmes que encaja.
- **Atribución de IA:** en todos los documentos, las ideas, los requisitos y las decisiones de diseño son del equipo, y la IA (Claude) ayudó a crearlas e implementarlas. Mantén esa redacción al tocar créditos, informe o `cad/README.md`: no presentes nada como hecho solo por la IA ni solo por el equipo.
- Hay 110 V en juego. Cualquier cambio en la lógica del relé, el tope o el cableado de la pistola debe mantener la advertencia de revisión por un profesor o electricista.
- Convención de commits: una línea corta en español, en indicativo ("Agrega…", "Quita…", "Cambia…").
