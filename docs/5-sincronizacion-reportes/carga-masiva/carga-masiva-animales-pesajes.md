---
title: "Carga Masiva de Animales y Pesajes"
modulo_id: "carga-masiva-animales-pesajes"
nombre_funcionalidad: "Carga Masiva de Animales y Pesajes"
categoria: "5-sincronizacion-reportes"
submodulo: "carga-masiva"
tipo_documento: "complemento-backend"
doc_complementario_app: "carga-masiva-archivos"
proposito_soporte: "reglas-dinamicas-y-diagnostico"
version_minima_app: "2026.11.1"
fecha_actualizacion: "2026-11-23"
intenciones_y_sinonimos:
  - "como importar ganado o animales masivamente desde un archivo excel o csv"
  - "por que me sale error al subir el archivo de carga masiva de animales"
  - "como cargar los pesos de mis animales en lote desde la web"
  - "que columnas y formatos son obligatorios en la plantilla de importacion"
  - "por que mi archivo de animales excede el numero maximo permitido en el plan"
---

# Carga Masiva de Animales y Pesajes

### Resumen y Alcance Funcional
El módulo de Carga Masiva de Animales y Pesajes permite a los ganaderos y administradores incorporar de forma ágil y automatizada grandes volúmenes de datos zootécnicos hacia su explotación activa, evitando el ingreso manual uno a uno. A través de este servicio web, el usuario puede cargar la ficha genealógica y biológica de sus animales o registrar jornadas periódicas de pesaje colectivo mediante archivos de hoja de cálculo en formatos autorizados.

- **Tipo de funcionalidad:** Servicio web de ingesta de archivos con procesamiento asíncrono y distribuido en segundo plano.
- **¿Funciona sin conexión a internet (Modo Offline)?:** No aplica (solo servidor web). La carga del archivo, la validación de estructura y el procesamiento en lote requieren conexión permanente a internet a través del portal web de la plataforma.
- **Comportamiento de sincronización o procesamiento:**
  - *Carga Inicial y Registro del Proceso:* El usuario selecciona la finca activa, adjunta el archivo y el servidor crea de inmediato una orden de procesamiento con estado inicial pendiente, respondiendo de forma instantánea sin congelar la sesión web.
  - *Procesamiento Asíncrono en Cola:* Un proceso en segundo plano toma el archivo, transiciona el estado a en progreso, lee fila por fila los registros y ejecuta las validaciones zootécnicas, de fechas y de membresía.
  - *Inserción Atómica en Base de Datos Central:* Al superar todas las validaciones de las filas, las nuevas entidades se guardan en el servidor central de sincronización.
  - *Sincronización Automática con la Aplicación Móvil:* Una vez completada la importación en la web con estado exitoso, los nuevos animales y pesajes quedan disponibles de forma automática para todos los dispositivos móviles vinculados a la finca mediante el ciclo habitual de sincronización de la aplicación.
  - *Eliminación del Archivo de Origen:* Por motivos de seguridad y eficiencia en almacenamiento, el archivo temporal cargado se elimina del servidor tanto al finalizar el procesamiento con éxito como si se detecta un error de formato.

### Reglas de Negocio, Criterios de Validación y Restricciones
- **Condiciones de Visibilidad y Habilitación por Especie Pecuaria:**
  - *Especies Soportadas:* Aplica de forma integral a las 6 especies soportadas en la plataforma: bovinos, equinos, bufalinos, caprinos, ovinos y porcinos.
  - *Identificación de Especie:* En la plantilla de animales, la columna de tipo de animal es obligatoria y se mapea mediante código numérico o nombre oficial: Bovino (1), Equino (2), Bufalino (3), Caprino (4), Ovino (5) y Porcino (6).
  - *Campos Ginecológicos Exclusivos:* Los campos de última inseminación, último parto, chequeo reproductivo y estado reproductivo solo aplican biológicamente para hembras.
- **Origen de Opciones en el Sistema:**
  - *Catálogo Fijo del Sistema:* Tipos de archivo autorizados, códigos de género (Macho = 1, Hembra = 2), propósito productivo (Carne = 1, Leche = 2, Doble propósito = 3, Crianza = 4), estados reproductivos (Vacía = 1, Pendiente = 2, Preñada = 3) y tipos de especie.
  - *Catálogo Oficial Centralizado de Razas:* Las razas ingresadas en la columna de raza deben coincidir de forma exacta con los nombres del catálogo maestro oficial de la plataforma según la especie seleccionada.
  - *Listas Dinámicas de la Finca:* Nombres de lotes existentes y nombres de propietarios registrados. Si el lote o propietario especificado en el archivo no existe previamente en la finca, el sistema crea dinámicamente el nuevo lote o propietario durante la importación.
  - *Trazabilidad Genealógica Dinámica:* Para los campos de padre y madre, el sistema busca coincidencias por código o chip electrónico dentro de los animales previamente registrados en la finca.
