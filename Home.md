# Proyecto Integrador 2 - Documento Maestro (Sprint 0)

## Tabla de Contenido
1. [Definición del Producto](#1-definición-del-producto)
2. [Determinación de Necesidades](#2-determinación-de-necesidades)
3. [User Story Mapping y Backlog](#3-user-story-mapping-y-backlog-del-producto)
4. [Diseño de la Arquitectura](#4-diseño-de-la-arquitectura)
5. [Diseño de Interfaces](#5-diseño-de-interfaces)

---

## 1. Definición del Producto

### 1.1 Descripción del problema y su solución software
La empresa **D&M Industrias Metálicas** presenta actualmente dificultades en la comunicación con sus clientes y en la gestión interna de la información relacionada con proyectos, cotizaciones y asignación de personal. El principal problema radica en que los canales de contacto son limitados y poco estructurados, basándose principalmente en comunicación manual y en herramientas como Excel, lo que genera reprocesos, pérdida de información y poca claridad al momento de iniciar nuevas obras.

**Solución propuesta:**
Desarrollo de una plataforma web que permita centralizar la información de la empresa y mejorar la experiencia tanto de clientes como del personal interno. Esta solución permitirá a los clientes visualizar proyectos realizados anteriormente, conocer el portafolio de servicios y comunicarse de forma más eficiente mediante un **chatbot basado en inteligencia artificial**, el cual recolectará y contextualizará la información necesaria antes de iniciar un proyecto.

Adicionalmente, el sistema incluirá módulos para la gestión automatizada de cotizaciones, asignación de personal a obras y seguimiento interno de tareas.

### 1.2 Personas y roles del proyecto

| Integrante | Rol |
| :--- | :--- |
| **Yaneiri Balzan** | Product Owner |
| **Camila Vélez García** | Frontend Developer |
| **Miguel Angel Rendón Quintero** | Backend Developer |
| **Samuel Molina Echeverri** | Tester/QA |
| **Andrés David Echeverri Barrientos** | UX |
| **Juan Manuel Lopera Soto** | Analista/Scrum Master |

### 1.3 Público objetivo y contexto

#### 1. Clientes de la empresa constructora
Personas naturales o jurídicas interesadas en la construcción de estructuras de concreto (Propietarios, Arquitectos, Inmobiliarias, Constructoras).
* **Necesidades:** Comprender servicios, visualizar obras previas, enviar requerimientos sin fricción y obtener cotizaciones preliminares.
* **Características:** Conocimientos técnicos variables, necesidad de inmediatez.

#### 2. Personal interno de la empresa
Administradores, Ingenieros de obra, Jefes de proyecto y personal administrativo.
* **Necesidades:** Gestión de cotizaciones, asignación de personal, seguimiento de proyectos y centralización de información.
* **Características:** Uso frecuente del sistema, conocimientos técnicos del negocio.

#### Contexto Tecnológico
* **Software:** Navegadores web modernos, servicios de IA (NLP), Bases de datos internas.
* **Hardware:** Dispositivos móviles (clientes) y Computadores de escritorio/portátiles (personal interno).

#### Diagrama de Contexto
<img width="1879" height="1211" alt="image" src="https://github.com/user-attachments/assets/633da367-4752-4ad3-881b-013d132b5ac6" />


### 1.4 Descripción del proceso de interacción

**Interacción del cliente externo:**
1.  Accede a la plataforma web.
2.  Visualiza el portafolio de proyectos y servicios.
3.  Inicia conversación con el chatbot.
4.  El chatbot recopila información (tipo, medidas, ubicación, presupuesto).
5.  La información se envía al área administrativa y el cliente recibe confirmación.

**Interacción del personal administrativo:**
1.  Accede mediante autenticación.
2.  Consulta solicitudes del chatbot.
3.  Genera cotizaciones automáticas/ajustadas.
4.  Asigna personal a obras y realiza seguimiento.

**Interacción del personal operativo:**
1.  Consulta obras asignadas.
2.  Visualiza tareas y actualiza avances.
3.  Reporta novedades.

### 1.5 Glosario de términos
* **Cimiento:** Estructura de concreto que transmite las cargas de una edificación al suelo.
* **Cotización:** Documento que detalla costos estimados de una obra.
* **Obra:** Proyecto de construcción ejecutado por la empresa.
* **Chatbot:** Sistema automatizado que interactúa con los usuarios mediante lenguaje natural.
* **Inteligencia Artificial:** Tecnología que permite analizar y comprender información ingresada por el usuario.
* **Sprint:** Iteración de trabajo dentro de la metodología ágil Scrum.
* **Product Owner:** Rol responsable de definir y priorizar las necesidades del producto.
* **Backlog:** Lista priorizada de funcionalidades del sistema.

---

## 2. Determinación de necesidades

### 2.1 Requisitos Funcionales

**Proceso de elicitación:** Análisis documental, Entrevistas simuladas con el PO y Brainstorming.

#### Módulo de Clientes
* **RF1:** Visualizar portafolio de proyectos.
* **RF2:** Conocer servicios ofrecidos.
* **RF3:** Iniciar comunicación mediante chatbot.
* **RF4:** Recolección de datos por chatbot (obra, dimensiones, ubicación, presupuesto).
* **RF5:** Almacenamiento de solicitudes generadas.

#### Módulo de Cotizaciones
* **RF6:** Generación automática de cotizaciones.
* **RF7:** Edición y aprobación de cotizaciones (Admin).
* **RF8:** Envío de cotizaciones al cliente.

#### Módulo de Gestión Interna
* **RF9:** Registro y gestión de empleados.
* **RF10:** Asignación de personal a obras.
* **RF11:** Definición de tareas por obra.
* **RF12:** Seguimiento de estado de obras.
* **RF13:** Actualización de avances e incidencias.

#### Módulo de Autenticación y Roles
* **RF14:** Inicio de sesión.
* **RF15:** Manejo de roles (Admin, Operativo).
* **RF16:** Restricción de funcionalidades por rol.

#### Módulo Administrativo
* **RF17:** Visualización de reportes básicos.
* **RF18:** Gestión de información de la empresa.
* **RF19:** Actualización de portafolio.
* **RF20:** Gestión de solicitudes del chatbot.

### 2.2 Análisis de la competencia

| Aplicación | Empresa | Costo | Diferenciador de nuestra solución |
| :--- | :--- | :--- | :--- |
| **PROCORE** | Procore Technologies | Alto (Licenciamiento) | Nuestra solución es accesible y personalizada para PyMEs, a diferencia de Procore que es para grandes corporaciones. |
| **BUILDERTREND** | Buildertrend Solutions | ~$99 USD/mes | Incluimos un **Chatbot con IA** personalizado para la recolección de requisitos, algo que Buildertrend no ofrece específicamente. |
| **PLANGRID** | Autodesk | Suscripción Anual | PlanGrid se enfoca en planos; nosotros nos enfocamos en mejorar la experiencia del cliente desde el primer contacto y la gestión operativa. |

---

## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping
* [Miro del Story Mapping](https://miro.com/welcomeonboard/UFFxVHQzWFhhd2FpVG9PZTZzMEx2ZTZVQmZxSjVETGVJcEZZVFBkeXlnQnJHZFhzdXpLTWNDN2hRc2lZNnAyVjd2c2g2US9kZmNZVkQxK2FiNThyL0JYdkd0R28rZXoxZWo5NDNCWkNTZGI5UkVjMUs3UGhxWXFYN3JqdlNLQ1dhWWluRVAxeXRuUUgwWDl3Mk1qRGVRPT0hdjE=?share_link_id=419149775394)

<img width="1265" height="1127" alt="Screenshot_2026-02-11-12-51-56-939_org mozilla firefox" src="https://github.com/user-attachments/assets/98f30954-2833-4b65-91ba-c1708e5935cb" />
<img width="1226" height="861" alt="Screenshot_2026-02-11-12-52-05-902_org mozilla firefox" src="https://github.com/user-attachments/assets/ee2e0745-6358-4d61-88a1-0d75a4d4231a" />
<img width="1669" height="884" alt="Screenshot_2026-02-11-12-52-12-910_org mozilla firefox" src="https://github.com/user-attachments/assets/70073063-b9cd-483e-9395-613347e3b859" />
<img width="1276" height="885" alt="Screenshot_2026-02-11-12-52-20-057_org mozilla firefox" src="https://github.com/user-attachments/assets/a8bdeba1-c15d-4ae4-ad41-4c6b4a1f035f" />


### 3.2 Backlog
* [Enlace al Backlog del Proyecto](https://github.com/users/JLopera10/projects/3)

### 3.3 Sprint 1 Planning

---

#### Épica 1: Portal Corporativo y Captación Inteligente

##### **US-01: Visualización de Portafolio**
* **Descripción:** Como cliente potencial, quiero ver un catálogo de proyectos pasados con fotos y descripciones para evaluar la experiencia de la empresa.
* **Lista de tareas:**
  * [ ] Diseñar el wireframe y mockup de la galería de proyectos (UX).
  * [ ] Crear modelo de datos `Project` en Django (Backend).
  * [ ] Crear endpoint API `GET /api/projects/` (Backend).
  * [ ] Desarrollar componente React para la tarjeta de proyecto (Frontend).
  * [ ] Implementar grid responsivo para la galería (Frontend).
  * [ ] Realizar pruebas de carga de imágenes (QA).
* **Criterios de aceptación:**
  * Galería con imágenes cargadas dinámicamente.
  * Tarjetas con título, ubicación y descripción.
  * Diseño responsivo (Mobile/Desktop).
* **Estimación:** 5 Puntos

##### **US-02: Filtrado de Proyectos**
* **Descripción:** Como cliente potencial, quiero filtrar el catálogo por tipo de obra.
* **Lista de tareas:**
  * [ ] Agregar campo `category` al modelo de datos (Backend).
  * [ ] Actualizar endpoint para aceptar query params `?category=x` (Backend).
  * [ ] Crear componente de UI para selector de filtros (Frontend).
  * [ ] Implementar lógica de filtrado en el estado de React (Frontend).
  * [ ] Validar que el filtro vacío muestre todos los proyectos (QA).
* **Criterios de aceptación:**
  * Menú desplegable o botones de categoría funcionales.
  * Actualización de vista sin recarga completa.
  * Opción "Ver todo" disponible.
* **Estimación:** 3 Puntos

##### **US-03: Información de la Empresa**
* **Descripción:** Como visitante, quiero acceder a una sección "Sobre Nosotros".
* **Lista de tareas:**
  * [ ] Redactar y validar textos institucionales (Product Owner).
  * [ ] Diseñar layout de la página informativa (UX).
  * [ ] Implementar vista estática en React con mapa integrado (Frontend).
* **Criterios de aceptación:**
  * Sección visible en menú principal.
  * Datos de contacto y mapa de Google Maps funcionales.
* **Estimación:** 2 Puntos

##### **US-04: Interacción con Chatbot IA**
* **Descripción:** Como cliente, quiero chatear con un asistente virtual para explicar mi proyecto.
* **Lista de tareas:**
  * [ ] Configurar credenciales y entorno para API de Gemini (Backend).
  * [ ] Crear servicio en Django para manejar el contexto de la conversación (Backend).
  * [ ] Diseñar widget de chat flotante (UX).
  * [ ] Desarrollar interfaz de chat (burbujas de mensaje, input) (Frontend).
  * [ ] Conectar interfaz con endpoint de mensajería (Frontend).
* **Criterios de aceptación:**
  * Chat flotante accesible.
  * Respuestas coherentes de la API Gemini.
  * Historial persistente durante la sesión.
* **Estimación:** 8 Puntos

##### **US-05: Depuración de Requerimientos**
* **Descripción:** Como sistema, quiero que la IA haga preguntas para extraer datos clave (m², ubicación).
* **Lista de tareas:**
  * [ ] Diseñar el "System Prompt" de Gemini para actuar como experto en construcción (Backend).
  * [ ] Implementar lógica de extracción de entidades (JSON Parsing) de la respuesta de la IA (Backend).
  * [ ] Probar diferentes flujos de conversación para asegurar la extracción de datos (QA).
* **Criterios de aceptación:**
  * La IA identifica falta de información y repregunta.
  * El sistema extrae datos estructurados en variables.
* **Estimación:** 8 Puntos

##### **US-06: Envío de Solicitud Depurada**
* **Descripción:** Como cliente, quiero confirmar y enviar la información recolectada.
* **Lista de tareas:**
  * [ ] Crear modelo `Request` para guardar la solicitud (Backend).
  * [ ] Crear vista de resumen de datos en el chat (Frontend).
  * [ ] Implementar botón de confirmación que active el guardado (Frontend/Backend).
  * [ ] Validar que los datos se guarden correctamente en BD (QA).
* **Criterios de aceptación:**
  * Resumen visual de datos antes de enviar.
  * Guardado exitoso en base de datos.
* **Estimación:** 3 Puntos

---

#### Épica 2: Gestión de Cotizaciones y Digitalización

##### **US-07: Bandeja de Solicitudes de Proyecto**
* **Descripción:** Como gerente comercial, quiero ver un listado de solicitudes depuradas.
* **Lista de tareas:**
  * [ ] Crear endpoint `GET /api/requests/` con permisos de admin (Backend).
  * [ ] Diseñar tabla de dashboard administrativo (UX).
  * [ ] Implementar tabla con paginación en el panel de admin (Frontend).
* **Criterios de aceptación:**
  * Tabla con fecha, cliente y resumen.
  * Estado visible (Pendiente/Cotizado).
* **Estimación:** 3 Puntos

##### **US-08: Carga de Cotizaciones**
* **Descripción:** Como estimador, quiero subir un Excel para digitalizar la información.
* **Lista de tareas:**
  * [ ] Investigar librería `pandas` o `openpyxl` para lectura de Excel (Backend).
  * [ ] Crear endpoint de carga de archivos (Backend).
  * [ ] Implementar lógica de validación de estructura del Excel (Backend).
  * [ ] Crear componente de "Drag & Drop" para archivos (Frontend).
* **Criterios de aceptación:**
  * Soporte .xlsx.
  * Mapeo correcto de columnas a BD.
  * Mensaje de error si el formato es inválido.
* **Estimación:** 8 Puntos

##### **US-09: Visualización de Cotizaciones**
* **Descripción:** Como gerente, quiero ver los datos del Excel en la web.
* **Lista de tareas:**
  * [ ] Crear modelos `Quotation` y `QuotationItem` (Backend).
  * [ ] Desarrollar vista de detalle de cotización (Frontend).
  * [ ] Mostrar totales calculados automáticamente (Frontend).
* **Criterios de aceptación:**
  * Tabla dinámica de ítems.
  * Coincidencia exacta con los valores del Excel.
* **Estimación:** 5 Puntos

##### **US-10: Generación de PDF**
* **Descripción:** Como administrativo, quiero descargar la cotización en PDF.
* **Lista de tareas:**
  * [ ] Integrar librería de generación de PDF (ej. ReportLab o WeasyPrint) (Backend).
  * [ ] Diseñar plantilla HTML/CSS para el PDF (Frontend/UX).
  * [ ] Crear botón de descarga en la vista de cotización (Frontend).
* **Criterios de aceptación:**
  * PDF con logo y formato profesional.
  * Descarga automática al hacer clic.
* **Estimación:** 5 Puntos

##### **US-11: Asociación de Cotización a Proyecto**
* **Descripción:** Como administrativo, quiero vincular una cotización a una solicitud existente.
* **Lista de tareas:**
  * [ ] Modificar modelo `Quotation` para tener llave foránea a `Request` (Backend).
  * [ ] Agregar selector de cliente en el formulario de carga (Frontend).
* **Criterios de aceptación:**
  * Posibilidad de seleccionar cliente al cargar Excel.
* **Estimación:** 2 Puntos

---

#### Épica 3: Gestión Operativa de Personal y Tareas

##### **US-12: Creación de Proyecto Activo**
* **Descripción:** Como administrador, quiero crear un proyecto para iniciar la gestión.
* **Lista de tareas:**
  * [ ] Crear formulario de alta de proyecto (Frontend).
  * [ ] Validar campos obligatorios (Backend/Frontend).
  * [ ] Pruebas de creación de registro (QA).
* **Criterios de aceptación:**
  * Formulario con fecha inicio/fin.
  * Registro exitoso en BD.
* **Estimación:** 3 Puntos

##### **US-13: Registro de Personal**
* **Descripción:** Como RRHH, quiero registrar empleados y sus roles.
* **Lista de tareas:**
  * [ ] Extender modelo `User` o crear perfil `Employee` (Backend).
  * [ ] Crear panel de administración de usuarios (Frontend).
  * [ ] Implementar select de roles (Ingeniero, Obrero, etc.) (Frontend).
* **Criterios de aceptación:**
  * CRUD de empleados funcional.
  * Asignación de rol correcta.
* **Estimación:** 5 Puntos

##### **US-14: Asignación de Personal**
* **Descripción:** Como director, quiero asignar empleados a un proyecto.
* **Lista de tareas:**
  * [ ] Crear relación ManyToMany entre `Project` y `Employee` (Backend).
  * [ ] Implementar componente de "Multi-select" o lista de chequeo (Frontend).
* **Criterios de aceptación:**
  * Empleado aparece vinculado al proyecto.
* **Estimación:** 3 Puntos

##### **US-15: Asignación de Tareas y Ayudantes**
* **Descripción:** Como director, quiero asignar tareas y ayudantes a un trabajador.
* **Lista de tareas:**
  * [ ] Crear modelo `Task` (Backend).
  * [ ] Crear formulario de creación de tarea en el contexto de un proyecto (Frontend).
  * [ ] Filtrar lista de asignables solo a los empleados del proyecto (Backend).
* **Criterios de aceptación:**
  * Tarea contiene descripción y fecha.
  * Solo se puede asignar a personal del proyecto.
* **Estimación:** 5 Puntos

##### **US-16: Reporte de Avance**
* **Descripción:** Como director, quiero ver el progreso de las tareas asignadas a un proyecto.
* **Lista de tareas:**
  * [ ] Implementar endpoint `PATCH /api/tasks/{id}/complete` (Backend).
  * [ ] Agregar checkbox interactivo en la lista de tareas (Frontend).
  * [ ] Feedback visual de tarea completada (tachado o color verde) (UX/Frontend).
* **Criterios de aceptación:**
  * Cambio de estado persistente.
  * Registro de fecha/hora de finalización.
* **Estimación:** 2 Puntos

##### **US-17: Monitoreo de Tareas y Ayudantes**
* **Descripción:** Como director, quiero ver un tablero de estado de tareas.
* **Lista de tareas:**
  * [ ] Crear vista de reporte con gráfico de barras (Librería de charts) (Frontend).
  * [ ] Agrupar tareas por estado (Pendiente vs Completada) (Backend).
* **Criterios de aceptación:**
  * Visualización clara del porcentaje de avance.
* **Estimación:** 5 Puntos

---

#### Épica 4: Administración y Seguridad

##### **US-18: Inicio de Sesión Seguro**
* **Descripción:** Como usuario, quiero ingresar con mis credenciales.
* **Lista de tareas:**
  * [ ] Configurar JWT (JSON Web Tokens) en Django (Backend).
  * [ ] Crear pantalla de Login (Frontend).
  * [ ] Manejar almacenamiento seguro del token en navegador (Frontend).
* **Criterios de aceptación:**
  * Validación correcta de usuario/pass.
  * Redirección al home tras login.
* **Estimación:** 5 Puntos

##### **US-19: Control de Acceso**
* **Descripción:** Como admin, quiero restringir vistas según rol.
* **Lista de tareas:**
  * [ ] Crear decoradores de permisos en Django (Backend).
  * [ ] Implementar "Protected Routes" en React Router (Frontend).
  * [ ] Pruebas de seguridad: intentar acceder a admin siendo obrero (QA).
* **Criterios de aceptación:**
  * Error 403 en accesos no autorizados.
  * Menú se adapta según el rol.
* **Estimación:** 5 Puntos

##### **US-20: Dashboard de Proyectos**
* **Descripción:** Como dueño, quiero un resumen del negocio.
* **Lista de tareas:**
  * [ ] Crear endpoints de métricas (total proyectos, alertas) (Backend).
  * [ ] Componer dashboard con widgets resumen (Frontend).
* **Criterios de aceptación:**
  * Carga rápida de métricas clave.
* **Estimación:** 3 Puntos

##### **US-21: Gestión de Perfil de Usuario**
* **Descripción:** Como usuario, quiero actualizar mi contraseña.
* **Lista de tareas:**
  * [ ] Endpoint de cambio de password (Backend).
  * [ ] Formulario de perfil de usuario (Frontend).
* **Criterios de aceptación:**
  * Validación de contraseña actual y nueva.
* **Estimación:** 2 Puntos

##### **US-22: Logout**
* **Descripción:** Como usuario, quiero cerrar sesión.
* **Lista de tareas:**
  * [ ] Implementar acción de limpiar tokens en cliente (Frontend).
  * [ ] Redirección al login (Frontend).
* **Criterios de aceptación:**
  * Imposibilidad de volver atrás tras logout.
* **Estimación:** 1 Punto


---

## 4. Diseño de la Arquitectura

### 4.1 Alcance
El alcance del Producto Mínimo Viable (MVP) se ha definido para abordar directamente el problema de comunicación y la ineficiencia en la gestión inicial de requerimientos de **D&M Industrias Metálicas**. El MVP se enfocará en el flujo primario **Cliente Externo-Administrador**.

#### A. Inclusión en el MVP (Fase 1: Enfoque en Comunicación y Solicitudes)

El MVP incluirá los siguientes módulos y funcionalidades, basados en los Requisitos Funcionales (RF):

#### Módulo de Clientes
* **Visualización de Portafolio y Servicios:** El cliente podrá consultar proyectos realizados y servicios ofrecidos (RF1, RF2).
* **Chatbot de Recolección de Datos:** Implementación del chatbot basado en IA como canal de contacto para recolectar información esencial del proyecto (tipo de obra, dimensiones, etc.) (RF3, RF4).
* **Almacenamiento de solicitudes:** Capacidad para almacenar y centralizar todas las solicitudes generadas por el chatbot (RF5).

#### Módulo de Gestión Administrativa
* **Autenticación y Roles:** Implementación del sistema de inicio de sesión con manejo de roles, inicialmente para el rol de Administrador (RF14, RF15, RF16).
* **Gestión de Solicitudes:** El Administrador podrá consultar y gestionar las solicitudes recibidas del chatbot (RF20).
* **Cotización Manual:** El sistema permitirá al Administrador editar y aprobar cotizaciones generadas manualmente o con base en la información inicial del chatbot, así como su envío al cliente (RF7, RF8).
* **Gestión de Información General:** Funcionalidades para la actualización del portafolio y la información empresarial (RF18, RF19).

### 4.2 Dimensiones del sistema y Requisitos no funcionales
#### Dimensiones del Sistema (Escenarios de Uso)

| Dimensión | Medida Estimada | Justificación |
| :---: | :---: | :---: |
| **Usuarios Concurrentes Internos** | 5 - 10 usuarios simultáneos (Rol Administrador y Personal Operativo futuro) | Estimación basada en el tamaño de una PyME del sector y el enfoque inicial del MVP. |
| **Usuarios Concurrentes Externos** | 50 - 100 usuarios simultáneos (Clientes consultando portafolio o interactuando con Chatbot) | Estimación de un tráfico moderado en la sección pública de la plataforma. |
| **Volumen de Solicitudes/Cotizaciones** | 10 - 20 solicitudes de contacto y cotizaciones nuevas por día. | Tasa de conversión esperada para la empresa en el proceso de captación. |
| **Tiempo de Respuesta del Chatbot** | Latencia máxima de 3 segundos por respuesta. | Requisito crítico de usabilidad para una interacción fluida y satisfactoria con la IA. |
| **Disponibilidad del Sistema** | 99.5% (Tasa de *uptime* anual) | Prioridad alta para el acceso público (Portafolio y Chatbot) y la gestión de solicitudes. |
| **Volumen de Datos** | Moderado (Cientos de proyectos en portafolio, miles de solicitudes almacenadas). | El volumen de datos crecerá progresivamente con la acumulación de historial de interacciones. |

---

#### Requisitos No Funcionales (RNF)

Los siguientes requisitos definen la calidad y las restricciones de la solución, siendo prioritarios para el MVP:

##### 1. Rendimiento y Eficiencia

*   **RNF1: Tiempos de Carga:** Todas las páginas de consulta de portafolio y servicios deben cargar en un máximo de **3 segundos** bajo condiciones de tráfico normales.
*   **RNF2: Latencia de Procesamiento:** El tiempo de procesamiento de las solicitudes de cotización (incluso las manuales) y la consulta de listados internos no debe superar los **5 segundos**.

##### 2. Seguridad

*   **RNF4: Protección de Datos:** Toda la información sensible (datos de clientes, cotizaciones, información de proyectos) debe almacenarse cifrada y transmitirse mediante protocolos seguros (HTTPS).
*   **RNF5: Manejo de Roles:** El sistema debe aplicar una restricción estricta de funcionalidades según el rol del usuario (Administrador vs. Operativo), cumpliendo con RF16.

##### 3. Usabilidad

*   **RNF6: Experiencia del Cliente:** El *chatbot* y el módulo de portafolio deben ser intuitivos y fáciles de usar en cualquier navegador web moderno, con especial atención a la experiencia en **dispositivos móviles**.
*   **RNF7: Flujo Administrativo:** La interfaz interna para la gestión de solicitudes y cotizaciones debe ser clara y permitir al Administrador completar sus tareas con el mínimo número de pasos.

##### 4. Escalabilidad y Mantenibilidad

*   **RNF8: Escalabilidad Horizontal:** La arquitectura debe diseñarse para permitir el escalado de componentes (servidores de aplicación, base de datos) que soporten el crecimiento futuro de usuarios y el desarrollo de módulos adicionales (ej. módulo operativo completo).
*   **RNF9: Mantenibilidad del Código:** El código debe seguir estándares de desarrollo, utilizar una arquitectura modular y estar debidamente documentado, para facilitar la corrección de errores y la incorporación de las funcionalidades excluidas del MVP.

### 4.3 Modelado del dominio
## Principales entidades del dominio

* **Cliente:** Representa a la persona natural o jurídica que interactúa con la plataforma para consultar el portafolio o solicitar servicios. Almacena información básica de contacto y el historial de sus interacciones con el chatbot.
* **Solicitud de Proyecto:** Es la entidad generada inicialmente por el Chatbot. Contiene los requerimientos preliminares captados (tipo de obra, dimensiones estimadas, ubicación y presupuesto) y sirve como base para la creación de una cotización.
* **Cotización:** Documento formal generado a partir de una solicitud. Incluye el desglose de costos, tiempos estimados de ejecución y términos comerciales. Puede estar en estado: *Pendiente, Aprobada o Rechazada*.
* **Obra / Proyecto:** Representa un contrato en ejecución o finalizado. Está vinculado a un cliente y contiene el registro de actividades, materiales y el estado actual del avance.
* **Empleado / Personal:** Entidad que representa al talento humano de la empresa (Ingenieros, personal operativo, administrativos). Se utiliza para la asignación de responsabilidades dentro de las obras.
* **Usuario:** Entidad transversal que gestiona el acceso al sistema mediante credenciales y define los permisos a través de Roles (Administrador, Operativo).

---

## Diagrama de Clases del Dominio

Se recomienda visualizar las siguientes relaciones en el diagrama de clases:

1.  Un **Cliente** puede generar múltiples **Solicitudes**.
2.  Una **Solicitud** puede dar origen a una o más **Cotizaciones**.
3.  Una **Cotización** aprobada se convierte en una **Obra**.
4.  Una **Obra** tiene asignados múltiples **Empleados**.
5.  El **Personal** interno tiene un **Usuario** asociado para acceder a la gestión de la plataforma.
<img width="512" height="341" alt="diagrama dominio" src="https://github.com/user-attachments/assets/0bda6480-fefe-4c40-8d5d-9b8dbc393b65" />


### 4.4 Descripción de los componentes
---

#### 1 Web Application Core (Contenedor Principal)
Gestiona el ciclo de vida de las peticiones HTTP, la seguridad, la autenticación y la lógica de presentación. Es el modulo principal.

* **Tecnología:** Python (Django Framework).
* **Responsabilidad:** Enrutamiento de URLs, gestión de sesiones de usuario y renderizado de vistas.

Dentro de este núcleo residen los siguientes módulos funcionales:

##### A. Módulo de Catalogo
Es la cara pública de la aplicación, diseñada para la visualización del catalogo de obras pasadas.
* **Tecnología:** Django Templates, Django ORM.
* **Función:** Consultar la base de datos para recuperar metadatos de imágenes y renderizar galerías organizadas para el usuario final.

##### B. Communication System (AI Chatbot Integration)
Módulo encargado de la interacción inteligente con el cliente.
* **Tecnología:** SDK de Google Generative AI (`google-generativeai`), JavaScript (Frontend asíncrono).
* **Función:** Actúa como interfaz de chat. Captura el input del usuario y lo envía al servicio de IA para su "depuración" y estructuración antes de almacenarlo para los administradores.

##### C. Virtualization System
Subsistema especializado en la ingesta y procesamiento de datos financieros y de proyectos.
* **Tecnología:** Librerías de análisis de datos (`pandas` / `openpyxl`), Django Forms.
* **Función:** Permite la carga de archivos `.xlsx`, lee su contenido y lo "virtualiza" en objetos HTML/Python interactivos, eliminando la necesidad de descarga para su lectura.

##### D. Management System
Panel de administración interna para la gestión de recursos.
* **Tecnología:** Django Admin / Vistas CRUD personalizadas.
* **Función:** Permite la gestión (CRUD) de proyectos y empleados. Su función crítica es la asignación de recursos, vinculando **Empleados** a **Proyectos** específicos para el control de operaciones.

---

#### 2.2. Capa de Persistencia y Almacenamiento

##### Database (Base de Datos Relacional)
* **Tecnología:** SQLite.
* **Descripción:** Almacena toda la información estructurada del sistema, incluyendo:
    * Usuarios y perfiles.
    * Relaciones Proyecto-Empleado.
    * Historial de chats depurados.
    * Metadatos de catálogos.

##### File Storage (Sistema de Archivos)
* **Tecnología:** Local File System (Configuración `MEDIA_ROOT` de Django).
* **Descripción


### 4.5 Diagrama de componentes del sistema
![IMG_20260209_140347](https://github.com/user-attachments/assets/2c85552f-8890-46e8-aa2c-17b137dbe432)


---

## 5. Diseño de Interfaces

### 5.1 Prototipo
* [Prototipo Visual del Programa en Figma](https://www.figma.com/make/6OVD5TgVuC7R8EJExe8lyD/Estructura-de-p%C3%A1gina-web?fullscreen=1&t=VgUkgcGOiSuBtrZp-1)
<img width="2000" height="450" alt="image" src="https://github.com/user-attachments/assets/af55203b-1c62-4991-bea6-c9c20c38ba8d" />
<img width="2000" height="450" alt="image" src="https://github.com/user-attachments/assets/c93393d4-6777-47ac-a3a1-40765d748b20" />
<img width="2000" height="450" alt="image" src="https://github.com/user-attachments/assets/1e44acea-2ea1-4746-a58b-cbd65c2258ba" />
<img width="2000" height="450" alt="image" src="https://github.com/user-attachments/assets/5b6aeb11-c6d3-45c5-b345-8d43e55fddc8" />
<img width="2000" height="450" alt="image" src="https://github.com/user-attachments/assets/deaf1d68-123a-4da6-a080-fe0dda6b85af" />


### 5.2 Prueba de prototipo

#### Escenario 1: Cliente externo
**Objetivo:** Consultar una obra y solicitar información.
1.  Ingresa a la página principal.
2.  Selecciona categoría (ej. Cubiertas).
3.  Visualiza listado y detalle de obra.
4.  Inicia conversación con chatbot.
* **Resultado:** El usuario logra identificar categorías, navegar y solicitar información de manera intuitiva.

#### Escenario 2: Personal administrativo (Admin)
**Objetivo:** Gestionar proyectos y cotizaciones.
1.  Cambia rol a Personal/Admin e inicia sesión.
2.  Accede al módulo administrativo.
3.  Visualiza proyectos y cotizaciones.
4.  Gestiona información y asignación de personal.
* **Resultado:** Acceso organizado a información interna, con clara diferenciación de funcionalidades según el rol.