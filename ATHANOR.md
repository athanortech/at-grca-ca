# AT-GRCA · CISO Assistant Community con la apariencia de Athanor Tech

Este repositorio es una copia de [CISO Assistant Community](https://github.com/intuitem/ciso-assistant-community), de **intuitem**, publicada bajo la licencia **AGPL-3.0** (ver `LICENSE-AGPL.txt` y `LICENSE.md`). Athanor Tech lo usa en su servicio AT-GRCA y publica aquí sus cambios, como pide la licencia.

**No es el producto oficial de intuitem.** «CISO Assistant» e «intuitem» son marcas de sus dueños.

**Base:** CISO Assistant Community **v4.3.5** (`bc61ac5c4808f07c8040808719590d3016271f44`). La próxima etiqueta de la imagen del frontend será **v4.3.5-at.5**.

## Qué cambia Athanor Tech

Solo la apariencia del frontend. El backend se usa sin cambios, con la imagen oficial de intuitem. No se usa ni se modifica nada de la carpeta `enterprise/`, que tiene otra licencia.

| Archivo | Cambio |
|---|---|
| `frontend/src/athanor-theme.css` (nuevo) | Colores de Athanor Tech: azul #0048A8 como primario y naranja #E34B1D como acento; los morados y rosados fijos pasan a tonos de azul, y el fucsia al naranja. |
| `frontend/src/app.css` | Una línea que carga `athanor-theme.css` después del tema de CISO Assistant. |
| `frontend/src/lib/components/Logo/Logo.svelte` | Muestra el logo de Athanor Tech (versión clara y para modo oscuro). |
| `frontend/src/lib/assets/athanor-logo.png`, `athanor-logo-oscuro.png` (nuevos) | El logo. |
| `frontend/static/favicon.ico`, `frontend/src/lib/assets/favicon.ico` | El ícono del navegador. |
| `frontend/messages/es.json`, `en.json` | Saludo del ingreso (at.4): «Te damos la bienvenida a AT-GRCA. Gobierno, riesgo y cumplimiento, **en un solo lugar.**»; «Acerca de AT-GRCA»; dos textos nuevos para el pie del ingreso (`atgrcaPoweredBy`, `atgrcaSourceCode`). En `es.json` (at.3): «Catálogo» en vez de «Catalogar», «requisitos no conformes», «Respuestas» (vista del encuestado) y los 24 textos del resumen de inicio que faltaban. En `es.json` (v4.3.5-at.4, tramo 1 de la traducción): 864 textos que faltaban en las pantallas de uso diario (navegación, tablas, auditorías, recorridos, riesgos, controles aplicados, evidencias, documentos e incidentes), en «usted» como el resto del archivo; además «Dominio» en vez de «Carpeta» (`folder`, `parentFolder` y el aviso del dominio global) y «Recorrido» en vez de «Preajuste» (`preset`). En `es.json` (v4.3.5-at.4, tramo 2): 89 textos del módulo de privacidad y vocabulario de la Ley 21.719 en unos 55 textos existentes: «Tratamiento» en vez de «Procesamiento», «Titular» en vez de «Interesado», «Encargado» en vez de «Contratista de datos», «Brecha de seguridad» en vez de «Violación de datos» y «Solicitud de titular». En `es.json` (v4.3.5-at.4, tramo 3): 281 textos de configuración, usuarios y llaves de seguridad, correo, asignaciones, terceros, portales e informes; donde el texto nombraba «CISO Assistant» ante el usuario, dice «AT-GRCA». En `es.json` (v4.3.5-at.5, tramo 4): 409 textos de gestión documental, indicadores, auditorías, riesgos, solicitudes y formularios, y la descripción de Recorridos; «Responsable» en vez de «Titular» para quien tiene asignado un objeto (`owner`), porque «Titular» quedó para el titular de datos de la Ley 21.719; «Mostrar todo» con minúscula. En `es.json` (v4.3.5-at.5, tramo 5): 427 textos del resto de lo que ve un usuario normal: comentarios, compromisos, mediciones técnicas, plan de control, campañas, gráfico de relaciones, carga masiva de evidencias, modelos de amenazas, análisis de impacto, exportaciones de hallazgos e incidentes, y las descripciones de los módulos en la configuración. En `es.json` (v4.3.5-at.5, tramo 6): 616 avisos, correos y mensajes: nombres de las plantillas de correo, títulos de los avisos dentro de la aplicación, errores, botones de agregar/modificar/eliminar/ver por tipo de objeto, alertas de Rayos X, recorridos, editor de matrices, carta Gantt, evaluaciones de impacto y solicitudes. |
| `frontend/src/routes/(authentication)/login/+page.svelte` | Pie del ingreso (at.4): «AT-GRCA usa CISO Assistant Community, de intuitem, con licencia AGPL-3.0» y enlace al código fuente de este repositorio. |
| `frontend/src/lib/components/SideBar/SideBarFooter.svelte` | «Acerca de AT-GRCA» muestra producto, base (CISO Assistant Community, AGPL-3.0) y enlace al código fuente (at.4). |
| `frontend/src/routes/(app)/(internal)/libraries/+page.svelte` | Catálogo → Bibliotecas abre filtrada en español y ordenada con las cargadas primero (`-is_loaded,urn`): así salen primero las de AT-GRCA y después las traducidas; quitando el filtro se ven todas (at.5 y at.6). |
| `frontend/src/routes/(app)/(internal)/presets/+page.svelte` | La pantalla Recorridos abre filtrada en Chile (región «cl») cuando hay recorridos chilenos, y muestra la bandera de Chile en el filtro; «Mostrar todo» sigue mostrando los demás (v4.3.5-at.4). |
| `frontend/src/routes/(authentication)/first-connexion/+page.svelte` | Sin los puntos que se agregaban al saludo (at.4). |
| `frontend/src/routes/(app)/+layout.svelte`, `(authentication)/login/+page.svelte`, `quantitative-risk-studies/[id=uuid]/executive-summary/+page.svelte` | El título de la pestaña dice «AT-GRCA» (at.3). |
| `frontend/src/lib/components/ChatWidget/ChatWidget.svelte` | El asistente de IA se presenta como «AT-GRCA» (at.3). |
| `frontend/src/routes/(authentication)/login/FormCard.svelte` | El botón de ingreso con SSO es azul lleno, el más visible (at.3). |
| `frontend/src/routes/(app)/(internal)/analytics/SummaryBriefing.svelte` | El resumen de inicio usa el color primario en vez de morados fijos (at.3). |
| `frontend/src/lib/utils/schemas.ts`, `frontend/src/lib/components/Forms/ModelForm/GeneralSettingForm.svelte` | Agrega el peso chileno (`CLP`) a las monedas de la configuración financiera y de los costos de los controles (v4.3.5-at.5). El servidor ya lo acepta: guarda la moneda como texto y lo muestra como «CLP 1.500K». |
| `frontend/src/routes/(authentication)/login/+page.svelte`, `frontend/src/lib/components/SideBar/SideBarFooter.svelte` | La pantalla de ingreso muestra la firma «Athanor Tech · Tecnología, seguridad e IA hechas en LATAM» y, al final, el enlace «Código fuente» (decisión del dueño del 14-12-2026). El crédito a CISO Assistant y el enlace «Código fuente» están también en el menú de usuario, en una sección «Acerca de AT-GRCA» visible para todos (también terceros); el enlace apunta a las versiones publicadas (`/releases`), donde cada etiqueta `vX.Y.Z-at.N` tiene el código exacto de la imagen que corre, como pide la AGPL-3.0 (sección 13). La ventana «Acerca de» indica además que el servidor es CISO Assistant de intuitem sin cambios (v4.3.5-at.6). Textos nuevos: `atgrcaTagline` y `atgrcaAboutTitle` en `es.json` y `en.json`. |
| `.github/workflows/at-grca-frontend.yml` (nuevo) | Arma la imagen `ghcr.io/athanortech/at-grca-ca-frontend` para amd64 y arm64. |
| `.github/workflows/at-grca-vista-previa.yml` (nuevo) | Levanta CISO Assistant con esa imagen dentro de GitHub y saca capturas para revisar cómo se ve. |
| `ATHANOR.md` (este archivo) | Explicación de los cambios. |

Las demás acciones de GitHub (`.github/workflows/`) vienen de intuitem y están **desactivadas** en este repositorio.

## Actualización mensual

1. `git fetch intuitem --tags` y `git merge vX.Y.Z` (la versión nueva de intuitem) en `main`.
2. Resolver los choques si los hay: solo pueden estar en los archivos de la tabla.
3. Desactivar las acciones nuevas que haya traído intuitem (`gh workflow list`, `gh workflow disable`).
4. Etiquetar `vX.Y.Z-at.1` y subir la etiqueta: GitHub arma la imagen.
5. En la instalación de AT-GRCA, cambiar la versión del frontend y la del backend a la misma `vX.Y.Z`.
