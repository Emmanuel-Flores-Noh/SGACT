# Manual de Usuario: Sistema de Gestión y Automatización de Constancias (SGACT)

**Institución:** Facultad de Matemáticas — Universidad Autónoma de Yucatán (UADY)  
**Sistema:** Sistema de Gestión y Automatización de Constancias (SGACT)  
**Versión:** 1.0  
**Audiencia:** Alumnos y Revisores (personal académico y administrativo)

---

## 1. Introducción

El **Sistema de Gestión y Automatización de Constancias (SGACT)** es un portal web diseñado para digitalizar y agilizar la solicitud, el pago, la revisión, la firma digital y la descarga de constancias oficiales de la Facultad de Matemáticas de la UADY.

Este manual describe, paso a paso, cómo utilizar cada módulo del sistema según el rol del usuario autenticado.

### 1.1 Requisitos mínimos de uso

Para operar SGACT correctamente se requiere:

* Un navegador web moderno y actualizado (Google Chrome, Microsoft Edge, Mozilla Firefox o Safari).
* Conexión a la red donde se encuentre desplegado el portal (en entorno local de desarrollo: `http://localhost:5173`).
* Cookies habilitadas en el navegador (necesarias para conservar la sesión activa).
* Credenciales institucionales registradas en el sistema (correo electrónico y contraseña).

---

## 2. Roles de Usuario y Estados de un Trámite

### 2.1 Roles disponibles

| Rol | Descripción | Secciones habilitadas |
| :--- | :--- | :--- |
| **Alumno** | Estudiante inscrito en la Facultad de Matemáticas que solicita trámites, realiza pagos y descarga sus constancias firmadas. | **Catálogo**, **Pasarela de pago** y **Historial** (Panel de seguimiento). |
| **Revisor** | Personal académico o administrativo encargado de revisar peticiones pagadas, estampar su firma digital y consultar el historial general. | **Bandeja** (Peticiones pendientes), **Atención y firma de trámite** e **Historial** (Historial general). |

### 2.2 Ciclo de vida y estados de un trámite

![Ciclo de vida de una constancia en SGACT](../docs_out/DiagramaFlujoTramite.svg)

Cada solicitud atraviesa cuatro estados claramente identificados mediante etiquetas de estado (*badges*) en el sistema:

| Estado | Significado | Acción disponible para el Alumno |
| :--- | :--- | :--- |
| **En confirmación de pago** | La solicitud fue registrada en la pasarela y el pago está pendiente de confirmación. | Esperar confirmación; descarga deshabilitada. |
| **En trámite** | El pago fue confirmado y la solicitud se encuentra en la bandeja del Revisor para validación y firma. | Esperar firma del revisor; descarga deshabilitada. |
| **Finalizado** | El Revisor aprobó y estampó su firma digital en la constancia oficial. | Botón **Descargar PDF** habilitado. |
| **Archivado** | Han transcurrido **6 meses** desde la emisión de la constancia (fin de vigencia). | El documento ya no está disponible para descarga. |

---

## 3. Acceso al Sistema (Inicio y Cierre de Sesión)

### 3.1 Iniciar sesión

1. Abra el navegador e ingrese a la dirección del portal (por defecto `http://localhost:5173`).
2. En la pantalla **SGACT — Iniciar sesión**, capture:
   * **Correo electrónico:** su correo registrado en el sistema (por ejemplo, `a20203669@alumnos.uady.mx`).
   * **Contraseña:** su contraseña de acceso.
3. Presione el botón **Entrar**.
4. Si las credenciales son válidas, el sistema lo redirigirá automáticamente a su panel correspondiente:
   * **Alumno:** `/dashboard/alumno/catalogo` (Catálogo de trámites).
   * **Revisor:** `/dashboard/revisor/bandeja` (Bandeja de peticiones pendientes).
5. Si los datos son incorrectos, aparecerá el aviso **"Credenciales incorrectas"**. Verifique su correo y contraseña e inténtelo nuevamente.

> **Nota sobre la sesión:** Por seguridad, la sesión autenticada tiene una duración de **1 hora**. Al vencer ese periodo, el sistema solicitará iniciar sesión nuevamente.

### 3.2 Navegación y cierre de sesión

En la barra superior del **Dashboard** encontrará:

* El encabezado institucional con su nombre (**Dashboard de \<Nombre\>**).
* Un **menú selector de secciones** para cambiar entre las vistas permitidas para su rol (**Catálogo / Historial** para Alumno; **Bandeja / Historial** para Revisor).
* El botón **Cerrar sesion**, que finaliza su sesión de forma segura y lo regresa a la pantalla de inicio de sesión.

### 3.3 Cuentas de prueba (entorno local)

Si está utilizando una instalación local inicializada con los datos semilla (`database/seed.sql`), puede probar ambos perfiles con las siguientes credenciales de ejemplo:

