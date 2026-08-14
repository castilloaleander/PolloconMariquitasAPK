# Muslos y Mariquitas — Control económico del negocio

App Android (Kotlin + Jetpack Compose), 100% offline, para controlar la economía
diaria de un negocio de venta de muslos de pollo con mariquitas.

## ⚠️ Importante sobre el .apk

Este proyecto se generó en un entorno sin Android SDK ni conexión a internet,
por lo que **no se pudo compilar el .apk aquí**. Lo que tienes es el código
fuente completo y listo para compilar: en Android Studio es cuestión de un
clic (ver instrucciones abajo). El motor de cálculo (la parte más delicada)
viene con pruebas unitarias. El proyecto incluye además un workflow de GitHub Actions
(`.github/workflows/android.yml`) que puede compilar la APK en la nube sin necesidad de PC.

---

## 1. Estructura del proyecto

```
MariquitasApp/
├── build.gradle.kts / settings.gradle.kts / gradle.properties
└── app/
    ├── build.gradle.kts
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml
        │   ├── res/values/themes.xml
        │   └── java/com/negocio/mariquitas/
        │       ├── MainActivity.kt          → navegación entre pantallas
        │       ├── MainViewModel.kt         → conecta datos + cálculo + UI
        │       ├── data/
        │       │   ├── DatosNegocio.kt      → capa de datos (precios, cantidades, producción)
        │       │   └── Repository.kt        → guarda todo localmente (SharedPreferences + CSV)
        │       ├── calc/
        │       │   └── CalculoEconomico.kt  → TODAS las fórmulas, centralizadas y puras
        │       ├── util/Formato.kt          → formato de CUP y porcentajes
        │       └── ui/
        │           ├── theme/               → colores y tema
        │           └── screens/             → 6 pantallas (ver abajo)
        └── test/java/com/negocio/mariquitas/calc/
            └── CalculoEconomicoTest.kt      → pruebas del caso de referencia
```

Como pide una arquitectura separada: **datos**, **motor de cálculo** y
**interfaz** están en carpetas distintas. Puedes cambiar cualquier fórmula en
`CalculoEconomico.kt` sin tocar ninguna pantalla.

## 2. Pantallas incluidas

1. **Resumen** — panel principal: ventas, costos, utilidad, márgenes y
   distribución de la utilidad, con avisos de pérdida.
2. **Datos** — "Datos del negocio": todos los precios y cantidades.
3. **Plato** — "Economía de cada plato": desagregación de cuánto representa
   cada insumo dentro del precio de venta, con barra de composición.
4. **Reparto** — "Distribución de la utilidad": los 6 fondos y verificación
   de que suman 100 %.
5. **Simular** — "Simulador": cambia precios/cantidades y ve el efecto al
   instante, sin tocar tus datos reales hasta que decidas aplicarlos.
6. **Historial** — días guardados (producción, ventas, costos, utilidad,
   margen y distribución).

## 3. Cómo abrir el proyecto en Android Studio

1. Instala **Android Studio** (versión reciente, ej. Koala o superior).
2. Abre Android Studio → `File > Open` → selecciona la carpeta `MariquitasApp`.
3. Android Studio generará automáticamente el *Gradle Wrapper* la primera vez
   (te lo pedirá o lo hace solo con "Sync Project with Gradle Files").
4. Espera a que sincronice las dependencias (necesita internet la primera vez,
   luego la app funciona 100% offline en el teléfono).

## 4. Cómo compilar el .apk

- **Para probar rápido:** conecta tu teléfono (o usa un emulador) y pulsa el
  botón ▶ *Run* en Android Studio.
- **Para generar el .apk instalable:**
  `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`.
  El archivo queda en `app/build/outputs/apk/debug/app-debug.apk`.
  Cópialo al teléfono e instálalo (activando "orígenes desconocidos" si
  Android lo pide).
- **Para una versión firmada (release):** `Build` → `Generate Signed Bundle / APK`.

## 5. Fórmulas utilizadas (resumen)

Todas viven en `CalculoEconomico.kt`:

- **Costo de cada insumo** = precio unitario × cantidad utilizada.
- **Costo total** = suma de los 9 costos (8 insumos + salario del cocinero).
- **Costo por plato** = costo total ÷ producción planificada.
- **Ingresos** = platos vendidos × precio de venta.
- **Utilidad total** = ingresos − costo total.
- **Utilidad por plato** = utilidad total ÷ platos vendidos.
- **Margen sobre ventas** = utilidad ÷ ingresos × 100.
- **Margen sobre costo** = utilidad ÷ costo total × 100.
- **Distribución de la utilidad** (30/20/20/10/10/10): cada fondo se calcula
  como `utilidad × porcentaje`, redondeado a 2 decimales. El último fondo
  (Mantenimiento) absorbe el céntimo de ajuste por redondeo, así los 6
  fondos siempre suman exactamente la utilidad total.

