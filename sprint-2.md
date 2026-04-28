# SPRINT 2 

##  4. FINANZAS

### 4.1 Presupuesto Pre-Operación

Este presupuesto estima los recursos necesarios para el desarrollo del sistema hasta su entrega como producto funcional (MVP), considerando tanto recursos humanos como tecnológicos.

| RUBROS | DESCRIPCIÓN | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|--------|------------|--------|---------------|----------|----------|
| PERSONAL (Desarrolladores) | Desarrollo frontend, backend e integración | Mes | $2.000.000 COP | 3 | $6.000.000 |
| PERSONAL (Diseño UX/UI) | Diseño de interfaces, experiencia de usuario | Mes | $1.500.000 COP | 1 | $1.500.000 |
| EQUIPOS (Computadores) | Equipos de desarrollo para el equipo | Unidad | $3.000.000 COP | 2 | $6.000.000 |
| LICENCIAS / ACTIVOS DIGITALES | Herramientas como Figma, servicios cloud, APIs IA | Mes | $300.000 COP | 3 | $900.000 |
| TRANSPORTE | Desplazamientos para reuniones o pruebas | Mes | $200.000 COP | 3 | $600.000 |
| REGISTRO PROPIEDAD INTELECTUAL | Registro del software como activo digital | Único | $500.000 COP | 1 | $500.000 |
| PUBLICIDAD INICIAL | Difusión básica del producto (digital) | Campaña | $1.000.000 COP | 1 | $1.000.000 |

### **TOTAL PRE-OPERACIÓN: $16.500.000 COP**

####  Consideraciones

- Este presupuesto representa un escenario **ideal de desarrollo comercial**, no el contexto académico.
- En la práctica del proyecto, estos costos no se ejecutan directamente, ya que:
  - El equipo de desarrollo es parte del curso
  - Se utilizan herramientas gratuitas o versiones educativas
- Permite proyectar el costo real si el producto se llevara al mercado

---

### 4.2 Presupuesto de Operación

El presupuesto de operación contempla los costos necesarios para mantener el sistema en funcionamiento una vez desplegado, considerando una escala pequeña acorde al MVP desarrollado.

---

###  Costos Fijos (Mensuales)

| Rubro | Descripción | Valor mensual |
|------|------------|--------------|
| Hosting / Servidores | Infraestructura cloud para backend y base de datos | $30.000 COP |
| Dominio web | Registro y mantenimiento del dominio del sistema | $5.000 COP |
| Servicios externos | Posibles servicios adicionales (CDN, almacenamiento básico) | $10.000 COP |

 **Total costos fijos: $45.000 COP/mes**

---

###  Costos Variables

| Rubro | Descripción | Valor por unidad |
|------|------------|------------------|
| Consumo API IA (Gemini) | Uso de chatbot basado en IA (versión gratuita) | $0 |
| Procesamiento de datos | Manejo de solicitudes y cotizaciones | $0 |
| Soporte técnico | No contemplado en el modelo actual | $0 |

 **Total variable estimado: $0 COP por cliente**

---

###  Consideraciones

- Se utilizan **API Keys gratuitas de Gemini**, suficientes para el volumen de usuarios esperado en el MVP  
- No se contempla soporte técnico ni mantenimiento continuo, ya que:
  - El sistema se entrega como producto final  
  - No existe vinculación del equipo como proveedor del servicio  
- Los costos reflejan únicamente la infraestructura mínima necesaria  
- En caso de escalabilidad, los costos aumentarían principalmente en:
  - Consumo de APIs  
  - Capacidad de servidores  
  - Almacenamiento  

---

##  5. RIESGOS

### 5.1 Inventario de Riesgos

Se identifican riesgos tanto a nivel técnico como operativo, considerando la naturaleza del sistema y su arquitectura.

