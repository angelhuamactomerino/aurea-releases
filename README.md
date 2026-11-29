# Aurea Releases 🚀

Canal oficial y público de distribución y actualización continua para **Aurea: Tu Santuario de Enfoque y Éxito Académico**.

---

## 📥 Descarga Directa de la Última Versión

- **Última Versión:** `v0.5.0` (Build `41`)
- **Descargar APK Oficial:** [Aurea.apk](https://raw.githubusercontent.com/angelhuamactomerino/aurea-releases/main/apk/Aurea.apk)
- **Manifiesto de Versión:** [version.json](https://raw.githubusercontent.com/angelhuamactomerino/aurea-releases/main/version.json)

---

## ✨ Novedades en v0.5.0 (Build 41)

- **Auditoría Matemática y Motor de Precisión (`AcademicCalculator` + `BigDecimal`):**
  - Resolución exacta mediante `BigDecimal` y bisección centesimal que elimina errores de coma flotante IEEE 754 (ej. pesos 15%/15%/70% o promedios `.5` con ruido decimal) y garantiza que cada estrategia generada apruebe exactamente el curso al simularla.
  - Cálculo exacto de peor caso (**Asegurado**, pendientes = 0), mejor caso (**Techo alcanzable**), déficit normalizado (incluso con pesos >100%) y **examen sustitutorio** con candidatos ordenados y simulación en 1 toque.
- **Nuevas Reglas Universitarias Reales (Room v15 + Cloud Sync):**
  - **Eliminar las N notas más bajas** dentro de conjuntos de prácticas o laboratorios, mostrando la insignia `Eliminada` en vivo tanto en tarjetas como en el simulador.
  - **Redondeo de nota final del curso** (`Decimales`, `.5 a favor` ej. 10.5 → 11, y `Piso`) y **Meta Personal** por curso con seguimiento dedicado incluso tras asegurar la aprobación.
  - **Plantillas de Sílabo en 1 toque** (Clásico Universitario, Ciencias e Ingeniería, Evaluación Continua, Proyecto y Talleres, Parcial + Final) y **Fechas de evaluación** con selector de calendario.
- **Nueva Organización en 3 Vistas (`Cursos`, `Agenda`, `Analítica`) y Simulador Potenciado:**
  - **Cursos:** buscador, barra visual de rango (`asegurado → techo` con marcador de mínimo y meta), registro rápido de notas en 1 toque y barra de avance temporal del ciclo.
  - **Agenda:** línea de tiempo de evaluaciones pendientes (Atrasadas, Próximos 7 días, Programadas y Sin fecha) con calificación rápida.
  - **Analítica:** mapa visual comparativo por curso, **Radar de Mayor Impacto en el Ponderado** según créditos, balance de créditos, **Historial Multiciclo** con gráfico de tendencia y exportación/compartición del reporte del ciclo.
  - **Simulador:** impacto en vivo en el **Ponderado del Ciclo**, solucionador rápido de meta (`11 / 13 / 15 / 16 / 18`), candidatos de sustitutorio y entrada decimal exacta al tocar cualquier nota.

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
