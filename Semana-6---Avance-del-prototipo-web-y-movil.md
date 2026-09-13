# Semana 6 - Avance del prototipo web y movil

## Objetivo del avance

Durante la Semana 6 se construyeron versiones navegables de los prototipos web y movil de Solventa. Estas versiones usan datos simulados y permiten validar los flujos principales, la navegacion y algunas condiciones de usabilidad antes de integrar los servicios reales del backend.

## Evidencias

| Evidencia | Enlace |
| --- | --- |
| Prototipo web publicado | [Abrir Solventa Web](https://juanes545.github.io/solventa-web/) |
| APK de la aplicacion movil | [Descargar ultima version](https://github.com/JUANES545/solventa-app/releases/latest/download/solventa.apk) |
| Repositorio del prototipo web | [Solventa Web](https://github.com/JUANES545/solventa-web) |
| Repositorio del prototipo movil | [Solventa App](https://github.com/JUANES545/solventa-app) |
| Inventario de pruebas exploratorias V3 | [Abrir inventario de pruebas](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_gomeza1_uniandes_edu_co/IQDwII5CJqksQLqjId5G72GpAZDM_5AIyVvgfZzRHT4R6uk?e=bsxn5m) |
| Video de presentacion del avance | PENDIENTE: agregar enlace al video del equipo |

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

### Validacion web

La compilacion para GitHub Pages, ESLint y las 21 pruebas automatizadas finalizaron correctamente. Tambien se ejecutaron 48 comprobaciones de accesibilidad WCAG A/AA sin encontrar infracciones y se reviso el comportamiento adaptable del portal del asesor.

## Prototipo movil

La aplicacion movil esta dirigida al cliente asegurado y contiene:

- Registro, inicio de sesion, recuperacion de acceso y aceptacion de terminos.
- Verificacion de identidad y flujo KYC simulado.
- Consulta de polizas y funcionamiento sin conexion para informacion disponible localmente.
- Cotizacion y contratacion simulada de un seguro de viaje.
- Registro de siniestros con seleccion de poliza, ubicacion y evidencias.
- Consulta de notificaciones y perfil.
- Uso de controles reales del dispositivo para seleccionar imagenes y obtener la ubicacion, manteniendo simulado el envio al servidor.
- Soporte inicial para espanol e ingles, accesibilidad y orientacion vertical.

## Alcance tecnico actual

Los dos prototipos trabajan con repositorios de datos simulados y no consumen todavia los microservicios de Solventa. La estructura se preparo para reemplazar estos datos por integraciones HTTP sin rehacer las pantallas ni la logica de presentacion.

## Pruebas con usuarios

El Inventario de pruebas exploratorias V3 registra la aplicacion y version evaluadas, el ambiente de pruebas, los escenarios ejecutados, los enlaces a los videos y los errores o incidencias encontrados. Al iniciar cada sesion se aclara que se evaluan la navegacion y los textos del prototipo, no a la persona participante. Los videos individuales se consultan directamente desde el inventario.