Todas las divisiones están protegidas contra división entre cero (si no hay
producción o ventas, el resultado es 0, no un error).

## 6. Caso de referencia (datos reales precargados)

| Insumo | Precio unitario | Cantidad para 19 platos | Costo |
|---|---:|---:|---:|
| Muslo de pollo | 800 CUP/lb | 9,5 lb (0,5 lb/plato) | 7.600,00 |
| Carbón | 550 CUP/lata | 0,5 lata | 275,00 |
| Harina | 450 CUP/lb | 1 lb | 450,00 |
| Sal | 120 CUP/lb | 3 cucharadas (≈45 g) | ≈11,90 |
| Salario cocinero | 1.000 CUP | 1 jornada | 1.000,00 |
| Mariquitas | 30 CUP/ración | 19 raciones | 570,00 |
| Aceite | 4.500 CUP/900 ml | 1 envase | 4.500,00 |
| Cajitas | 50 CUP | 19 unidades | 950,00 |
| Condimento | 80 CUP/sobre | 1 sobre | 80,00 |
| **COSTO TOTAL** | | | **≈15.436,90 CUP** |

Con 19 platos vendidos a 1.000 CUP: ingresos = 19.000 CUP, utilidad ≈3.563,10 CUP,
costo por plato ≈812,47 CUP, utilidad por plato ≈187,53 CUP, margen sobre ventas ≈18,75 %
y margen sobre costo ≈23,08 %.

La sal se estima a 15 g por cucharada y 453,592 g por libra. La cantidad de pollo
corresponde a 0,5 lb por plato: 0,5 × 19 = 9,5 lb.

## 7. Cómo compilar sin PC mediante GitHub Actions

El proyecto incluye `.github/workflows/android.yml`. Después de subir todo el
proyecto a un repositorio de GitHub, abre la pestaña **Actions**, selecciona
**Compilar APK Android** y pulsa **Run workflow**. GitHub instalará Java, Android SDK
y Gradle en la nube, compilará `app-debug.apk` y lo publicará como artefacto
**MariquitasApp-debug** para descargarlo desde el teléfono.

## 8. Cómo correr las pruebas

En Android Studio: click derecho sobre
`app/src/test/java/.../CalculoEconomicoTest.kt` → `Run 'CalculoEconomicoTest'`.
O por terminal, dentro de la carpeta del proyecto: `./gradlew test`.

## 9. Cómo modificar los porcentajes de distribución de la utilidad

Abre `app/src/main/java/com/negocio/mariquitas/calc/CalculoEconomico.kt` y
localiza la función `distribuirUtilidad`:

```kotlin
fun distribuirUtilidad(utilidad: Double): DistribucionUtilidad {
    val reinversion    = redondear(utilidad * 0.30)  // ← cambia aquí
    val reserva        = redondear(utilidad * 0.20)  // ← cambia aquí
    val capitalTrabajo = redondear(utilidad * 0.20)  // ← cambia aquí
    val propietario1   = redondear(utilidad * 0.10)  // ← cambia aquí
    val propietario2   = redondear(utilidad * 0.10)  // ← cambia aquí
    ...
}
```

Solo tienes que cambiar los números (0.30, 0.20, etc.) por los nuevos
porcentajes, en formato decimal, y **asegurarte de que sumen 1.00 (100%)**.
El fondo de "Mantenimiento" siempre se calcula al final como el resto, así
que si quieres que sea un porcentaje fijo también, ajusta esa línea igual
que las demás y quita el cálculo por diferencia. No hace falta tocar
ninguna pantalla: todas las vistas (Resumen, Reparto, Historial) leen estos
valores automáticamente del motor de cálculo.

## 10. Validaciones incluidas

- No se aceptan precios ni cantidades negativas (el campo se marca en rojo).
- Todas las divisiones están protegidas contra división entre cero.
- Aviso visible si el negocio opera con pérdida.
- Aviso si el precio de venta es menor que el costo por plato.
- Verificación automática de que los 6 fondos de distribución suman
  exactamente la utilidad (con mensaje de error si no cuadra).