| Rol | Correo electrónico | Contraseña |
| :--- | :--- | :--- |
| **Alumno** | `a20203669@alumnos.uady.mx` | `Prueba` |
| **Revisor** | `prueba@prueba.com` | `Prueba` |

---

## 4. Guía para el Alumno

### 4.1 Consultar el catálogo y solicitar un trámite

1. Al iniciar sesión como **Alumno**, accederá directamente a **Catálogo** (`/dashboard/alumno/catalogo`).
2. En esta vista se enlistan los trámites disponibles (por ejemplo, **Constancia de estudios**), mostrando su descripción, costo en pesos mexicanos (MXN) y periodo de vigencia (6 meses).
3. Localice el trámite que desea solicitar y haga clic en el botón **Solicitar** de la tarjeta correspondiente.

> Si ocurre un error de conexión al cargar el catálogo, presione el botón **Reintentar**.

### 4.2 Revisar el resumen del trámite (Paso 1 de la pasarela)

1. Tras seleccionar un trámite, se abrirá el **Paso 1: Resumen** (`/dashboard/alumno/pasarela/<id>`).
2. Verifique el nombre del trámite, su descripción, vigencia y monto total.
3. Haga clic en **Continuar al pago** para avanzar al paso 2, o en **Cancelar** para regresar al catálogo.

### 4.3 Procesar el pago (Paso 2 de la pasarela)

En el **Paso 2: Método de pago** (`/dashboard/alumno/pasarela/<id>/pago`), la pasarela muestra un aviso indicando que se trata de una pasarela simulada (no realiza cargos bancarios reales).

1. Seleccione uno de los tres métodos de pago disponibles y complete los campos requeridos:

| Método de pago | Campos requeridos | Reglas de validación |
| :--- | :--- | :--- |
| **Tarjeta de crédito o débito** | Titular de la tarjeta, Número de tarjeta, Vencimiento, CVV | Titular: solo letras (3 a 80 caracteres). Número: 13 a 19 dígitos válidos por algoritmo de Luhn (para pruebas puede usar `4242 4242 4242 4242`). Vencimiento: formato `MM/AA` vigente. CVV: 3 o 4 dígitos. |
| **Transferencia bancaria** | Banco de origen, Titular de la cuenta, CLABE interbancaria | Banco: seleccionar de la lista (BBVA, Banorte, Santander, HSBC, Banamex, Scotiabank, Inbursa u Otro). Titular: solo letras (3 a 80 caracteres). CLABE: exactamente 18 dígitos. |
| **Pago en OXXO** | Nombre de quien paga, Teléfono de contacto | Nombre: solo letras (3 a 80 caracteres). Teléfono: exactamente 10 dígitos. |

2. Verifique el **Total a pagar** al pie del formulario.
3. Presione **Confirmar y solicitar**.
4. Si algún campo contiene errores, el sistema marcará los campos inválidos y mostrará el motivo debajo de cada uno. Corrija los datos y vuelva a enviar.
5. Al completarse correctamente, aparecerá la pantalla **Solicitud registrada** con:
   * El **Folio de la solicitud** (`#<id>`).
   * La etiqueta de estado **En confirmación de pago**.
   * El método de pago elegido y el monto.
   * Botones para **Ir al panel de seguimiento** o **Volver al catálogo**.

> Si ocurre una falla temporal del servidor al procesar el pago, la solicitud no se registra y puede presionar **Reintentar pago** sin volver a capturar sus datos.

### 4.4 Consultar el panel de seguimiento (Historial)

1. Seleccione **Historial** en el menú superior del dashboard (`/dashboard/alumno/historial`).
2. Se mostrará el **Panel de seguimiento** con todas sus solicitudes ordenadas en una lista. Cada registro presenta:
   * Nombre del trámite.
   * Etiqueta con el **estado actual**.
   * Número de **Folio** (`#<id>`) y fecha/hora de solicitud.
3. Si aún no tiene trámites registrados, podrá hacer clic en **Solicitar un trámite** para ir directamente al catálogo.

### 4.5 Descargar la constancia finalizada

En la columna derecha de cada solicitud en el **Panel de seguimiento** verá una de las siguientes opciones según su estado:

* **En confirmación de pago / En trámite:** El botón **Descargar PDF** aparece deshabilitado con el mensaje *"Disponible cuando el trámite finalice"*.
* **Finalizado:** El botón **Descargar PDF** está activo. Al hacer clic, el navegador descargará el archivo oficial `constancia-<folio>.pdf` con el escudo institucional, sus datos académicos, la fecha de emisión y la firma digital del revisor.
* **Archivado:** Se muestra el aviso *"El documento ya no está disponible: las constancias se archivan 6 meses después de emitirse."*

---

## 5. Guía para el Revisor

### 5.1 Consultar la bandeja de peticiones pendientes

