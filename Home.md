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
*(PEGAR IMAGEN)*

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
*(AGREGAR IMAGEN DEL STORY MAPPING)*

### 3.2 Backlog
* [Enlace al Backlog del Proyecto](https://github.com/users/JLopera10/projects/3)

### 3.3 Sprint 1 Planning
*(AGREGAR REPRESENTACIÓN TEXTUAL DEL BACKLOG)*

---

## 4. Diseño de la Arquitectura

### 4.1 Alcance
*(Pendiente de definición)*

### 4.2 Dimensiones del sistema y Requisitos no funcionales
*(Pendiente de definición)*

### 4.3 Modelado del dominio
*(Insertar diagramas de clases o entidad-relación aquí)*

### 4.4 Descripción de los componentes
*(Pendiente de definición)*

### 4.5 Diagrama de componentes del sistema
*(AGREGAR IMAGEN DE LA ARQUITECTURA)*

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