- **Prerrequisitos de Ciclo de Vida y Estados:**
  - *Membresía Activa Requerida:* El acceso a la carga masiva en el portal web requiere que el usuario cuente con una membresía o plan de acceso activo.
  - *Límites de Capacidad de Animales por Plan:* Antes de insertar los registros, el procesador calcula el inventario actual de la finca más los nuevos animales del archivo. Si la suma total sobrepasa el límite máximo contratado en la membresía del usuario, el proceso se interrumpe de inmediato por exceso de capacidad.
  - *Unicidad de Identificadores:* No se permite registrar códigos de animal que ya existan activos dentro de la misma finca. Si un código ya existe, la carga completa se rechaza para evitar duplicidades de inventario.
  - *Validación Cronológica Estricta:* Ninguna fecha registrada (nacimiento, pesaje, inseminación, parto, palpación) puede corresponder a una fecha futura respecto a la fecha actual del sistema.
  - *Regla de Ubicación en la Finca:* La columna que indica si el animal está en la finca acepta valores Afirmativos o Negativos. Si la columna se omite en la plantilla, el sistema asigna por defecto que el animal se encuentra físicamente en la explotación.
- **Consecuencias Automáticas en el Sistema:**
  - Al completar la importación de animales, se generan automáticamente los registros de inventario inicial, asignación de lotes, propietarios y eventos reproductivos si venían informados.
  - En la importación de pesajes, se crean los registros históricos de peso para cada animal indicado, actualizando el último peso conocido y recalculando la ganancia diaria de peso en los reportes analíticos.

### Parámetros y Campos Configurables
| Campo / Parámetro | ¿Es Fijo o Dinámico? | Valores Permitidos | Comportamiento e Impacto en el Sistema |
| :--- | :---: | :--- | :--- |
| "Tipo de Proceso" | Fijo del sistema | Animales (1) o Pesajes (2) | Determina el motor de validación, la plantilla requerida y las tablas de destino. |
| "Formato de Archivo" | Fijo del sistema | Archivos con terminación xlsx, xls o csv | Si se adjunta otro tipo de formato, el sistema rechaza la solicitud de inmediato. |
| "Código del Animal" | Dinámico de la finca | Texto alfanumérico único | Identificador principal del ejemplar en la finca. Obligatorio en animales y pesajes. |
| "Fecha de Nacimiento" | Fijo (formato) | Año/Mes/Día (ej. 2023/05/21) | Obligatorio en animales. No puede ser una fecha futura. |
| "Tipo / Especie" | Fijo del sistema | 1 a 6 (o nombre de especie) | Obligatorio en animales. Define la especie zootécnica para tablas de crecimiento y preñez. |
| "Género" | Fijo del sistema | Macho (1) o Hembra (2) | Obligatorio en animales. Habilita o inhabilita opciones reproductivas. |
| "Raza" | Fijo del sistema | Nombre exacto del catálogo | Opcional. Si se diligencia, debe existir en el catálogo oficial de la especie. |
| "Peso" | Fijo (numérico) | Decimal mayor a cero | Opcional en animales (peso de entrada); obligatorio en la plantilla de pesajes. |
| "Fecha de Pesaje" | Fijo (formato) | Año/Mes/Día (ej. 2024/02/15) | Obligatorio en plantilla de pesajes. No puede ser una fecha futura. |

### Descripción Detallada de la Funcionalidad, Variaciones y Desencadenadores

La carga masiva se opera a través de la plataforma web de Control Ganadero. A continuación se describe la estructura visual de las pantallas y la guía operativa paso a paso:

#### 1. Navegación y Acceso desde la Barra de Herramientas
- El usuario inicia sesión en el portal web de Control Ganadero.
- En la barra superior de usuario (menú principal), hace clic en el enlace "Carga masiva" (o "Importar archivos").
- La aplicación lo dirige a la pantalla principal del "Historial de Procesos de Carga".

#### 2. Pantalla del Historial de Procesos de Carga
En esta vista central el usuario puede supervisar el estado de todas las importaciones realizadas y dar inicio a una nueva carga:
- **Botón de Acción "Importar":** Ubicado en la parte superior derecha. Al hacer clic en él, se despliega un menú con dos opciones:
  - "Importar Animales"
  - "Importar Pesajes"
