# Harmony Architect

> Plugin VST3 en C++/JUCE para componer thall/djent generando y transformando MIDI editable.

## Descripción

Harmony Architect es un plugin **VST3** (instrumento con salida MIDI) pensado para REAPER, orientado a componer música original aplicando *formas de composición* sobre material MIDI que siempre queda editable a mano.

La idea central: todo resultado — generado por reglas, escrito por el usuario o transformado — es un **clip MIDI editable**. El plugin se organiza en dos pestañas que comparten un editor tipo piano roll:

- **Ritmos** — patrones de percusión en rejilla, con compases irregulares, polirritmia y patrones euclídeos.
- **Armonía y melodía** — progresiones, voicings y motivos con técnicas de desarrollo.

## Stack

- C++17
- JUCE 8.0.6 (vía CMake FetchContent)
- CMake 3.22+
- VST3 + Standalone
- MSVC / Visual Studio Build Tools 2022 (Windows)

## Decisiones de arquitectura

- **Core desacoplado de la UI y de JUCE** cuando es posible: teoría musical, generadores y transformadores se testean sin abrir un host.
- **Un único modelo de clip**: `Clip` = lista de notas + metadatos (compás, tonalidad). Los generadores producen clips; los transformadores reciben y devuelven clips.
- **Unidades en ticks** (960 PPQ). El modelo nunca guarda segundos ni píxeles; los píxeles se calculan solo al dibujar.
- **Vista separada de los datos**: el piano roll lee y modifica el `ValueTree` mediante comandos con `UndoManager`.
- **Notas bloqueables**: al regenerar solo cambian las notas desbloqueadas.
- **Cadena de transformaciones no destructiva**: clip original + lista de transformaciones, con opción de aplanar.
- **Semilla (seed)** por generador para resultados reproducibles.
- **Hilos**: la UI edita en el hilo de mensajes; `processBlock` lee una copia inmutable. Nunca se comparte el `ValueTree` con el hilo de audio, ni se asigna memoria ni se bloquea dentro de `processBlock`.
- **Compases irregulares** (7/8, 11/8, 5/4…) soportados desde el inicio.
- **Exportación a `.mid`** como respaldo si el host no permite arrastrar clips desde el plugin.

## Requisitos

- CMake 3.22 o superior
- Compilador C++17 (MSVC 2022 en Windows)
- REAPER u otro host VST3 para probar
- JUCE se descarga automáticamente en `third_party/` al configurar

## Instalación y uso

```bash
cmake -S . -B build
cmake --build build --config Release

# Tests del Core (sin host)
cmake --build build --target HarmonyArchitectTests
ctest --test-dir build
```

## Estructura del proyecto

```
Source/
    Core/
    Model/
    UI/
    PluginEditor.cpp
    PluginEditor.h
    PluginProcessor.cpp
    PluginProcessor.h
Tests/
    ClipPlayerTests.cpp
    ClipSerializationTests.cpp
    CMakeLists.txt
    Main.cpp
    TimeSignatureTests.cpp
.gitignore
CLAUDE.md
CMakeLists.txt
Harmony Architect.html
Harmony Architect.pdf
```

## Notas

- `CLAUDE.md` contiene la especificación funcional y de arquitectura completa del plugin.
- El repositorio se llama `midiEdit`; el producto es **Harmony Architect** (`PRODUCT_NAME` en `CMakeLists.txt`).