| Código | Riesgo | Descripción | Causa | Consecuencia |
|--------|--------|------------|-------|-------------|
| R1 | Falla del servidor | Caída del sistema por problemas de hosting | Fallos en infraestructura | Interrupción del servicio |
| R2 | Respuestas incorrectas del chatbot | IA genera información incoherente | Limitaciones del modelo IA | Mala captura de requerimientos |
| R3 | Pérdida de datos | Fallos en base de datos | Errores en persistencia | Pérdida de información crítica |
| R4 | Bajo rendimiento | Lentitud en carga o procesamiento | Consultas ineficientes | Mala experiencia de usuario |
| R5 | Baja adopción del sistema | Usuarios no utilizan la plataforma | Mala UX o falta de confianza | Pérdida de valor del producto |
| R6 | Errores en carga de Excel | Archivos con formato incorrecto | Falta de validaciones robustas | Fallos en cotizaciones |
| R7 | Problemas de integración | Fallos entre frontend y backend | APIs mal definidas | Datos inconsistentes |

---

### 5.2 Matriz Probabilidad – Impacto

<img width="800" height="500" alt="grafico matriz de riesgos con tabla profesional azul" src="https://github.com/user-attachments/assets/e3b581e8-2384-4adf-86f2-5768f0059b65" />

---

### 5.3 Matriz RACI

| Actividad | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|----------|-------------------|------------------|---------------|-------------|
| Identificar riesgos | A | R | C | I |
| Analizar riesgos | C | R | A | I |
| Definir estrategias | C | R | A | I |
| Implementar mitigación | I | R | A | C |
| Seguimiento y control | I | R | A | C |

---

### 5.4 Estrategias de Mitigación

| Riesgo | Estrategia | Responsable | Acción específica |
|--------|-----------|------------|------------------|
| R1 | Uso de infraestructura confiable | TL | Implementar servicios cloud estables |
| R2 | Mejora del chatbot | TL | Ajuste de prompts y validaciones |
| R3 | Backups automáticos | TL | Programar copias periódicas |
| R4 | Optimización del sistema | TL | Mejorar consultas y frontend |
| R5 | Mejora UX/UI | PO | Ajustar interfaz según feedback |
| R6 | Validaciones estrictas | TL | Verificar estructura de archivos |
| R7 | Pruebas de integración | SM / TL | Testing continuo entre módulos |

---

###  Enfoque general de riesgos

- Se priorizan riesgos de **integración y calidad de datos**, ya que el sistema depende de múltiples módulos conectados  
- Se da especial importancia al chatbot, por ser el componente diferenciador  
- Las estrategias están orientadas a:
  - Prevención  
  - Detección temprana  
  - Reducción del impacto  
---

#  6. PROTOCOLO DE PRUEBAS DE USABILIDAD

El protocolo de pruebas de usabilidad se define con el objetivo de evaluar la interacción real de los usuarios con el sistema, considerando tanto el flujo de clientes externos como el de usuarios internos. En este Sprint se prioriza validar la comprensión del sistema, la facilidad de uso y la coherencia del flujo completo de negocio.

---

##  Protocolo

###  Tareas

Las tareas fueron diseñadas para representar objetivos reales de los usuarios y cubrir las funcionalidades principales del sistema (historias de usuario del Sprint 1 y mejoras del Sprint 2).

**Flujo de cliente externo:**

pedirle al cliente que: 
- Navegue por el portafolio de proyectos disponibles (US-01)  
- Aplique filtros para encontrar proyectos similares (US-02)  
- Consulte la información de la empresa (US-03)  
- Inicie una interacción con el chatbot (US-04)  
- Describa una idea de proyecto mediante lenguaje natural (US-04)  

Estas tareas permiten evaluar la primera interacción del usuario con la plataforma, su capacidad de exploración y la facilidad para iniciar un proceso de solicitud.

**Flujo de usuario interno:**

pedirle al usuario que:
- Visualice las solicitudes generadas por el chatbot (US-07)  
- Cargue una cotización en formato Excel (US-08)  
- Revise la cotización estructurada en el sistema (US-09)  
- Asocie la cotización a una solicitud (US-11)  
- Creae un proyecto activo (US-12)  
- Registre personal técnico (US-13)  
- Asigne personal al proyecto (US-14)  
- Cree tareas y asignar ayudantes (US-15)  

Estas tareas representan el flujo operativo completo, permitiendo validar la continuidad del sistema desde la captación del cliente hasta la gestión del proyecto.

 Las tareas están redactadas de forma clara y comprensible  
 Representan objetivos reales del usuario  
 Cubren el flujo completo del sistema  