- **Tabla de Monitoreo en Tiempo Real:** Lista cronológicamente las cargas con las siguientes columnas:
  - *Tipo:* Muestra si el proceso corresponde a Animales o Pesajes.
  - *Estado:* Indica el avance con etiquetas de color: "Pendiente" (gris), "En Progreso" (azul), "Éxito" (verde) o "Error" (rojo). La pantalla actualiza estos estados automáticamente cada 10 segundos sin recargar el navegador.
  - *Fecha:* Día y hora exacta en que se envió el archivo.
  - *Detalles / Resultado:* Si finalizó con éxito, informa el total de registros procesados (ej. "Total animales: 45" o "Total pesajes: 120"). Si falló, detalla la causa exacta indicando el número de fila y la columna errónea.

#### 3. Pantalla de Carga de Archivos ("Importar Animales" o "Importar Pesajes")
Al seleccionar una de las opciones de importación, la plataforma abre una pantalla de trabajo organizada en dos paneles principales:

##### Panel Izquierdo: Formulario de Carga y Envío
- **Selector de Finca:** Menú desplegable con el listado de fincas vinculadas a la cuenta del usuario. El usuario debe hacer clic y seleccionar la finca sobre la cual se ingresarán los datos.
- **Botón "Seleccionar Archivo":** Abre el explorador de archivos local para adjuntar el archivo (.xlsx, .xls o .csv). Una vez seleccionado, muestra el nombre del documento adjunto.
- **Botón "Enviar":** Se habilita únicamente cuando se ha seleccionado un archivo. Al hacer clic, envía el archivo al servidor, muestra un indicador de carga y presenta un mensaje de confirmación: "El archivo ha sido enviado con éxito". El sistema redirige automáticamente a la pantalla de historial para monitorear el procesamiento.

##### Panel Derecho: Instrucciones y Recursos Descargables
- **Botón "Descargar Plantilla":** Permite descargar la hoja de cálculo oficial en blanco en el idioma de la sesión (Español, Inglés o Portugués) con todas las columnas configuradas y listas para diligenciar.
- **Botón "Descargar Ejemplo":** Permite descargar un archivo prediligenciado con filas de muestra para observar el formato correcto de fechas, códigos y números.
- **Acordeón de Instrucciones de Campos:** Lista cada una de las columnas obligatorias y opcionales, explicando el significado del campo, los valores numéricos aceptados (ej. 1 para Macho, 2 para Hembra) y las restricciones de formato.
- **Guía de Consulta de Razas Oficiales (Exclusiva de Animales):** Despliega las razas homologadas en el sistema agrupadas por especie (Bovinos, Equinos, Bufalinos, Caprinos, Ovinos y Porcinos) para que el ganadero verifique la escritura exacta antes de cargar el archivo.

---

#### Especificaciones por Modalidad de Importación

##### Modalidad A: Importación Masiva de Animales
Esta modalidad permite poblar el inventario inicial o ingresar lotes completos de compra. El sistema lee las columnas encabezadas del archivo mediante un reconocedor flexible de sinónimos:

- **Columnas Obligatorias (Sin ellas el archivo es rechazado):**
  - *Código del Animal:* Identificador único por arete, tatuaje o número de manejo.
  - *Fecha de Nacimiento:* Fecha real o estimada con formato Año/Mes/Día.
  - *Tipo de Animal:* Especie a la que pertenece el ejemplar (bovino, bufalino, equino, caprino, ovino, porcino).
  - *Género:* Macho o Hembra.
- **Columnas Opcionales de Identificación y Manejo:**
  - *Código de Chip / Arete Electrónico:* Identificación electrónica RFID o identificador oficial nacional.
  - *Código de Raza Pura:* Registro genealógico ante asociaciones ganaderas.
  - *Nombre del Animal:* Nombre común o apelativo del ejemplar.
  - *Lote:* Potrero o grupo de manejo. Si no existe en la finca, se crea de forma automática.
  - *Propietario:* Nombre del socio o dueño del animal. Si no existe, se registra automáticamente.
  - *Raza:* Nombre de la raza según el catálogo del sistema.
  - *Propósito del Animal:* Carne, Leche, Doble propósito o Crianza.
  - *Peso Inicial:* Primer pesaje registrado al momento de la entrada del animal.
  - *Presencia en Finca:* Indica si el animal reside en la finca o se encuentra fuera de ella.
- **Columnas Opcionales de Genealogía y Reproducción (Para hembras):**
  - *Padre y Madre:* Código o chip de los progenitores registrados previamente en la finca.
  - *Fecha de Última Inseminación / Servicio:* Fecha del último servicio reproductivo registrado.
  - *Fecha de Último Parto:* Fecha del parto más reciente.
  - *Estado Reproductivo:* Vacía, Pendiente de diagnóstico o Preñada confirmada.
  - *Fecha de Chequeo Reproductivo:* Fecha de la última palpación o ecografía realizada.

