# Proyecto Integrador 2 - Documento Maestro (Sprint 1)

## Tabla de Contenido
1. [Descripción del negocio](#1-descripción-del-negocio)
2. [Análisis del Mercado](#2-análisis-del-mercado)
3. [Producto o Servicio](#3-producto-o-servicio)
4. [Diseño de casos de Pruebas Funcionales](#4-diseño-de-casos-de-pruebas-funcionales)

---
## 1. Descripción del negocio

### 1.1 Descripción del Negocio
D&M Industrias Metálicas es una empresa perteneciente al sector de la construcción, especializada en el diseño y ejecución de estructuras metalicas. A pesar de contar con experiencia en el desarrollo de obras, actualmente presenta deficiencias significativas en la gestión de la información y en los procesos de interacción con sus clientes.
El proceso actual de captación y gestión de proyectos se basa en herramientas manuales y no integradas, como hojas de cálculo (Excel) y comunicación informal a través de distintos canales. Esto genera múltiples problemáticas operativas y estratégicas, entre ellas:
* Falta de centralización de la información
* Pérdida de trazabilidad en las solicitudes de clientes
* Ambigüedad en los requerimientos iniciales de los proyectos
* Retrasos en la generación de cotizaciones
* Incremento de reprocesos debido a información incompleta o incorrecta

Estas dificultades impactan directamente en la eficiencia operativa de la empresa y en la experiencia del cliente, afectando la capacidad de respuesta y la calidad del servicio.
En este contexto, se propone el desarrollo de una plataforma web centralizada, cuyo objetivo es optimizar el proceso de captación de clientes y estructurar la información desde el primer contacto. Esta solución incorpora un sistema de interacción basado en inteligencia artificial (chatbot), el cual permite recolectar y depurar automáticamente los requerimientos del cliente antes de su procesamiento interno.

### 1.2 Misión y Visión
#### Misión:
Diseñar e implementar una solución tecnológica que permita optimizar la gestión de la información y mejorar la interacción entre la empresa y sus clientes, mediante el uso de herramientas digitales modernas e inteligencia artificial.
#### Visión:
Consolidarse como una solución innovadora en el sector de la construcción, liderando la digitalización de procesos en pequeñas y medianas empresas, especialmente en la fase de captación y estructuración de proyectos.
Estas definiciones están alineadas con la propuesta de valor del sistema, ya que apuntan a la eficiencia, la innovación y la mejora continua de los procesos empresariales.

---
## 2. Análisis del Mercado

### 2.1 Investigación de mercado
El sector de la construcción, especialmente en el segmento de pequeñas y medianas empresas, presenta un nivel bajo de digitalización en comparación con otros sectores productivos. Muchas empresas continúan utilizando herramientas tradicionales para la gestión de clientes y proyectos, lo que limita su capacidad de escalabilidad y eficiencia.
Existen soluciones tecnológicas en el mercado como:
* Procore
* Buildertrend
* PlanGrid

Estas plataformas ofrecen funcionalidades robustas para la gestión de proyectos, sin embargo, presentan varias limitaciones en el contexto específico del problema identificado:
* Están orientadas a grandes empresas con alta capacidad de inversión
* Requieren licencias costosas y configuraciones complejas
* No se enfocan en la automatización del proceso inicial de captación de requerimientos
* No incorporan mecanismos inteligentes de interacción con el cliente en etapas tempranas

En este sentido, se identifica una oportunidad para desarrollar una solución más accesible, enfocada en PyMEs y centrada en mejorar la experiencia del cliente desde el primer contacto.

### 2.2 Segmentación del mercado

El mercado se segmenta en dos grupos principales, de acuerdo con el tipo de usuario y su interacción con el sistema:

#### 1. Clientes externos

- Personas naturales interesadas en proyectos de construcción  
- Arquitectos e ingenieros independientes  
- Empresas constructoras e inmobiliarias  

**Este grupo se caracteriza por:**

- Tener diferentes niveles de conocimiento técnico  
- Requerir información clara, rápida y estructurada  
- Valorar la facilidad de uso y la inmediatez en la respuesta  

#### 2. Usuarios internos

- Administradores  
- Ingenieros de obra  
- Personal operativo  

Este grupo requiere:

- Herramientas para la gestión eficiente de la información  
- Acceso centralizado a solicitudes y proyectos  
- Seguimiento estructurado de actividades  

### 2.3 Clientes objetivo

El sistema se enfoca principalmente en clientes externos que buscan iniciar proyectos de construcción y requieren un canal eficiente para comunicar sus necesidades.

Se identifican los siguientes insights clave:

- Los usuarios prefieren interfaces simples e intuitivas  
- Existe una necesidad de reducir la fricción en el proceso de contacto inicial  
- La claridad en la información mejora la toma de decisiones  

Por otro lado, los usuarios internos se benefician de la estructuración de la información, lo que facilita la gestión y reduce errores en etapas posteriores.

---
## 3. Producto o Servicio

### 3.1 Descripción del Producto / Servicio
El producto desarrollado corresponde a una aplicación web de tipo cliente-servidor, diseñada para centralizar la interacción entre la empresa y sus clientes, así como la gestión inicial de los proyectos.

El sistema está compuesto por los siguientes módulos funcionales:

- **Módulo de portafolio:** permite visualizar proyectos realizados, incluyendo imágenes, descripciones y características relevantes  
- **Sistema de chatbot:** interfaz conversacional que permite recolectar información del cliente mediante lenguaje natural  
- **Módulo de solicitudes:** almacena los requerimientos capturados para su posterior procesamiento  

Durante el Sprint 1 se desarrolló una primera versión (MVP) de estos módulos, enfocada en validar la funcionalidad básica del sistema.

## 3.2 Propuesta de valor
La propuesta de valor del sistema se basa en la optimización del proceso de captación de clientes mediante el uso de tecnología.

Los principales beneficios son:
- **Automatización:** reducción de la intervención manual en la recolección de requerimientos  
- **Estandarización:** captura estructurada de la información desde el inicio  
- **Eficiencia:** disminución de tiempos en la gestión de solicitudes  
- **Experiencia de usuario:** interacción intuitiva y accesible  

El elemento diferenciador clave es la incorporación de un chatbot con inteligencia artificial, que actúa como intermediario inteligente entre el cliente y la empresa.

---
## 4. Diseño de casos de Pruebas Funcionales

### 4.1 Enfoque de pruebas
Para el Sprint 1 se definió un enfoque de pruebas funcionales manuales basadas en historias de usuario, con el objetivo de validar que cada funcionalidad implementada en el MVP cumple con los criterios de aceptación establecidos.

El diseño de las pruebas se realizó siguiendo el modelo **Given – When – Then (Dado – Cuando – Entonces)**, lo cual permite:
- Establecer condiciones iniciales claras  
- Definir acciones del usuario  
- Verificar resultados esperados de forma objetiva  

Adicionalmente, se garantizó la trazabilidad entre:
- Historia de Usuario (HU)  
- Caso de Prueba (CP)  
- Resultado de ejecución (éxito o error)  


### 4.2 Casos de prueba por historia de usuario

### US-01: Visualización de Portafolio

**Descripción:**  
Como cliente potencial, quiero ver un catálogo de proyectos pasados con fotos y descripciones, para evaluar si la experiencia de la empresa se ajusta a lo que necesito.

#### Casos de prueba asociados

**CP-01.1: Carga inicial del portafolio**

- **Dado** que el usuario accede a la página principal  
- **Cuando** navega a la sección de portafolio  
- **Entonces** el sistema debe mostrar un listado de proyectos  

**Validaciones:**
- Se renderizan múltiples tarjetas de proyectos  
- Cada tarjeta contiene imagen, título y descripción  
- No se presentan errores visuales  


**CP-01.2: Visualización de información de proyecto**

- **Dado** que el usuario visualiza el portafolio  
- **Cuando** observa una tarjeta de proyecto  
- **Entonces** debe visualizar información relevante del proyecto  

**Validaciones:**
- Imagen cargada correctamente  
- Texto legible y estructurado  
- Información consistente con los datos  

**Resultado de ejecución:**

- ✔ Portafolio cargado correctamente  
- ⚠ Algunos retrasos en carga de imágenes  
- ⚠ Posibles inconsistencias en tamaños de tarjetas  


### US-02: Filtrado de Proyectos

**Descripción:**  
Como cliente potencial, quiero poder filtrar el catálogo por tipo de obra para encontrar ejemplos similares a mi necesidad.

#### Casos de prueba asociados

**CP-02.1: Aplicación de filtro**

- **Dado** que existen categorías de proyectos  
- **Cuando** el usuario selecciona una categoría  
- **Entonces** el sistema debe mostrar únicamente proyectos de dicha categoría  

**Validaciones:**
- El listado cambia dinámicamente  
- No se recarga la página  
- Los resultados corresponden a la categoría  


**CP-02.2: Restablecimiento del filtro**

- **Dado** que un filtro ha sido aplicado  
- **Cuando** el usuario selecciona “ver todos”  
- **Entonces** el sistema debe mostrar todos los proyectos nuevamente  

**Validaciones:**
- Se restablece el listado completo  
- No quedan filtros residuales  
- La interfaz se actualiza correctamente  

**Resultado de ejecución:**

- ✔ Filtro funcional  
- ⚠ Retraso en actualización del estado en algunos casos  
- ⚠ Falta de feedback visual claro al aplicar filtro  


### US-03: Información de la Empresa

**Descripción:**  
Como visitante de la web, quiero acceder a una sección informativa de la empresa, para conocer su trayectoria, ubicación y descripciones generales.

#### Casos de prueba asociados

**CP-03.1: Acceso a la sección informativa**

- **Dado** que el usuario se encuentra en la página principal  
- **Cuando** selecciona la opción “Sobre nosotros”  
- **Entonces** debe ser redirigido a la sección informativa  

**Validaciones:**
- Navegación correcta  
- URL o vista cambia correctamente  
- No hay errores de carga  


**CP-03.2: Visualización de contenido**

- **Dado** que el usuario accede a la sección  
- **Cuando** visualiza el contenido  
- **Entonces** debe observar información de la empresa  

**Validaciones:**
- Texto institucional visible  
- Información estructurada  
- Elementos visuales correctamente renderizados  

**Resultado de ejecución:**

- ✔ Página accesible  
- ✔ Contenido visible  
- ⚠ Posibles mejoras en diseño responsive  


### US-04: Interacción con Chatbot IA

**Descripción:**  
Como cliente interesado, quiero iniciar una conversación con un asistente virtual basado en IA, para explicar mi idea de proyecto en lenguaje natural.

#### Casos de prueba asociados

**CP-04.1: Apertura del chatbot**

- **Dado** que el usuario está en la plataforma  
- **Cuando** hace clic en el botón del chat  
- **Entonces** debe desplegarse la interfaz del chatbot  

**Validaciones:**
- Chat visible en pantalla  
- Input habilitado  
- Interfaz usable  


**CP-04.2: Envío de mensaje**

- **Dado** que el chatbot está abierto  
- **Cuando** el usuario escribe un mensaje  
- **Entonces** el sistema debe procesarlo y responder  

**Validaciones:**
- Mensaje del usuario se muestra  
- Se recibe respuesta del sistema  
- Flujo conversacional continuo  


**CP-04.3: Flujo conversacional básico**

- **Dado** que el usuario interactúa con el chatbot  
- **Cuando** responde preguntas del sistema  
- **Entonces** el chatbot debe continuar la conversación de forma coherente  

**Validaciones:**
- Persistencia del contexto  
- Coherencia en respuestas  
- No se interrumpe la interacción  

**Resultado de ejecución:**

- ✔ Interfaz funcional  
- ✔ Envío y recepción de mensajes  
- ⚠ Respuestas inconsistentes en algunos casos  
- ⚠ Falta de estructuración de datos en backend  

### US-07: Bandeja de Solicitudes de Proyecto

**Descripción:**  
Como gerente comercial, quiero ver un listado de las solicitudes depuradas por la IA para poder proseguir con el proceso de iniciación del proyecto.

#### Casos de prueba asociados

**CP-07.1: Visualización de solicitudes**

- **Dado** que existen solicitudes registradas en el sistema  
- **Cuando** el usuario accede a la bandeja de solicitudes  
- **Entonces** el sistema debe mostrar un listado de solicitudes  

**Validaciones:**
- Se muestran múltiples registros  
- Cada solicitud contiene información básica (fecha, cliente, resumen)  
- No hay errores de carga  



**CP-07.2: Visualización de estado de solicitud**

- **Dado** que las solicitudes tienen un estado asociado  
- **Cuando** el usuario visualiza la bandeja  
- **Entonces** debe poder identificar el estado de cada solicitud  

**Validaciones:**
- El estado es visible (Pendiente, Cotizado, etc.)  
- El estado corresponde a la información almacenada  
- La visualización es clara para el usuario  


**Resultado de ejecución:**

- ✔ Listado de solicitudes funcional  
- ✔ Información básica visible  
- ⚠ Posibles mejoras en paginación o rendimiento con muchos registros  



### US-08: Carga de Cotizaciones

**Descripción:**  
Como estimador de costos, quiero subir un archivo Excel al sistema, para digitalizar la información automáticamente.

#### Casos de prueba asociados

**CP-08.1: Carga de archivo Excel válido**

- **Dado** que el usuario tiene un archivo Excel válido  
- **Cuando** lo carga en el sistema  
- **Entonces** el sistema debe procesar el archivo correctamente  

**Validaciones:**
- El archivo es aceptado (.xlsx)  
- Se procesa sin errores  
- Se genera la información correspondiente en el sistema  



**CP-08.2: Validación de formato de archivo**

- **Dado** que el archivo no cumple con la estructura esperada  
- **Cuando** el usuario intenta cargarlo  
- **Entonces** el sistema debe mostrar un mensaje de error  

**Validaciones:**
- Se detecta el formato inválido  
- Se muestra mensaje claro al usuario  
- No se procesa información incorrecta  



**Resultado de ejecución:**

- ✔ Carga de archivos funcional  
- ✔ Procesamiento correcto en casos válidos  
- ⚠ Errores cuando el formato no coincide exactamente  
- ⚠ Mensajes de error mejorables  



### US-09: Visualización de Cotizaciones

**Descripción:**  
Como gerente de proyectos, quiero visualizar los datos del Excel directamente en la web, para revisarlos rápidamente.

#### Casos de prueba asociados

**CP-09.1: Visualización de cotización**

- **Dado** que existe una cotización cargada en el sistema  
- **Cuando** el usuario accede a su visualización  
- **Entonces** debe ver los datos estructurados en la interfaz  

**Validaciones:**
- Los datos se muestran en formato tabular  
- La información coincide con el archivo original  
- La interfaz es clara y legible  



**CP-09.2: Cálculo de totales**

- **Dado** que la cotización contiene múltiples ítems  
- **Cuando** se visualiza la información  
- **Entonces** el sistema debe calcular y mostrar los totales correctamente  

**Validaciones:**
- Totales correctos  
- Coincidencia con el Excel  
- Actualización automática  



**Resultado de ejecución:**

- ✔ Visualización correcta de datos  
- ✔ Coincidencia con información del Excel  
- ⚠ Posibles mejoras en presentación visual  
- ⚠ Rendimiento con archivos grandes  


### US-11: Asociación de Cotización a Proyecto

**Descripción:**  
Como sistema, quiero vincular una cotización a una solicitud de cliente o un proyecto iniciado, para mantener la trazabilidad.

#### Casos de prueba asociados

**CP-11.1: Asociación de cotización a solicitud**

- **Dado** que existe una cotización y una solicitud registrada  
- **Cuando** se realiza la asociación  
- **Entonces** el sistema debe vincular correctamente ambos elementos  

**Validaciones:**
- La relación se guarda en base de datos  
- La cotización queda asociada a la solicitud correcta  
- No se generan duplicados  



**CP-11.2: Visualización de la asociación**

- **Dado** que la cotización ya está asociada  
- **Cuando** se consulta la información  
- **Entonces** debe reflejar la relación correctamente  

**Validaciones:**
- La asociación es visible en la interfaz  
- La información es consistente  
- Se mantiene la trazabilidad  



**Resultado de ejecución:**

- ✔ Asociación funcional  
- ✔ Persistencia de datos correcta  
- ⚠ Validaciones de integridad mejorables  



### US-12: Creación de Proyecto Activo

**Descripción:**  
Como administrador, quiero crear un proyecto en el sistema tras la aprobación, para iniciar la gestión operativa.

#### Casos de prueba asociados

**CP-12.1: Creación de proyecto**

- **Dado** que el usuario accede al formulario de creación  
- **Cuando** ingresa la información requerida  
- **Entonces** el sistema debe registrar el proyecto  

**Validaciones:**
- Campos obligatorios completos  
- Registro exitoso en base de datos  
- Confirmación al usuario  



**CP-12.2: Validación de campos**

- **Dado** que existen campos obligatorios  
- **Cuando** el usuario omite información  
- **Entonces** el sistema debe impedir el registro  

**Validaciones:**
- Mensajes de error claros  
- No se crea el proyecto  
- Validaciones consistentes  



**Resultado de ejecución:**

- ✔ Creación funcional  
- ✔ Validaciones básicas implementadas  
- ⚠ Mensajes de error mejorables  

---

### US-13: Registro de Personal

**Descripción:**  
Como administrador, quiero agregar empleados al sistema con sus roles técnicos, para tenerlos disponibles para asignación.

#### Casos de prueba asociados

**CP-13.1: Registro de empleado**

- **Dado** que el administrador accede al formulario  
- **Cuando** ingresa los datos del empleado  
- **Entonces** el sistema debe registrarlo correctamente  

**Validaciones:**
- Datos guardados en base de datos  
- Rol asignado correctamente  
- Confirmación de registro  



**CP-13.2: Validación de datos de entrada**

- **Dado** que el formulario requiere datos obligatorios  
- **Cuando** el usuario ingresa datos inválidos o incompletos  
- **Entonces** el sistema debe mostrar errores  

**Validaciones:**
- Validación de campos  
- Mensajes claros  
- Prevención de registros inválidos  



**Resultado de ejecución:**

- ✔ Registro funcional  
- ✔ Asignación de roles correcta  
- ⚠ Validaciones más estrictas necesarias  

---

### US-14: Asignación de Personal

**Descripción:**  
Como director de obra, quiero asignar empleados a un proyecto, para definir quién trabaja en él.

#### Casos de prueba asociados

**CP-14.1: Asignación de empleados**

- **Dado** que existen empleados y proyectos registrados  
- **Cuando** se asignan empleados a un proyecto  
- **Entonces** el sistema debe guardar la relación  

**Validaciones:**
- Asociación correcta en base de datos  
- Empleados vinculados al proyecto  
- Persistencia de la información  



**CP-14.2: Visualización de asignación**

- **Dado** que los empleados están asignados  
- **Cuando** se consulta el proyecto  
- **Entonces** deben visualizarse los empleados asociados  

**Validaciones:**
- Lista correcta de empleados  
- Información consistente  
- Interfaz clara  



**Resultado de ejecución:**

- ✔ Asignación funcional  
- ✔ Relación persistente  
- ⚠ Mejora en visualización requerida  



### US-15: Asignación de Tareas y Ayudantes

**Descripción:**  
Como director de obra, quiero asignar tareas específicas y un ayudante determinado a un trabajador vinculado a un proyecto para gestionar el personal correctamente.

#### Casos de prueba asociados

**CP-15.1: Creación de tarea**

- **Dado** que el usuario accede al módulo de tareas  
- **Cuando** crea una tarea con información válida  
- **Entonces** el sistema debe registrarla  

**Validaciones:**
- Tarea creada correctamente  
- Información almacenada  
- Confirmación visible  



**CP-15.2: Asignación de trabajador y ayudante**

- **Dado** que existen empleados asociados al proyecto  
- **Cuando** se asigna una tarea  
- **Entonces** el sistema debe vincular trabajador y ayudante  

**Validaciones:**
- Solo empleados del proyecto son asignables  
- Relación correcta  
- Persistencia en base de datos  



**Resultado de ejecución:**

- ✔ Creación de tareas funcional  
- ✔ Asignación correcta de personal  
- ⚠ Validaciones de asignación mejorables  





### 4.3 Ejecución de pruebas
Las pruebas fueron ejecutadas en un entorno local de desarrollo, validando el comportamiento del sistema en condiciones normales de uso.

Se realizaron pruebas en:
- Navegadores web modernos  
- Diferentes resoluciones de pantalla  
- Interacciones reales de usuario  

El enfoque fue validar tanto la funcionalidad como la experiencia de usuario.

### 4.4 Reporte de errores
Durante la ejecución de los casos de prueba se identificaron los siguientes tipos de errores:

#### Errores funcionales
- Retrasos en actualización de filtros  
- Respuestas inconsistentes del chatbot  

#### Errores de interfaz
- Problemas de diseño responsive  
- Inconsistencias en tamaños de componentes  

#### Errores de rendimiento
- Carga lenta de imágenes  


### 4.5 Trazabilidad HU – CP – Errores
Se estableció una relación directa entre cada historia de usuario y sus respectivos casos de prueba, lo que permitió:
- Validar el cumplimiento funcional del sistema  
- Identificar errores específicos por funcionalidad  
- Priorizar correcciones para futuros sprints  

Esta trazabilidad garantiza que el proceso de pruebas está alineado con los objetivos del Sprint y con los requerimientos del sistema.
