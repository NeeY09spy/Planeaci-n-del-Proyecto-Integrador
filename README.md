# Planeaci-n-del-Proyecto-Integrador
Basado en los requisitos del software previamente definido, crearás un cronograma de actividades para su diseño, desarrollo, pruebas e implementación.

Arquitectura de la Aplicación
Componentes Principales
Cliente
•	Navegador Web
•	Aplicación Responsive
Servidor Web
•	Nginx o Apache
Servidor de Aplicaciones
•	Java Spring Boot
Repositorio de Código
•	GitHub
Base de Datos
•	MySQL/PostgreSQL
Integración Continua
•	Travis CI (o Drone CI)
Control de Calidad
•	JUnit
•	SonarLint
•	Maven

Milestone 1: BETA
Objetivo: Construir una versión funcional que permita validar la solución y obtener retroalimentación temprana.
EPIC 1: Configuración del Proyecto
Tarea BETA-001
Nombre: Creación del repositorio GitHub
Descripción Crear el repositorio principal e inicializar la estructura base del proyecto.

Etiquetas
•	Setup
•	GitHub
•	Infraestructura
Tiempo estimado 2 horas
Criterios de aceptación
•	Repositorio creado.
•	README generado.
•	Licencia agregada.
•	Archivo .gitignore configurado.
No cubre
•	Integración continua.
•	Configuración de despliegue.
Tarea BETA-002
Nombre Creación de ramas principales
Descripción Configurar ramas master y develop para la administración del código.
Etiquetas
•	Git
•	Configuración
Tiempo 1 hora
Criterios
•	Branch master creada.
•	Branch develop creada.
•	Reglas de protección aplicadas.
No cubre
•	Automatización de merges.


Tarea BETA-003
Nombre Configuración de Trello/Gitlo/Zube
Descripción Crear tablero con listas, etiquetas y flujo de trabajo.
Etiquetas
•	Gestión
•	Planeación
Tiempo 2 horas
Criterios
•	Tablero creado.
•	Milestones definidos.
•	Etiquetas configuradas.
EPIC 2: Infraestructura Base
Tarea BETA-004
Nombre Configuración inicial de Spring Boot
Descripción Generar la estructura base del proyecto.
Etiquetas
•	Backend
•	API
Tiempo 4 horas
Criterios
•	Proyecto compila correctamente.
•	Dependencias instaladas.
No cubre
•	Implementación de módulos.




Tarea BETA-005
Nombre Configuración de Base de Datos
Descripción Crear conexión inicial con MySQL/PostgreSQL.
Etiquetas
•	Backend
•	BaseDatos
Tiempo 5 horas
Criterios
•	Conexión funcional.
•	Variables externas configuradas.
No cubre
•	Respaldos.
•	Alta disponibilidad.
EPIC 3: Gestión de Usuarios
Tarea BETA-006
Nombre Diseño de entidad Usuario
Etiquetas
•	Backend
•	ModeloDatos
Tiempo 3 horas
Incluye
•	ID
•	Nombre
•	Correo
•	Rol
•	Contraseña


No cubre
•	Recuperación de contraseña.
Tarea BETA-007
Nombre CRUD de Usuarios
Etiquetas
•	Backend
•	API
•	Usuarios
Tiempo 8 horas
Criterios
•	Crear usuario
•	Consultar usuario
•	Actualizar usuario
•	Eliminar usuario
No cubre
•	Auditoría detallada.
Tarea BETA-008
Nombre Autenticación
Etiquetas
•	Seguridad
•	Usuarios
Tiempo 10 horas
Criterios
•	Login funcional.
•	Sesión validada.
No cubre
•	OAuth.
•	Autenticación biométrica.
EPIC 4: Integración Continua
Tarea BETA-009
Nombre Configuración de Travis-CI
Etiquetas
•	DevOps
•	CI/CD
Tiempo 4 horas
Criterios
•	Pipeline conectado al repositorio.
•	Build automático.
Tarea BETA-010
Nombre Pruebas Unitarias JUnit
Etiquetas
•	Testing
•	Calidad
Tiempo 6 horas
Criterios
•	Mínimo una prueba automática.
•	Ejecución desde Travis-CI.
No cubre
•	Pruebas de carga.
•	Pruebas de estrés.
Milestone 2: GENERAL AVAILABILITY (GA)
Objetivo
Convertir la solución Beta en una versión lista para producción.



EPIC 5: Optimización
Tarea GA-001
Nombre Optimización de consultas
Etiquetas
•	Backend
•	Rendimiento
Tiempo 8 horas
Criterios
•	Reducir tiempos de carga.
•	Mejorar consultas SQL.
Tarea GA-002
Nombre Manejo avanzado de errores
Etiquetas
•	Calidad
•	Backend
Tiempo 5 horas
Criterios
•	Respuestas HTTP estandarizadas.
•	Logs de errores.
EPIC 6: Seguridad
Tarea GA-003
Nombre Implementación de roles y permisos
Etiquetas
•	Seguridad
•	Usuarios
Tiempo 8 horas


Criterios
•	Roles configurados.
•	Restricciones por perfil.
Tarea GA-004
Nombre Encriptación de datos sensibles
Etiquetas
•	Seguridad
Tiempo 6 horas
Criterios
•	Contraseñas cifradas.
•	Datos protegidos.
EPIC 7: Despliegue
Tarea GA-005
Nombre Preparación para Producción
Etiquetas
•	DevOps
•	Deploy
Tiempo 4 horas
Criterios
•	Variables de entorno.
•	Configuración estable.
Tarea GA-006
Nombre Documentación Técnica
Etiquetas
•	Documentación
Tiempo 6 horas


Criterios
•	Manual técnico.
•	Guía de instalación.
•	Arquitectura documentada.
No cubre
•	Capacitación de usuarios finales.


Etiquetas recomendadas para Trello
Prioridad
•	Alta
•	Media
•	Baja
Tipo
•	Backend
•	Frontend
•	DevOps
•	Testing
•	Seguridad
•	Documentación
Estado
•	Pendiente
•	En Progreso
•	En Revisión
•	Aprobado
•	Desplegado
Milestone
•	Beta
•	GA


Flujo de Trabajo Git
1. Crear tarea
Shell
git checkout develop
git pull
git checkout -b feature/BETA-007-crud-usuarios
2. Desarrollo
Shell
git add .
git commit -m "BETA-007 Implementación CRUD usuarios"
3. Push
Shell
git push origin feature/BETA-007-crud-usuarios
4. Pull Request
Plain Text
feature/BETA-007-crud-usuarios
↓
develop
5. Liberación
Plain Text
develop
↓
master

