# Conformidad de Viaje – Reporte SAP TM

Aplicación SAP Fiori (List Report, OData V4) que muestra las órdenes de flete de SAP TM con sus datos de transporte, ubicaciones, eventos, costos y facturación. Se publica en el Launchpad **Portal Ledesma 360** (SAP Build Work Zone, BTP Cloud Foundry).

## Qué hace

- Lista las órdenes de flete (`TorId`) con filtros por fecha, clase de documento, transportista, conductor, matrícula y creador.
- Muestra una barra con el **total de peso bruto y distancia** de los documentos filtrados.
- Botón **"Exportar (todas las columnas)"**: descarga a Excel todos los campos, aunque no estén visibles en la tabla.
- Controla el acceso: sin la role collection `ZTM_CONFVIAJE_VISU` se muestra un cartel de acceso denegado.

## Arquitectura

| Capa | Componente |
|---|---|
| Backend (S/4HANA, `s4tstpp`) | CDS `ZI_CONFVIAJE` → proyección `ZC_CONFVIAJE`, servicio `ZUI_CONFVIAJE_O4` |
| Conexión | Destination `S4_BACKEND_CC` (Cloud Connector) |
| Frontend | SAP Fiori Elements List Report (`webapp/`) + extensión de controller (`webapp/ext/controller/ListReportExt.controller.js`) |
| Seguridad | XSUAA (`xs-security.json`), scope `ZTM_CONFVIAJE_VISU` exigido en la ruta `/sap` (`xs-app.json`) |
| Deploy | MTA (`mta.yaml`) al HTML5 Application Repository |

Las anotaciones de UI (columnas, filtros, etiquetas, orden) vienen del backend (metadata extension de `ZC_CONFVIAJE`), por lo que se cambian ahí sin redeployar la app.

## Desarrollo local

Requiere Node.js LTS y acceso a la destination `S4_BACKEND_CC` (SAP Business Application Studio).

```bash
npm install
npm start           # app contra el backend real
npm run start-mock  # app con datos de prueba
```

## Build y deploy

```bash
npm run build:mta                                   # genera mta_archives/fiori-tm-confviaje_<versión>.mtar
cf deploy mta_archives/fiori-tm-confviaje_0.0.1.mtar
```

Después del deploy, abrir el Launchpad en incógnito o refrescar el proveedor "HTML5 Apps" en Channel Manager si sigue mostrando la versión anterior.

## Notas

- La URL del servicio en `manifest.json` debe ser **relativa** (`sap/opu/...`, sin `/` inicial) para que funcione dentro del Launchpad.
- El servicio tiene que devolver **una fila por `TorId`**. Si una association de la CDS devuelve varios registros por documento, UI5 (1.13x en adelante) rechaza las claves duplicadas y la tabla queda vacía.
