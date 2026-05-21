# Peticiones asíncronas desde JavaScript

Proyecto de práctica del módulo DWEC que muestra cómo realizar peticiones asíncronas en JavaScript usando XHR y jQuery para consumir datos XML y JSON.

## Contenido del proyecto

- `DWEC07_01_xhr_xml.html` - Ejemplo de `XMLHttpRequest` con datos en formato XML cargados desde el archivo local `datos_paises.xml`.
- `DWEC07_02_xhr_json.html` - Ejemplo de `XMLHttpRequest` con datos JSON cargados desde la API pública `JSONPlaceholder`.
- `DWEC07_03_jquery_xml.html` - Ejemplo de carga de XML usando jQuery y AJAX para mostrar los mismos datos de `datos_paises.xml`.
- `DWEC07_04_jquery_json.html` - Ejemplo de consultas JSON usando jQuery con los métodos `$.ajax()`, `$.get()` y `$.getJSON()`.
- `datos_paises.xml` - Archivo XML local con información de países, usado por los ejemplos XML.

## Descripción general

Este proyecto demuestra:

- Uso de `XMLHttpRequest` para realizar peticiones AJAX clásicas.
- Lectura y parseo de datos XML locales.
- Consumo de APIs REST públicas en formato JSON.
- Manejo de respuestas asíncronas y actualización dinámica del DOM.
- Uso de jQuery para simplificar peticiones AJAX y procesamiento de datos.

## Cómo usarlo

1. Abrir el proyecto desde un servidor local o entorno que permita peticiones HTTP.
   - Si usas XAMPP, copia la carpeta en `htdocs` y accede desde `http://localhost/Tarea_UD_7_DEWC/`.
2. Abrir cualquiera de los archivos HTML en el navegador.
3. Pulsar el botón correspondiente para cargar los datos.

## Requisitos

- Navegador moderno con soporte para JavaScript.
- Conexión a Internet para los ejemplos que consumen `https://jsonplaceholder.typicode.com`.
- Servidor local para cargar el archivo `datos_paises.xml` desde HTML en `DWEC07_01_xhr_xml.html` y `DWEC07_03_jquery_xml.html`.

## Estructura de archivos

- `DWEC07_01_xhr_xml.html` - Carga XML local con `XMLHttpRequest`.
- `DWEC07_02_xhr_json.html` - Carga JSON remoto con `XMLHttpRequest`.
- `DWEC07_03_jquery_xml.html` - Carga XML local con jQuery.
- `DWEC07_04_jquery_json.html` - Carga JSON remoto con jQuery.
- `datos_paises.xml` - Datos de ejemplo en XML.

## Autor

- Proyecto listo para subir a GitHub como práctica de peticiones asíncronas en JavaScript.
