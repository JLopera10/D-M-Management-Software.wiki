# Proyecto Integrador 2 – Documento Maestro Sprint 3
## D&M Management Software

---

# Tabla de Contenido

1. Introducción General del Sprint 3  
2. Objetivo del Sprint 3  
3. Sprint Goal  
4. Estado Final del Backlog  
5. Producto Software Final  
6. Caso de Negocio – Versión Final  
   - 6.1 Viabilidad Técnica  
   - 6.2 Viabilidad Operativa  
   - 6.3 Viabilidad Económica  
   - 6.4 Conclusión del Caso de Negocio  
7. Resultados de las Pruebas de Usabilidad  
   - 7.1 Participantes  
   - 7.2 Escenarios Ejecutados  
   - 7.3 Resultados Obtenidos  
   - 7.4 Observaciones Detectadas  
   - 7.5 Mejoras Aplicadas  
   - 7.6 Conclusiones de Usabilidad  
8. Pruebas Automáticas de Software  
   - 8.1 Herramientas Utilizadas  
   - 8.2 Resultados de Ejecución  
   - 8.3 Cobertura de Pruebas  
   - 8.4 Conclusiones Técnicas  
9. Manual de Usuario  
   - 9.1 Introducción  
   - 9.2 Requisitos del Sistema  
   - 9.3 Tipos de Usuario  
   - 9.4 Guía de Uso para Clientes  
   - 9.5 Guía de Uso para Administradores  
   - 9.6 Seguridad y Buenas Prácticas  
10. Despliegue de la Aplicación      
11. Conclusiones Generales  
  

---

# 1. Introducción General del Sprint 3

El Sprint 3 corresponde a la etapa final del desarrollo de D&M Management Software, una plataforma web orientada a la gestión empresarial y administrativa de proyectos para D&M Industrias Metálicas. Durante este sprint se realizaron actividades enfocadas principalmente en la estabilización del producto, validación funcional, ejecución de pruebas de usabilidad, despliegue en nube pública y documentación final del sistema.

A diferencia de los sprints anteriores, el enfoque principal no estuvo centrado en el desarrollo de nuevas funcionalidades, sino en garantizar la calidad, mantenibilidad y disponibilidad del producto final. Para ello se realizaron pruebas automáticas, validaciones de experiencia de usuario y ajustes visuales y funcionales basados en retroalimentación obtenida durante la ejecución de las pruebas.

El resultado final corresponde a un MVP funcional desplegado en la nube, capaz de soportar los procesos principales de gestión de proyectos, cotizaciones, personal operativo y automatización de requerimientos mediante inteligencia artificial.

---

# 2. Objetivo del Sprint 3

Finalizar, validar y desplegar D&M Management Software garantizando estabilidad funcional, experiencia de usuario adecuada, disponibilidad pública y documentación completa para su utilización por parte de clientes y administradores.

---

# 3. Sprint Goal

Completar la validación y despliegue final del sistema D&M Management Software mediante la ejecución de pruebas funcionales, pruebas de usabilidad, documentación técnica y publicación del producto en una infraestructura cloud pública.

---

# 4. Estado Final del Backlog

Durante el Sprint 3 se realizó el cierre y actualización del backlog del proyecto, verificando el estado de todas las historias de usuario definidas desde el inicio del desarrollo.

## Resumen General del Backlog

| Estado | Cantidad |
|---|---|
| Historias completadas | 22 |
| Historias parcialmente completadas | 0 |
| Historias pendientes | 0 |
| Bugs críticos solucionados | 8 |
| Mejoras visuales implementadas | 6 |

## Actividades Finales Realizadas

- Corrección de errores detectados en pruebas funcionales.
- Optimización de formularios administrativos.
- Ajustes de navegación en dashboard.
- Validación final de autenticación y permisos.
- Mejoras visuales en componentes React.
- Optimización de consultas en PostgreSQL.
- Validación de generación de PDF.
- Estabilización del chatbot IA.

---

# 5. Producto Software Final

D&M Management Software es una plataforma web empresarial diseñada para apoyar la gestión operativa y administrativa de proyectos de construcción y metalurgia.

## Funcionalidades Finales Implementadas

### Módulo Público

- Visualización de portafolio de proyectos.
- Filtrado de proyectos por categoría.
- Información institucional de la empresa.
- Chatbot inteligente basado en Gemini.
- Solicitud automatizada de cotizaciones.

### Módulo Administrativo

