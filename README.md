# Color Rush 🎨⚡

Juego hypercasual basado en el **efecto Stroop**: la palabra dice un color pero
está pintada de otro, y la regla alterna entre tocar el *significado* o el
*color de la tinta*.

## Arquitectura

```
color-rush/
├── index.html              # Estructura de pantallas (menú, juego, game over)
├── css/
│   └── styles.css          # Capa visual (tokens de diseño en :root)
└── js/
    ├── main.js             # Punto de entrada: construye e inyecta dependencias
    ├── config.js           # Constantes de balance, colores y monetización
    ├── utils.js            # Funciones puras (shuffle, pick, clamp...)
    ├── core/
    │   ├── EventBus.js     # Pub/Sub: desacopla todos los sistemas
    │   ├── StateManager.js # Máquina de estados finitos (MENU→PLAYING→GAME_OVER)
    │   └── GameEngine.js   # Game loop (rAF + delta time) y orquestación
    ├── systems/
    │   ├── RoundGenerator.js  # Lógica Stroop: palabra, tinta, regla, trampa
    │   ├── ScoreManager.js    # Puntos, combo, nivel, récord
    │   ├── StorageManager.js  # Persistencia con fallback a memoria
    │   ├── AudioManager.js    # Sonido procedural (Web Audio, sin assets)
    │   └── AdsManager.js      # AdMob (interstitial cada N partidas)
    └── ui/
        └── UIManager.js    # Única capa que toca el DOM
```

**Principios aplicados:** separación de responsabilidades, inyección de
dependencias, máquina de estados validada, pub/sub para desacoplar, cero
lógica en la capa de UI, configuración centralizada.

## Probar en local

Los módulos ES requieren un servidor (no funciona abriendo el archivo directo):

```bash
npx serve .
# o
python3 -m http.server 8080
```

Abre http://localhost:8080

## Empaquetar para Play Store (Capacitor)

```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Color Rush" com.shopbrothers.colorrush --web-dir .
npx cap add android
npx cap sync
npx cap open android   # abre Android Studio → Build → Generate Signed Bundle
```

## Activar AdMob

1. `npm i @capacitor-community/admob`
2. En `js/config.js`: `ADS.ENABLED = true` y coloca tus IDs reales
3. Descomenta las líneas marcadas en `js/systems/AdsManager.js`

## Ajustar dificultad

Todo el balance vive en `js/config.js` → `DIFFICULTY`. Sin tocar más código.
