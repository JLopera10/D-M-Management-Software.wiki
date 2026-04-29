
## Índice

- [Finanzas](#finanzas)
  - [Presupuesto Pre-Operativo](#presupuesto-pre-operativo)
    - [Justificación General del Presupuesto](#justificación-general-del-presupuesto)
  - [Presupuesto de la Operación](#presupuesto-de-la-operación)
    - [Costos Fijos](#costos-fijos)
    - [Costos Variables](#costos-variables)
- [Gestión de Riesgos](#gestión-de-riesgos)
  - [Lista de Riesgos Identificados](#lista-de-riesgos-identificados)
    - [Matriz de Riesgos](#matriz-de-riesgos)
  - [Matriz RACI de Riesgos](#matriz-raci-de-riesgos)
  - [Estrategias de Mitigación](#estrategias-de-mitigación)
- [Pruebas](#pruebas)
  - [Protocolo de Pruebas de Usabilidad](#protocolo-de-pruebas-de-usabilidad--dm-management-software)
    - [Información General](#información-general)
    - [Protocolo](#protocolo)
  - [Estrategia de Pruebas Automáticas](#estrategia-de-pruebas-automáticas)

#Finanzas
## Presupuesto Pre-Operativo

**Duración total del proyecto:** 4 meses | **Dedicación:** Medio tiempo (20 h/sem)

---

| RUBRO | DESCRIPCIÓN | UNIDAD | COSTO UNIT. (COP) | CANT. | SUBTOTAL (COP) |
|---|---|---|---:|---:|---:|
| **PERSONAL** | Backend Developer (4 meses) | Mes | $3.200.000 | 4 | $12.800.000 |
| | Tester / QA (4 meses) | Mes | $2.200.000 | 4 | $8.800.000 |
| | Analista / Scrum Master (4 meses) | Mes | $2.800.000 | 4 | $11.200.000 |
| | UX Designer (3 meses) | Mes | $2.300.000 | 3 | $6.900.000 |
| | Frontend Developer (3 meses) | Mes | $3.000.000 | 3 | $9.000.000 |
| | Product Owner (suministrado por cliente) | Mes | $0 | 4 | $0 |
| **Subtotal Personal** | | | | | **$48.700.000** |
| **EQUIPOS** | Computadores de desarrollo | Unidad | $600.000 | 5 | $3.000.000 |
| | Periféricos y accesorios | Unidad | $150.000 | 5 | $750.000 |
| **Subtotal Equipos** | | | | | **$3.750.000** |
| **LICENCIAS Y ACTIVOS DIGITALES** | Dominio web (.com) | Unidad | $70.000 | 1 | $70.000 |
| | SSL | Unidad | $80.000 | 1 | $80.000 |
| | Herramientas de diseño y colaboración | Mes | $120.000 | 4 | $480.000 |
| **Subtotal Licencias y Activos Digitales** | | | | | **$630.000** |
| **INFRAESTRUCTURA** | Servidor AWS EC2 | Mes | $220.000 | 4 | $880.000 |
| | Base de datos PostgreSQL administrada | Mes | $140.000 | 4 | $560.000 |
| | Almacenamiento AWS S3 | Mes | $50.000 | 4 | $200.000 |
| | Consumo Gemini API | Mes | $120.000 | 4 | $480.000 |
| | Hosting frontend y despliegue | Mes | $90.000 | 4 | $360.000 |
| **Subtotal Infraestructura** | | | | | **$2.480.000** |
| **TRANSPORTE** | Reuniones presenciales y desplazamientos | Mes | $100.000 | 4 | $400.000 |
| **Subtotal Transporte** | | | | | **$400.000** |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | Registro de software y documentación | Unidad | $450.000 | 1 | $450.000 |
| **Subtotal Registro de Propiedad Intelectual** | | | | | **$450.000** |
| **PUBLICIDAD** | Diseño de material promocional y lanzamiento | Unidad | $500.000 | 1 | $500.000 |
| **Subtotal Publicidad** | | | | | **$500.000** |
| **TOTAL GENERAL** | | | | | **$56.910.000** |

---

### Justificación General del Presupuesto

**Personal:** El rubro de personal representa el mayor costo del proyecto debido a que incluye las actividades de análisis, diseño, desarrollo, pruebas y gestión del sistema durante los 4 meses de ejecución. Los valores fueron estimados con base en tarifas promedio del mercado colombiano para proyectos de desarrollo de software de medio tiempo.

**Equipos:** Se contempló un costo proporcional del uso de equipos de cómputo y periféricos necesarios para el desarrollo, pruebas y despliegue de la plataforma.

**Licencias y Activos Digitales:** Incluye la adquisición del dominio web, certificados SSL y herramientas colaborativas utilizadas para diseño, gestión y documentación del proyecto.

**Infraestructura:** Corresponde a los servicios necesarios para la operación de la plataforma, incluyendo servidores AWS, base de datos PostgreSQL, almacenamiento en la nube y el consumo estimado de la API Gemini para el chatbot inteligente.

**Transporte:** Incluye desplazamientos ocasionales para reuniones de seguimiento y validación del proyecto.

**Registro de Propiedad Intelectual:** Contempla el costo aproximado del registro del software y documentación asociada.

**Publicidad:** Incluye recursos básicos para presentación y difusión inicial de la plataforma.

---

## Presupuesto de la Operación

Una vez establecido el presupuesto para desarrollar el producto, se presenta el costo estimado de su distribución, venta y uso operativo. Se detallan los costos fijos y variables para mantener la operación.

### Costos Fijos

Costos que se mantienen independientemente del número de clientes o proyectos activos.

| RUBRO | VALOR MENSUAL APROXIMADO (COP) |
|---|---:|
| Hosting y servidor AWS EC2 | $220.000 |
| Base de datos PostgreSQL administrada | $140.000 |
| Almacenamiento AWS S3 | $50.000 |
| Dominio web | $6.000 |
| Certificado SSL | $7.000 |
| Herramientas colaborativas y gestión | $120.000 |
| Mantenimiento y soporte técnico básico | $400.000 |
| Monitoreo y respaldo del sistema | $80.000 |
| **TOTAL COSTOS FIJOS MENSUALES** | **$1.023.000** |

### Costos Variables

Costos asociados al número de clientes, uso del sistema y consumo del chatbot.

| RUBRO | VALOR POR UNIDAD O CLIENTE (COP) |
|---|---:|
| Consumo Gemini API por cliente activo | $4.000 |
| Almacenamiento adicional por proyecto | $10.000 |
| Soporte adicional por cliente | $25.000 |
| Envío de correos/notificaciones masivas | $1.500 |
| Procesamiento de nuevas cotizaciones | $3.000 |
| Consumo incremental de infraestructura AWS | $5.000 |
| **COSTO VARIABLE PROMEDIO POR CLIENTE** | **$48.500** |

---

# Gestión de Riesgos

## Lista de Riesgos Identificados

| CÓDIGO | RIESGO | DESCRIPCIÓN |
|---|---|---|
| R1 | Falla del servidor | Interrupción temporal de los servicios desplegados en AWS debido a fallas de infraestructura o configuración. |
| R2 | Caída de la base de datos | Pérdida de disponibilidad de PostgreSQL que impida consultar o almacenar información del sistema. |
| R3 | Consumo excesivo de la API Gemini | Incremento inesperado en el uso del chatbot que genere sobrecostos o limitaciones de consumo. |
| R4 | Vulnerabilidades de seguridad | Accesos no autorizados, robo de información o ataques por malas configuraciones de autenticación y permisos. |
| R5 | Retrasos en el desarrollo | Incumplimiento del cronograma debido a dificultades técnicas, académicas o de coordinación del equipo. |
| R6 | Errores en producción | Fallos funcionales detectados después del despliegue que afecten la experiencia de los usuarios. |
| R7 | Problemas de integración frontend-backend | Incompatibilidades entre React y Django durante el intercambio de datos mediante APIs. |
| R8 | Pérdida de información | Eliminación accidental de datos o fallos en los respaldos de la plataforma. |
| R9 | Baja disponibilidad del equipo | Ausencia temporal de integrantes clave por motivos académicos, personales o de salud. |
| R10 | Cambios de requisitos | Modificaciones en las necesidades del cliente durante el desarrollo que afecten tiempos y costos. |
| R11 | Bajo rendimiento del sistema | Lentitud en la plataforma debido a consultas ineficientes, múltiples usuarios o mala optimización. |
| R12 | Dependencia de servicios externos | Fallos o cambios en servicios de terceros como AWS o Gemini que afecten la operación del sistema. |
| R13 | Errores en el chatbot | Respuestas incorrectas o inconsistentes generadas por la inteligencia artificial. |
| R14 | Problemas de despliegue | Errores durante la publicación de nuevas versiones en el entorno productivo. |
| R15 | Fallos en pruebas | Cobertura insuficiente de pruebas que permita que errores críticos lleguen a producción. |
| R16 | Sobrecarga del sistema | Incremento inesperado de usuarios o solicitudes simultáneas que afecte la estabilidad y disponibilidad de la plataforma. |
| R17 | Configuración incorrecta de permisos | Asignación inadecuada de roles o permisos que permita acceso indebido a información o funcionalidades restringidas. |
| R18 | Fallos de autenticación | Problemas en el inicio de sesión o validación de usuarios que impidan el acceso al sistema. |
| R19 | Incompatibilidad entre versiones | Conflictos entre librerías, frameworks o dependencias utilizadas en frontend y backend. |
| R20 | Falta de capacitación del usuario | Dificultades de uso de la plataforma por parte de empleados o administradores debido a desconocimiento funcional. |
| R21 | Errores humanos en administración | Configuraciones incorrectas o eliminación accidental de información por parte de administradores del sistema. |
| R22 | Escalabilidad limitada | La arquitectura inicial podría no soportar un crecimiento acelerado de clientes o funcionalidades futuras. |

### Matriz de Riesgos

<img width="972" height="415" alt="image" src="https://github.com/user-attachments/assets/990cdfb4-3a60-46ba-97ea-c813f7a2d326" />


---

## Matriz RACI de Riesgos

> **R** — Responsible (Ejecuta la tarea) &nbsp;|&nbsp; **A** — Accountable (Responsable final) &nbsp;|&nbsp; **C** — Consulted (Brinda información o criterio) &nbsp;|&nbsp; **I** — Informed (Se mantiene informado)

| Código | Riesgo | Product Owner | Frontend Developer | Backend Developer | Tester / QA | UX Designer | Analista / Scrum Master |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| R1 | Falla del servidor | I | I | R | C | I | A |
| R2 | Caída de la base de datos | I | I | R | C | I | A |
| R3 | Consumo excesivo de la API Gemini | C | I | R | C | I | A |
| R4 | Vulnerabilidades de seguridad | I | C | R | C | I | A |
| R5 | Retrasos en el desarrollo | C | R | R | R | R | A |
| R6 | Errores en producción | I | R | R | C | I | A |
| R7 | Problemas de integración frontend-backend | I | R | R | C | I | A |
| R8 | Pérdida de información | I | I | R | C | I | A |
| R9 | Baja disponibilidad del equipo | C | I | I | I | I | A |
| R10 | Cambios de requisitos | A | I | I | I | C | R |
| R11 | Bajo rendimiento del sistema | I | C | R | C | I | A |
| R12 | Dependencia de servicios externos | I | I | R | C | I | A |
| R13 | Errores en el chatbot | C | I | R | C | I | A |
| R14 | Problemas de despliegue | I | C | R | C | I | A |
| R15 | Fallos en pruebas | I | C | C | R | I | A |
| R16 | Sobrecarga del sistema | I | I | R | C | I | A |
| R17 | Configuración incorrecta de permisos | I | I | R | C | I | A |
| R18 | Fallos de autenticación | I | C | R | C | I | A |
| R19 | Incompatibilidad entre versiones | I | R | R | C | I | A |
| R20 | Falta de capacitación del usuario | C | I | I | I | R | A |
| R21 | Errores humanos administrativos | C | I | R | C | I | A |
| R22 | Escalabilidad limitada | I | C | R | C | I | A |

## **Estrategias de mitigación**

**R1 - Falla del servidor:** Implementar monitoreo continuo de la infraestructura en AWS mediante alertas automáticas de disponibilidad, consumo de recursos y estado de los servicios. Adicionalmente, configurar respaldos automáticos y políticas de recuperación ante fallos para minimizar el tiempo de inactividad en caso de incidentes.

**R2 - Caída de la base de datos:** Configurar respaldos automáticos diarios de PostgreSQL, además de mecanismos de recuperación y replicación para reducir el riesgo de pérdida de información. También se recomienda monitorear el rendimiento de la base de datos y realizar mantenimientos preventivos periódicos.

**R3 - Consumo excesivo de la API Gemini:** Establecer límites de consumo mensual y monitoreo constante de las solicitudes realizadas a la API de Gemini. Optimizar los prompts enviados al chatbot para reducir tokens innecesarios y aplicar validaciones que eviten consultas repetitivas o abusivas por parte de los usuarios.

**R4 - Vulnerabilidades de seguridad:** Implementar autenticación segura, cifrado de contraseñas y manejo adecuado de permisos por roles. Además, realizar revisiones periódicas de seguridad, validación de entradas de usuario y actualizaciones constantes de dependencias para prevenir accesos no autorizados y ataques comunes.

**R5 - Retrasos en el desarrollo:** Dividir el proyecto en entregas parciales y realizar seguimiento semanal del avance mediante metodologías ágiles. Mantener una priorización clara de tareas críticas y reuniones de control para identificar bloqueos tempranamente y redistribuir cargas de trabajo cuando sea necesario.

**R6 - Errores en producción:** Mantener ambientes separados para desarrollo, pruebas y producción, realizando validaciones antes de cada despliegue. Implementar pruebas automáticas y revisiones de código para detectar errores antes de que afecten a los usuarios finales.

**R7 - Problemas de integración frontend-backend:** Definir contratos API claros desde etapas tempranas del proyecto y documentar adecuadamente las estructuras de datos. Realizar pruebas de integración frecuentes entre React y Django para identificar incompatibilidades antes de las fases finales de desarrollo.

**R8 - Pérdida de información:** Automatizar procesos de respaldo en la base de datos y almacenamiento cloud, asegurando copias periódicas de la información crítica. Adicionalmente, implementar controles de acceso y políticas de recuperación que permitan restaurar datos en caso de fallos o eliminaciones accidentales.

**R9 - Baja disponibilidad del equipo:** Mantener documentación técnica actualizada y distribuir el conocimiento entre varios integrantes para evitar dependencia excesiva de una sola persona. También se recomienda planificar tareas con anticipación y establecer mecanismos de comunicación claros para reducir impactos ante ausencias temporales.

**R10 - Cambios de requisitos:** Realizar validaciones frecuentes con el Product Owner y documentar formalmente cualquier cambio solicitado. Además, establecer un control de alcance que permita analizar el impacto de nuevas funcionalidades sobre el tiempo, costo y recursos disponibles del proyecto.

**R11 - Bajo rendimiento del sistema:** Optimizar consultas a la base de datos, reducir cargas innecesarias en el frontend y aplicar mecanismos de caché para mejorar los tiempos de respuesta. Además, monitorear constantemente el consumo de CPU, memoria y almacenamiento en AWS para detectar cuellos de botella antes de que afecten la experiencia del usuario.

**R12 - Dependencia de servicios externos:** Mantener configuraciones de respaldo y mecanismos de contingencia para reducir el impacto de fallos en servicios como AWS o Gemini. También se recomienda monitorear la disponibilidad de estos servicios y diseñar la arquitectura de manera que algunos módulos puedan seguir operando parcialmente ante interrupciones externas.

**R13 - Errores en el chatbot:** Validar continuamente las respuestas generadas por Gemini mediante pruebas funcionales y revisión de escenarios frecuentes. Ajustar prompts y parámetros del modelo para mejorar la precisión de las respuestas y establecer mensajes de contingencia cuando la IA no pueda responder adecuadamente.

**R14 - Problemas de despliegue:** Automatizar el proceso de despliegue utilizando pipelines y configuraciones estandarizadas para reducir errores manuales. Además, mantener ambientes separados de desarrollo, pruebas y producción, permitiendo validar nuevas versiones antes de publicarlas definitivamente.

**R15 - Fallos en pruebas:** Incrementar la cobertura de pruebas unitarias, funcionales y de integración durante todo el ciclo de desarrollo. Complementar esto con revisiones de código y pruebas manuales en funcionalidades críticas para reducir la probabilidad de errores en producción.

**R16 - Sobrecarga del sistema:** Configurar mecanismos de escalabilidad automática en AWS y monitorear constantemente el tráfico y consumo de recursos. También se recomienda optimizar consultas y limitar procesos innecesarios para garantizar estabilidad incluso ante incrementos inesperados de usuarios.

**R17 - Configuración incorrecta de permisos:** Implementar validaciones estrictas de roles y permisos en backend y frontend, además de realizar auditorías periódicas sobre los accesos asignados a cada usuario. Esto permitirá prevenir accesos indebidos a funcionalidades o información sensible.

**R18 - Fallos de autenticación:** Implementar mecanismos robustos de validación de sesiones, manejo seguro de tokens y políticas de recuperación de contraseñas. También es importante realizar pruebas periódicas sobre el flujo de autenticación para detectar errores o vulnerabilidades tempranamente.

**R19 - Incompatibilidad entre versiones:** Mantener un control de versiones claro para dependencias y librerías utilizadas en React, Django y PostgreSQL. Además, utilizar entornos controlados y realizar pruebas de compatibilidad antes de actualizar frameworks o paquetes críticos.

**R20 - Falta de capacitación del usuario:** Elaborar manuales de usuario, guías rápidas y sesiones básicas de capacitación para facilitar la adopción de la plataforma. También se recomienda incluir interfaces intuitivas y mensajes de ayuda dentro del sistema para reducir errores de uso.

**R21 - Errores humanos administrativos:** Implementar validaciones y confirmaciones antes de ejecutar acciones críticas como eliminación o modificación de información importante. Además, restringir funcionalidades sensibles mediante permisos específicos y mantener registros de auditoría sobre acciones administrativas.

**R22 - Escalabilidad limitada:** Diseñar la arquitectura del sistema de forma modular y desacoplada para facilitar futuras ampliaciones. Adicionalmente, realizar pruebas de carga periódicas y monitorear el comportamiento de la infraestructura para anticipar necesidades de crecimiento.


#Pruebas 
## Protocolo de Pruebas de Usabilidad – D&M Management Software
 
### Información General
 
| Campo | Descripción |
|---|---|
| **Nombre del proyecto** | D&M Management Software |
| **Tipo de sistema** | Plataforma web de gestión empresarial con chatbot inteligente |
| **Objetivo de la prueba** | Evaluar la facilidad de uso, eficiencia, comprensión y satisfacción de los usuarios al interactuar con la plataforma |
| **Usuarios objetivo** | Clientes externos, administradores y personal operativo |
| **Modalidad** | Prueba moderada presencial o remota |
| **Duración estimada por sesión** | 30 – 45 minutos |
| **Cantidad estimada de participantes** | 5 – 10 usuarios |
| **Herramientas de apoyo** | Navegador web, grabación de pantalla, formulario de observaciones y encuesta de satisfacción |
 
---
 
### Protocolo
 
| Categoría | Puntos de revisión / preguntas |
|---|---|
| **Tareas** | • ¿Los usuarios logran navegar fácilmente por el portafolio de proyectos? <br> • ¿Los usuarios comprenden cómo iniciar interacción con el chatbot? <br> • ¿Los participantes logran solicitar una cotización sin ayuda? <br> • ¿Los administradores pueden gestionar empleados y obras correctamente? <br> • ¿Las tareas representan procesos reales de clientes y personal interno? <br> • ¿La redacción de las tareas es clara y comprensible para usuarios no técnicos? |
| **Hipótesis y preguntas** | • Se espera que los usuarios puedan completar las tareas principales sin asistencia externa. <br> • Se espera que el chatbot reduzca el tiempo necesario para recolectar información de un nuevo proyecto. <br> • Se espera que los administradores comprendan fácilmente la gestión de tareas y personal. <br> • ¿Los usuarios entienden claramente la navegación de la plataforma? <br> • ¿La interfaz transmite correctamente la información de servicios y proyectos? <br> • ¿El flujo de generación de cotizaciones es intuitivo? <br> • ¿Los tiempos de ejecución de tareas son adecuados? <br> • ¿Los usuarios se sienten satisfechos con la experiencia general del sistema? <br> • ¿Los errores cometidos por los usuarios son mínimos y recuperables? |
| **Criterios de evaluación** | • Tiempo promedio para completar cada tarea. <br> • Porcentaje de usuarios que completan exitosamente las tareas. <br> • Cantidad de errores cometidos durante la interacción. <br> • Número de veces que el usuario solicita ayuda. <br> • Nivel de satisfacción reportado al finalizar la prueba. <br> • Facilidad percibida de navegación y comprensión de la interfaz. |
| **Escenarios de prueba** | • Consultar el portafolio de proyectos. <br> • Iniciar conversación con el chatbot. <br> • Solicitar una cotización proporcionando datos del proyecto. <br> • Iniciar sesión como administrador. <br> • Registrar un empleado. <br> • Asignar personal a una obra. <br> • Actualizar el estado de una tarea u obra. <br> • Consultar reportes básicos del sistema. |
| **Observaciones del evaluador** | • Registrar dudas frecuentes de los usuarios. <br> • Identificar puntos donde los usuarios se detienen o presentan confusión. <br> • Detectar problemas de navegación, accesibilidad o comprensión visual. <br> • Registrar comentarios espontáneos realizados durante la prueba. |
| **Resultados esperados** | • Los usuarios completan la mayoría de tareas sin asistencia. <br> • El chatbot facilita la recolección de información inicial. <br> • Los administradores logran gestionar información sin dificultad significativa. <br> • La plataforma presenta una experiencia intuitiva y consistente. |
| **Acciones posteriores** | • Corregir problemas de navegación identificados. <br> • Optimizar flujos complejos o poco intuitivos. <br> • Ajustar mensajes, formularios y elementos visuales según retroalimentación obtenida. <br> • Repetir pruebas después de aplicar mejoras críticas. |


## **Estrategia de Pruebas Automáticas**

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| **US-01 – Visualización de Portafolio (Carga de proyectos desde backend)** | Pruebas de Integración | Se valida la correcta comunicación entre React y la API de Django para obtener el listado de proyectos, incluyendo imágenes, títulos y descripciones almacenadas en PostgreSQL. |
| **US-01 – Visualización de Portafolio (Renderizado de tarjetas de proyecto)** | Pruebas Unitarias | Permite verificar que cada componente visual renderice correctamente la información recibida y maneje estados vacíos o errores de carga. |
| **US-01 – Visualización de Portafolio (Navegación completa del usuario)** | Pruebas E2E | Se valida el flujo completo desde que el usuario ingresa al catálogo hasta que visualiza detalles de un proyecto específico. |
| **US-01 – Flujo alternativo: fallo de carga de proyectos** | Pruebas de Escenarios | Permite verificar que el sistema muestre mensajes adecuados cuando la API no responde o no existen proyectos registrados. |
| **US-02 – Filtrado de Proyectos (Lógica de filtrado por categoría)** | Pruebas Unitarias | Se valida que el algoritmo de filtrado muestre únicamente los proyectos correspondientes al tipo de obra seleccionado. |
| **US-02 – Filtrado de Proyectos (Integración filtro + backend)** | Pruebas de Integración | Permite comprobar que los filtros aplicados desde frontend generen correctamente las consultas hacia el backend y devuelvan resultados válidos. |
| **US-02 – Filtrado de Proyectos (Experiencia completa del filtrado)** | Pruebas E2E | Se valida el comportamiento del usuario al seleccionar filtros, cambiar categorías y limpiar filtros activos. |
| **US-02 – Flujo alternativo: filtro sin resultados** | Pruebas de Escenarios | Permite comprobar que el sistema informe correctamente cuando no existan proyectos asociados al filtro seleccionado. |
| **US-03 – Información de la Empresa (Renderizado de contenido institucional)** | Pruebas Unitarias | Se valida que los componentes de la sección “Sobre Nosotros” carguen correctamente textos, imágenes y elementos informativos. |
| **US-03 – Información de la Empresa (Disponibilidad de la página)** | Pruebas E2E | Se valida que los usuarios puedan acceder correctamente a la sección desde la navegación principal de la plataforma. |
| **US-03 – Integración de contenido administrativo** | Pruebas de Integración | Permite verificar que la información administrada desde backend se visualice correctamente en frontend. |
| **US-03 – Flujo alternativo: contenido incompleto** | Pruebas de Escenarios | Permite validar el comportamiento del sistema cuando existan campos vacíos, imágenes faltantes o errores en el contenido institucional. |
| **US-04 – Interacción con Chatbot IA (Conexión con Gemini API)** | Pruebas de Integración | Se valida la correcta comunicación entre Django y la API de Gemini, incluyendo envío y recepción de mensajes. |
| **US-04 – Interacción con Chatbot IA (Manejo del estado del chat)** | Pruebas Unitarias | Permite validar el manejo de mensajes, historial de conversación y actualización del estado visual del chat en React. |
| **US-04 – Conversación completa cliente-chatbot** | Pruebas E2E | Se valida el flujo completo desde que el usuario inicia el chat hasta recibir respuestas de la IA. |
| **US-04 – Flujo alternativo: falla en la API Gemini** | Pruebas de Escenarios | Permite verificar que el sistema maneje correctamente errores de conexión, tiempos de espera o respuestas inválidas de la IA. |
| **US-05 – Depuración de Requerimientos (Extracción de datos clave)** | Pruebas de Propiedades | Permite validar que el sistema identifique correctamente atributos como área, ubicación y presupuesto en múltiples formatos de entrada. |
| **US-05 – Depuración de Requerimientos (Lógica conversacional)** | Pruebas Unitarias | Se valida que la IA formule preguntas adicionales cuando falten datos importantes dentro de la conversación. |
| **US-05 – Flujo completo de depuración conversacional** | Pruebas E2E | Permite comprobar que el chatbot recopile progresivamente toda la información requerida antes de finalizar la solicitud. |
| **US-05 – Flujo alternativo: respuestas ambiguas o incompletas** | Pruebas de Escenarios | Se valida que el chatbot detecte información insuficiente y solicite aclaraciones adicionales al usuario antes de continuar. |
| **US-06 – Envío de Solicitud Depurada (Validación de datos antes del envío)** | Pruebas Unitarias | Permite validar que el formulario verifique correctamente la existencia y formato de los datos recolectados por el chatbot antes de enviarlos al backend. |
| **US-06 – Persistencia de solicitudes en base de datos** | Pruebas de Integración | Se valida la correcta comunicación entre frontend, backend y PostgreSQL para almacenar solicitudes de proyectos. |
| **US-06 – Flujo completo de confirmación y envío** | Pruebas E2E | Permite validar todo el proceso desde la confirmación de datos por parte del cliente hasta el almacenamiento exitoso de la solicitud. |
| **US-06 – Flujo alternativo: información incompleta o inválida** | Pruebas de Escenarios | Se valida que el sistema impida enviar solicitudes incompletas y muestre mensajes de error adecuados. |
| **US-07 – Bandeja de Solicitudes de Proyecto (Consulta de solicitudes)** | Pruebas de Integración | Permite validar la obtención correcta de solicitudes almacenadas desde PostgreSQL hacia la interfaz administrativa. |
| **US-07 – Renderizado de bandeja de solicitudes** | Pruebas Unitarias | Se verifica que las tablas, tarjetas o listas de solicitudes se rendericen correctamente con sus respectivos estados y datos. |
| **US-07 – Navegación y visualización administrativa completa** | Pruebas E2E | Permite comprobar el flujo completo del gerente comercial al ingresar y revisar solicitudes depuradas. |
| **US-07 – Flujo alternativo: bandeja vacía** | Pruebas de Escenarios | Se valida el comportamiento del sistema cuando no existen solicitudes registradas. |
| **US-08 – Carga de Cotizaciones (Carga de archivo Excel)** | Pruebas Unitarias | Permite validar formatos permitidos, tamaño de archivo y restricciones antes del procesamiento del Excel. |
| **US-08 – Procesamiento del Excel en backend** | Pruebas de Integración | Se valida la correcta lectura y procesamiento del archivo Excel desde Django hacia la base de datos. |
| **US-08 – Flujo completo de digitalización de cotización** | Pruebas E2E | Permite verificar el proceso completo desde la carga del archivo hasta la visualización de la información digitalizada. |
| **US-08 – Flujo alternativo: archivo inválido o corrupto** | Pruebas de Escenarios | Se valida que el sistema detecte archivos incorrectos y muestre mensajes claros de error al usuario. |
| **US-09 – Visualización de Cotizaciones (Consulta de información digitalizada)** | Pruebas de Integración | Permite validar que los datos procesados desde el Excel se recuperen correctamente desde PostgreSQL. |
| **US-09 – Renderizado de datos de cotización** | Pruebas Unitarias | Se valida que tablas, valores y detalles de cotización se muestren correctamente en frontend. |
| **US-09 – Flujo completo de consulta de cotización** | Pruebas E2E | Se valida el recorrido completo del gerente desde el acceso a la bandeja hasta la visualización detallada de la cotización. |
| **US-09 – Flujo alternativo: cotización inexistente o incompleta** | Pruebas de Escenarios | Permite validar el manejo de errores cuando los datos de la cotización no existen o presentan inconsistencias. |
| **US-10 – Generación de PDF (Construcción del documento PDF)** | Pruebas Unitarias | Se valida que la lógica de generación construya correctamente el PDF con formato, datos y estructura esperada. |
| **US-10 – Generación de PDF desde backend** | Pruebas de Integración | Permite verificar que Django genere correctamente archivos PDF utilizando la información almacenada en la base de datos. |
| **US-10 – Descarga completa de cotización en PDF** | Pruebas E2E | Se valida el flujo completo desde la solicitud del usuario hasta la descarga exitosa del documento. |
| **US-10 – Flujo alternativo: error en generación del PDF** | Pruebas de Escenarios | Permite comprobar que el sistema gestione correctamente errores de generación o archivos corruptos. |
| **US-11 – Asociación de Cotización a Proyecto (Relación entre entidades)** | Pruebas Unitarias | Se valida la lógica encargada de relacionar correctamente una cotización con una solicitud existente. |
| **US-11 – Persistencia de asociación en base de datos** | Pruebas de Integración | Permite verificar que las relaciones entre proyectos y cotizaciones se almacenen correctamente en PostgreSQL. |
| **US-11 – Flujo completo de vinculación administrativa** | Pruebas E2E | Se valida el proceso completo de selección y asociación de una cotización desde la interfaz administrativa. |
| **US-11 – Flujo alternativo: proyecto inexistente o duplicado** | Pruebas de Escenarios | Permite comprobar que el sistema detecte inconsistencias y evite asociaciones inválidas o repetidas. |
| **US-12 – Creación de Proyecto Activo (Validación de datos del proyecto)** | Pruebas Unitarias | Permite validar reglas de negocio, campos obligatorios y formatos antes de crear un proyecto activo. |
| **US-12 – Registro de proyecto en backend y base de datos** | Pruebas de Integración | Se valida la correcta persistencia del proyecto activo en PostgreSQL mediante las APIs de Django. |
| **US-12 – Flujo completo de creación de proyecto** | Pruebas E2E | Permite verificar el recorrido completo del administrador desde el formulario hasta la creación exitosa del proyecto. |
| **US-12 – Flujo alternativo: datos incompletos o duplicados** | Pruebas de Escenarios | Se valida que el sistema impida registrar proyectos con información inválida o repetida. |
| **US-13 – Registro de Personal (Validación de datos de empleados)** | Pruebas Unitarias | Permite validar reglas de negocio, campos obligatorios, formatos de correo, identificación y restricciones antes de registrar un empleado. |
| **US-13 – Persistencia de empleados en base de datos** | Pruebas de Integración | Se valida la correcta comunicación entre frontend, backend y PostgreSQL para almacenar información del personal. |
| **US-13 – Flujo completo de registro de empleados** | Pruebas E2E | Permite verificar el proceso completo desde el diligenciamiento del formulario hasta la creación exitosa del empleado. |
| **US-13 – Flujo alternativo: empleado duplicado o datos inválidos** | Pruebas de Escenarios | Se valida que el sistema detecte registros repetidos o información incorrecta y muestre mensajes apropiados. |
| **US-14 – Asignación de Personal (Lógica de asignación a proyectos)** | Pruebas Unitarias | Permite validar las reglas de asignación de empleados según disponibilidad, rol y proyecto seleccionado. |
| **US-14 – Relación empleado-proyecto en base de datos** | Pruebas de Integración | Se valida que las asignaciones realizadas desde frontend se almacenen correctamente en PostgreSQL mediante Django. |
| **US-14 – Flujo completo de asignación de personal** | Pruebas E2E | Permite verificar el recorrido completo del director desde la selección del proyecto hasta la asignación exitosa del personal. |
| **US-14 – Flujo alternativo: empleado no disponible o proyecto inexistente** | Pruebas de Escenarios | Se valida que el sistema impida asignaciones inválidas y notifique adecuadamente los errores encontrados. |
| **US-15 – Asignación de Tareas y Ayudantes (Validación de tareas)** | Pruebas Unitarias | Permite validar campos obligatorios, fechas, prioridades y reglas de asignación antes de registrar tareas. |
| **US-15 – Integración de tareas con empleados y proyectos** | Pruebas de Integración | Se valida la correcta relación entre tareas, trabajadores y ayudantes dentro de la base de datos. |
| **US-15 – Flujo completo de asignación de tareas** | Pruebas E2E | Permite comprobar el proceso completo de creación, asignación y visualización de tareas dentro del sistema. |
| **US-15 – Flujo alternativo: conflictos de asignación o datos incompletos** | Pruebas de Escenarios | Se valida que el sistema detecte inconsistencias como tareas duplicadas, empleados ocupados o formularios incompletos. |
| **US-16 – Reporte de Avance (Cálculo de progreso del proyecto)** | Pruebas Unitarias | Permite validar la lógica encargada de calcular porcentajes de avance y estados de tareas asociadas al proyecto. |
| **US-16 – Consulta de avances desde backend** | Pruebas de Integración | Se valida que los datos de progreso obtenidos desde PostgreSQL sean consistentes y se reflejen correctamente en frontend. |
| **US-16 – Flujo completo de visualización de avances** | Pruebas E2E | Permite verificar que el director pueda acceder correctamente al estado general del proyecto y sus tareas. |
| **US-16 – Flujo alternativo: tareas sin actualizar o datos inconsistentes** | Pruebas de Escenarios | Se valida que el sistema maneje adecuadamente proyectos sin avances registrados o con información incompleta. |
| **US-17 – Monitoreo de Tareas y Ayudantes (Renderizado del tablero de estado)** | Pruebas Unitarias | Permite validar el comportamiento de componentes visuales como tableros Kanban, estados y listas de tareas. |
| **US-17 – Integración de estados y tareas en tiempo real** | Pruebas de Integración | Se valida la correcta sincronización de estados de tareas entre frontend, backend y base de datos. |
| **US-17 – Flujo completo de monitoreo operativo** | Pruebas E2E | Permite comprobar el recorrido completo del director al consultar estados, responsables y progreso de tareas. |
| **US-17 – Flujo alternativo: tareas sin responsable o estados inválidos** | Pruebas de Escenarios | Se valida que el sistema detecte inconsistencias en la asignación o seguimiento de tareas y muestre alertas adecuadas. |
| **US-18 – Inicio de Sesión Seguro (Validación de credenciales)** | Pruebas Unitarias | Permite validar reglas de autenticación, formatos de entrada y manejo de credenciales antes de enviar solicitudes al backend. |
| **US-18 – Autenticación con backend y generación de sesión/token** | Pruebas de Integración | Se valida la correcta comunicación entre React, Django y PostgreSQL para autenticar usuarios y generar tokens o sesiones seguras. |
| **US-18 – Flujo completo de inicio de sesión** | Pruebas E2E | Permite verificar el proceso completo desde el ingreso de credenciales hasta el acceso exitoso a la plataforma. |
| **US-18 – Flujo alternativo: credenciales inválidas** | Pruebas de Escenarios | Se valida que el sistema rechace accesos inválidos y muestre mensajes adecuados sin comprometer información sensible. |
| **US-19 – Control de Acceso (Validación de permisos por rol)** | Pruebas Unitarias | Permite validar la lógica encargada de restringir funcionalidades según el rol del usuario autenticado. |
| **US-19 – Protección de rutas y APIs** | Pruebas de Integración | Se valida que Django y React restrinjan correctamente el acceso a endpoints y vistas protegidas. |
| **US-19 – Flujo completo de acceso según rol** | Pruebas E2E | Permite verificar que cada tipo de usuario visualice únicamente las funcionalidades autorizadas. |
| **US-19 – Flujo alternativo: intento de acceso no autorizado** | Pruebas de Escenarios | Se valida que el sistema bloquee accesos indebidos y redireccione correctamente a páginas seguras o mensajes de error. |
| **US-20 – Dashboard de Proyectos (Cálculo de métricas y estadísticas)** | Pruebas Unitarias | Permite validar la lógica encargada de calcular indicadores, porcentajes y métricas del negocio. |
| **US-20 – Integración de información consolidada** | Pruebas de Integración | Se valida que los datos provenientes de múltiples módulos sean recuperados correctamente desde PostgreSQL y procesados por Django. |
| **US-20 – Flujo completo de visualización del dashboard** | Pruebas E2E | Permite verificar el recorrido completo del dueño o administrador al consultar el resumen general del negocio. |
| **US-20 – Flujo alternativo: ausencia de datos o métricas inconsistentes** | Pruebas de Escenarios | Se valida el comportamiento del sistema cuando no existen registros suficientes o se presentan inconsistencias en la información mostrada. |
| **US-21 – Gestión de Perfil de Usuario (Validación de cambio de contraseña)** | Pruebas Unitarias | Permite validar políticas de seguridad como longitud mínima, complejidad y coincidencia de contraseñas. |
| **US-21 – Actualización de credenciales en backend** | Pruebas de Integración | Se valida que la nueva contraseña sea almacenada correctamente en PostgreSQL utilizando mecanismos seguros de cifrado. |
| **US-21 – Flujo completo de actualización de perfil** | Pruebas E2E | Permite comprobar el proceso completo desde la edición del perfil hasta la confirmación exitosa del cambio de contraseña. |
| **US-21 – Flujo alternativo: contraseña incorrecta o inválida** | Pruebas de Escenarios | Se valida que el sistema rechace cambios inválidos y muestre mensajes claros al usuario. |
| **US-22 – Logout (Cierre seguro de sesión)** | Pruebas Unitarias | Permite validar la eliminación correcta de tokens, sesiones y estados de autenticación en frontend. |
| **US-22 – Invalidación de sesión en backend** | Pruebas de Integración | Se valida que Django invalide correctamente sesiones o tokens activos al cerrar sesión. |
| **US-22 – Flujo completo de cierre de sesión** | Pruebas E2E | Permite verificar el proceso completo desde que el usuario solicita cerrar sesión hasta la redirección segura fuera del sistema. |
| **US-22 – Flujo alternativo: expiración o sesión inválida** | Pruebas de Escenarios | Se valida que el sistema maneje correctamente sesiones expiradas o inválidas sin comprometer la seguridad de la aplicación. |