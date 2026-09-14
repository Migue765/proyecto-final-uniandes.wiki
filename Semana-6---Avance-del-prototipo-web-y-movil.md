# Semana 6 - Avance del prototipo web y movil

## Objetivo del avance

Durante la Semana 6 se construyeron versiones navegables de los prototipos web y movil de Solventa. Estas versiones usan datos simulados y permiten validar los flujos principales, la navegacion y algunas condiciones de usabilidad antes de integrar los servicios reales del backend.

## Acceso a los prototipos

| Recurso | Enlace |
| --- | --- |
| Prototipo web publicado | [Abrir Solventa Web](https://juanes545.github.io/solventa-web/) |
| APK de la aplicacion movil | [Descargar ultima version](https://github.com/JUANES545/solventa-app/releases/latest/download/solventa.apk) |
| Repositorio del prototipo web | [Solventa Web](https://github.com/JUANES545/solventa-web) |
| Repositorio del prototipo movil | [Solventa App](https://github.com/JUANES545/solventa-app) |

## Evidencias de validacion

| Evidencia | Enlace |
| --- | --- |
| Inventario de pruebas exploratorias V3 | [Abrir inventario de pruebas](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_gomeza1_uniandes_edu_co/IQDwII5CJqksQLqjId5G72GpAZDM_5AIyVvgfZzRHT4R6uk?e=bsxn5m) |
| Video de presentacion de los prototipos navegables | [Ver presentacion](https://uniandes-my.sharepoint.com/:v:/g/personal/a_arandio_uniandes_edu_co/IQBjtHoLED1WSprXk8eXq2foAZRlG2Uj9YMicLxLTQh5Axc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=KT7XFh) |
| Usuario 1 - prueba del prototipo web | [Ver prueba con usuario](https://uniandes-my.sharepoint.com/:v:/g/personal/ma_gomeza1_uniandes_edu_co/IQCC9ZIIpWq_QqVehym8pfi4AeQuNJIO7P6gh-STqThKFnQ?e=XHmekv) |
| Usuario 1 - prueba del prototipo movil | [Ver prueba con usuario](https://uniandes-my.sharepoint.com/:v:/g/personal/ma_gomeza1_uniandes_edu_co/IQAnWr4_JAqKQrw_e_LsK6dSAVVowLJ7HN8wFhGhfWSeNlg?e=OiqdGB) |
| Usuario 2 - prueba del prototipo movil | [Ver prueba con usuario](https://uniandes-my.sharepoint.com/:v:/g/personal/ma_gomeza1_uniandes_edu_co/IQCyTuAax7c6QKarPVHCh2U5AXtsnUDgzshD-VAUHIDN_J8?e=kiMlH7) |

## Prototipo web

La version web incluye un portal de autoservicio para el cliente y otro de venta asistida para el asesor. El cliente puede cotizar y consultar sus productos; el asesor puede buscar clientes, revisar su informacion y acompañar una cotizacion con trazabilidad.

### Capturas del mockup navegable

| Cliente: inicio | Cliente: cotizacion de viaje |
| :---: | :---: |
| ![Panel de inicio del cliente](images/semana-6/web/01-cliente-inicio.png) | ![Formulario de cotizacion de viaje](images/semana-6/web/02-cliente-cotizacion.png) |
| **Cliente: comparacion de planes** | **Cliente: consulta de polizas** |
| ![Comparacion de planes](images/semana-6/web/03-cliente-planes.png) | ![Consulta de polizas](images/semana-6/web/04-cliente-polizas-siniestros.png) |
| **Asesor: panel comercial** | **Asesor: busqueda de clientes** |
| ![Panel del asesor](images/semana-6/web/05-asesor-dashboard.png) | ![Busqueda de clientes](images/semana-6/web/06-asesor-clientes.png) |
| **Asesor: ficha del cliente** | **Asesor: historial de cotizaciones** |
| ![Ficha del cliente](images/semana-6/web/07-asesor-ficha-cliente.png) | ![Historial de cotizaciones asistidas](images/semana-6/web/08-asesor-cotizacion-historial.png) |

## Prototipo movil

La aplicacion movil permite recorrer los flujos principales del cliente asegurado: registro y verificacion de identidad, consulta de polizas, cotizacion de viaje y reporte de siniestros. Los datos y envios son simulados, pero el prototipo utiliza controles del dispositivo para seleccionar evidencias y obtener la ubicacion.

### Capturas del mockup navegable

| Registro e identidad | Inicio | Consulta de polizas | Poliza sin conexion |
| :---: | :---: | :---: | :---: |
| ![Registro y verificacion de identidad](images/semana-6/mobile/01-acceso-identidad.png) | ![Inicio de la aplicacion movil](images/semana-6/mobile/02-inicio.png) | ![Consulta de polizas](images/semana-6/mobile/03-polizas.png) | ![Detalle de poliza disponible sin conexion](images/semana-6/mobile/04-polizas-offline.png) |
| **Cotizacion de viaje** | **Comparacion de planes** | **Reporte de siniestro** | **Resultado del reporte** |
| ![Formulario de cotizacion de viaje](images/semana-6/mobile/05-cotizacion-viaje.png) | ![Comparacion y seleccion de planes](images/semana-6/mobile/06-comparacion-contratacion.png) | ![Reporte de siniestro con evidencias](images/semana-6/mobile/07-reporte-siniestro.png) | ![Confirmacion del reporte de siniestro](images/semana-6/mobile/08-notificaciones-resultado.png) |

## Condiciones de usabilidad

| Condicion | Implementacion en los prototipos |
| --- | --- |
| Accesibilidad | La web incluye navegacion por teclado, enlace para saltar al contenido, etiquetas ARIA y mensajes de estado. Se ejecutaron 48 comprobaciones WCAG A/AA sin infracciones. En Android se definieron etiquetas y estados semanticos, descripciones de contenido y controles con areas tactiles accesibles. |
| Localizacion | Las fechas y los valores monetarios se presentan segun la configuracion regional activa. La web usa los formatos `es-CO` y `en-US`, mientras que Android toma la configuracion regional del dispositivo. |
| Internacionalizacion | Los textos en espanol e ingles estan separados de la logica de la aplicacion. La web usa Transloco y Android recursos `values` y `values-en`, lo que permite cambiar el idioma sin modificar los flujos. |

## Pruebas con usuarios

El Inventario de pruebas exploratorias V3 registra la aplicacion y version evaluadas, el ambiente de pruebas, los escenarios ejecutados, los enlaces a los videos y los errores o incidencias encontrados. Al iniciar cada sesion se aclara que se evaluan la navegacion y los textos del prototipo, no a la persona participante. Los videos individuales se consultan directamente desde el inventario.
