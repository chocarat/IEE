# IEE · Toma de datos

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para tomar datos in situ del Informe de Evaluación del Edificio y generar un Word de apoyo para el volcado en el programa del Ministerio.

**Abrir la app:** https://chocarat.github.io/IEE/index.html

## Qué hace
- Recoge la ficha del edificio: identificación, titular, características, urbanismo, documentación, huecos de fachada e información constructiva.
- Registra la inspección en hojas, una por zona común o elemento privativo, con observaciones y fotos.
- Permite marcar las fotos (mano alzada, flecha, círculo, recuadro) y hacer ráfagas de fotos.
- Genera un Word con la ficha, la distribución, la información constructiva, las fotografías, el registro de la inspección y un resumen estadístico.
- Muestra una vista previa en pantalla del documento antes de generar el Word.
- Funciona sin conexión una vez instalada. Solo la generación del Word y la vista previa necesitan internet, para cargar las librerías.
- Sincroniza con una carpeta (OneDrive) para trabajar entre móvil y ordenador.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Es independiente del resto de apps de la suite, aunque comparten dominio.

### Edificio y hojas de inspección
Un **IEE** reúne los datos del edificio. Cada visita se registra en **hojas de inspección**: una por zona común (portal, escalera, cubierta, ascensor, fachada…) o por elemento privativo (vivienda, local, trastero, oficina, garaje). Las hojas guardan su fecha, así que una inspección de varios días queda registrada. La app cuenta sola los privativos inspeccionados por tipo y los compara con la distribución del edificio.

En las hojas de vivienda se anotan estado, suelo, carpintería, vidrio, persianas, ACS, calefacción, aire acondicionado y potencias (para el CEE). Las zonas comunes con envolvente (fachada, cubierta, azotea, medianería) recogen el aislamiento, y el ascensor sus medidas.

### Información constructiva
Tarjeta de la ficha del edificio para la descripción normalizada de los sistemas constructivos (cimentación y estructura, cerramientos y cubiertas, instalaciones). Se rellena antes, durante o después de la visita, con listas y casillas que admiten texto libre. En el Word solo sale lo rellenado.

### Huecos de fachada y aire acondicionado
Los huecos se anotan por fachada (tipo, medidas, marco, vidrio y persiana) y la app calcula la superficie por fachada y orientación. Además se anota el número de aparatos de aire acondicionado vistos en cada fachada.

### Resumen estadístico
Al final del Word se añade un resumen calculado con las hojas de elementos privativos: porcentaje inspeccionado sobre el total del edificio, viviendas por tipo de ACS, con aire acondicionado y por tipo de calefacción. Cada tabla incluye una estimación para el conjunto del edificio. Las viviendas no accesibles o no habitadas no se computan. Es una extrapolación orientativa, solo a efectos estadísticos.

### Vista previa
El botón **Vista previa** genera el Word y lo muestra en pantalla, a ancho completo y con zoom, sin guardar ni descargar nada. Desde la vista previa se puede cerrar o generar el Word. Es una representación aproximada: el aspecto exacto es el del archivo .docx abierto en Word.

### Carga ligera
La lista de IEE es solo un índice. Los datos completos de cada IEE se cargan al abrirlo y se guardan por separado. Así la app arranca rápido aunque haya muchas hojas con fotos.

### Fotos
Las fotos se reducen para que la app y el Word no pesen demasiado. Con una carpeta de guardado elegida, los originales a resolución completa se guardan en `Fotos`, con una subcarpeta por expediente. Las fotos de una ráfaga que no se asignan a ninguna hoja se descartan de la app al cerrarla, pero los originales permanecen en la carpeta.

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive. La app escribe en ella:
- Los Word generados (`IEE_expediente.docx`), opcionalmente en una subcarpeta por expediente.
- Los originales de las fotos.
- La copia automática (`iee-autocopia.json`).
- La carpeta `Intercambio`, con un JSON por IEE.

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de IEE | Recuperar la estructura |
| Exportar JSON | Copia completa, con todos los IEE, hojas y fotos | Copia de seguridad total |
| Intercambio | Un JSON por IEE (`iee-….json`) | Pasar el trabajo entre dispositivos |

### Trabajar en varios dispositivos
La ficha del edificio se rellena cómodamente en el ordenador y la inspección se hace en el móvil. Con **Sincronizar con la carpeta**, la app lee los JSON de `Intercambio` y trae los IEE nuevos o actualizados. El servicio de sincronización de archivos (OneDrive, FolderSync) mueve los JSON entre dispositivos.

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil).

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `guia.pdf` | Guía de uso (botón ? de la app) |

## Historial de versiones
### v2.4
- Información constructiva en la ficha del edificio (cimentación y estructura, cerramientos y cubiertas, instalaciones), con sección propia en el Word.
- Número de aparatos de aire acondicionado vistos por fachada.
- Calefacción en la hoja de vivienda.
- Resumen estadístico al final del Word: porcentaje inspeccionado, viviendas por tipo de ACS, con aire acondicionado y por tipo de calefacción, con estimación para el edificio.
- Guía de uso actualizada.

### v2.3
- Vista previa en pantalla del documento antes de generar el Word (botones «Vista previa» junto a «Generar Word»).

### v2.1 y v2.2
- Sin documentar.

### v2.0
- Registro y ajustes ligeros.
- Datos de cada IEE cargados al abrirlo y guardados por separado.
- Intercambio con un JSON por IEE.
- Fotos no asignadas a hojas descartadas al cerrar la ráfaga (los originales quedan en la carpeta).

### v1.x
- Versiones iniciales (sin documentar).

## Autor y licencia
© 2026 Javier Peña Alcalde. Licencia MIT.
Usa [docx](https://github.com/dolanmiu/docx) (MIT) para generar el Word y [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) (Apache-2.0) para la vista previa.
