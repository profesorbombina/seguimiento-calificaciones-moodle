# Ayuda - Seguimiento y Calificaciones en Moodle

Esta herramienta analiza un archivo del calificador de Moodle y un listado de participantes para construir un seguimiento del curso.

## Como usar el sistema

1. Abri `index.html` en el navegador o desde la URL publicada en GitHub Pages.
2. En **Calificaciones**, carga el archivo exportado desde Moodle en formato XLSX, XLS, ODS o CSV.
3. En **Participantes**, pega el listado copiado desde la pantalla Participantes de Moodle.
4. Completa **Actividades a realizar a la Fecha** con la cantidad de actividades esperadas hasta el momento.
5. Completa el umbral de **Riesgo Alto** con la cantidad maxima de entregas para considerar riesgo alto.
6. Completa el umbral de **Riesgo Bajo** con la cantidad minima de entregas para considerar bajo riesgo.
7. Completa la **Nota de aprobacion**.
8. Presiona **Analizar curso**.

## Filtros disponibles

- **Participante**: busca por nombre, correo, grupo o datos del participante.
- **Riesgo**: filtra por Riesgo Bajo, Riesgo Medio o Riesgo Alto.
- **Promedio**: filtra estudiantes sin promedio, debajo de aprobacion o aprobados.
- **Senal**: filtra por sin ingreso, sin entregas, promedio bajo o sin correo.
- **Ultimo acceso**: usa una linea de tiempo con dos puntos moviles para filtrar "desde" y "hasta". Los estados son 0, 1, 7, 28, 90, 180, 365+ y **Nunca**. Para ver un solo estado, ubica ambos puntos en la misma posicion.

## Informe descargable

El boton **Descargar informe** genera un archivo Excel con este nombre:

`Informe del Calificador y Participantes dd-mm-aaaa.xlsx`

El archivo incluye hojas de dashboard, calificaciones, seguimiento, alertas, reporte para coordinacion y correos sugeridos.

## Publicacion en GitHub Pages

El proyecto esta preparado para publicarse como sitio estatico:

1. Subir `index.html` al repositorio.
2. Ir a **Settings > Pages**.
3. Elegir **Deploy from a branch**.
4. Seleccionar `main` y `/ (root)`.
5. Guardar con **Save**.

## Insercion en Google Sites

1. Publicar el proyecto en GitHub Pages.
2. Copiar la URL publica.
3. En Google Sites, elegir **Insertar > Incorporar > URL**.
4. Pegar la URL del sitio publicado.
