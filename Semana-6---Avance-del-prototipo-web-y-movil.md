# Semana 6 - Avance del prototipo web y movil

## Objetivo del avance

Durante la Semana 6 se construyeron versiones navegables de los prototipos web y movil de Solventa. Estas versiones usan datos simulados y permiten validar los flujos principales, la navegacion y algunas condiciones de usabilidad antes de integrar los servicios reales del backend.

## Evidencias

| Evidencia | Enlace |
| --- | --- |
| Prototipo web publicado | [Abrir Solventa Web](https://juanes545.github.io/solventa-web/) |
| Repositorio del prototipo web | [JUANES545/solventa-web](https://github.com/JUANES545/solventa-web) |
| Repositorio del prototipo movil | [JUANES545/solventa-app](https://github.com/JUANES545/solventa-app) |
| APK de la aplicacion movil | [Descargar ultima version](https://github.com/JUANES545/solventa-app/releases/latest/download/solventa.apk) |
| Inventario de pruebas exploratorias | PENDIENTE: agregar enlace al archivo diligenciado |
| Videos de pruebas con usuarios | PENDIENTE: agregar enlaces registrados en el inventario |
| Video de presentacion del avance | PENDIENTE: agregar enlace al video del equipo |

## Prototipo web

La version disponible corresponde actualmente al portal del cliente. Incluye:

- Inicio de sesion con una cuenta de demostracion.
- Panel de inicio con resumen de productos y accesos principales.
- Cotizacion de seguros con resultados simulados.
- Consulta de polizas y detalle de cada poliza.
- Consulta y reporte de siniestros.
- Consulta de pagos y notificaciones.
- Gestion del perfil, configuracion y ayuda.
- Soporte inicial de accesibilidad, localizacion e internacionalizacion.

Como siguiente incremento se implementara el rol de asesor para soportar la venta asistida. Los portales de operaciones y socios estan contemplados en el alcance general del proyecto, pero sus flujos detallados aun deben definirse antes de implementarlos.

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

Las pruebas exploratorias deben registrar el dispositivo utilizado, el escenario ejecutado, el enlace al video y los hallazgos encontrados. Los videos de las pruebas con usuarios son evidencias distintas del video general en el que el equipo presenta el avance.

## Limitaciones y siguientes pasos

- Unificar los datos de la persona de demostracion entre web y movil.
- Integrar el portal web para asesores y validar el flujo de venta asistida.
- Definir con mayor detalle los permisos y recorridos de operaciones y socios antes de construirlos.
- Reemplazar gradualmente los repositorios simulados por adaptadores de API.
- Incorporar los hallazgos obtenidos durante las pruebas exploratorias.
