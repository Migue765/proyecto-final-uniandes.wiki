# Semana 7 - Version final del prototipo web y movil

## Version final

La version final de Solventa define la navegacion y la funcionalidad comprometidas para Proyecto Final 2. Ambos canales comparten marca, sistema de diseño y lenguaje del negocio, pero responden a necesidades diferentes.

## Investigacion UX y validacion

| Documento | Evidencia complementaria |
| --- | --- |
| **[Investigacion UX: contexto, AEIOU y benchmarking](documents/semana-7/investigacion-ux-contexto-y-benchmarking.pdf)** | **[Pruebas exploratorias con usuarios](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_gomeza1_uniandes_edu_co/IQCxAzLAEEjRSZB502CSeOuEAZBJbKARbO2n-ukhYCMWpVs?e=SCbUoI)** |
| Sintesis de la investigacion realizada, contexto de uso, objetivos, metodos, hallazgos y oportunidades de diseño. | Inventario, ejecucion y evidencias detalladas que sustentan los hallazgos obtenidos. |

## Acceso directo

| Sistema de diseño | Prototipo web | Prototipo mobile |
| :---: | :---: | :---: |
| <img src="images/semana-7/sistema-de-diseno.gif" alt="Recorrido por el sistema de diseño de Solventa" width="280"> | <img src="images/semana-7/prototipo-web.gif" alt="Navegacion del prototipo web de Solventa" width="280"> | <img src="images/semana-7/prototipo-mobile.gif" alt="Navegacion del prototipo mobile de Solventa" width="280"> |
| Fundamentos, variables y componentes | Asesor y operacion | Cliente asegurado |
| **[Abrir archivo Figma](https://www.figma.com/design/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-dise%C3%B1o--Copia-)** | **[Abrir prototipo web](https://www.figma.com/proto/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-diseno-y-prototipo-final?node-id=2011-2&starting-point-node-id=2011%3A2&page-id=2019%3A35&scaling=scale-down&content-scaling=fixed)** | **[Abrir prototipo mobile](https://www.figma.com/proto/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-diseno-y-prototipo-final?node-id=2031-11&starting-point-node-id=2031%3A11&page-id=2031%3A2&scaling=scale-down&content-scaling=fixed)** |

## Cobertura por canal

| Web | Mobile |
| --- | --- |
| Panel del asesor y busqueda de clientes | Acceso, registro, recuperacion y biometria simulada |
| Cotizacion asistida | Cotizacion completa de viaje |
| Perfilamiento con Finanzas Abiertas y Datos Abiertos | Comparacion de planes, pago, OTP y emision simulados |
| Oferta de vida hipotecaria explicable | Oferta hipotecaria preparada por asesor |
| Suscripcion y emision | Billetera y detalle de polizas sin conexion |
| Gestion de siniestro asistido | Reporte, evidencias, escaneo y geolocalizacion |
| Renovaciones, modificaciones y cancelaciones | Confirmacion, seguimiento y avisos |
| Eventos y pagos parametricos | Perfil, idioma, tema y accesibilidad |

## Navegacion web

| Mapa del recorrido | Conexiones del prototipo |
| :---: | :---: |
| <img src="images/semana-7/flujo-web.svg" alt="Mapa del recorrido del prototipo web" width="430"> | <img src="images/semana-7/navegacion-web.gif" alt="Demostracion de la navegacion del prototipo web" width="360"> |

## Navegacion mobile

| Mapa del recorrido | Conexiones del prototipo |
| :---: | :---: |
| <img src="images/semana-7/flujo-mobile.svg" alt="Mapa del recorrido del prototipo mobile" width="430"> | <img src="images/semana-7/navegacion-mobile.gif" alt="Demostracion de la navegacion del prototipo mobile" width="360"> |

## Condiciones de usabilidad

| Condicion | Evidencia en el prototipo |
| --- | --- |
| Accesibilidad | Contraste, foco visible, controles de al menos 48 x 48, estados con texto, navegacion por teclado, TalkBack y muestra con texto ampliado. |
| Localizacion | Fechas y valores monetarios se presentan segun la region; se usan COP y formatos de fecha localizados. |
| Internacionalizacion | Web usa Transloco y Android usa recursos `values` y `values-en`; el diseño contempla expansion del texto. |
| Continuidad | Marca, tipografia, colores, estados y terminologia se mantienen entre web y mobile. |

## Implementacion y validacion

| Recurso | Proposito |
| --- | --- |
| [Web publicada](https://juanes545.github.io/solventa-web/) | Avance de implementacion que busca mantener fidelidad con el prototipo final en Figma. |
| [APK Android](https://github.com/JUANES545/solventa-app/releases/download/v0.3.0/solventa.apk) | Version ejecutable del avance mobile. |
| [Repositorio web](https://github.com/JUANES545/solventa-web) | Codigo fuente y automatizacion del canal web. |
| [Repositorio mobile](https://github.com/JUANES545/solventa-app) | Codigo fuente, pruebas y releases del canal mobile. |
| [Pruebas exploratorias](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_gomeza1_uniandes_edu_co/IQCxAzLAEEjRSZB502CSeOuEAZBJbKARbO2n-ukhYCMWpVs?e=SCbUoI) | Inventario y evidencias de validacion con usuarios. |

## Alcance del prototipo

Los datos y operaciones son simulados. El prototipo valida funcionalidad, navegacion e interaccion; no procesa pagos reales, identidad productiva, documentos, decisiones aseguradoras ni integraciones reales con terceros.

El alcance final se usara como guia para la implementacion de Proyecto Final 2.