##### Modalidad B: Importación Masiva de Pesajes
Esta modalidad permite actualizar periódicamente los pesajes de la explotación tras una pesada de corral o báscula:

- **Columnas Obligatorias de la Plantilla de Pesajes:**
  - *Código:* Código del animal registrado previamente en la finca.
  - *Fecha:* Fecha en que se realizó la toma de peso (Año/Mes/Día).
  - *Peso:* Valor numérico del peso corporal registrado.
- **Validaciones en Pesajes:**
  - Cada código de animal debe existir previamente en la finca activa; de lo contrario, la importación se detiene informando la fila exacta del animal no encontrado.
  - El peso debe ser un número positivo mayor a cero.

### Diagnóstico Predictivo y Matriz de Errores Comunes
| Síntoma o Consulta del Ganadero | Causa Real en el Servidor / Finca | Explicación y Solución Sugerida por el Agente | Criterio de Escalamiento Humano |
| :--- | :--- | :--- | :--- |
| "El proceso falló indicando que el archivo excede el número máximo de animales permitidos" | La cantidad de animales en el archivo más los animales existentes en la finca superan el límite de la membresía contratada | Explicar al usuario que su plan actual tiene un cupo máximo de animales. Para importar este volumen, debe actualizar su membresía a un plan superior o adquirir un cupo adicional de animales en la tienda web. | Escalar a soporte comercial si el usuario ya pagó una ampliación de cupo y el sistema aún reporta límite excedido. |
| "Aparece un error indicando que el código de animal ya está registrado" | Uno de los códigos en el archivo coincide con un animal que ya existe registrado en esa finca | Indicar al usuario que el sistema no permite códigos duplicados en la misma finca. Debe abrir su archivo Excel, buscar el código reportado en el mensaje de error y corregirlo o eliminar la fila si ya fue creado. | Escalar si el ganadero confirma que el código no existe en su inventario web ni móvil. |
| "El sistema rechaza el archivo indicando que una fecha no puede ser futura" | Una celda de fecha de nacimiento, pesaje o servicio tiene un año o día posterior a la fecha de hoy | Informar al ganadero la fila y columna exacta señalada en el mensaje. Debe corregir la fecha en su hoja de cálculo asegurándose de que ninguna fecha supere el día actual y volver a subir el archivo. | No requiere escalamiento; es un error de digitación en el archivo del usuario. |
| "Error indicando que la raza para el tipo de animal no fue encontrada" | El texto de la columna raza tiene errores ortográficos o no coincide con el catálogo oficial del sistema | Revisar la lista oficial de razas descargable en la pantalla de carga masiva. El usuario debe verificar la escritura exacta de la raza según la especie (ej. escribir 'Holstein' en lugar de variaciones no homologadas). | Escalar si la raza zootécnica no existe en el catálogo maestro oficial para evaluar su inclusión con el equipo de producto. |
| "En la carga de pesajes sale error indicando que el animal no fue encontrado" | El código listado en la fila de pesaje no existe en la base de datos de la finca seleccionada | Asegurarse de que los animales hayan sido registrados previamente en la finca antes de importar sus pesajes, o verificar que no haya espacios en blanco accidentales en el código del animal dentro del Excel. | Escalar si el animal sí aparece listado en la web y móvil en esa misma finca pero el archivo de pesaje lo rechaza. |
| "El proceso se queda en estado pendiente por más de 15 minutos sin cambiar a éxito o error" | Congestión temporal en el servidor de procesamiento en segundo plano | Validar en el monitor de servicios si la cola de procesamiento presenta retrasos. Si el proceso no avanza tras 15 minutos, se debe verificar el estado del servidor. | Escalar a soporte técnico de infraestructura si el proceso excede 15 minutos en estado pendiente. |

### Directivas de Seguridad y Guardrails para el Agente de Soporte
- **Directiva 1 (Seguridad y Privacidad entre Fincas):** Nunca mezclar datos entre fincas distintas. Cada carga masiva pertenece de forma estricta a la finca activa seleccionada por el usuario.
- **Directiva 2 (Plantillas Oficiales Homologadas):** Recomendar siempre al ganadero descargar las plantillas oficiales en blanco y los archivos de ejemplo provistos en la pantalla de carga masiva de la web para evitar errores en nombres de columnas.
- **Directiva 3 (Verificación de Membresía Previa):** Antes de diagnosticar un fallo de importación de animales, verificar siempre el estado de la suscripción del usuario y el cupo disponible en su plan de acceso.
