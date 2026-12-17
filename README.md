# IEE · Toma de datos

PWA para tomar datos in situ del Informe de Evaluación del Edificio y generar un Word de apoyo para el volcado en el programa del Ministerio.

**Abrir la app:** https://chocarat.github.io/IEE/index.html

## Qué hace
- Recoge la ficha del edificio: identificación, titular, características, urbanismo y documentación.
- Registra la inspección en hojas, una por zona común o elemento privativo, con observaciones y fotos.
- Permite marcar las fotos (mano alzada, flecha, círculo, recuadro) y hacer ráfagas de fotos.
- Genera un Word con la ficha, la distribución, las fotografías y el registro de la inspección.
- Muestra una vista previa en pantalla del documento antes de generar el Word.
- Funciona sin conexión una vez instalada. Solo la generación del Word y la vista previa necesitan internet, para cargar las librerías.
- Sincroniza con una carpeta (OneDrive) para trabajar entre móvil y ordenador.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Es independiente del resto de apps de la suite, aunque comparten dominio.

### Edificio y hojas de inspección
Un **IEE** reúne los datos del edificio. Cada visita se registra en **hojas de inspección**: una por zona común (portal, escalera, cubierta, ascensor, fachada…) o por elemento privativo (vivienda, local, trastero, oficina, garaje). Las hojas guardan su fecha, así que una inspección de varios días queda registrada. La app cuenta sola los privativos inspeccionados por tipo y los compara con la distribución del edificio.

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