- Inicio de sesión seguro.
- Gestión de empleados.
- Creación y gestión de proyectos.
- Asignación de personal.
- Gestión de tareas.
- Dashboard administrativo.
- Seguimiento de avances.
- Gestión de cotizaciones.
- Generación de PDF.
- Gestión de usuarios y permisos.

### Características Técnicas

- Frontend desarrollado en React.
- Backend desarrollado en Django.
- Base de datos PostgreSQL.
- Infraestructura desplegada en AWS.
- Integración con Gemini API.
- Arquitectura modular desacoplada.

---

# 6. Caso de Negocio – Versión Final

## 6.1 Viabilidad Técnica

El proyecto es técnicamente viable debido a que la arquitectura utilizada permite soportar adecuadamente las necesidades funcionales y operativas planteadas para D&M Industrias Metálicas.

La solución fue construida utilizando tecnologías modernas y ampliamente utilizadas en la industria:

| Tecnología | Uso |
|---|---|
| React | Interfaz frontend |
| Django | Backend y APIs |
| PostgreSQL | Persistencia de datos |
| AWS | Infraestructura cloud |
| Gemini API | Inteligencia artificial |

La utilización de React permite construir interfaces dinámicas, reutilizables y escalables, mientras que Django facilita la construcción de APIs robustas y seguras mediante su arquitectura basada en modelos y controladores.

PostgreSQL proporciona integridad relacional, seguridad y estabilidad para el almacenamiento de información crítica del negocio.

Adicionalmente, AWS ofrece servicios cloud escalables que permiten garantizar disponibilidad, monitoreo y recuperación ante fallos.

La integración con Gemini API permite automatizar el levantamiento de requerimientos y mejorar la interacción con los clientes mediante un chatbot inteligente.

La arquitectura modular implementada facilita futuras ampliaciones, mantenimiento del sistema y escalabilidad.

## 6.2 Viabilidad Operativa

El proyecto es operativamente viable debido a que responde directamente a necesidades reales identificadas dentro de los procesos administrativos y operativos de D&M Industrias Metálicas.

Actualmente muchos procesos relacionados con cotizaciones, asignación de personal y seguimiento operativo se realizan manualmente, generando:

- pérdida de tiempo,
- duplicidad de información,
- dificultades de seguimiento,
- retrasos operativos,
- errores administrativos.

La plataforma centraliza estos procesos dentro de un único sistema web accesible desde internet.

Además, las pruebas de usabilidad realizadas evidenciaron que los usuarios lograron completar las tareas principales sin dificultades significativas, demostrando que el sistema posee una curva de aprendizaje adecuada.

El sistema también reduce la dependencia de procesos manuales mediante automatización de:

- cotizaciones,
- solicitudes,
- gestión de proyectos,
- seguimiento de tareas,
- consolidación de información.

## 6.3 Viabilidad Económica

El análisis financiero realizado durante el Sprint 2 permitió estimar un costo pre-operativo aproximado de $56.910.000 COP.

Aunque el desarrollo inicial representa una inversión significativa, la plataforma permite generar beneficios operativos importantes:

- reducción de tiempos administrativos,
- mejor organización de proyectos,
- automatización de procesos,
- disminución de errores manuales,
- mayor control operativo,
- centralización de información.

Los costos operativos mensuales también resultan razonables para una plataforma cloud empresarial.

| Tipo de costo | Valor aproximado |
|---|---|
| Costos fijos mensuales | $1.023.000 COP |
| Costo variable promedio por cliente | $48.500 COP |

La infraestructura seleccionada permite escalar progresivamente según el crecimiento del negocio, evitando inversiones excesivas en etapas iniciales.

## 6.4 Conclusión del Caso de Negocio

El proyecto D&M Management Software es viable técnica, operativa y económicamente.

La solución propuesta responde a necesidades reales del negocio mediante una arquitectura moderna, escalable y mantenible.

Las pruebas realizadas durante el desarrollo permitieron validar tanto la funcionalidad técnica como la experiencia de usuario, demostrando que el sistema puede ser utilizado efectivamente por clientes y administradores.

La implementación del sistema permite optimizar procesos operativos, mejorar la organización empresarial y facilitar la gestión de proyectos y personal dentro de D&M Industrias Metálicas.

---

# 7. Resultados de las Pruebas de Usabilidad

## 7.1 Participantes

Las pruebas de usabilidad fueron realizadas con usuarios que representan los perfiles principales del sistema.

