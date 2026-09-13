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

La version web incluye portales separados para cliente y asesor, con sesiones y permisos independientes.

### Portal del cliente

- Inicio de sesion con una cuenta de demostracion.
- Panel de inicio con resumen de productos y accesos principales.
- Cotizacion de seguros con resultados simulados.
- Consulta de polizas y detalle de cada poliza.
- Consulta y reporte de siniestros.
- Consulta de pagos y notificaciones.
- Gestion del perfil, configuracion y ayuda.
- Soporte inicial de accesibilidad, localizacion e internacionalizacion.

### Portal del asesor

- Inicio de sesion con el rol `ADVISOR` y redireccion automatica a su portal.
- Dashboard con indicadores comerciales simulados.
- Busqueda de clientes por nombre, documento o correo.
- Ficha del cliente con estado de KYC, consentimiento, polizas y cotizaciones.
- Contexto persistente para identificar al cliente que esta siendo atendido.
- Cotizacion asistida con formulario de viaje y comparacion de planes.
- Registro explicito del consentimiento entregado por el cliente.
- Preparacion de la suscripcion y entrega de la cotizacion al cliente.
- Historial con trazabilidad del asesor y del cliente asociados.
- Estados simulados de carga, resultados vacios y errores.

Los guards separan las rutas `/app` y `/advisor` e impiden el acceso cruzado entre los dos portales. No se agregaron modulos vacios de operaciones o socios.

### Validacion web

- 21 pruebas automatizadas aprobadas.
- Analisis de ESLint y compilacion de produccion aprobados.
- Configuracion de GitHub Pages conservada con `base href="/solventa-web/"`.
- 48 comprobaciones de accesibilidad sin infracciones WCAG A/AA.
- Recorrido completo del asesor y regresion del portal del cliente verificados.
- Cinco vistas moviles del portal del asesor revisadas sin desbordamiento horizontal.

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

El Inventario de pruebas exploratorias V3 registra la aplicacion y version evaluadas, el ambiente de pruebas, los escenarios ejecutados, los enlaces a los videos y los errores o incidencias encontrados. Por esta razon, los videos individuales de las pruebas se consultan directamente desde ese documento.
