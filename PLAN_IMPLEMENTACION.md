# Plan de implementación

## Pasos para armar el proyecto

### 1. Sprint 0: configuración y comprensión del alcance

1. Confirmar el alcance con base en el [acta de constitución](acta_de_constitucion_grupo_6.docx) y registrar los requisitos funcionales y exclusiones.
2. Definir casos de uso principales:
   - Gestión de huéspedes y habitaciones.
   - Creación, modificación y cancelación de reservas.
   - Control de disponibilidad.
   - Check-in y check-out.
   - Carga de consumos.
   - Cierre y liquidación de cuentas.
   - Reportes de ocupación, ingresos y consumos.
3. Medir la línea base simulada actual: tiempo de check-in, reservas superpuestas y tiempo dedicado al registro.
4. Crear el backlog inicial, priorizar historias de usuario y estimar los releases.
5. Distribuir responsabilidades entre los integrantes y acordar la Definition of Done.
6. Elegir convenciones de Git, ramas, revisiones de código y gestión de tareas.

La exclusión de facturación y cobros debe mantenerse explícita en el alcance.

### 2. Diseño de arquitectura y dominios

7. Diseñar el dominio separando al menos las áreas:
   - Huéspedes.
   - Habitaciones.
   - Reservas.
   - Estadías.
   - Consumos.
   - Tarifas.
   - Reportes.
8. Crear un diagrama de componentes con .NET, REST API, PostgreSQL y Keycloak.
9. Diseñar el modelo de datos, identificando relaciones y reglas de integridad.
10. Definir identificadores, estados de habitaciones y reservas, restricciones temporales y validaciones.
11. Establecer una API REST siguiendo convenciones HTTP, códigos de estado y documentación OpenAPI.
12. Diseñar la estrategia de integración con APIs externas de reservas, como Booking.
13. Registrar decisiones arquitectónicas importantes, riesgos y supuestos.

Para el nivel universitario conviene utilizar una arquitectura en capas o una separación por módulos:

- API y controladores.
- Servicios o casos de uso.
- Dominio.
- Acceso a datos.
- Contratos y DTO.
- Integraciones externas.

### 3. Preparación del entorno

14. Configurar una solución **.NET 10**.
15. Crear los proyectos de API, dominio, persistencia, pruebas e integración.
16. Configurar PostgreSQL mediante **Docker**.
17. Configurar Keycloak mediante **Docker**.
18. Crear Docker Compose para levantar todos los componentes del entorno local.
19. Configurar variables de entorno y secretos sin incluir credenciales en el repositorio.
20. Configurar migraciones y inicialización de datos de PostgreSQL.
21. Agregar documentación de instalación y comandos de inicio.

El README ya identifica las tecnologías principales y su agrupación, lo que puede usarse como base de la arquitectura: [.NET 10, Docker, REST, PostgreSQL y Keycloak](README.md).

### 4. Seguridad e identidad

22. Configurar realms, usuarios, roles y reglas de acceso en Keycloak.
23. Crear roles acordes al hotel, por ejemplo:
   - Gerente.
   - Recepcionista.
   - Personal autorizado.
24. Configurar autenticación OpenID Connect desde el frontend hacia Keycloak.
25. Configurar validación de tokens JWT en la API .NET.
26. Restringir operaciones sensibles según el rol.
27. Implementar auditoría básica de cambios importantes.

Keycloak aporta un sistema de autenticación y autorización real sin delegar la seguridad a implementaciones improvisadas.

### 5. Implementación de la persistencia

28. Crear las entidades y migraciones de PostgreSQL.
29. Implementar reglas de integridad referencial y restricciones cuando corresponda.
30. Agregar índices para búsquedas por fechas, documentos y estados.
31. Implementar repositorios o servicios de acceso a datos.
32. Agregar datos de prueba representativos.
33. Implementar transacciones para operaciones críticas.

Se debe prestar especial atención a la reserva: dos huéspedes no pueden reservar simultáneamente la misma habitación para intervalos superpuestos.

### 6. Release 1: núcleo del sistema

34. Implementar login y autorización por roles.
35. Implementar el módulo de habitaciones:
   - Alta y edición.
   - Capacidad.
   - Tarifas.
   - Estados libre, ocupada y no disponible.
36. Implementar el módulo de huéspedes:
   - Datos personales.
   - Documento.
   - Contacto.
   - Historial de estadías.
37. Implementar reservas:
   - Alta y modificación.
   - Cancelación.
   - Consulta de disponibilidad por fechas.
