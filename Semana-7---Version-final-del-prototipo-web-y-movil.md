# Semana 7 - Version final del prototipo web y movil

## Version final

La version final de Solventa define la navegacion y la funcionalidad comprometidas para Proyecto Final 2. Ambos canales comparten marca, sistema de diseño y lenguaje del negocio, pero responden a necesidades diferentes.

| Prototipo web | Prototipo mobile |
| :---: | :---: |
| **Asesor y operacion** | **Cliente asegurado** |
| Venta asistida, perfilamiento, suscripcion, siniestros y ciclo de vida. | Acceso, cotizacion, polizas offline, evidencias, ubicacion y avisos. |
| **[Abrir prototipo web navegable](https://www.figma.com/proto/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-diseno-y-prototipo-final?node-id=2011-2&starting-point-node-id=2011%3A2&page-id=2019%3A35&scaling=scale-down&content-scaling=fixed)** | **[Abrir prototipo mobile navegable](https://www.figma.com/proto/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-diseno-y-prototipo-final?node-id=2031-11&starting-point-node-id=2031%3A11&page-id=2031%3A2&scaling=scale-down&content-scaling=fixed)** |
| [Abrir web publicada](https://juanes545.github.io/solventa-web/) | [Descargar APK](https://github.com/JUANES545/solventa-app/releases/download/v0.3.0/solventa.apk) |

> **Archivo Figma:** [Abrir sistema de diseño y prototipo final](https://www.figma.com/design/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-dise%C3%B1o--Copia-)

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

```mermaid
flowchart LR
    A[Panel del asesor] --> B[Buscar cliente]
    B --> C[Ficha del cliente]
    C --> D[Cotizacion asistida]
    D --> E[Perfilamiento y oferta]
    E --> F[Suscripcion y emision]
    C --> G[Gestion de siniestro]
    A --> H[Operacion y ciclo de vida]
```

## Navegacion mobile

```mermaid
flowchart LR
    A[Acceso] --> B[Inicio]
    B --> C[Cotizacion de viaje]
    C --> D[Planes]
    D --> E[Pago y OTP]
    E --> F[Poliza emitida]
    B --> G[Oferta hipotecaria]
    G --> H[Estado de suscripcion]
    F --> I[Reportar siniestro]
    I --> J[Evidencias]
    J --> K[Ubicacion]
    K --> L[Confirmacion y seguimiento]
```

## Condiciones de usabilidad

| Condicion | Evidencia en el prototipo |
| --- | --- |
| Accesibilidad | Contraste, foco visible, controles de al menos 48 x 48, estados con texto, navegacion por teclado, TalkBack y muestra con texto ampliado. |
| Localizacion | Fechas y valores monetarios se presentan segun la region; se usan COP y formatos de fecha localizados. |
| Internacionalizacion | Web usa Transloco y Android usa recursos `values` y `values-en`; el diseño contempla expansion del texto. |
| Continuidad | Marca, tipografia, colores, estados y terminologia se mantienen entre web y mobile. |

## Evidencias y accesos

| Sistema de diseño | Prototipo web | Prototipo mobile |
| :---: | :---: | :---: |
| <img src="images/semana-7/sistema-de-diseno.gif" alt="Recorrido por el sistema de diseño de Solventa" width="280"> | <img src="images/semana-7/prototipo-web.gif" alt="Navegacion del prototipo web de Solventa" width="280"> | <img src="images/semana-7/prototipo-mobile.gif" alt="Navegacion del prototipo mobile de Solventa" width="280"> |

| Recurso | Enlace |
| --- | --- |
| Prototipo final en Figma (Sistema de diseño) | [Abrir archivo](https://www.figma.com/design/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-dise%C3%B1o--Copia-) |
| Prototipo web navegable | [Abrir Presentation Mode](https://www.figma.com/proto/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-diseno-y-prototipo-final?node-id=2011-2&starting-point-node-id=2011%3A2&page-id=2019%3A35&scaling=scale-down&content-scaling=fixed) |
| Prototipo mobile navegable | [Abrir Presentation Mode](https://www.figma.com/proto/nJOUczPWhuJJT8rSKlw69o/Solventa---Sistema-de-diseno-y-prototipo-final?node-id=2031-11&starting-point-node-id=2031%3A11&page-id=2031%3A2&scaling=scale-down&content-scaling=fixed) |
| Web publicada | [Abrir avance de implementacion](https://juanes545.github.io/solventa-web/) - version en desarrollo que busca mantener fidelidad con el prototipo final en Figma. |
| APK Android | [Descargar APK](https://github.com/JUANES545/solventa-app/releases/download/v0.3.0/solventa.apk) |
| Repositorio web | [JUANES545/solventa-web](https://github.com/JUANES545/solventa-web) |
| Repositorio mobile | [JUANES545/solventa-app](https://github.com/JUANES545/solventa-app) |
| Pruebas exploratorias | [Abrir inventario](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_gomeza1_uniandes_edu_co/IQCxAzLAEEjRSZB502CSeOuEAZBJbKARbO2n-ukhYCMWpVs?e=SCbUoI) |

## Alcance del prototipo

Los datos y operaciones son simulados. El prototipo valida funcionalidad, navegacion e interaccion; no procesa pagos reales, identidad productiva, documentos, decisiones aseguradoras ni integraciones reales con terceros.

El alcance final se usara como guia para la implementacion de Proyecto Final 2.