---

###  Hipótesis y Preguntas

#### Hipótesis

Las hipótesis se plantean con base en las mejoras realizadas durante el Sprint 2:

- H1: Los usuarios pueden navegar el sistema e identificar sus funcionalidades sin necesidad de capacitación previa  
- H2: El chatbot permite recolectar información suficiente y estructurada para generar solicitudes útiles  
- H3: El flujo completo (solicitud → cotización → proyecto) es comprensible para los usuarios internos  
- H4: Las mejoras implementadas en la interfaz reducen la confusión y los errores de interacción  
- H5: La integración entre módulos disminuye la necesidad de reprocesos  

---

#### Preguntas de investigación

- ¿El usuario entiende cómo iniciar la interacción con el sistema?  
- ¿El chatbot guía adecuadamente la conversación?  
- ¿La información recolectada es clara y útil para el procesamiento interno?  
- ¿El flujo entre módulos es intuitivo o presenta interrupciones?  
- ¿Existen puntos donde el usuario duda o comete errores?  
- ¿El sistema proporciona feedback claro en acciones como carga, error o éxito?  

---

#### Criterios de evaluación

Los criterios definidos permiten medir la usabilidad de forma objetiva:

- Tiempo de ejecución de cada tarea  
- Tasa de éxito (porcentaje de tareas completadas sin ayuda)  
- Número de errores cometidos por el usuario  
- Cantidad de reprocesos necesarios  
- Nivel de satisfacción del usuario (escala cualitativa)  

Adicionalmente se evaluará:

- Claridad de la interfaz  
- Consistencia visual  
- Percepción de rapidez del sistema  

---

## 6. PRUEBAS AUTOMÁTICAS DE SOFTWARE

Estrategia definida para garantizar la calidad, estabilidad y correcto funcionamiento del sistema mediante pruebas automatizadas.

Las pruebas automáticas se enfocan principalmente en:

- Validación de lógica de negocio (backend)
- Integración entre módulos (frontend – backend – base de datos)
- Verificación de flujos completos del sistema (E2E)

Estas pruebas complementan las pruebas manuales realizadas en el Sprint 1, permitiendo detectar errores de forma temprana y evitar regresiones en el sistema.

---

###  Requisitos Técnicos de Pruebas

- **Cobertura mínima:**  
  Cada funcionalidad debe contar con al menos:
  -  1 prueba de flujo normal (Happy Path)  
  -  1 prueba de flujo alternativo (error o caso inválido)

- **Tipos de pruebas utilizadas:**
  - Pruebas de integración
  - Pruebas E2E (End-to-End)
  - Pruebas unitarias (validaciones específicas)

- **CI/CD (Integración continua):**
  - Ejecución automática en cada Pull Request  
  - No se permite merge si existen pruebas fallidas  

- **Análisis estático:**
  - Revisión de errores de código detectados en Sprint 1  
  - Mejora de calidad y buenas prácticas  

---

##  Funcionalidad: Portafolio de Proyectos (US-01, US-02)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Carga de proyectos desde backend | Integración | Se valida que el endpoint entregue correctamente los datos y que estos se rendericen en el frontend |
| Visualización de tarjetas de proyectos | Integración | Se comprueba que cada proyecto contiene imagen, título y descripción |
| Filtrado por categoría (Happy Path) | Integración | Se valida que el filtro retorne únicamente los proyectos correspondientes |
| Restablecer filtro | Integración | Se verifica que el sistema recupere el listado completo |
| Filtrado con categoría inexistente | Integración | Se valida que el sistema maneje correctamente listas vacías |
| Flujo completo: carga + filtrado | E2E | Se simula el comportamiento real del usuario navegando el portafolio |

---

##  Funcionalidad: Chatbot IA (US-04)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Envío de mensaje al chatbot | Integración | Se valida la comunicación entre frontend y backend |
| Recepción de respuesta IA | Integración | Se comprueba que el sistema procese la respuesta correctamente |
| Persistencia de conversación | Integración | Se verifica que el contexto del chat se mantenga |
| Flujo conversacional completo | E2E | Se simula la interacción completa del usuario con el chatbot |
| Mensaje vacío o inválido | Unitarias | Se valida que el sistema no procese entradas inválidas |
| Manejo de error de API IA | Integración | Se verifica comportamiento ante fallos del servicio externo |

