# Controles UI: Contenedores 

Este proyecto es una práctica de desarrollo en Android utilizando el **SDK de Supabase** y diversos **Contenedores** para la visualización de datos.

<p align="center">
<img src="app/src/main/res/drawable/captura.png" alt="Captura de pantalla" width="300">

## Descripción de la Actividad

La actividad principal se centra en la implementación de una interfaz que utiliza contenedores para mostrar una lista de alumnos obtenida desde una base de datos en Supabase.

### Características principales:
*   **Integración con Supabase SDK:** Uso de Postgrest-kt para realizar consultas a la base de datos de manera eficiente y asíncrona.
*   **Gestión de Imágenes con Glide:** Las fotos de los alumnos se cargan dinámicamente desde URLs externas utilizando la librería Glide, aplicando transformaciones circulares para mejorar la estética.
*   **Diseño de Ítems Personalizado:** Se ha diseñado un layout (`item_alumno.xml`) que organiza la información del alumno (Nombre, Correo y Teléfono) junto con su fotografía e iconos descriptivos.
*   **Uso de ListView/Adapters:** Implementación de un `ArrayAdapter` personalizado (`AlumnoAdapter`) para vincular los datos del modelo `Alumno` con la interfaz gráfica.

## Tecnologías Utilizadas
*   **Kotlin:** Lenguaje de programación principal.
*   **Supabase (Postgrest):** Backend como servicio para la gestión de datos.
*   **Glide:** Librería para la carga y gestión de imágenes.
*   **Ktor:** Cliente HTTP utilizado internamente por el SDK de Supabase.
*   **XML Layouts:** Diseño de interfaces mediante contenedores como `LinearLayout`.

---
*Práctica de Contenedores y SDK de Supabase.*
