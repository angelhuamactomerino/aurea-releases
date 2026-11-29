# Aurea Releases 🚀

Canal oficial y público de distribución y actualización continua para **Aurea: Tu Santuario de Enfoque y Éxito Académico**.

---

## 📥 Descarga Directa de la Última Versión

- **Última Versión:** `v0.5.2` (Build `43`)
- **Descargar APK Oficial:** [Aurea.apk](https://raw.githubusercontent.com/angelhuamactomerino/aurea-releases/main/apk/Aurea.apk)
- **Manifiesto de Versión:** [version.json](https://raw.githubusercontent.com/angelhuamactomerino/aurea-releases/main/version.json)

---

## ✨ Novedades en v0.5.2 (Build 43)

- **Centro de Exportación Completa del Ciclo Académico (`AcademicCycleExporter`):**
  - Accesible en 1 toque desde el botón superior de descarga en Académico y desde la pestaña **Analítica**.
  - Exporta **todos los datos del ciclo** en 4 formatos listos para usar:
    - **Reporte Completo (`.md`):** legible para personas, tutores o asistentes de IA; incluye resumen del ponderado, **cuánto vale cada crédito** (`% del ciclo`, máx. puntos y sensibilidad `+1 pt`), tabla comparativa de cursos, todas las notas obtenidas por curso y conjunto (marcando `Eliminada` y `PENDIENTE`), qué te falta para aprobar, estrategias verificadas, meta personal, sustitutorio, agenda pendiente y radar de mayor impacto.
    - **Hoja de Cálculo (`.csv` UTF-8 BOM):** lista para Excel y Google Sheets con filas estructuradas de `RESUMEN_CICLO`, `CURSO` y `EVALUACION`.
    - **Boleta Imprimible (`.pdf`):** documento nativo A4 multipágina listo para archivar, imprimir o compartir.
    - **Respaldo Estructurado (`.json`):** exportación íntegra sin pérdida de todos los campos calculados y evaluaciones.
  - Incluye **vista previa**, **Compartir archivo** (`FileProvider`), **Guardar en el dispositivo** (Storage Access Framework) y **Copiar al portapapeles**.

### Anteriores: v0.5.1 (Build 42) y v0.5.0 (Build 41)
- Aporte exacto al Ponderado del Ciclo en cada tarjeta de curso, evaluación y simulador; **Simulador Global de Ponderado del Ciclo (multicurso)** y tarjeta **Desglose del Ponderado** en Analítica.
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