---

##  Funcionalidad: Solicitudes de Proyecto (US-07)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Registro de solicitud desde chatbot | Integración | Se valida que los datos capturados se almacenen correctamente |
| Visualización de solicitudes | Integración | Se comprueba que el backend retorne correctamente la información |
| Visualización de estado | Integración | Se verifica que el estado corresponda a la base de datos |
| Flujo completo: chatbot → solicitud | E2E | Se valida la integración entre módulos |
| Consulta sin datos | Integración | Se valida comportamiento cuando no hay registros |
| Datos incompletos | Unitarias | Se evita registro de información inválida |

---

##  Funcionalidad: Carga de Cotizaciones (US-08)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Carga de archivo Excel válido | Integración | Se valida procesamiento correcto del archivo |
| Extracción de datos | Integración | Se comprueba que la información se interprete correctamente |
| Archivo con formato inválido | Integración | Se verifica manejo de errores |
| Archivo vacío | Unitarias | Se valida rechazo del sistema |
| Flujo completo de carga | E2E | Se simula la carga y almacenamiento de cotización |

---

##  Funcionalidad: Visualización de Cotizaciones (US-09)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Visualización de datos en tabla | Integración | Se valida renderizado correcto |
| Cálculo de totales | Unitarias | Se comprueba exactitud de cálculos |
| Coincidencia con Excel original | Integración | Se valida integridad de datos |
| Visualización sin datos | Integración | Se verifica comportamiento en vacío |
| Flujo completo: carga → visualización | E2E | Se valida el flujo completo |

---

##  Funcionalidad: Gestión de Proyectos (US-11, US-12)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Asociación cotización → solicitud | Integración | Se valida relación en base de datos |
| Visualización de asociación | Integración | Se comprueba trazabilidad |
| Creación de proyecto | Integración | Se valida registro correcto |
| Validación de campos obligatorios | Unitarias | Se evita registro inválido |
| Flujo completo: solicitud → proyecto | E2E | Se valida el ciclo completo |

---

##  Funcionalidad: Gestión de Personal (US-13, US-14, US-15)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Registro de empleados | Integración | Se valida almacenamiento en base de datos |
| Validación de datos de entrada | Unitarias | Se evita información inválida |
| Asignación de empleados a proyecto | Integración | Se comprueba relación correcta |
| Visualización de asignaciones | Integración | Se valida consistencia de datos |
| Creación de tareas | Integración | Se valida registro correcto |
| Asignación de tareas y ayudantes | Integración | Se comprueba lógica de negocio |
| Asignación inválida (empleado no pertenece al proyecto) | Integración | Se valida restricción |
| Flujo completo: registro → asignación → tareas | E2E | Se valida funcionamiento completo |

---

##  Cobertura de Pruebas

Cada funcionalidad implementada en el sistema cumple con:

-  Pruebas de flujo normal (Happy Path)
-  Pruebas de error o flujo alternativo

Esto garantiza que el sistema:

- Funciona correctamente en condiciones ideales  
- Maneja adecuadamente errores y casos inválidos  
- Mantiene la integridad de los datos  
- Reduce riesgos de fallos en producción  

---

##  Enfoque General

La estrategia de pruebas automáticas está orientada a:

- Validar la **integración entre todos los módulos del sistema**
- Garantizar la **calidad del backend y la persistencia de datos**
- Complementar las pruebas manuales enfocadas en **UX**

El uso de pruebas E2E permite asegurar que los flujos críticos del sistema (como chatbot → solicitud → cotización → proyecto) funcionen correctamente de inicio a fin.
---

##  Resultados generales del Sprint 2

- Mejora en la estabilidad del sistema  
- Reducción de errores funcionales críticos  
- Mayor coherencia en la integración de módulos  
- Persistencia de algunos problemas menores en:
  - Rendimiento  
  - Mensajes de error  
  - experiencia visual  