1. Al iniciar sesión como **Revisor**, el sistema abre automáticamente la vista **Peticiones Pendientes** (`/dashboard/revisor/bandeja`).
2. Esta bandeja muestra únicamente las solicitudes cuyo pago ya fue confirmado y se encuentran en estado **En trámite**, ordenadas de la más antigua a la más reciente para priorizar su atención.
3. Cada elemento muestra:
   * Nombre del procedimiento solicitado.
   * Nombre completo y matrícula del alumno.
   * Fecha y hora de solicitud y número de **Folio**.
   * Etiqueta de estado **En trámite**.
4. Haga clic sobre cualquier petición (o en el enlace **Atender y firmar →**) para abrir la pantalla de revisión y firma.

### 5.2 Atender, previsualizar y firmar una constancia

La vista de atención (`/dashboard/revisor/bandeja/<folio>`) se divide en dos paneles:

* **Panel izquierdo (Vista previa del documento):** muestra una imagen en tiempo real de cómo quedará la constancia oficial con los datos del alumno y la firma seleccionada o dibujada.
* **Panel derecho (Firma del Revisor):** permite elegir cómo estampar la firma.

#### Opción A: Dibujar firma en recuadro

1. Seleccione la pestaña **Dibujar firma en recuadro**.
2. Dibuje su firma con el mouse o pantalla táctil dentro del recuadro blanco.
3. Al soltar el trazo, la vista previa del panel izquierdo se actualizará automáticamente mostrando su firma estampada en la constancia.
4. Utilice los controles inferiores si desea ajustar el trazo:
   * **Deshacer:** revierte el último trazo.
   * **Borrar:** limpia por completo el lienzo.
   * **Rehacer:** restaura un trazo deshecho.

#### Opción B: Seleccionar firma preconfigurada

1. Seleccione la pestaña **Seleccionar firma preconfigurada**.
2. Si tiene firmas guardadas en su perfil, aparecerán en una cuadrícula. Haga clic en la firma que desee utilizar; la vista previa del documento se actualizará de inmediato.
3. Si aún no cuenta con firmas preconfiguradas, el sistema mostrará un aviso indicando que puede utilizar la pestaña **Dibujar firma en recuadro**.

#### Aprobar y finalizar el trámite

1. Verifique en la vista previa que los datos del estudiante y la firma sean correctos.
2. Presione el botón **Aprobar y firmar constancia** (ubicado tanto en el encabezado como al pie del panel derecho). Este botón permanece deshabilitado mientras no exista una firma activa.
3. Se abrirá un **modal de confirmación** advirtiendo que la acción es definitiva. Confirme la aprobación.
4. El sistema guardará la firma, cambiará el estado del trámite a **Finalizado**, registrará el cambio en la bitácora y lo redirigirá de vuelta a la **Bandeja**. A partir de ese instante, el alumno podrá descargar su constancia en PDF.

> Para regresar sin realizar cambios, utilice el botón **Regresar** en la parte superior izquierda.

### 5.3 Consultar el historial general de peticiones

1. En el menú selector superior del dashboard, elija **Historial** (`/dashboard/revisor/historial`).
2. Se mostrará el **Historial General de Peticiones**, agrupado por folio y ordenado desde el movimiento más reciente hasta el más antiguo.
3. Cada tarjeta muestra el trámite, datos del alumno, fecha de solicitud, folio y su **estado actual**.
4. Haga clic sobre cualquier tarjeta para desplegar su **Historial detallado**, que presenta una línea de tiempo cronológica con cada transición de estado y su fecha exacta.

---

## 6. Preguntas Frecuentes y Solución de Problemas

| Situación | Causa probable | Solución recomendada |
| :--- | :--- | :--- |
| El sistema me redirige a la pantalla de inicio de sesión al navegar. | Su sesión de 1 hora expiró o intentó acceder a una ruta de otro rol. | Inicie sesión nuevamente con la cuenta correspondiente a su rol. |
| El botón **Descargar PDF** está deshabilitado en el Panel de seguimiento. | El trámite sigue en estado **En confirmación de pago** o **En trámite**. | Espere a que el pago sea confirmado y un Revisor firme el documento (estado **Finalizado**). |
| No puedo descargar una constancia que antes sí estaba disponible. | Han transcurrido más de 6 meses desde su emisión y el trámite pasó a estado **Archivado**. | Solicite una nueva constancia desde el **Catálogo**. |
| La pasarela rechaza mi número de tarjeta en pruebas. | El número ingresado no cumple con la validación del algoritmo de Luhn o la fecha `MM/AA` ya venció. | Utilice un número de prueba válido como `4242 4242 4242 4242` y una fecha futura. |
| El botón **Aprobar y firmar constancia** no se habilita para el Revisor. | No se ha dibujado una firma en el lienzo ni seleccionado una firma preconfigurada. | Dibuje una firma o seleccione una preconfigurada antes de aprobar. |
| No se cargan el catálogo, la bandeja o la vista previa del documento. | Pérdida temporal de conexión con el servidor backend o base de datos. | Presione **Reintentar** o recargue la página. Si el problema persiste, contacte al administrador del sistema. |