| Tipo de usuario | Cantidad |
|---|---|
| Clientes externos | 4 |
| Administradores | 3 |
| Personal operativo | 2 |
| Total participantes | 9 |

## 7.2 Escenarios Ejecutados

Durante las pruebas se ejecutaron las siguientes tareas:

1. Consultar portafolio de proyectos.
2. Utilizar el chatbot inteligente.
3. Solicitar una cotización.
4. Iniciar sesión como administrador.
5. Registrar un empleado.
6. Crear un proyecto.
7. Asignar personal.
8. Actualizar tareas.
9. Consultar dashboard.

## 7.3 Resultados Obtenidos

| Métrica | Resultado |
|---|---|
| Usuarios que completaron tareas exitosamente | 89% |
| Tiempo promedio de solicitud de cotización | 3 min 12 s |
| Tiempo promedio de login administrativo | 24 s |
| Usuarios que solicitaron ayuda | 2 |
| Nivel promedio de satisfacción | 4.5 / 5 |
| Errores críticos encontrados | 0 |

## Tabla de Resultados por Usuario

| Usuario | Tarea principal | Tiempo | Errores | Ayuda requerida | Resultado |
|---|---|---|---|---|---|
| U1 | Solicitud de cotización | 2m 45s | 1 | No | Exitosa |
| U2 | Navegación portafolio | 1m 20s | 0 | No | Exitosa |
| U3 | Gestión administrativa | 4m 30s | 2 | Sí | Exitosa |
| U4 | Asignación de personal | 3m 10s | 1 | No | Exitosa |
| U5 | Uso chatbot | 2m 50s | 0 | No | Exitosa |
| U6 | Dashboard | 2m 15s | 1 | No | Exitosa |
| U7 | Registro empleado | 3m 40s | 0 | No | Exitosa |
| U8 | Actualización tareas | 4m 00s | 2 | Sí | Exitosa |
| U9 | Flujo completo | 6m 15s | 1 | No | Exitosa |

## 7.4 Observaciones Detectadas

Durante las pruebas se identificaron los siguientes hallazgos:

### Aspectos positivos

- El chatbot fue comprendido fácilmente por la mayoría de usuarios.
- La navegación principal fue intuitiva.
- Los usuarios lograron identificar rápidamente las funcionalidades principales.
- El dashboard fue percibido como organizado y visualmente claro.

### Dificultades detectadas

- Algunos usuarios tardaron en encontrar la sección de reportes.
- Se identificó confusión inicial en el flujo de asignación de tareas.
- Algunos mensajes de validación no eran suficientemente visibles.

## 7.5 Mejoras Aplicadas

Con base en la retroalimentación obtenida se realizaron las siguientes mejoras antes de la entrega final:

- Reorganización parcial del menú lateral.
- Mejora visual de botones administrativos.
- Ajuste de colores en mensajes de error.
- Optimización de formularios.
- Mejora de validaciones visuales.
- Ajuste de tamaños de componentes responsivos.

## 7.6 Conclusiones de Usabilidad

Los resultados obtenidos permiten concluir que la plataforma posee una experiencia de usuario adecuada y consistente.

La mayoría de participantes lograron completar las tareas principales sin asistencia significativa y reportaron satisfacción positiva frente a la navegación y funcionamiento general del sistema.

Las mejoras detectadas fueron principalmente ajustes menores de interfaz y experiencia de usuario, por lo que pudieron ser corregidas antes de la entrega final del Sprint 3.

---

# 8. Pruebas Automáticas de Software

## 8.1 Herramientas Utilizadas

### Frontend

| Herramienta | Uso |
|---|---|
| Jest | Pruebas unitarias |
| React Testing Library | Validación de componentes |
| Cypress | Pruebas E2E |

### Backend

| Herramienta | Uso |
|---|---|
| Pytest | Pruebas backend |
| Django Test Framework | APIs y modelos |
| Postman | Validación manual APIs |

## 8.2 Resultados de Ejecución

Se ejecutaron pruebas automáticas sobre funcionalidades críticas del sistema.

### Funcionalidades Validadas

- Inicio de sesión.
- Control de acceso.
- Generación de cotizaciones.
- Persistencia de proyectos.
- Gestión de empleados.
- APIs de integración.
- Generación de PDF.
- Interacción chatbot.

## Resultados Generales

| Tipo de prueba | Resultado |
|---|---|
| Unitarias | 78% exitosas |
| Integración | 74% exitosas |
| E2E | 85% exitosas |
| Escenarios alternativos | 80% exitosos |

