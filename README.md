# Herramientas — descargas

Ejecutables listos para usar en Windows (no requieren instalación ni permisos de administrador: se descarga el `.exe` y se abre) y la app de Fe de Vida para tablets Android.

| Herramienta | Descargar la última versión | Todas las versiones |
|---|---|---|
| **Tiempo de trámite — Largo plazo (IVM)**<br>Reemplaza el libro «TIEMPO DE TRAMITE DE LARGO PLAZO». | [⬇ TiempoTramite.exe](https://github.com/bosc12/herramientas/releases/download/TiempoTramite-ultima/TiempoTramite.exe) | [Versiones](https://github.com/bosc12/herramientas/releases?q=TiempoTramite&expanded=true) |
| **Pensionados fallecidos — Pagos de más**<br>Reemplaza los libros de «CUENTAS POR COBRAR PAGO DE PENSIONES». Cruza el listado de defunciones del Tribunal Electoral con la planilla, calcula los pagos de más por quincena y registra las retenciones. Muestra el tipo de cobro y el banco de cada caso (también de los libros históricos, en todas las PCs), con filtro y gráficos por banco. En Retenciones la tabla se ordena y filtra por columna. Tablero con promedio de días de retraso y filtro por rango de años. Lee la planilla nueva en Excel o en texto (.txt). Registra los montos recuperados por Cuentas por Cobrar (a mano o desde los informes de Cuentas por Cobrar de 2024 y 2026) y muestra el real pagado de más y el % recuperado. Varias personas trabajan sobre la misma base central. | [⬇ PensionadosFallecidos.exe](https://github.com/bosc12/herramientas/releases/download/PensionadosFallecidos-ultima/PensionadosFallecidos.exe) | [Versiones](https://github.com/bosc12/herramientas/releases?q=PensionadosFallecidos&expanded=true) |
| **Control de Horas Extras — Prestaciones Económicas**<br>Reemplaza la «Plantilla_Envio_Departamentos» y la «HERRAMIENTA HORAS EXTRAS DEPTOS». Cada jefe o encargado registra las horas extras (fuerzas de tarea) de su equipo: cantidad, actividad y horario, en una grilla tipo Excel o subiendo su planilla. Panel con gráficos, desempeño por funcionario e historial de cargas con el Excel original. Entrada con el usuario de red; cada uno ve solo su departamento o sección. | [⬇ HorasExtras.exe](https://github.com/bosc12/herramientas/releases/download/HorasExtras-ultima/HorasExtras.exe) | [Versiones](https://github.com/bosc12/herramientas/releases?q=Horas+Extras&expanded=true) |
| **Control de expedientes (DENPE)**<br>Carga la descarga del mainframe de cualquier departamento (o el libro «CUADRO FINAL - FONDO COMPLEMENTARIO 861»). Quién tiene cada expediente, tiempos y cuellos de botella. | [⬇ ControlExpedientes.exe](https://github.com/bosc12/herramientas/releases/download/ControlExpedientes-ultima/ControlExpedientes.exe) | [Versiones](https://github.com/bosc12/herramientas/releases?q=ControlExpedientes&expanded=true) |
| **Calculadora de prestaciones e incrementos excesivos**<br>Reemplaza el libro 100152.xlsm. Requiere activación BOSG (la primera vez muestra el código de la PC para enviarlo por WhatsApp). | [⬇ RevisionIncrementos.exe](https://github.com/bosc12/herramientas/releases/download/CalculoPension-ultima/RevisionIncrementos.exe) | [Versiones](https://github.com/bosc12/herramientas/releases?q=CalculoPension&expanded=true) |
| **Fe de Vida (tablets Android)**<br>App de captura de la fe de vida de jubilados y pensionados. Necesita el servidor Fe de Vida en la PC de campo. | [⬇ FeDeVida.apk](https://github.com/bosc12/herramientas/releases/download/FeDeVida-ultima/FeDeVida.apk) | [Versiones](https://github.com/bosc12/herramientas/releases?q=FeDeVida&expanded=true) |
| **Inventario de expedientes (tablets Android)**<br>App para contar los expedientes en los puestos y anaqueles y compararlos con los cortes de Control de expedientes. Necesita el servidor del inventario en la PC maestra. Se actualiza sola. | [⬇ InventarioExpedientes.apk](https://github.com/bosc12/herramientas/releases/download/InventarioApp-ultima/InventarioExpedientes.apk) | [Versiones](https://github.com/bosc12/herramientas/releases?q=InventarioApp&expanded=true) |

Los enlaces de **Descargar la última versión** no cambian: siempre bajan la versión más reciente.

## Primera vez
1. Descargue el `.exe` y guárdelo en una carpeta propia, por ejemplo `Documentos\Herramientas`.
2. Haga doble clic para abrirlo.
3. Windows puede mostrar **«Windows protegió su PC»**, porque el programa no está firmado digitalmente. Se abre con **Más información → Ejecutar de todas formas**. Esto solo pasa la primera vez.

## Fe de Vida en la tablet
1. Desde la tablet, abra el enlace **⬇ FeDeVida.apk** y descárguelo.
2. Ábralo desde la notificación de descarga o desde **Archivos → Descargas**.
3. Android puede pedir permiso para **instalar apps de origen desconocido**: permítalo para el navegador o la app de archivos y vuelva atrás para instalar.
4. Para actualizar, instale el APK nuevo encima del anterior: la vinculación con el servidor y los usuarios se conservan.

## Inventario de expedientes en la tablet
1. Desde la tablet, abra el enlace **⬇ InventarioExpedientes.apk**, descárguelo e instálelo (igual que Fe de Vida).
2. En **Ajustes → Apps → Inventario**, active **Instalar apps desconocidas**. Con eso la app se actualiza sola desde aquí, sin reinstalar ni volver a vincular.

## Actualizar a una versión nueva (Windows)
La *Calculadora de prestaciones* (desde la v2.9) avisa sola cuando hay una versión nueva y se actualiza con un clic: no hace falta seguir estos pasos.

1. Cierre el programa. En *Tiempo de trámite*, *Control de expedientes*, *Pensionados fallecidos* y *Control de Horas Extras* se usa el botón **Cerrar sistema** (*Horas Extras* se actualiza solo: guarda los datos en el servidor central).
2. *(Recomendado)*: descargue un respaldo (*Tiempo de trámite*: **Respaldo y compartir → Descargar base**; *Pensionados fallecidos*: **Respaldo → Descargar base**; *Control de expedientes*: **Respaldo → Descargar respaldo**).
3. Descargue el `.exe` nuevo y reemplace el anterior.
4. Ábralo. Los datos se conservan, porque se guardan aparte del programa, en la carpeta del usuario.

---
Desarrollado por BOSG. Uso interno. Los resultados son de apoyo técnico y deben validarse antes de usarse en trámites oficiales.