38. Agregar validaciones de solapamiento y cambios inválidos.
39. Exponer los servicios mediante REST API.
40. Agregar pruebas unitarias e integración.
41. Completar la documentación de Swagger/OpenAPI.
42. Realizar una demostración interna y obtener aprobación del Release 1.

### 7. Release 2: operación diaria

43. Implementar check-in.
44. Cambiar automáticamente el estado de la habitación durante la operación.
45. Implementar check-out operativo.
46. Cargar consumos asociados a una habitación o estadía.
47. Registrar producto o servicio, cantidad, fecha y precio.
48. Mantener historial de consumos.
49. Gestionar errores de estados inconsistentes o habitaciones no disponibles.
50. Realizar pruebas funcionales completas del flujo de recepción.

### 8. Release 3: cierre y reportes

51. Implementar el cálculo de la liquidación de la estadía.
52. Sumar consumos registrados al alojamiento.
53. Generar el detalle de la cuenta sin integrar cobros ni facturación.
54. Implementar reportes de ocupación.
55. Implementar reportes de ingresos por período.
56. Implementar reportes de consumos por categoría.
57. Incorporar filtros por fechas y exportación si resulta necesario.
58. Repetir pruebas de límites, precisión decimal y períodos.
59. Obtener el MVP completo y documentar sus procesos.

### 9. Interfaz de usuario

El README no especifica una tecnología frontend. Conviene acordar primero si se utilizará una SPA, una aplicación Blazor o una interfaz de servidor.

60. Seleccionar el frontend y justificar la decisión.
61. Diseñar las pantallas de recepción y administración.
62. Implementar navegación, formularios y validaciones.
63. Integrar autenticación y permisos de Keycloak.
64. Mostrar disponibilidad, estados y consumos de manera clara.
65. Realizar pruebas de usabilidad con casos de prueba representativos.

Blazor tiene una ventaja académica: puede integrarse directamente con el ecosistema .NET. React o Angular serían alternativas adecuadas si el equipo quiere separar completamente el frontend y el backend.

### 10. Integración con APIs externas

66. Seleccionar una API externa disponible para realizar pruebas.
67. Diseñar adaptadores y clientes separados de la lógica principal.
68. Registrar reservas externas sin escribir controles de disponibilidad duplicados.
69. Definir manejo de errores, reintentos y registros de auditoría.
70. Trabajar inicialmente con datos simulados si la API real no está disponible.
71. Evitar acoplar el dominio directamente a formatos externos.

### 11. Calidad y nivel universitario

72. Incorporar pruebas unitarias para reglas de disponibilidad y cierre de cuenta.
73. Incorporar pruebas de integración para API y PostgreSQL.
74. Incorporar pruebas de autenticación y autorización.
75. Medir cobertura como referencia, sin considerarla reemplazo de pruebas funcionales.
76. Configurar compilación y análisis automatizado si el entorno lo permite.
77. Mantener documentación técnica y manual de usuario.
78. Explicar y justificar cada tecnología utilizada:
   - .NET 10: backend y servicios.
   - REST API: comunicación HTTP y integración.
   - PostgreSQL: persistencia estructurada y relaciones.
   - Docker: reproducción del entorno.
   - Keycloak: autenticación centralizada y roles.

### 12. Validación académica y entrega final

79. Ejecutar las operaciones principales sobre datos simulados en un entorno controlado.
80. Registrar casos de prueba, resultados e incidentes encontrados.
81. Corregir defectos durante sprints cortos.
82. Medir el tiempo de check-in y la incidencia de reservas superpuestas usando datos de prueba.
83. Comparar los resultados con la línea base simulada.
84. Preparar el manual operativo, la guía técnica y la documentación de mantenimiento.
85. Documentar mejoras futuras y dejar fuera facturación y cobros salvo una ampliación aprobada.
86. Preparar la presentación final con decisiones técnicas, arquitectura, riesgos y resultados.

## Entregables finales sugeridos

- Código versionado y organizado.
- Entorno Docker reproducible.
- Migraciones y datos iniciales.
- API REST documentada.
- Sistema de login y roles.
- Tests automatizados.
- Diagramas de arquitectura y modelo de datos.
- Manual técnico y manual de usuario.
- Evidencia de las pruebas funcionales.
- Comparación entre indicadores de línea base simulada y resultados finales.
- Presentación académica que explique decisiones técnicas y resultados del proyecto.