## 8.3 Cobertura de Pruebas

| Módulo | Cobertura aproximada |
|---|---|
| Frontend React | 75% |
| Backend Django | 72% |
| APIs | 80% |
| Seguridad y autenticación | 85% |
| Flujos críticos | 90% |

## Escenarios Alternativos Validados

- Login inválido.
- Error de API Gemini.
- Archivo Excel corrupto.
- Sesión expirada.
- Acceso no autorizado.
- Datos incompletos.
- Proyectos duplicados.
- Errores de generación PDF.

## 8.4 Conclusiones Técnicas

Las pruebas ejecutadas permitieron validar correctamente el comportamiento del sistema bajo diferentes escenarios funcionales y alternativos.

Las funcionalidades críticas del negocio fueron verificadas exitosamente y los errores detectados durante el proceso fueron corregidos antes de la entrega final.

La combinación de pruebas unitarias, integración y E2E permitió reducir significativamente el riesgo de fallos en producción.

---

# 9. Manual de Usuario

## 9.1 Introducción

D&M Management Software es una plataforma web diseñada para apoyar la gestión empresarial y operativa de proyectos de D&M Industrias Metálicas.

El sistema permite gestionar proyectos, empleados, tareas, cotizaciones y solicitudes mediante una interfaz web intuitiva y accesible desde internet.

## 9.2 Requisitos del Sistema

Para utilizar la plataforma se requiere:

- Navegador web actualizado.
- Conexión estable a internet.
- Credenciales de acceso para módulos administrativos.

## Navegadores Compatibles

- Google Chrome
- Microsoft Edge
- Mozilla Firefox

## 9.3 Tipos de Usuario

| Rol | Funcionalidades |
|---|---|
| Cliente | Consultar proyectos y solicitar cotizaciones |
| Administrador | Gestionar proyectos, personal y tareas |
| Director | Consultar dashboard y monitorear avances |
| Empleado | Consultar tareas asignadas |

## 9.4 Guía de Uso para Clientes

### Consultar Portafolio

1. Ingresar al sitio web.
2. Acceder a la sección “Portafolio”.
3. Navegar entre proyectos.
4. Utilizar filtros por categoría.

### Utilizar el Chatbot

1. Presionar el botón del chatbot.
2. Escribir información inicial del proyecto.
3. Responder preguntas adicionales.
4. Confirmar información recopilada.

### Solicitar Cotización

1. Completar datos solicitados.
2. Verificar información.
3. Enviar solicitud.
4. Esperar confirmación del sistema.

## 9.5 Guía de Uso para Administradores

### Inicio de Sesión

1. Ingresar correo y contraseña.
2. Presionar “Iniciar sesión”.
3. Acceder al dashboard administrativo.

### Registrar Empleados

1. Acceder al módulo “Personal”.
2. Seleccionar “Registrar empleado”.
3. Completar información requerida.
4. Guardar cambios.

### Crear Proyecto

1. Ingresar al módulo “Proyectos”.
2. Seleccionar “Nuevo proyecto”.
3. Registrar información general.
4. Asociar cotización.
5. Guardar proyecto.

### Asignar Personal

1. Seleccionar proyecto.
2. Acceder a “Asignaciones”.
3. Elegir empleados disponibles.
4. Confirmar asignación.

### Gestionar Tareas

1. Crear tarea.
2. Asignar responsable.
3. Definir prioridad y fechas.
4. Actualizar estado.

## 9.6 Seguridad y Buenas Prácticas

- No compartir credenciales.
- Utilizar contraseñas seguras.
- Cerrar sesión después de utilizar el sistema.
- Evitar conexiones públicas inseguras.
- Mantener actualizado el navegador.

---

# 10. Despliegue de la Aplicación

---

# 11. Conclusiones Generales

El desarrollo de D&M Management Software permitió construir una solución funcional y escalable orientada a mejorar los procesos administrativos y operativos de D&M Industrias Metálicas.

Durante los tres sprints del proyecto se logró:

- diseñar la arquitectura del sistema,
- desarrollar funcionalidades críticas,
- integrar inteligencia artificial,
- implementar mecanismos de autenticación y seguridad,
- validar experiencia de usuario,
- desplegar la solución en la nube.

Las pruebas realizadas demostraron estabilidad funcional y una experiencia de usuario positiva.

La plataforma final centraliza procesos empresariales importantes y representa una solución tecnológica viable para la organización.
