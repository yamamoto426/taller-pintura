# Taller de Pintura 3D

Simulador tipo tycoon de pintura en three.js. Mezclas pigmentos, agitas la tintométrica, pintas la pared con el rodillo, preparas material y entregas pedidos a clientes.

**Jugar:** https://yamamoto426.github.io/taller-pintura/

Se puede instalar como app desde el navegador (PWA) y funciona sin conexión después de la primera carga.

## Cómo jugar

1. **Pigmentos:** toca los frascos de la fila del mesón. Cada toque suma 1 dosis (máximo 3 por color).
2. **Tintométrica:** tócala para agitar hasta 80% o más. Con 95% o más, la pintura queda lista para el bono.
3. **Pared:** desliza el dedo sobre la pared hasta cubrir 75% o más.
4. **Material:** toca cuñetes (5 gal) o galones (1 gal) de los estantes para preparar la cantidad exacta del pedido.
5. **Entrega:** toca el timbre dorado o al cliente.

### Bonos y puntaje

- **Pintura lista (+30%):** mezcla ≥95% y color 3 puntos por encima del mínimo del nivel.
- **Bono rápido (+25%):** con contrarreloj activo, entrega antes de la mitad del tiempo.
- **Racha:** cada entrega perfecta sube el multiplicador. Un fallo lo reinicia.

### Dificultad

El botón **Nv** cambia entre 5 niveles. Aplica al próximo pedido y queda guardado en el navegador.

| Nivel | Pedido | Color mínimo | Tiempo |
|---|---|---|---|
| 1 Aprendiz | 10–25 m² | 88% | 60 s |
| 2 Pintor | 15–45 m² | 90% | 45 s |
| 3 Maestro | 30–70 m² | 92% | 35 s |
| 4 Experto | 50–110 m² | 94% | 28 s |
| 5 Maestro de obra | 80–150 m² | 96% | 22 s |

## Controles de la columna derecha

- **Nv:** dificultad.
- **📋 Recetas:** las 10 mezclas de color. El color del pedido actual aparece marcado.
- **🛠️ Tienda:** mejoras del taller.
- **🧽 Reset:** vacía la mezcla de los frascos.
- **❓ Ayuda:** explica el juego.
- **+ / −:** zoom del taller.

## Pintor

Toca el piso vacío para que el pintor camine hasta ahí. Tócalo una vez para hablarle. Si lo tocas tres veces seguidas, se molesta y no camina unos segundos.

## Resaltado de pasos

Solo se iluminan los objetos con los que puedes interactuar en el paso actual, cada uno con su color:

- Frascos de pigmento: rosa.
- Tintométrica: cian.
- Pared: verde lima.
- Estantes de cuñetes y galones: amarillo.
- Timbre y cliente: dorado.

## Instalar en el celular

1. Abre la página en Brave o Chrome.
2. Menú de tres puntos → **Instalar app** o **Agregar a pantalla de inicio**.
3. Recarga dos veces la primera vez, para que se guarde el caché.

## Estructura

```
taller-pintura/
├── index.html        # Juego completo (HTML, CSS y JavaScript)
├── manifest.json     # Configuración de la PWA
├── sw.js             # Service worker: caché y modo sin conexión
├── icons/            # Íconos de la app (192 y 512 px)
├── js/vendor/        # three.min.js (lo descarga el script de subida)
├── .nojekyll         # Le indica a GitHub Pages que no use Jekyll
└── README.md
```

## Requisitos

- Navegador con WebGL (cualquier celular actual).
- Conexión la primera vez: three.js y Tailwind se cargan desde internet. Después se guardan en el caché.

## Subir cambios

El script `subir_taller.py` copia el paquete nuevo al repo, actualiza la versión del caché y sube con commit y push. Se corre desde Termux.

## Pendientes conocidos

Ver la pestaña **Issues** del repo.
