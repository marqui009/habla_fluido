# Habla Fluido

Aplicación móvil en **Flutter** con servidor **proxy en Node.js** para practicar inglés en cinco habilidades: **pronunciación (shadowing)**, **oído (dictado)**, **lectura**, **escritura** y **conversación**, respaldada por repetición espaciada (**SM-2**), promedio móvil exponencial (**EMA**) y un plan diario adaptativo de 20 minutos.

## Características principales

- **Plan diario adaptativo**: reparte una sesión diaria de 20 minutos entre las 5 habilidades con el método del mayor resto, dando tiempo extra de refuerzo a la habilidad más débil.
- **Comparador palabra por palabra**: alineación mediante programación dinámica y distancia de Levenshtein para clasificar cada palabra en correcta, parecida, sustituida, omitida o sobrante.
- **Repetición espaciada (SM-2) y recuperación activa**: reprograma frases practicadas y exige recordar en inglés antes de revelar y escuchar la respuesta.
- **Tutor simulado y tutor con IA vía proxy seguro**:
  - Por defecto usa `TutorSimulado` (sin internet ni costo).
  - Para IA real, el servidor en `proxy/` protege la llave de API (`ANTHROPIC_API_KEY`) y el prompt del sistema, valida entradas y salidas, y limita solicitudes por minuto.
- **Arquitectura limpia**: `lib/dominio/` es 100 % Dart puro sin dependencias de Flutter ni plugins.

## Estructura del proyecto

```text
habla_fluido/
├── lib/
│   ├── dominio/          # Reglas pedagógicas, comparador, SM-2, progreso, plan diario y contratos (Dart puro)
│   ├── datos/            # TutorSimulado, TutorHttp, VozReal, VozSimulada y persistencia
│   ├── presentacion/
│   │   ├── vm/           # ViewModels (ChangeNotifier)
│   │   └── pantallas/    # Pantallas y widgets de retroalimentación
│   ├── dependencias.dart # Raíz de composición
│   └── main.dart
├── test/                 # Pruebas unitarias y de ViewModels (TDD)
└── proxy/                # Servidor proxy Node.js (prompt.js, server.js, test/proxy.test.js)
```

## Cómo ejecutar la app

```bash
# Ejecutar pruebas de Flutter
flutter test

# Analizar código
flutter analyze

# Ejecutar con tutor simulado (sin internet ni API key)
flutter run

# Ejecutar conectado a tu proxy de IA
flutter run --dart-define=TUTOR_URL=https://tu-servidor.com/tutor
```

## Cómo ejecutar el proxy (Node.js)

```bash
cd proxy

# Ejecutar pruebas del proxy (sin internet ni API key)
node --test

# Arrancar el servidor (la llave nunca se guarda en el repositorio ni en la app)
export ANTHROPIC_API_KEY=tu_llave
node server.js
```

En Windows PowerShell:

```powershell
cd proxy
node --test
$env:ANTHROPIC_API_KEY="tu_llave"
node server.js
```

## Privacidad y permisos

- El avance y las tarjetas de repaso se guardan localmente con `shared_preferences`.
- El reconocimiento de voz utiliza el servicio del sistema operativo (Google en Android, Apple en iOS) y requiere permisos de micrófono (`RECORD_AUDIO` en Android, `NSMicrophoneUsageDescription` y `NSSpeechRecognitionUsageDescription` en iOS).
