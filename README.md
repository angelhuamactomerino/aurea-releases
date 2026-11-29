# Aurea Releases 🚀

Canal oficial y público de distribución y actualización continua para **Aurea: Tu Santuario de Enfoque y Éxito Académico**.

---

## 📥 Descarga Directa de la Última Versión

- **Última Versión:** `v0.5.1` (Build `42`)
- **Descargar APK Oficial:** [Aurea.apk](https://raw.githubusercontent.com/angelhuamactomerino/aurea-releases/main/apk/Aurea.apk)
- **Manifiesto de Versión:** [version.json](https://raw.githubusercontent.com/angelhuamactomerino/aurea-releases/main/version.json)

---

## ✨ Novedades en v0.5.1 (Build 42)

- **Aporte al Ponderado en Vivo en Cada Curso y Evaluación:**
  - Cada tarjeta de curso muestra ahora una barra dedicada de **Aporte al ponderado** indicando cuánto ponderado del ciclo te va dando (`Actual`, `Asegurado` y `Techo` sobre el máximo teórico según créditos), su `% del ciclo` y su sensibilidad (`+1 pt aquí = +0.XX al ponderado`).
  - Cada evaluación individual y cada conjunto muestran en vivo cuántos puntos del curso y cuántos puntos del **ponderado del ciclo** aportan (`+X.XX pts · +Y.YY pond.`).
- **Simulador de Notas con Ponderado Completo y Meta Libre:**
  - Panel en vivo dentro del simulador de curso mostrando simultáneamente **cuánto te da ese curso al ponderado** (`Actual` y `Asegurado` con deltas) y el **Ponderado del Ciclo** (`Calificadas` y `Asegurado`), funcionando incluso con 1 o más cursos.
  - Nuevo chip **`Otra...`** para resolver cualquier meta decimal personalizada y despliegue de nota final redondeada en tiempo real.
- **Nuevo Simulador Global de Ponderado del Ciclo (Multicurso) y Desglose Visual:**
  - Accesible en 1 toque desde el encabezado y desde **Analítica**: permite ajustar todos los cursos a la vez con controles rápidos, ver el aporte exacto de cada curso, créditos aprobados y resolver metas de ponderado del ciclo respetando el rango real `[asegurado, techo]` de cada curso.
  - Nueva tarjeta **Desglose del Ponderado** con barra apilada multicolor (`Actual` vs `Asegurado`) en **Analítica** y propagación fiel del redondeo por curso al ponderado del ciclo + normalización exacta de aportes en sílabos >100%.

### Anterior: v0.5.0 (Build 41)
- Auditoría matemática con `BigDecimal` + bisección exacta, eliminación de las N notas más bajas (`Eliminada`), redondeo final por curso, Meta Personal, plantillas de sílabo en 1 toque, fechas con selector, registro rápido de notas y organización en 3 vistas (`Cursos`, `Agenda`, `Analítica`).

---

## 📚 Novedades Anteriores (v0.2.2 y previas)

- **Carga Automática y Rápida de Partida + Módulo Académico Depurado (v0.2.2):**
  - Consultas paralelas en Cloud Firestore dentro de una transacción atómica en Room, edición aislada de prácticas dentro de conjuntos y validación estricta de pesos, fechas y decimales.
- **Formicarium, Protección Monotónica y Acompañantes Universales:**
  - Catálogo de **43 especies nativas del Perú agrupadas en 14 géneros**, temas adaptativos (**Sistema**, **Claro**, **Dark Slate** y **Midnight OLED**), Pomodoro y Modo Búnker protegidos con `MonotonicClockGuard`, Charlote (26 pistas 1:1) y paquetes `.zip` universales.

---

## 🔄 Actualización In-App

La aplicación Aurea consulta automáticamente este repositorio público (`version.json`) para verificar si existe una nueva compilación (`manifest.versionCode > BuildConfig.VERSION_CODE`) y descargar el APK firmado directamente en el dispositivo sin necesidad de tokens o credenciales privadas de GitHub.

> [!NOTE]
> **Respaldo en Google Drive:** Siempre que se actualice este repositorio en GitHub, la versión correspondiente también se actualizará en **Google Drive > `Proyectos` > `Aurea`**.
