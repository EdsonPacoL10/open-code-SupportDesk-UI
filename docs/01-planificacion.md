# SupportDesk UI — Planificación del Proyecto

| Campo | Valor |
|---|---|
| Documento | Planificación del Proyecto |
| Ubicación | `docs/01-planificacion.md` |
| Versión | 1.0 |
| Estado | Aprobado |
| Fecha | 2026-12-29 |
| Ámbito | Planificación funcional y técnica previa al desarrollo |
| Moneda de estimación | Puntos de historia (Fibonacci) y tallas S/M/L/XL |

## Control de versiones

| Versión | Fecha | Descripción | Estado |
|---|---|---|---|
| 1.0 | 2026-12-29 | Versión inicial consolidada con los acuerdos de planificación aprobados. | Aprobado |

## Tabla de contenido

1. [Propósito y alcance del documento](#1-propósito-y-alcance-del-documento)
2. [Resumen ejecutivo](#2-resumen-ejecutivo)
3. [Objetivos](#3-objetivos)
4. [Alcance y limitaciones](#4-alcance-y-limitaciones)
5. [Actores y roles](#5-actores-y-roles)
6. [Requisitos funcionales](#6-requisitos-funcionales)
7. [Requisitos no funcionales](#7-requisitos-no-funcionales)
8. [Historias de usuario y criterios de aceptación](#8-historias-de-usuario-y-criterios-de-aceptación)
9. [Reglas de negocio](#9-reglas-de-negocio)
10. [Modelo de dominio preliminar](#10-modelo-de-dominio-preliminar)
11. [Riesgos técnicos](#11-riesgos-técnicos)
12. [Backlog priorizado](#12-backlog-priorizado)
13. [Etapas de desarrollo](#13-etapas-de-desarrollo)
14. [Estimación de complejidad](#14-estimación-de-complejidad)
15. [Convenciones de desarrollo y gobernanza Git/GitHub](#15-convenciones-de-desarrollo-y-gobernanza-gitgithub)
16. [Acuerdos aprobados, control de cambios y preguntas abiertas](#16-acuerdos-aprobados-control-de-cambios-y-preguntas-abiertas)
17. [Glosario](#17-glosario)
18. [Anexo A: Matriz de trazabilidad](#anexo-a-matriz-de-trazabilidad)

---

## 1. Propósito y alcance del documento

Este documento es la referencia funcional y técnica de SupportDesk UI durante todo el ciclo de desarrollo. Consolida los objetivos, el alcance, los actores, los requisitos, las historias de usuario, los criterios de aceptación, las reglas de negocio, los riesgos, el backlog, las etapas y las estimaciones aprobadas.

Su uso previsto es:

- Validar el alcance y las reglas de negocio antes de escribir código.
- Servir de base para el diseño de arquitectura, la definición de tareas técnicas y la planificación de cada etapa.
- Permitir la verificación de entregables mediante historias, criterios de aceptación y matriz de trazabilidad.
- Controlar el alcance: toda funcionalidad no recogida en este documento requiere una solicitud de cambio explícita.

Este documento no contiene implementación, configuración ni decisiones de código de detalle; esas decisiones se documentarán en los artefactos de arquitectura y en la etapa E0.

---

## 2. Resumen ejecutivo

SupportDesk UI será una aplicación frontend empresarial para la gestión de incidencias de soporte técnico. La primera versión se construirá con **React + TypeScript + Vite + Tailwind CSS**, sin backend real. Los servicios serán simulados y la persistencia se realizará en el navegador mediante `localStorage`, encapsulado tras interfaces de repositorio para permitir una futura sustitución por una API real.

La versión 1.0 cubrirá el alcance intermedio aprobado:

- Autenticación simulada con tres roles: Solicitante, Agente y Administrador.
- Gestión completa de incidencias: creación, consulta, detalle, edición y cancelación.
- Asignación, reasignación y flujo de estados con reglas explícitas.
- Comentarios e historial de actividad inmutable.
- Búsqueda, filtros combinables, ordenación y paginación.
- Dashboard básico con métricas, tiempo medio de resolución y actividad reciente.
- Administración de usuarios y categorías con desactivación lógica, sin borrado físico.

El proyecto se organiza en **8 etapas (E0–E7)**, **10 módulos**, **25 historias de usuario**, **3 tareas técnicas habilitadoras**, **30 requisitos funcionales**, **14 requisitos no funcionales**, **20 reglas de negocio** y **12 riesgos técnicos**. La estimación total es de **71 puntos de historia** con el desglose propuesto (rango inicial de 68–71 SP para el módulo de administración).

Los idiomas se separan de forma estricta: **todo el código, identificadores, archivos, ramas, commits y pruebas se escriben en inglés**; **todas las vistas y mensajes dirigidos al usuario se muestran en español**.

---

## 3. Objetivos

### 3.1 Objetivo general

Construir una aplicación frontend empresarial, mantenible y verificable para la gestión de incidencias de soporte técnico, que permita a solicitantes, agentes y administradores completar el ciclo de vida de una incidencia mediante servicios simulados y persistencia local, sirviendo como base evolutiva para una futura integración con un backend real.

### 3.2 Objetivos específicos

| ID | Objetivo específico | Criterio de medición |
|---|---|---|
| OE-01 | Entregar el alcance intermedio aprobado en la versión 1.0. | 30 requisitos funcionales implementados y verificados; 25 historias de usuario aceptadas. |
| OE-02 | Completar el desarrollo en las 8 etapas planificadas. | Etapas E0–E7 cerradas con sus criterios de salida; hitos R1 y R2 entregados. |
| OE-03 | Mantener la trazabilidad completa entre requisitos, historias, reglas y etapas. | Matriz de trazabilidad del Anexo A sin requisitos funcionales huérfanos. |
| OE-04 | Asegurar la calidad del código y de las reglas de negocio. | TypeScript estricto, lint sin errores; cobertura ≥ 80 % en dominio y servicios; 100 % de transiciones válidas e inválidas cubiertas con pruebas unitarias. |
| OE-05 | Garantizar una experiencia accesible en los flujos críticos. | Flujos críticos operables solo con teclado, con foco visible, etiquetas accesibles y contraste equivalente a WCAG 2.1 AA. |
| OE-06 | Persistir la información de forma fiable en el navegador. | Los datos sobreviven a recargas; el esquema está versionado; los errores de cuota o datos corruptos se gestionan sin pérdida silenciosa. |
| OE-07 | Cumplir la separación de idiomas aprobada. | 100 % de identificadores y artefactos de código en inglés; 100 % de textos visibles al usuario en español y centralizados. |
| OE-08 | Gestionar el proyecto con Git y GitHub de forma ordenada. | Ramas por tipo, commits convencionales en inglés, Pull Requests revisados y trazabilidad con historias/etapas. |

---

## 4. Alcance y limitaciones

### 4.1 Alcance incluido (versión 1.0)

- **Autenticación simulada:** inicio de sesión con credenciales locales, restauración de sesión, cierre de sesión y rutas protegidas por rol.
- **Gestión de incidencias:** creación por parte del Solicitante, listado con alcance según rol, detalle, edición y cancelación.
- **Identificación de incidencias:** código legible único con formato `INC-AAAA-0001`.
- **Flujo de trabajo:** estados `Nueva`, `Asignada`, `En progreso`, `Resuelta`, `Cerrada` y `Cancelada`; asignación, reasignación, inicio, resolución, reapertura y cierre.
- **Colaboración:** comentarios cronológicos e historial de actividad inmutable.
- **Consulta:** búsqueda por texto, filtros combinables, ordenación y paginación.
- **Dashboard:** métricas globales, tiempo medio de resolución y actividad reciente para Agentes y Administradores.
- **Administración:** gestión de usuarios y categorías con activación/desactivación lógica.
- **Persistencia local:** datos semilla, esquema versionado y recuperación ante datos corruptos o cuota excedida.
- **Calidad:** pruebas unitarias, de integración, de componentes y E2E de flujos críticos; accesibilidad y diseño responsive.

### 4.2 Fuera de alcance (no se implementa en esta versión)

- Backend real, API HTTP, base de datos remota o sincronización entre dispositivos.
- Autenticación real, registro público, recuperación o cambio de contraseña, MFA, SSO o integración con directorios.
- SLA, vencimientos, escalado automático, cierre automático o calendarios laborales.
- Notificaciones por correo, push o en tiempo real.
- Adjuntos o carga de archivos.
- Base de conocimiento, preguntas frecuentes o plantillas de respuesta.
- Multitenencia u organizaciones múltiples.
- Exportación o importación de datos.
- Internacionalización de la interfaz, selector de idiomas o modo oscuro.
- Eliminación física de incidencias, usuarios o categorías.
- Auditoría externa, trazabilidad de seguridad o analítica de uso.
- Aplicación móvil nativa o PWA offline.

Cualquier elemento de esta lista requiere una solicitud de cambio aprobada antes de incorporarse al backlog.

### 4.3 Supuestos

- Los usuarios son empleados internos de una única organización; la interfaz se usa en español.
- Se dispone de un navegador moderno con `localStorage` y Web Crypto API.
- El entorno de desarrollo dispone de Node.js LTS, npm y Git; las versiones exactas y herramientas de prueba se fijan en E0.
- El repositorio GitHub será el punto único de verdad para código, issues, hitos y Pull Requests.
- Existe al menos un usuario Administrador y un usuario Agente activos en los datos semilla para operar el sistema.
- El volumen esperado es acotado (hasta 1.000 incidencias en datos típicos), coherente con el almacenamiento local.

### 4.4 Dependencias

- Stack aprobado: React, TypeScript, Vite y Tailwind CSS.
- Herramientas de calidad propuestas a confirmar en E0: Vitest y Testing Library para pruebas unitarias/integración/componentes; Playwright para E2E. Su selección definitiva y versiones se registrarán en E0.
- Solución de enrutamiento SPA compatible con React (a decidir en E0; los requisitos de rutas protegidas son obligatorios).
- Git y GitHub para control de versiones, revisión y seguimiento.

### 4.5 Limitaciones

- **Sin backend:** los datos residen solo en el navegador del usuario; no hay colaboración real ni consistencia entre dispositivos.
- **Sin seguridad real:** la autenticación simulada no constituye un control de seguridad de producción. El control de acceso se aplica en la capa de servicios, pero puede ser manipulado localmente.
- **Capacidad de almacenamiento:** `localStorage` tiene cuota limitada (típicamente ~5 MB por origen) y escritura síncrona.
- **Concurrencia:** varias pestañas pueden sobrescribirse mutuamente; se mitigará con sincronización por evento `storage`, pero no existe garantía transaccional.
- **Pérdida de datos:** limpiar el almacenamiento del navegador elimina la información; no hay respaldo externo.
- **Credenciales:** no existe recuperación, cambio ni administración de contraseña por parte del usuario final en esta versión.
- **Rendimiento:** la búsqueda, filtros y ordenación son locales; el objetivo está acotado a 1.000 incidencias.

---

## 5. Actores y roles

### 5.1 Definición de actores

| Actor | Código de rol | Descripción |
|---|---|---|
| Solicitante | `REQUESTER` | Usuario que reporta incidencias y realiza seguimiento de las suyas. |
| Agente de soporte | `AGENT` | Usuario que atiende, comenta y resuelve incidencias asignadas o disponibles. |
| Administrador | `ADMIN` | Usuario que supervisa la operación, administra usuarios y categorías y gestiona acciones excepcionales sobre incidencias. |
| Sistema (servicios simulados) | No aplica | Capa lógica que valida reglas, genera numeración, registra historial y persiste datos. No es un usuario humano. |

La autenticación es simulada. Los usuarios no se registran públicamente: el Administrador los crea y los datos semilla garantizan cuentas iniciales para cada rol.

### 5.2 Matriz de permisos

Leyenda: **Sí** = permitido; **No** = denegado; **Condición** = permitido solo bajo la regla indicada.

| Acción | Solicitante (`REQUESTER`) | Agente (`AGENT`) | Administrador (`ADMIN`) | Referencia |
|---|---|---|---|---|
| Iniciar y cerrar sesión | Sí | Sí | Sí | RF-01, RF-03 |
| Ver identidad y rol en la interfaz | Sí | Sí | Sí | RF-05 |
| Crear incidencia | Sí | No | No | RF-06, RN-03 |
| Ver listado de incidencias | Solo propias | Todas | Todas | RF-08, RN-01 |
| Ver detalle de incidencia | Solo propias | Todas | Todas | RF-09, RN-01 |
| Editar título, descripción, categoría o prioridad | Solo propias y en estado `Nueva` | No | Cualquiera en estado no terminal | RF-10, RN-06 |
| Cancelar incidencia | Solo propias en `Nueva` o `Asignada` | No | Cualquiera en `Nueva` o `Asignada` | RF-11, RN-07 |
| Asignar incidencia en `Nueva` | No | Solo a sí mismo | A cualquier Agente activo | RF-12, RN-05 |
| Reasignar incidencia | No | No | Sí, desde `Asignada` o `En progreso` | RF-13, RN-05 |
| Iniciar trabajo (`Asignada` → `En progreso`) | No | Solo si es el agente asignado | No | RF-14, RN-04 |
| Resolver (`En progreso` → `Resuelta`) | No | Solo si es el agente asignado | No | RF-15, RN-04 |
| Reabrir (`Resuelta` → `En progreso`) | Solo propias | No | Sí | RF-16, RN-08 |
| Cerrar (`Resuelta` → `Cerrada`) | Solo propias | No | Sí | RF-17, RN-09 |
| Comentar en incidencia | Solo propias y no terminal | Cualquiera no terminal | Cualquiera no terminal | RF-18, RN-10 |
| Ver comentarios e historial | Solo propias | Todas | Todas | RF-09, RF-19, RF-20 |
| Buscar, filtrar, ordenar y paginar | Solo propias | Todas | Todas | RF-21 a RF-25, RN-16 |
| Ver dashboard | No | Sí | Sí | RF-26 a RF-28, RN-17 |
| Administrar usuarios | No | No | Sí | RF-29, RN-13 |
| Administrar categorías | No | No | Sí | RF-30, RN-14 |

> Nota de seguridad: la matriz se aplica en la interfaz (ocultando o deshabilitando acciones) **y** en la capa de servicios (rechazando la operación). La interfaz por sí sola no es un control de autorización válido.

---

## 6. Requisitos funcionales

Los requisitos funcionales se agrupan en siete módulos. La prioridad usa MoSCoW y la etapa indica dónde se entrega.

### 6.1 Módulo AUTH — Autenticación y sesión simulada

| ID | Descripción | Prioridad | Etapa |
|---|---|---|---|
| RF-01 | Permitir el inicio de sesión con email y contraseña validados contra los usuarios persistidos. | Must | E2 |
| RF-02 | Persistir la sesión activa en almacenamiento local y restaurarla al recargar la aplicación. | Must | E2 |
| RF-03 | Permitir el cierre de sesión, eliminando la sesión activa y redirigiendo al inicio de sesión. | Must | E2 |
| RF-04 | Proteger las rutas según autenticación y rol, mostrando acceso denegado cuando corresponda. | Must | E2 |
| RF-05 | Mostrar en la interfaz el nombre y el rol del usuario autenticado. | Must | E2 |

### 6.2 Módulo TICKETS — Gestión de incidencias

| ID | Descripción | Prioridad | Etapa |
|---|---|---|---|
| RF-06 | Permitir al Solicitante crear una incidencia con título, descripción, categoría y prioridad. | Must | E3 |
| RF-07 | Generar un código legible único y correlativo con formato `INC-AAAA-0001` al crear la incidencia. | Must | E3 |
| RF-08 | Listar incidencias según el alcance del rol: propias para Solicitante; todas para Agente y Administrador. | Must | E3 |
| RF-09 | Mostrar el detalle de una incidencia con sus datos, comentarios e historial. | Must | E3 |
| RF-10 | Permitir la edición de incidencia según rol y estado permitidos. | Must | E3 |
| RF-11 | Permitir la cancelación de incidencia según rol y estado permitidos. | Must | E3 |

### 6.3 Módulo WORKFLOW — Asignación y flujo de estados

| ID | Descripción | Prioridad | Etapa |
|---|---|---|---|
| RF-12 | Asignar una incidencia en estado `Nueva` a un Agente activo, pasando a `Asignada`. | Must | E4 |
| RF-13 | Permitir al Administrador reasignar una incidencia en `Asignada` o `En progreso` a otro Agente activo. | Must | E4 |
| RF-14 | Permitir al Agente asignado iniciar el trabajo de una incidencia `Asignada`, pasando a `En progreso`. | Must | E4 |
| RF-15 | Permitir al Agente asignado resolver una incidencia `En progreso`, pasando a `Resuelta`. | Must | E4 |
| RF-16 | Permitir al Solicitante propietario o al Administrador reabrir una incidencia `Resuelta`, pasando a `En progreso`. | Must | E4 |
| RF-17 | Permitir al Solicitante propietario o al Administrador cerrar una incidencia `Resuelta`, pasando a `Cerrada`. | Must | E4 |

### 6.4 Módulo COLLAB — Colaboración y trazabilidad

| ID | Descripción | Prioridad | Etapa |
|---|---|---|---|
| RF-18 | Permitir agregar comentarios a incidencias visibles y no terminales según la matriz de permisos. | Must | E5 |
| RF-19 | Mostrar el hilo de comentarios en orden cronológico. | Must | E5 |
| RF-20 | Registrar y mostrar el historial inmutable de actividad de cada incidencia. | Must | E5 |

### 6.5 Módulo QUERY — Búsqueda, filtros, orden y paginación

| ID | Descripción | Prioridad | Etapa |
|---|---|---|---|
| RF-21 | Buscar incidencias por texto en código, título y descripción, sin distinguir mayúsculas ni tildes. | Must | E5 |
| RF-22 | Filtrar incidencias por estado, prioridad, categoría y agente asignado (este último solo Agente/Administrador). | Must | E5 |
| RF-23 | Ordenar el listado por fecha de creación, última actualización, prioridad o estado. | Must | E5 |
| RF-24 | Paginar el listado con tamaños de página de 10, 20 y 50 elementos. | Must | E5 |
| RF-25 | Restablecer filtros y mostrar estados vacíos claros cuando no haya resultados. | Must | E3/E5 |

### 6.6 Módulo DASH — Dashboard

| ID | Descripción | Prioridad | Etapa |
|---|---|---|---|
| RF-26 | Mostrar métricas globales: total, distribución por estado, prioridad y categoría, sin asignar, abiertas y cerradas. | Should | E6 |
| RF-27 | Mostrar el tiempo medio de resolución de incidencias resueltas. | Should | E6 |
| RF-28 | Mostrar la actividad reciente de las últimas 10 entradas del historial. | Should | E6 |

### 6.7 Módulo ADMIN — Administración

| ID | Descripción | Prioridad | Etapa |
|---|---|---|---|
| RF-29 | Permitir al Administrador listar, crear, editar, activar y desactivar usuarios, sin eliminarlos físicamente. | Should | E6 |
| RF-30 | Permitir al Administrador listar, crear, editar, activar y desactivar categorías, sin eliminarlas físicamente. | Should | E6 |

---

## 7. Requisitos no funcionales

| ID | Categoría | Requisito | Criterio de verificación |
|---|---|---|---|
| RNF-01 | Usabilidad | Toda operación debe ofrecer retroalimentación clara de carga, éxito o error en español, con mensajes accionables y sin estados sin salida. | Revisión de flujos y pruebas de componentes; cada acción muestra estado o mensaje. |
| RNF-02 | Accesibilidad | Los flujos críticos deben cumplir WCAG 2.1 AA en lo aplicable: HTML semántico, etiquetas, foco visible y gestionado, navegación por teclado, contraste ≥ 4.5:1 en texto normal y anuncios de errores mediante regiones accesibles. | Revisión con teclado y listas de verificación; pruebas de componentes con roles y etiquetas accesibles. |
| RNF-03 | Rendimiento percibido | La aplicación debe ser usable de forma fluida en un equipo de desarrollo típico: retroalimentación visual inmediata en interacciones y búsqueda/filtrado/ordenación sobre 1.000 incidencias en menos de 200 ms en memoria. | Medición en E7 con datos semilla masivos; build de producción sin advertencias bloqueantes. |
| RNF-04 | Responsive | La interfaz debe ser funcional en anchos de 360 px a 1920 px, con enfoque desktop-first y sin pérdida de funcionalidad ni desbordamientos inaccesibles. | Revisión visual en 360, 768, 1024 y 1440 px. |
| RNF-05 | Mantenibilidad | TypeScript en modo estricto; reglas de negocio puras e independientes de React; acceso a datos detrás de repositorios; componentes sin lógica de dominio; sin `any` implícito ni duplicación injustificada. | Revisión de código, lint y typecheck sin errores. |
| RNF-06 | Pruebas | Pruebas unitarias de dominio y servicios, integración de persistencia, componentes críticos y E2E de flujos críticos. Cobertura ≥ 80 % en dominio y servicios; 100 % de transiciones permitidas y prohibidas cubiertas. | Informe de cobertura y ejecución de suites en cada etapa; E2E de login, ciclo de incidencia y permisos. |
| RNF-07 | Persistencia local robusta | Almacenamiento encapsulado y versionado; validación de datos al cargar; manejo de cuota excedida, almacenamiento no disponible y JSON corrupto sin pérdida silenciosa; copia de respaldo antes de migrar o reinicializar. | Pruebas de integración con almacenamiento simulado y escenarios de corrupción/cuota. |
| RNF-08 | Seguridad simulada | Contraseñas nunca en texto plano (hash PBKDF2-SHA-256 con sal mediante Web Crypto API); sesión guarda solo el identificador de usuario y se revalida contra el repositorio; autorización en servicios; mensajes de login genéricos; sin secretos ni datos sensibles en logs o repositorio. | Revisión de código y pruebas de autorización; documentación de que no es seguridad de producción. |
| RNF-09 | Compatibilidad | Soportar las dos últimas versiones estables de Chrome, Edge y Firefox en la fecha de ejecución; sin soporte para Internet Explorer. | Pruebas manuales/automatizadas en navegadores objetivo antes de cerrar E7. |
| RNF-10 | Idioma y formatos | Código, nombres de archivo, identificadores, tipos, commits, ramas y descripciones de pruebas en inglés. Textos visibles, mensajes, validaciones y notificaciones en español, centralizados en un catálogo de mensajes. Fechas y números con `Intl` en `es-ES`. | Revisión de convenciones; búsqueda de texto visible fuera del catálogo; pruebas de formato. |
| RNF-11 | Errores y observabilidad | Manejo centralizado de errores; límite de errores de React con mensaje en español; logs técnicos en inglés solo en desarrollo; sin telemetría externa; sin registrar credenciales ni datos sensibles. | Pruebas de error boundary y revisión de logs. |
| RNF-12 | Escalabilidad de datos | Soportar hasta 1.000 incidencias en datos típicos con paginación y operaciones locales dentro del objetivo de RNF-03; tamaños máximos de campos acotados por RN-12. | Prueba de carga con datos semilla masivos en E7. |
| RNF-13 | Documentación | README con instalación, scripts, credenciales demo, estructura y limitaciones; este documento actualizado ante cambios aprobados; decisiones arquitectónicas relevantes registradas en ADR breves. | Revisión de documentación al cierre de cada etapa y en la entrega. |
| RNF-14 | Calidad de entrega | Cada entrega debe compilar en modo producción, pasar lint, typecheck y pruebas, y ser reproducible con versiones fijadas y lockfile comprometido. | Verificación en cada Pull Request y antes de cada release. |

---

## 8. Historias de usuario y criterios de aceptación

Formato: cada historia incluye prioridad MoSCoW, estimación en puntos de historia (SP), etapa, requisitos funcionales y reglas de negocio asociadas. Los criterios se expresan en Gherkin (Dado / Cuando / Entonces) en español.

### 8.1 Módulo AUTH

#### US-01 — Iniciar sesión

- **Como** usuario registrado (Solicitante, Agente o Administrador)
- **Quiero** iniciar sesión con mi email y contraseña
- **Para** acceder a las funcionalidades de SupportDesk UI según mi rol.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 2 SP | E2 | RF-01 | RN-13, RN-15 |

Criterios de aceptación:

1. Dado que estoy en la pantalla de inicio de sesión y existe un usuario activo con credenciales correctas, cuando envío el formulario, entonces se crea la sesión, soy redirigido a la vista inicial de mi rol (Solicitante: "Mis incidencias"; Agente y Administrador: "Incidencias") y la cabecera muestra mi nombre y mi rol en español.
2. Dado que introduzco credenciales incorrectas o un correo de usuario inactivo, cuando envío el formulario, entonces se muestra el mensaje genérico en español "No fue posible iniciar sesión. Verifica tus credenciales.", no se crea sesión y no se revela si el correo existe o si la cuenta está inactiva.
3. Dado que dejo campos vacíos o introduzco un email con formato inválido, cuando intento enviar, entonces se muestran errores de validación en español asociados a cada campo y no se realiza ninguna operación.
4. Mientras la operación está en curso, el botón de envío se deshabilita y se muestra retroalimentación visual; la contraseña se enmascara y no aparece en logs ni en la interfaz tras el envío.

#### US-02 — Restaurar sesión activa

- **Como** usuario autenticado
- **Quiero** que mi sesión se restaure al recargar la aplicación
- **Para** continuar trabajando sin volver a introducir mis credenciales.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E2 | RF-02 | RN-15 |

Criterios de aceptación:

1. Dado que existe una sesión activa y el usuario referenciado sigue existiendo y activo, cuando recargo o abro la aplicación en una ruta permitida, entonces la sesión se restaura, el usuario y su rol se recargan desde el repositorio y se muestra la vista solicitada.
2. Dado que la sesión almacenada referencia un usuario inexistente o inactivo, cuando cargo la aplicación, entonces la sesión se elimina, se redirige al inicio de sesión y se muestra el mensaje "Tu sesión ya no es válida. Inicia sesión nuevamente."
3. Dado que no existe sesión activa, cuando intento acceder a una ruta protegida, entonces se me redirige al inicio de sesión.

#### US-03 — Cerrar sesión

- **Como** usuario autenticado
- **Quiero** cerrar mi sesión
- **Para** proteger mi acceso cuando dejo de usar la aplicación.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E2 | RF-03 | RN-15 |

Criterios de aceptación:

1. Dado que estoy autenticado, cuando selecciono "Cerrar sesión", entonces se elimina la sesión activa, se me redirige al inicio de sesión y la opción de volver atrás no permite acceder a vistas protegidas.
2. Dado que cierro sesión, cuando otro usuario inicia sesión después, entonces los datos de incidencias, usuarios y categorías permanecen persistidos y no se exponen datos del usuario anterior en la interfaz.

#### US-04 — Control de acceso por rol

- **Como** sistema
- **Quiero** restringir rutas y acciones según el rol del usuario
- **Para** garantizar que cada rol acceda solo a lo permitido.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E2 | RF-04, RF-05 | RN-01, RN-15 |

Criterios de aceptación:

1. Dado que no estoy autenticado, cuando intento acceder a cualquier ruta protegida, entonces se me redirige al inicio de sesión.
2. Dado que soy un usuario autenticado y accedo a una ruta para la que mi rol no está autorizado, entonces se muestra una vista de "Acceso denegado" en español con un enlace a mi vista inicial, y la navegación solo muestra las opciones permitidas para mi rol.
3. Dado que intento ejecutar una operación no permitida para mi rol, cuando la capa de servicios la procesa, entonces la operación se rechaza con un error de autorización en español, independientemente de que la interfaz muestre u oculte el control.
4. Dado que estoy autenticado, entonces la cabecera y el menú muestran mi nombre y la etiqueta en español de mi rol (`Solicitante`, `Agente` o `Administrador`).

### 8.2 Módulo TICKETS

#### US-05 — Crear incidencia

- **Como** Solicitante
- **Quiero** crear una incidencia con título, descripción, categoría y prioridad
- **Para** reportar un problema al equipo de soporte.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 3 SP | E3 | RF-06, RF-07 | RN-02, RN-03, RN-12, RN-18 |

Criterios de aceptación:

1. Dado que soy Solicitante y completo título, descripción, categoría activa y prioridad opcional, cuando envío el formulario, entonces se crea la incidencia con estado `Nueva`, prioridad `Media` si no seleccioné otra, propietario igual a mi usuario, agente asignado vacío, código `INC-AAAA-0001` correlativo, fecha de creación/actualización y evento `CREATED` en el historial; se muestra "Incidencia creada correctamente." y se navega a su detalle.
2. Dado que ingreso un título con longitud fuera de 5–120 caracteres, una descripción fuera de 10–2.000 caracteres o no selecciono categoría activa, cuando intento guardar, entonces se muestran errores de validación en español por campo y no se crea la incidencia.
3. Dado que el selector de categorías solo muestra categorías activas, cuando selecciono una y creo la incidencia, entonces la categoría queda asociada aunque después se desactive.
4. Dado que selecciono "Cancelar" en el formulario, entonces regreso al listado sin crear incidencias ni registrar eventos.
5. Dado que la persistencia falla por cuota u otro error, cuando envío el formulario, entonces se revierte la creación (incluido el correlativo), se muestra un mensaje de error en español y no se navega al detalle.

#### US-06 — Consultar mis incidencias

- **Como** Solicitante
- **Quiero** ver únicamente las incidencias que he creado
- **Para** hacer seguimiento de mis solicitudes.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E3 | RF-08, RF-25 | RN-01, RN-16 |

Criterios de aceptación:

1. Dado que soy Solicitante y existen incidencias de varios usuarios, cuando accedo a "Mis incidencias", entonces solo veo las incidencias cuyo solicitante soy yo, con código, título, categoría, prioridad, estado, agente asignado o "Sin asignar" y fecha de creación.
2. Dado que no tengo incidencias, entonces se muestra el estado vacío "Aún no has creado incidencias." con un enlace o botón para crear una nueva.
3. Dado que creo una incidencia, cuando vuelvo al listado, entonces aparece en primer lugar al estar ordenado por fecha de creación descendente por defecto.
4. Dado que intento acceder por URL al detalle de una incidencia ajena, entonces no se muestran sus datos y se muestra el mensaje "No se encontró la incidencia o no tienes permisos para verla."

#### US-07 — Consultar todas las incidencias

- **Como** Agente o Administrador
- **Quiero** ver todas las incidencias registradas
- **Para** supervisar y gestionar la operación de soporte.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E3 | RF-08 | RN-01, RN-16 |

Criterios de aceptación:

1. Dado que soy Agente o Administrador, cuando accedo al listado "Incidencias", entonces veo todas las incidencias con código, título, solicitante, agente asignado o "Sin asignar", categoría, prioridad, estado y fecha de creación.
2. Dado que no existen incidencias, entonces se muestra el estado vacío "No hay incidencias registradas."
3. Dado que soy Solicitante, cuando intento acceder al listado global, entonces la ruta no está disponible para mi rol y la operación se rechaza.

#### US-08 — Ver detalle de incidencia

- **Como** usuario con permiso de visualización
- **Quiero** ver toda la información de una incidencia
- **Para** entender su estado y contexto.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E3 | RF-09 | RN-01, RN-11 |

Criterios de aceptación:

1. Dado que tengo permiso para ver una incidencia, cuando abro su detalle, entonces se muestran código, título, descripción, categoría (con indicación "(inactiva)" si aplica), prioridad, estado, solicitante, agente asignado o "Sin asignar", fechas de creación, actualización y, si existen, resolución, cierre o cancelación.
2. Dado que la incidencia tiene comentarios e historial, entonces el detalle muestra ambas secciones en orden cronológico y la información es coherente con US-17 y US-18.
3. Dado que la incidencia no existe o no tengo permiso para verla, entonces se muestra "No se encontró la incidencia o no tienes permisos para verla." sin revelar detalles.
4. Las fechas se muestran formateadas en español (`es-ES`) y las acciones disponibles corresponden a mi rol y al estado actual.

#### US-09 — Editar incidencia

- **Como** Solicitante propietario o Administrador
- **Quiero** modificar los datos de una incidencia en los estados permitidos
- **Para** corregir o completar la información.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E3 | RF-10 | RN-06, RN-12 |

Criterios de aceptación:

1. Dado que soy el Solicitante propietario y la incidencia está en `Nueva`, cuando entro en modo edición y guardo cambios válidos, entonces se actualizan título, descripción, categoría activa o prioridad, se actualiza `updatedAt`, se registra un evento `UPDATED` con los campos modificados y se muestra "Incidencia actualizada correctamente."
2. Dado que soy Administrador y la incidencia está en estado no terminal (`Nueva`, `Asignada`, `En progreso` o `Resuelta`), entonces puedo editarla con las mismas validaciones y registro de historial.
3. Dado que no cumplo las condiciones de rol o estado, entonces el control de edición no se muestra y la capa de servicios rechaza la operación sin modificar la incidencia.
4. Dado que edito una incidencia cuya categoría está inactiva, entonces debo seleccionar una categoría activa para poder guardar; si cancelo la edición, no se realizan cambios.
5. Dado que introduzco valores inválidos según RN-12, entonces se muestran errores en español y no se guarda ningún cambio ni evento.

#### US-10 — Cancelar incidencia

- **Como** Solicitante propietario o Administrador
- **Quiero** cancelar una incidencia que ya no requiere atención
- **Para** cerrarla sin continuar el flujo de resolución.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E3 | RF-11 | RN-07, RN-20 |

Criterios de aceptación:

1. Dado que soy Solicitante propietario o Administrador y la incidencia está en `Nueva` o `Asignada`, cuando selecciono "Cancelar incidencia" y confirmo en el diálogo "¿Cancelar la incidencia? Esta acción no se puede deshacer.", entonces el estado pasa a `Cancelada`, se registra `cancelledAt`, se actualiza `updatedAt`, se añade el evento al historial y se muestra "Incidencia cancelada correctamente."
2. Dado que la incidencia está en `En progreso`, `Resuelta`, `Cerrada` o `Cancelada`, entonces la opción no está disponible y el servicio rechaza la operación.
3. Dado que soy Agente u otro Solicitante, entonces no puedo cancelar la incidencia y el servicio rechaza la operación.
4. Dado que abro el diálogo de confirmación y selecciono "Volver", entonces no se realizan cambios ni se registra actividad.

### 8.3 Módulo WORKFLOW

#### US-11 — Asignar incidencia

- **Como** Agente o Administrador
- **Quiero** asignar una incidencia en estado `Nueva` a un Agente activo
- **Para** iniciar su atención.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 3 SP | E4 | RF-12 | RN-04, RN-05 |

Criterios de aceptación:

1. Dado que soy Administrador y la incidencia está en `Nueva`, cuando selecciono un Agente activo y confirmo la asignación, entonces el estado pasa a `Asignada`, se registra el agente asignado, se añade el evento `ASSIGNED` al historial, se actualiza `updatedAt` y se muestra "Incidencia asignada correctamente."
2. Dado que soy Agente y la incidencia está en `Nueva` y sin asignar, cuando selecciono "Tomar incidencia", entonces la incidencia se asigna a mí y pasa a `Asignada` con el evento correspondiente.
3. Dado que soy Agente, entonces no puedo asignar la incidencia a otro Agente; el selector solo me permite tomarla para mí.
4. Dado que no existen Agentes activos, cuando el Administrador intenta asignar, entonces la acción se deshabilita y se muestra "No hay agentes activos disponibles."
5. Dado que la incidencia no está en `Nueva` o el usuario no tiene permiso, entonces la acción no se muestra y el servicio rechaza la operación sin cambios.

#### US-12 — Reasignar incidencia

- **Como** Administrador
- **Quiero** cambiar el Agente responsable de una incidencia en `Asignada` o `En progreso`
- **Para** balancear la carga o resolver ausencias.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 3 SP | E4 | RF-13 | RN-04, RN-05 |

Criterios de aceptación:

1. Dado que soy Administrador y la incidencia está en `Asignada`, cuando selecciono un Agente activo distinto del actual y confirmo, entonces cambia el agente asignado, el estado permanece `Asignada`, se registra `REASSIGNED` con agente anterior y nuevo, se actualiza `updatedAt` y se muestra "Incidencia reasignada correctamente."
2. Dado que la incidencia está en `En progreso`, cuando reasigno a otro Agente activo, entonces el estado pasa a `Asignada`, cambia el agente asignado y se registra el evento con ambos cambios; el nuevo Agente puede iniciar el trabajo.
3. Dado que selecciono al mismo Agente actual o un usuario que no es Agente activo, entonces se muestra un error de validación en español y no se modifica nada.
4. Dado que la incidencia está en `Resuelta`, `Cerrada` o `Cancelada`, o el usuario no es Administrador, entonces la acción no está disponible y el servicio la rechaza.

#### US-13 — Iniciar trabajo

- **Como** Agente asignado
- **Quiero** marcar una incidencia `Asignada` como `En progreso`
- **Para** indicar que he comenzado su atención.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 2 SP | E4 | RF-14 | RN-04, RN-05 |

Criterios de aceptación:

1. Dado que soy el Agente asignado y la incidencia está en `Asignada`, cuando selecciono "Iniciar trabajo", entonces el estado pasa a `En progreso`, se actualiza `updatedAt`, se registra el cambio en el historial y se muestra "Incidencia marcada como En progreso."
2. Dado que otro Agente, un Solicitante o un Administrador intenta iniciar el trabajo, entonces la acción no está disponible y el servicio la rechaza con un error de autorización o transición inválida.
3. Dado que la incidencia ya no está en `Asignada`, entonces la acción no se muestra y el servicio rechaza la operación sin modificar el historial.

#### US-14 — Resolver incidencia

- **Como** Agente asignado
- **Quiero** marcar una incidencia `En progreso` como `Resuelta`
- **Para** notificar que el trabajo está finalizado.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 2 SP | E4 | RF-15 | RN-04, RN-05 |

Criterios de aceptación:

1. Dado que soy el Agente asignado y la incidencia está en `En progreso`, cuando selecciono "Marcar como resuelta", entonces el estado pasa a `Resuelta`, se registra `resolvedAt` con la fecha actual, se actualiza `updatedAt`, se añade el evento al historial y se muestra "Incidencia marcada como Resuelta."
2. Dado que la incidencia fue reabierta y resuelta de nuevo, entonces `resolvedAt` se actualiza con la nueva fecha y el historial conserva todos los eventos anteriores.
3. Dado que no soy el Agente asignado o la incidencia no está en `En progreso`, entonces la acción no está disponible y el servicio la rechaza sin cambios.
4. No es obligatorio añadir un comentario para resolver; si se desea detalle, se usa el flujo de comentarios.

#### US-15 — Reabrir incidencia

- **Como** Solicitante propietario o Administrador
- **Quiero** reabrir una incidencia `Resuelta`
- **Para** continuar la atención si el problema persiste.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 2 SP | E4 | RF-16 | RN-04, RN-08 |

Criterios de aceptación:

1. Dado que soy el Solicitante propietario o Administrador y la incidencia está en `Resuelta`, cuando selecciono "Reabrir incidencia", entonces el estado pasa a `En progreso`, `resolvedAt` se establece en vacío, se conserva el Agente asignado, se actualiza `updatedAt`, se registra la reapertura en el historial y se muestra "Incidencia reabierta."
2. Dado que soy Agente u otro Solicitante, entonces la acción no está disponible y el servicio la rechaza.
3. Dado que la incidencia está en `Cerrada` o `Cancelada`, entonces no se puede reabrir y el servicio rechaza la operación.
4. Tras la reapertura, el Agente asignado puede continuar el flujo desde `En progreso` y resolver o recibir reasignación del Administrador.

#### US-16 — Cerrar incidencia

- **Como** Solicitante propietario o Administrador
- **Quiero** cerrar definitivamente una incidencia `Resuelta`
- **Para** finalizar su ciclo de vida.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 1 SP | E4 | RF-17 | RN-04, RN-09, RN-20 |

Criterios de aceptación:

1. Dado que soy el Solicitante propietario o Administrador y la incidencia está en `Resuelta`, cuando selecciono "Cerrar incidencia" y confirmo en el diálogo "¿Cerrar la incidencia? Esta acción es definitiva y no se puede reabrir.", entonces el estado pasa a `Cerrada`, se registra `closedAt`, se actualiza `updatedAt`, se añade el evento al historial y se muestra "Incidencia cerrada correctamente."
2. Dado que la incidencia está en `Cerrada`, entonces no se muestran acciones de edición, comentario, asignación, cambio de estado ni reapertura, y el servicio rechaza cualquier intento.
3. Dado que soy Agente u otro Solicitante, o la incidencia no está en `Resuelta`, entonces la acción no está disponible y el servicio la rechaza.
4. Dado que cancelo el diálogo de confirmación, entonces no se producen cambios.

### 8.4 Módulo COLLAB

#### US-17 — Comentar incidencia

- **Como** usuario con permiso para ver una incidencia no terminal
- **Quiero** añadir comentarios
- **Para** compartir información y seguimiento con los implicados.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 3 SP | E5 | RF-18, RF-19 | RN-10, RN-12 |

Criterios de aceptación:

1. Dado que tengo permiso para ver una incidencia en estado `Nueva`, `Asignada`, `En progreso` o `Resuelta`, cuando escribo un comentario de 1–1.000 caracteres y lo envío, entonces se guarda con autor y fecha, aparece al final del hilo cronológico, se registra `COMMENT_ADDED` en el historial y el campo se limpia mostrando una confirmación.
2. Dado que el comentario está vacío, contiene solo espacios o supera 1.000 caracteres, entonces se muestra un error de validación en español y no se guarda.
3. Dado que la incidencia está en `Cerrada` o `Cancelada`, o no tengo permiso de visualización, entonces no se muestra el formulario y el servicio rechaza la operación.
4. Los comentarios no se pueden editar ni eliminar; no existen controles para ello y el servicio lo impide.

#### US-18 — Consultar historial de actividad

- **Como** usuario con permiso de visualización
- **Quiero** consultar el historial cronológico e inmutable de una incidencia
- **Para** conocer quién hizo cada cambio y cuándo.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 2 SP | E5 | RF-20 | RN-11 |

Criterios de aceptación:

1. Dado que abro el detalle de una incidencia, entonces la sección de historial muestra los eventos en orden cronológico ascendente con nombre del actor, etiqueta de acción en español, fecha formateada y detalle cuando aplique (estado anterior/nuevo, agente anterior/nuevo, campos modificados, referencia al comentario).
2. El historial incluye al menos creación, edición, asignación, reasignación, cambios de estado, reapertura, cancelación, cierre y comentarios.
3. No existen acciones para modificar o eliminar entradas del historial; el servicio lo impide y las entradas se conservan al desactivar usuarios o categorías.
4. Dado que una incidencia no tuviera eventos (caso defensivo), entonces se muestra "Sin actividad registrada."

### 8.5 Módulo QUERY

#### US-19 — Buscar incidencias

- **Como** usuario autenticado
- **Quiero** buscar incidencias por texto
- **Para** encontrar rápidamente una incidencia por su código, título o descripción.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 2 SP | E5 | RF-21, RF-25 | RN-16 |

Criterios de aceptación:

1. Dado que estoy en el listado de incidencias, cuando introduzco un término de búsqueda, entonces la lista muestra las incidencias visibles para mi rol cuyo código, título o descripción contiene el término, sin distinguir mayúsculas ni tildes y con una actualización estable tras una pausa breve (debounce ≤ 300 ms).
2. Dado que combino búsqueda y filtros activos, entonces se aplican ambos criterios con lógica AND y la paginación vuelve a la página 1.
3. Dado que no hay coincidencias, entonces se muestra "No se encontraron incidencias con los criterios seleccionados." y se ofrece la acción "Limpiar filtros".
4. Dado que soy Solicitante, la búsqueda solo opera sobre mis incidencias; nunca revela incidencias de otros usuarios.
5. Al limpiar el término de búsqueda, los demás filtros activos se mantienen y la lista se actualiza.

#### US-20 — Filtrar incidencias

- **Como** Agente o Administrador
- **Quiero** filtrar incidencias por estado, prioridad, categoría y agente asignado
- **Para** acotar el listado según lo que necesito gestionar. El Solicitante puede usar los mismos filtros sobre sus propias incidencias, excepto el de agente.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 3 SP | E5 | RF-22, RF-25 | RN-16 |

Criterios de aceptación:

1. Dado que estoy en el listado, entonces dispongo de filtros de estado, prioridad y categoría; Agente y Administrador disponen además de filtro por agente (incluido "Sin asignar").
2. Dado que selecciono varios filtros, cuando se aplican, entonces se combinan con lógica AND, la paginación vuelve a la página 1 y se indica visualmente que hay filtros activos.
3. Dado que soy Agente o Administrador y filtro por un agente inactivo que tiene incidencias históricas, entonces el filtro lo incluye con la etiqueta "(inactivo)" y devuelve sus incidencias.
4. Dado que pulso "Limpiar filtros", entonces se restablecen todos los filtros y la búsqueda a su valor inicial y se muestra la primera página del listado completo visible para mi rol.
5. Dado que no hay resultados, entonces se muestra el estado vacío de US-19 sin errores.

#### US-21 — Ordenar y paginar incidencias

- **Como** usuario autenticado
- **Quiero** ordenar y paginar el listado
- **Para** revisar los resultados de forma cómoda y predecible.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Must | 3 SP | E5 | RF-23, RF-24, RF-25 | RN-16 |

Criterios de aceptación:

1. Dado que estoy en el listado, entonces puedo ordenar por "Más recientes" (por defecto, fecha de creación descendente), "Más antiguas", "Última actualización" (descendente), "Prioridad" (Crítica, Alta, Media, Baja) y "Estado" (Nueva, Asignada, En progreso, Resuelta, Cerrada, Cancelada), con desempate determinista por fecha de creación descendente y luego por código descendente.
2. Dado que existen más resultados que el tamaño de página, entonces puedo elegir 10 (por defecto), 20 o 50 elementos por página y navegar con controles de página anterior, siguiente y números de página.
3. Se muestra el resumen "Mostrando X–Y de Z" y los controles se deshabilitan cuando no aplican (primera/última página o cero resultados).
4. Al cambiar orden, filtros, búsqueda o tamaño de página, la paginación vuelve a la página 1.
5. Dado que no hay resultados, entonces la paginación se oculta o queda deshabilitada y se muestra el estado vacío correspondiente.

### 8.6 Módulo DASH

#### US-22 — Visualizar métricas del dashboard

- **Como** Agente o Administrador
- **Quiero** ver un resumen global de las incidencias
- **Para** supervisar la carga y distribución del soporte.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Should | 3 SP | E6 | RF-26 | RN-01, RN-17 |

Criterios de aceptación:

1. Dado que soy Agente o Administrador, cuando accedo al dashboard, entonces veo el total de incidencias, la distribución por estado, por prioridad y por categoría, el número de incidencias sin agente asignado, y los totales de abiertas, cerradas y canceladas.
2. Las métricas se calculan sobre todas las incidencias persistidas y reflejan los cambios cuando vuelvo a cargar o navego al dashboard después de una operación.
3. Si no existen incidencias, todas las métricas muestran 0 y se muestra un estado vacío informativo.
4. Dado que soy Solicitante, no tengo acceso al dashboard; la ruta muestra acceso denegado y el servicio rechaza el cálculo.

#### US-23 — Consultar tiempo medio de resolución y actividad reciente

- **Como** Agente o Administrador
- **Quiero** ver el tiempo medio de resolución y los últimos eventos
- **Para** evaluar la evolución operativa reciente.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Should | 2 SP | E6 | RF-27, RF-28 | RN-11, RN-17 |

Criterios de aceptación:

1. Dado que existen incidencias con `resolvedAt` registrado (`Resuelta` o `Cerrada`), entonces se muestra el promedio de `resolvedAt - createdAt` redondeado al minuto, con formato en español (por ejemplo, "2 d 3 h 15 min" o "45 min").
2. Dado que no existen incidencias con `resolvedAt`, entonces se muestra "Sin datos suficientes" en lugar de un valor numérico.
3. Dado que existen eventos en el historial, entonces se muestran los últimos 10 (constante configurable `RECENT_ACTIVITY_LIMIT = 10`) ordenados de más reciente a más antiguo, con actor, acción en español, código de incidencia como enlace a su detalle y fecha formateada.
4. Dado que no existe actividad, entonces se muestra "Sin actividad reciente."
5. Las incidencias canceladas no forman parte del cálculo del tiempo medio de resolución.

### 8.7 Módulo ADMIN

#### US-24 — Gestionar usuarios

- **Como** Administrador
- **Quiero** crear, editar, activar y desactivar usuarios
- **Para** administrar el acceso a SupportDesk UI sin eliminar su trazabilidad.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Should | 5 SP | E6 | RF-29 | RN-13, RN-20 |

Criterios de aceptación:

1. Dado que soy Administrador, cuando accedo a la administración de usuarios, entonces veo nombre, email, rol y estado activo/inactivo; puedo crear un usuario con nombre, email único, rol y contraseña inicial, quedando activo por defecto.
2. Dado que creo o edito con datos inválidos o email duplicado (sin distinguir mayúsculas), entonces se muestran errores en español y no se guarda. La contraseña inicial debe cumplir RN-12, nunca se muestra después de guardada y se almacena con hash PBKDF2-SHA-256 con sal.
3. Dado que intento desactivar mi propia cuenta, cambiar mi propio rol, desactivar o degradar al último Administrador activo, o desactivar/degradar a un Agente con incidencias en estados `Asignada`, `En progreso` o `Resuelta`, entonces la operación se rechaza con un mensaje en español que explica el motivo.
4. Dado que desactivo un usuario con confirmación previa, entonces no puede iniciar sesión, su sesión existente se invalida en la siguiente carga o acción, no aparece en selectores de asignación de nuevas incidencias y sus referencias históricas se conservan. Puedo reactivarlo.
5. No existe opción de eliminación física; no se muestra ni la contraseña almacenada ni la posibilidad de cambiarla en esta versión.
6. Dado que no soy Administrador, la ruta y las operaciones se rechazan.

#### US-25 — Gestionar categorías

- **Como** Administrador
- **Quiero** crear, editar, activar y desactivar categorías
- **Para** mantener el catálogo de clasificación de incidencias.

| Prioridad | Estimación | Etapa | Requisitos | Reglas |
|---|---|---|---|---|
| Should | 3 SP | E6 | RF-30 | RN-14, RN-20 |

Criterios de aceptación:

1. Dado que soy Administrador, cuando accedo a la administración de categorías, entonces veo nombre, descripción y estado; puedo crear y editar categorías con nombre único (sin distinguir mayúsculas) de 3–60 caracteres y descripción opcional de hasta 200 caracteres.
2. Dado que intento desactivar la última categoría activa, entonces la operación se rechaza con un mensaje en español.
3. Dado que desactivo una categoría con confirmación previa, entonces deja de aparecer en los selectores de creación y edición de incidencias, pero las incidencias existentes conservan la categoría, se muestra como "(inactiva)" en su detalle y sigue disponible en los filtros para incidencias históricas. Puedo reactivarla.
4. No existe opción de eliminación física; las categorías inactivas no se borran y la información histórica permanece.
5. Dado que creo o edito con datos inválidos o nombre duplicado, entonces se muestran errores en español y no se guarda.
6. Dado que no soy Administrador, la ruta y las operaciones se rechazan.

### 8.8 Definition of Ready y Definition of Done

**Definition of Ready (DoR)** para cada historia:

- Identificador, descripción, prioridad, estimación y etapa asignados.
- Requisitos funcionales y reglas de negocio asociados.
- Criterios de aceptación verificables y sin ambigüedad.
- Dependencias identificadas.
- Términos de interfaz visibles definidos en español; identificadores de dominio en inglés.
- Sin bloqueo externo pendiente.

**Definition of Done (DoD)** para cada historia:

- Código compila en modo estricto; lint y typecheck sin errores.
- Pruebas unitarias/de integración/componentes añadidas o actualizadas según aplique; cobertura cumplida.
- Pruebas E2E actualizadas si la historia afecta un flujo crítico.
- Todos los criterios de aceptación verificados.
- Textos visibles en español y centralizados; código y pruebas en inglés.
- Accesibilidad básica revisada: teclado, foco, etiquetas, errores anunciados.
- Historial y persistencia verificados cuando aplique.
- Sin secretos, credenciales en claro ni datos sensibles en logs.
- Pull Request revisado y aprobado; documentación afectada actualizada.

---

## 9. Reglas de negocio

### RN-01 — Visibilidad y alcance por rol

- El Solicitante solo puede ver sus propias incidencias.
- Agentes y Administradores pueden ver todas las incidencias.
- Toda operación debe validar el alcance en la capa de servicios; la ocultación en la interfaz es complementaria, no suficiente.

### RN-02 — Identificador legible y correlativo

- Formato: `INC-AAAA-0001`, donde `AAAA` es el año de creación y `0001` es un correlativo anual de cuatro dígitos que se reinicia cada 1 de enero.
- El correlativo es único por año, se genera al crear la incidencia y no se reutiliza aunque la creación falle o la incidencia se cancele.
- Si una escritura falla, la operación completa (incidencia, historial y correlativo) se revierte.

### RN-03 — Valores iniciales de incidencia

- Estado inicial: `Nueva` (`NEW`).
- Prioridad por defecto: `Media` (`MEDIUM`).
- Solicitante: usuario autenticado que crea la incidencia; solo un `REQUESTER` puede crear.
- Agente asignado: vacío.
- Campos obligatorios: título, descripción, categoría y prioridad.
- Fechas iniciales: `createdAt = updatedAt` con el instante de creación; `resolvedAt`, `closedAt` y `cancelledAt` vacíos.

### RN-04 — Máquina de estados y transiciones

Estados: `Nueva` (`NEW`), `Asignada` (`ASSIGNED`), `En progreso` (`IN_PROGRESS`), `Resuelta` (`RESOLVED`), `Cerrada` (`CLOSED`), `Cancelada` (`CANCELLED`).

| Estado origen | Estado destino | Actor permitido | Condición / efecto |
|---|---|---|---|
| Nueva | Asignada | Administrador (a cualquier Agente activo) o Agente (a sí mismo) | Asigna `assigneeId`, actualiza `updatedAt`, registra historial. |
| Asignada | Asignada | Administrador | Reasignación a otro Agente activo; cambia `assigneeId`, registra `REASSIGNED`. |
| Asignada | En progreso | Agente asignado | Inicia trabajo; registra cambio de estado. |
| En progreso | Asignada | Administrador | Reasignación a otro Agente activo; cambia `assigneeId` y estado, registra evento con ambos cambios. |
| En progreso | Resuelta | Agente asignado | Registra `resolvedAt` y cambio de estado. |
| Resuelta | En progreso | Solicitante propietario o Administrador | Reabre; limpia `resolvedAt`, conserva `assigneeId`, registra reapertura. |
| Resuelta | Cerrada | Solicitante propietario o Administrador | Cierra; registra `closedAt`, estado terminal. |
| Nueva | Cancelada | Solicitante propietario o Administrador | Cancela con confirmación; registra `cancelledAt`, estado terminal. |
| Asignada | Cancelada | Solicitante propietario o Administrador | Cancela con confirmación; conserva `assigneeId`, registra `cancelledAt`, estado terminal. |

- Cualquier otra transición es inválida y debe rechazarse sin modificar la incidencia ni el historial.
- `Cerrada` y `Cancelada` son terminales: no admiten transiciones, edición ni comentarios.
- Los Agentes no pueden iniciar ni resolver incidencias que no tengan asignadas.
- Los Administradores no realizan transiciones operativas de inicio o resolución; solo asignan, reasignan, reabren, cierran o cancelan según la tabla.

### RN-05 — Invariante de asignación y agentes elegibles

- Todo ticket en estado `Asignada`, `En progreso` o `Resuelta` debe tener un `assigneeId` que corresponda a un usuario con rol `AGENT` y `active = true`.
- Solo pueden asignarse o reasignarse incidencias a Agentes activos.
- Un Agente puede tomar para sí mismo una incidencia `Nueva`; no puede asignarla a otro.
- El Administrador puede asignar cualquier incidencia `Nueva` y reasignar cualquier incidencia `Asignada` o `En progreso`.
- No se permite asignar a un Administrador ni a un Solicitante.

### RN-06 — Edición de incidencias

- El Solicitante propietario puede editar título, descripción, categoría y prioridad solo mientras la incidencia esté en `Nueva`.
- El Administrador puede editar esos campos en cualquier estado no terminal (`Nueva`, `Asignada`, `En progreso`, `Resuelta`).
- Agentes y otros Solicitantes no pueden editar campos de la incidencia.
- Toda edición actualiza `updatedAt` y registra un evento `UPDATED` con los campos modificados.
- Si la categoría actual está inactiva, debe seleccionarse una categoría activa para poder guardar.

### RN-07 — Cancelación

- Solo el Solicitante propietario o un Administrador pueden cancelar.
- Solo se permite en estados `Nueva` y `Asignada`.
- Requiere confirmación explícita.
- Establece estado `Cancelada`, registra `cancelledAt` y `updatedAt`, conserva `assigneeId` si existía y añade el evento al historial.
- `Cancelada` es terminal y no se puede reabrir.

### RN-08 — Reapertura

- Solo el Solicitante propietario o un Administrador pueden reabrir.
- Solo se permite desde `Resuelta` hacia `En progreso`.
- Conserva el Agente asignado, limpia `resolvedAt`, actualiza `updatedAt` y registra la reapertura en el historial.
- No se permite reabrir incidencias `Cerradas` ni `Canceladas`.

### RN-09 — Cierre

- Solo el Solicitante propietario o un Administrador pueden cerrar.
- Solo se permite desde `Resuelta` hacia `Cerrada`.
- Requiere confirmación explícita e informa que es definitivo.
- Establece `closedAt` y `updatedAt`, registra el evento y deja el estado en modo terminal sin reapertura.

### RN-10 — Comentarios

- Pueden comentar los usuarios con permiso de visualización de la incidencia: Solicitante propietario; Agente o Administrador para cualquier incidencia.
- Solo se permite comentar en estados no terminales (`Nueva`, `Asignada`, `En progreso`, `Resuelta`).
- El comentario requiere texto no vacío tras recortar espacios, de 1 a 1.000 caracteres.
- Los comentarios son inmutables: no se editan ni se eliminan.
- Cada comentario registra autor y fecha y genera un evento `COMMENT_ADDED` en el historial con referencia al comentario.

### RN-11 — Historial inmutable

- El historial es un registro append-only por incidencia; ninguna entrada puede modificarse ni eliminarse desde la aplicación.
- Cada entrada contiene: identificador, incidencia, actor, tipo de evento, fecha/hora y metadatos del cambio (estado anterior/nuevo, agente anterior/nuevo, campos modificados o referencia al comentario, según aplique).
- Tipos de evento mínimos: `CREATED`, `UPDATED`, `ASSIGNED`, `REASSIGNED`, `STATUS_CHANGED`, `COMMENT_ADDED`.
- Los eventos se muestran en orden cronológico ascendente, con desempate estable por identificador/secuencia.

### RN-12 — Validaciones y límites

| Campo | Regla |
|---|---|
| Título de incidencia | Obligatorio; texto recortado de 5 a 120 caracteres. |
| Descripción de incidencia | Obligatoria; texto recortado de 10 a 2.000 caracteres. |
| Comentario | Obligatorio; texto recortado de 1 a 1.000 caracteres. |
| Nombre de categoría | Obligatorio; texto recortado de 3 a 60 caracteres; único sin distinguir mayúsculas ni espacios extremos. |
| Descripción de categoría | Opcional; texto recortado de hasta 200 caracteres. |
| Nombre completo de usuario | Obligatorio; texto recortado de 3 a 100 caracteres. |
| Email de usuario | Obligatorio; formato válido; máximo 254 caracteres; normalizado a minúsculas para unicidad. |
| Contraseña | Obligatoria al crear usuario; 8 a 100 caracteres; al menos una letra y un dígito. |
| Prioridad | Uno de `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`; por defecto `MEDIUM`. |
| Estado | Uno de los seis estados definidos en RN-04. |

Las validaciones se aplican tanto en la interfaz como en la capa de servicios. Los mensajes de error se muestran en español y asociados al campo correspondiente.

### RN-13 — Usuarios y credenciales

- No existe registro público; los usuarios solo los crea el Administrador o provienen del seed.
- El email es único sin distinguir mayúsculas. El rol es uno de `REQUESTER`, `AGENT`, `ADMIN`.
- Los usuarios no se eliminan físicamente; se activan o desactivan.
- El Administrador no puede desactivarse ni cambiar su propio rol.
- Debe existir siempre al menos un Administrador activo; no se puede desactivar ni degradar al último Administrador activo.
- No se puede desactivar ni cambiar de rol a un Agente con incidencias en estados `Asignada`, `En progreso` o `Resuelta`; primero deben reasignarse o cerrarse según corresponda.
- Un usuario inactivo no puede iniciar sesión, no puede ser asignado y su sesión existente se invalida en la siguiente carga o acción.
- Las contraseñas nunca se muestran ni se registran en logs; se almacenan como hash PBKDF2-SHA-256 con sal individual mediante Web Crypto API.
- En esta versión no existe recuperación ni cambio de contraseña por el usuario final.

### RN-14 — Categorías

- Nombre único sin distinguir mayúsculas; se normaliza recortando espacios extremos.
- No se eliminan físicamente; se activan o desactivan.
- Debe existir al menos una categoría activa.
- Las categorías inactivas no se ofrecen para crear o editar incidencias.
- Las incidencias existentes conservan su categoría aunque se inactive; en el detalle se muestra como "(inactiva)" y la categoría permanece disponible para filtros históricos.
- Cada incidencia debe referenciar una categoría existente.

### RN-15 — Sesión y autorización

- La sesión almacena únicamente el identificador del usuario; el usuario, rol y estado se recargan desde el repositorio en cada inicialización y antes de operaciones sensibles.
- La sesión no tiene expiración automática en esta versión; permanece hasta el cierre de sesión o hasta que el usuario sea inválido/inactivo.
- El login muestra un error genérico ante credenciales incorrectas o usuario inactivo.
- Las rutas protegidas redirigen al login si no hay sesión; si el rol no está autorizado, muestran acceso denegado.
- La capa de servicios revalida autenticación y autorización en cada operación.

### RN-16 — Búsqueda, filtros, orden y paginación

- La búsqueda busca en código, título y descripción, ignorando mayúsculas y tildes; recorta espacios del término.
- Los filtros disponibles son estado, prioridad y categoría para todos los roles; agente asignado (incluido "Sin asignar") solo para Agente y Administrador. El filtro por agente incluye agentes inactivos con etiqueta "(inactivo)".
- Todos los filtros activos y la búsqueda se combinan con lógica AND.
- El orden por defecto es fecha de creación descendente. Desempates: fecha de creación descendente y luego código descendente.
- Orden de prioridad: `CRITICAL > HIGH > MEDIUM > LOW`.
- Orden de estado: `NEW < ASSIGNED < IN_PROGRESS < RESOLVED < CLOSED < CANCELLED`.
- Tamaños de página: 10 (por defecto), 20 y 50. Cambios de filtro, búsqueda, orden o tamaño de página reinician la página a 1.
- El alcance por rol se aplica antes que cualquier filtro o búsqueda.

### RN-17 — Métricas del dashboard

- El dashboard está disponible solo para Agente y Administrador y se calcula sobre todas las incidencias persistidas.
- **Sin asignar:** incidencias con `assigneeId` vacío (por invariante, estado `Nueva`).
- **Abiertas:** `Nueva`, `Asignada`, `En progreso` y `Resuelta`.
- **Cerradas:** `Cerrada`. **Canceladas:** `Cancelada`.
- **Distribución por categoría:** incluye todas las categorías con incidencias, activas o inactivas; las inactivas se etiquetan "(inactiva)".
- **Tiempo medio de resolución:** promedio de `resolvedAt - createdAt` sobre incidencias con `resolvedAt` registrado (`Resuelta` y `Cerrada`). Las canceladas y no resueltas se excluyen. Se redondea al minuto y se muestra en español; si no hay datos, "Sin datos suficientes".
- **Actividad reciente:** últimas 10 entradas del historial global (`RECENT_ACTIVITY_LIMIT = 10`), de más reciente a más antigua, con desempate estable.

### RN-18 — Persistencia, seed y recuperación

- Todos los datos se almacenan en `localStorage` bajo una clave con espacio de nombres y versión de esquema, gestionada por un único adaptador de persistencia.
- El seed se aplica solo en la primera ejecución o tras una reinicialización autorizada; incluye al menos un Administrador activo, un Agente activo, un Solicitante activo y categorías iniciales activas. Las credenciales demo se documentan en el README, no en este documento.
- Al cargar, los datos se validan; si el esquema es anterior y existe migración, se crea una copia de respaldo y se migra. Si los datos están corruptos o no son compatibles, se preserva el contenido original en una clave de respaldo, se reinicializa con el seed y se informa al usuario mediante un aviso no bloqueante en español.
- Si falla la escritura por cuota o almacenamiento no disponible, la operación se rechaza con un mensaje en español, se revierte el estado en memoria y no se registran cambios parciales.
- Los cambios realizados en otra pestaña se detectan mediante el evento `storage` y se recargan; la concurrencia sigue siendo último-en-escribir-gana y se documenta como limitación.

### RN-19 — Sin borrado físico

- No existe eliminación física de incidencias, usuarios ni categorías en la aplicación.
- Las incidencias se cancelan; usuarios y categorías se desactivan.
- Las referencias históricas (solicitante, agente, categoría, actor de historial) se conservan aunque el usuario o la categoría estén inactivos.

### RN-20 — Confirmación de acciones terminales o de desactivación

- Cancelar una incidencia, cerrar una incidencia y desactivar un usuario o una categoría requieren confirmación explícita en un diálogo en español.
- Si el usuario cancela el diálogo, no se produce ningún cambio ni evento.
- El cierre advierte que la acción es definitiva y no se puede reabrir. La cancelación advierte que no se puede deshacer. La desactivación indica que la entidad dejará de estar disponible para nuevas operaciones.
- El cierre de sesión y la reapertura no requieren confirmación.

---

## 10. Modelo de dominio preliminar

Los nombres de entidades, propiedades y valores de dominio se definen en inglés. Las etiquetas visibles se resuelven en la capa de presentación con mapas de traducción al español.

### 10.1 Entidades y campos

#### User

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (UUID) | Identificador interno. |
| `fullName` | string | 3–100 caracteres. |
| `email` | string | Único sin distinguir mayúsculas; normalizado a minúsculas. |
| `role` | `REQUESTER` \| `AGENT` \| `ADMIN` | Rol de autorización. |
| `active` | boolean | Desactivación lógica. |
| `credentialSalt` | string | Sal individual para hash de contraseña (almacenada por el adaptador de credenciales). |
| `credentialHash` | string | Hash PBKDF2-SHA-256; nunca se expone en la interfaz. |
| `createdAt` | ISO-8601 string | Fecha de creación. |
| `updatedAt` | ISO-8601 string | Última modificación. |

#### Category

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (UUID) | Identificador interno. |
| `name` | string | 3–60 caracteres; único sin distinguir mayúsculas. |
| `description` | string \| null | Hasta 200 caracteres. |
| `active` | boolean | Desactivación lógica. |
| `createdAt` | ISO-8601 string | Fecha de creación. |
| `updatedAt` | ISO-8601 string | Última modificación. |

#### Ticket

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (UUID) | Identificador interno. |
| `code` | string | Formato `INC-AAAA-0001`; único. |
| `title` | string | 5–120 caracteres. |
| `description` | string | 10–2.000 caracteres. |
| `categoryId` | string | Referencia a `Category`. |
| `priority` | `LOW` \| `MEDIUM` \| `HIGH` \| `CRITICAL` | Por defecto `MEDIUM`. |
| `status` | `NEW` \| `ASSIGNED` \| `IN_PROGRESS` \| `RESOLVED` \| `CLOSED` \| `CANCELLED` | Estado actual. |
| `requesterId` | string | Referencia al `User` solicitante. |
| `assigneeId` | string \| null | Referencia al `User` Agente asignado. |
| `createdAt` | ISO-8601 string | Fecha de creación. |
| `updatedAt` | ISO-8601 string | Última modificación. |
| `resolvedAt` | ISO-8601 string \| null | Se establece al resolver; se limpia al reabrir. |
| `closedAt` | ISO-8601 string \| null | Se establece al cerrar. |
| `cancelledAt` | ISO-8601 string \| null | Se establece al cancelar. |

#### Comment

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (UUID) | Identificador interno. |
| `ticketId` | string | Referencia a `Ticket`. |
| `authorId` | string | Referencia al `User` autor. |
| `body` | string | 1–1.000 caracteres. |
| `createdAt` | ISO-8601 string | Fecha de creación; inmutable. |

#### ActivityEntry

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (UUID) | Identificador interno; también sirve de desempate estable. |
| `ticketId` | string | Referencia a `Ticket`. |
| `actorId` | string | Referencia al `User` que realizó la acción. |
| `type` | `CREATED` \| `UPDATED` \| `ASSIGNED` \| `REASSIGNED` \| `STATUS_CHANGED` \| `COMMENT_ADDED` | Tipo de evento. |
| `timestamp` | ISO-8601 string | Fecha y hora del evento. |
| `metadata` | objeto | Campos opcionales: `fromStatus`, `toStatus`, `fromAssigneeId`, `toAssigneeId`, `changedFields`, `commentId`, `reopened`. |

#### TicketSequence (entidad técnica de persistencia)

| Campo | Tipo | Notas |
|---|---|---|
| `year` | number | Año calendario del correlativo. |
| `lastValue` | number | Último correlativo emitido para ese año. |

#### Session (almacenamiento de sesión)

| Campo | Tipo | Notas |
|---|---|---|
| `userId` | string | Único dato persistido de la sesión; el usuario se recarga desde el repositorio. |

### 10.2 Relaciones

- Un `User` con rol `REQUESTER` puede ser solicitante de muchas `Ticket`; un `Ticket` tiene exactamente un solicitante.
- Un `User` con rol `AGENT` puede ser asignado a muchas `Ticket`; un `Ticket` tiene como máximo un agente asignado, obligatorio en estados `ASSIGNED`, `IN_PROGRESS` y `RESOLVED`.
- Una `Category` puede estar asociada a muchas `Ticket`; un `Ticket` referencia exactamente una categoría.
- Un `Ticket` tiene cero o muchos `Comment`; cada comentario pertenece a un único `Ticket` y a un único autor.
- Un `Ticket` tiene uno o muchos `ActivityEntry`; cada entrada pertenece a un único `Ticket` y referencia un actor.
- Las referencias históricas se conservan aunque el usuario o la categoría estén inactivos.

### 10.3 Diagrama de estados

```
NEW ──asignar──▶ ASSIGNED ──iniciar──▶ IN_PROGRESS ──resolver──▶ RESOLVED ──cerrar──▶ CLOSED
 │                   │                     │                         │
 │                   │◀──reasignar─────────┘                         └──reabrir──▶ IN_PROGRESS
 │                   │
 ├──cancelar──▶ CANCELLED ◀──cancelar──┘
```

- `CLOSED` y `CANCELLED` son terminales.
- Las reasignaciones en `ASSIGNED` mantienen el estado; en `IN_PROGRESS` regresan a `ASSIGNED`.
- La reapertura conserva el agente asignado y vuelve a `IN_PROGRESS`.

---

## 11. Riesgos técnicos

Escala de probabilidad e impacto: Alta, Media, Baja.

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|---|
| R-01 | Cuota de `localStorage` excedida o almacenamiento no disponible (modo privado, bloqueo del navegador). | Media | Alto | Límites de campos en RN-12; datos acotados; adaptador único con manejo de errores; rollback ante fallo de escritura; mensaje claro en español; comprobar disponibilidad al inicio. |
| R-02 | Corrupción de datos o evolución incompatible del esquema local. | Media | Alto | `schemaVersion`, validación al cargar, migraciones probadas, respaldo previo, reinicialización con seed y aviso al usuario; pruebas de integración de escenarios corruptos. |
| R-03 | Concurrencia entre pestañas y sobrescritura de datos. | Media | Medio | Sincronización con evento `storage`; revalidación de sesión/rol antes de operar; confirmaciones en acciones críticas; limitación documentada como último-en-escribir-gana. |
| R-04 | Percepción de seguridad real en una autenticación simulada. | Media | Alto | Advertencia explícita en README y documentación; hash PBKDF2 con sal; autorización en servicios; mensajes de login genéricos; sin secretos en logs; no usar en producción. |
| R-05 | Regresiones en la máquina de estados y permisos. | Media | Alto | Transiciones centralizadas en dominio puro; tabla exhaustiva de pruebas permitidas/prohibidas; invariante de asignación validado en servicios; UI solo refleja reglas. |
| R-06 | Crecimiento no controlado del alcance (scope creep). | Alta | Medio | MoSCoW y lista explícita de fuera de alcance; control de cambios; nuevas ideas al backlog futuro sin compromiso. |
| R-07 | Deuda de accesibilidad y usabilidad. | Media | Medio | Criterios WCAG aplicables por etapa; HTML semántico, teclado, foco y contraste; revisión en DoD; pruebas con roles y etiquetas accesibles. |
| R-08 | Pruebas inestables por fechas, identificadores o almacenamiento compartido. | Media | Medio | Inyectar reloj y generador de identificadores; temporizadores falsos; limpiar `localStorage` por prueba; selectores estables por rol/etiqueta. |
| R-09 | Deriva de versiones de dependencias. | Media | Bajo | Versiones fijadas y lockfile en el repositorio; actualizaciones mediante PR con lint, typecheck y pruebas. |
| R-10 | Desviación de estimaciones o capacidad disponible. | Media | Medio | Estimación relativa en SP; reestimación al cerrar E1; historias Should diferibles mediante control de cambios; etapas pequeñas con criterios de salida. |
| R-11 | Mezcla de idiomas entre código y textos visibles. | Media | Bajo | Convención explícita en DoD; catálogo centralizado de mensajes en español; revisión de código; búsqueda de literales visibles fuera del catálogo. |
| R-12 | Pérdida de datos locales durante demos o desarrollo. | Baja | Alto | Procedimiento de reinicio de seed documentado; sin borrado físico; respaldo antes de migrar o reinicializar; datos demo acotados. |

---

## 12. Backlog priorizado

### 12.1 Criterio de priorización

- **Método:** MoSCoW.
- **Must:** imprescindible para el flujo operativo básico y la versión 1.0.
- **Should:** incluido en el alcance aprobado de la versión 1.0, planificado en la release R2; solo podría diferirse a una release posterior mediante decisión explícita.
- **Could:** no se identifican historias nuevas dentro del alcance aprobado; cualquier propuesta requiere control de cambios.
- **Won't (esta versión):** todo lo listado en la sección 4.2.

### 12.2 Releases e hitos

| Release | Etapas | Contenido | Resultado esperado |
|---|---|---|---|
| R1 — MVP funcional | E0–E5 | Tareas técnicas ET-01, ET-02; US-01 a US-21. | Flujo completo de autenticación, gestión de incidencias, asignación, estados, comentarios, historial, búsqueda, filtros, orden y paginación. |
| R2 — Completitud y endurecimiento | E6–E7 | US-22 a US-25; tarea técnica ET-03. | Dashboard, administración de usuarios y categorías, accesibilidad, rendimiento, E2E y cierre de calidad. |

### 12.3 Backlog ordenado

| Orden | ID | Tipo | Historia / tarea | Módulo | MoSCoW | Release | SP | Etapa | Dependencias |
|---:|---|---|---|---|---|---|---:|---|---|
| 1 | ET-01 | Técnica | Fundaciones del proyecto, estructura y estándares | Fundaciones | Must | R1 | 3 | E0 | — |
| 2 | ET-02 | Técnica | Dominio, repositorios y persistencia local simulada | Dominio | Must | R1 | 8 | E1 | ET-01 |
| 3 | US-01 | Historia | Iniciar sesión | AUTH | Must | R1 | 2 | E2 | ET-02 |
| 4 | US-02 | Historia | Restaurar sesión activa | AUTH | Must | R1 | 1 | E2 | US-01 |
| 5 | US-03 | Historia | Cerrar sesión | AUTH | Must | R1 | 1 | E2 | US-01 |
| 6 | US-04 | Historia | Control de acceso por rol | AUTH | Must | R1 | 1 | E2 | US-01 |
| 7 | US-05 | Historia | Crear incidencia | TICKETS | Must | R1 | 3 | E3 | US-01, US-04 |
| 8 | US-06 | Historia | Consultar mis incidencias | TICKETS | Must | R1 | 1 | E3 | US-04 |
| 9 | US-07 | Historia | Consultar todas las incidencias | TICKETS | Must | R1 | 1 | E3 | US-04 |
| 10 | US-08 | Historia | Ver detalle de incidencia | TICKETS | Must | R1 | 1 | E3 | US-06, US-07 |
| 11 | US-09 | Historia | Editar incidencia | TICKETS | Must | R1 | 1 | E3 | US-08 |
| 12 | US-10 | Historia | Cancelar incidencia | TICKETS | Must | R1 | 1 | E3 | US-08 |
| 13 | US-11 | Historia | Asignar incidencia | WORKFLOW | Must | R1 | 3 | E4 | US-08 |
| 14 | US-12 | Historia | Reasignar incidencia | WORKFLOW | Must | R1 | 3 | E4 | US-11 |
| 15 | US-13 | Historia | Iniciar trabajo | WORKFLOW | Must | R1 | 2 | E4 | US-11 |
| 16 | US-14 | Historia | Resolver incidencia | WORKFLOW | Must | R1 | 2 | E4 | US-13 |
| 17 | US-15 | Historia | Reabrir incidencia | WORKFLOW | Must | R1 | 2 | E4 | US-14 |
| 18 | US-16 | Historia | Cerrar incidencia | WORKFLOW | Must | R1 | 1 | E4 | US-14 |
| 19 | US-17 | Historia | Comentar incidencia | COLLAB | Must | R1 | 3 | E5 | US-08 |
| 20 | US-18 | Historia | Consultar historial de actividad | COLLAB | Must | R1 | 2 | E5 | US-05, US-08 |
| 21 | US-19 | Historia | Buscar incidencias | QUERY | Must | R1 | 2 | E5 | US-06, US-07 |
| 22 | US-20 | Historia | Filtrar incidencias | QUERY | Must | R1 | 3 | E5 | US-06, US-07 |
| 23 | US-21 | Historia | Ordenar y paginar incidencias | QUERY | Must | R1 | 3 | E5 | US-06, US-07 |
| 24 | US-22 | Historia | Visualizar métricas del dashboard | DASH | Should | R2 | 3 | E6 | US-06, US-07, US-18 |
| 25 | US-23 | Historia | Tiempo medio de resolución y actividad reciente | DASH | Should | R2 | 2 | E6 | US-22 |
| 26 | US-24 | Historia | Gestionar usuarios | ADMIN | Should | R2 | 5 | E6 | US-04 |
| 27 | US-25 | Historia | Gestionar categorías | ADMIN | Should | R2 | 3 | E6 | US-05 |
| 28 | ET-03 | Técnica | Calidad, accesibilidad y pruebas E2E | Calidad | Must | R2 | 8 | E7 | Todas las anteriores |

**Total:** 71 SP (extremo superior del rango inicial de 68–71 SP; el módulo ADMIN se estimó inicialmente en 5–8 SP y el desglose de US-24 y US-25 cierra en 8 SP).

### 12.4 Resumen de puntos por release

| Release | SP | Historias / tareas |
|---|---:|---|
| R1 — MVP funcional | 50 | ET-01, ET-02, US-01 a US-21 |
| R2 — Completitud y endurecimiento | 21 | US-22 a US-25, ET-03 |
| **Total** | **71** | **25 US + 3 ET** |

### 12.5 Elementos Could y Won't

- **Could:** no se identifican historias adicionales dentro del alcance aprobado. Cualquier nueva funcionalidad (por ejemplo, exportación, notificaciones o filtros adicionales) debe entrar por control de cambios.
- **Won't (esta versión):** todos los elementos de la sección 4.2, en particular backend real, SLA, notificaciones, adjuntos, base de conocimiento, multitenencia, tiempo real, i18n, seguridad real y borrado físico.

---

## 13. Etapas de desarrollo

Cada etapa termina con sus criterios de salida verificados y un Pull Request de integración revisado hacia la rama principal. La calidad y las pruebas se aplican de forma incremental; ET-03 consolida la verificación final.

### E0 — Fundaciones del proyecto

- **Objetivo:** establecer una base técnica reproducible y los estándares de trabajo.
- **Alcance:** proyecto Vite + React + TypeScript estricto + Tailwind CSS; estructura inicial de carpetas por capas; lint, formato, typecheck y runner de pruebas; scripts de desarrollo, build y verificación; documentación base; convenciones Git/GitHub; configuración de rutas y layout vacío sin funcionalidad de negocio.
- **Entregables:** repositorio inicializable, build de producción funcional, prueba de humo de la herramienta de pruebas, README inicial con scripts y convenciones, borrador de estructura de capas.
- **Dependencias:** ninguna.
- **Criterios de salida:** `build`, `lint`, `typecheck` y prueba de humo en verde; estructura acordada; versiones fijadas con lockfile; no hay lógica de negocio ni datos persistidos.
- **Estimación:** 3 SP (S). **Módulo:** M1.

### E1 — Dominio, repositorios y persistencia simulada

- **Objetivo:** modelar el dominio puro y la capa de datos simulada antes de construir la interfaz.
- **Alcance:** entidades y tipos; máquina de estados y validaciones puras; generación de códigos `INC-AAAA-0001` con reloj inyectable; contratos de repositorio; adaptador `localStorage` con esquema versionado, seed, respaldo, migración básica y manejo de corrupción/cuota; servicios de aplicación iniciales con autorización; pruebas unitarias e integración.
- **Entregables:** dominio y repositorios implementados y probados; seed con usuarios y categorías demo; documentación breve de esquema y decisiones arquitectónicas.
- **Dependencias:** E0.
- **Criterios de salida:** cobertura ≥ 80 % en dominio y servicios; 100 % de transiciones válidas e inválidas probadas; round-trip de persistencia y escenarios de corrupción/cuota verificados; sin interfaz de usuario funcional.
- **Estimación:** 8 SP (M). **Módulo:** M2.

### E2 — Acceso, shell y autorización

- **Objetivo:** habilitar el acceso autenticado y la navegación por rol.
- **Alcance:** US-01 a US-04; login simulado con PBKDF2, sesión, logout, restauración, rutas protegidas, vista de acceso denegado, layout con cabecera/identidad/rol/navegación, catálogo inicial de mensajes en español, componentes base accesibles.
- **Entregables:** pantalla de login, shell de aplicación, guardas de ruta, navegación por rol y pruebas.
- **Dependencias:** E1.
- **Criterios de salida:** US-01 a US-04 aceptadas; sesión sobrevive a recarga; usuario inactivo/sesión inválida se rechaza; accesibilidad básica de login y navegación verificada; pruebas de autenticación y autorización en verde.
- **Estimación:** 5 SP (M). **Módulo:** M3.

### E3 — Gestión de incidencias

- **Objetivo:** permitir el ciclo básico de creación, consulta, edición y cancelación de incidencias.
- **Alcance:** US-05 a US-10; formulario de creación con validaciones; listados por rol con estado vacío; detalle con secciones preparadas para comentarios e historial; edición por rol/estado; cancelación con confirmación; integración con numeración e historial.
- **Entregables:** vistas de listado, creación, detalle y edición; acciones de cancelación; pruebas de componente e integración.
- **Dependencias:** E2.
- **Criterios de salida:** US-05 a US-10 aceptadas; visibilidad por rol verificada; códigos correlativos y cancelación con historial comprobados; validaciones en español; sin regresiones en autenticación.
- **Estimación:** 8 SP (M). **Módulo:** M4.

### E4 — Flujo de estados y asignación

- **Objetivo:** completar la operación de soporte con asignación, reasignación y transiciones de estado.
- **Alcance:** US-11 a US-16; interfaz y servicios de asignación/toma de incidencia, reasignación, inicio, resolución, reapertura y cierre; invariantes de Agente activo; confirmaciones de cierre; historial de cada transición; pruebas unitarias de todas las transiciones y pruebas de componente.
- **Entregables:** acciones de flujo integradas en el detalle; selectores de agentes activos; pruebas exhaustivas de máquina de estados y permisos.
- **Dependencias:** E3.
- **Criterios de salida:** US-11 a US-16 aceptadas; 100 % de transiciones permitidas y prohibidas cubiertas; no se puede asignar a usuarios inactivos o a no-Agentes; estados terminales bloquean acciones; historial registra todos los cambios.
- **Estimación:** 13 SP (L). **Módulo:** M5.

### E5 — Colaboración, consulta y trazabilidad

- **Objetivo:** habilitar el seguimiento colaborativo y la localización eficiente de incidencias.
- **Alcance:** US-17 a US-21 y RF-25; comentarios cronológicos inmutables; visualización completa del historial; búsqueda normalizada; filtros combinables; ordenación; paginación; estados vacíos y limpieza de filtros.
- **Entregables:** hilo de comentarios, línea de tiempo de historial, barra de búsqueda/filtros/orden, paginación y pruebas.
- **Dependencias:** E4.
- **Criterios de salida:** US-17 a US-21 aceptadas; búsqueda sin mayúsculas/tildes; filtros AND y alcance por rol; paginación y reset de página verificados; rendimiento aceptable con conjunto de datos de prueba; cierre funcional de R1.
- **Estimación:** 13 SP (L; 5 SP de M6 + 8 SP de M7). **Módulos:** M6 y M7.

### E6 — Dashboard y administración

- **Objetivo:** entregar visibilidad operativa y la administración del sistema.
- **Alcance:** US-22 a US-25; dashboard con métricas y actividad reciente; tiempo medio de resolución; administración de usuarios con credenciales hasheadas y reglas de integridad; administración de categorías; confirmaciones de desactivación; pruebas de componentes y servicios.
- **Entregables:** vistas de dashboard y administración; servicios de métricas y gestión; pruebas de reglas de última categoría/último administrador/agente con incidencias activas.
- **Dependencias:** E5.
- **Criterios de salida:** US-22 a US-25 aceptadas; dashboard restringido a Agente/Administrador; métricas coinciden con RN-17; usuarios y categorías no se eliminan físicamente; reglas de integridad verificadas; textos en español y formatos `es-ES`.
- **Estimación:** 10–13 SP (cierre en 13 SP con el desglose: 5 SP de M8 + 8 SP de M9). **Módulos:** M8 y M9.

### E7 — Calidad, accesibilidad y cierre

- **Objetivo:** verificar y endurecer la aplicación antes de la entrega de la versión 1.0.
- **Alcance:** ET-03; revisión de accesibilidad y teclado de flujos críticos; pruebas E2E de login, permisos, ciclo completo de incidencia, persistencia tras recarga y administración; prueba de carga con 1.000 incidencias; revisión responsive; revisión de idioma y consistencia de mensajes; corrección de defectos; actualización de README, ADR y documentación.
- **Entregables:** suites unitarias/integración/componentes/E2E en verde; informe breve de cobertura, rendimiento y accesibilidad; README final; versión 1.0 etiquetada.
- **Dependencias:** E6.
- **Criterios de salida:** DoD cumplido para todas las historias; RNF verificados; sin defectos conocidos de severidad alta o media; build de producción reproducible; documentación actualizada; release R2 cerrada.
- **Estimación:** 8 SP (M). **Módulo:** M10.

### 13.1 Calendario de hitos y criterios de transición

| Hito | Etapas | Criterio de transición |
|---|---|---|
| Base técnica lista | E0–E1 | Dominio y persistencia probados; fundaciones verificadas. |
| R1 — MVP funcional | E2–E5 | US-01 a US-21 aceptadas; flujo completo de incidencia y consulta operativo. |
| R2 — Versión 1.0 | E6–E7 | US-22 a US-25 aceptadas; ET-03 completada; RNF verificados. |

---

## 14. Estimación de complejidad

### 14.1 Método y escala

- Se utiliza planificación relativa con **puntos de historia Fibonacci** (1, 2, 3, 5, 8, 13) y tallas T-shirt: **S** (≤ 3 SP), **M** (5–8 SP), **L** (13 SP), **XL** (> 13 SP; debe dividirse antes de entrar en una etapa).
- La estimación incluye implementación, pruebas, accesibilidad básica y revisión; no incluye gestión de proyecto ni buffer comercial.
- Los SP no equivalen a horas. Solo tras E1, con velocidad observada, podrá establecerse una previsión temporal.
- Las tareas técnicas habilitadoras también se estiman y forman parte del total.

### 14.2 Estimación por módulo

| Módulo | Alcance principal | Talla | SP | Justificación |
|---|---|---|---:|---|
| M1 — Fundaciones y estructura | ET-01 | S | 3 | Configuración inicial, scripts y estructura; sin lógica de negocio. |
| M2 — Dominio y persistencia simulada | ET-02 | M | 8 | Entidades, máquina de estados, validaciones, repositorios, adaptador `localStorage` versionado, seed y pruebas de corrupción/cuota. |
| M3 — Autenticación y autorización simuladas | US-01 a US-04 | M | 5 | Hashing PBKDF2, sesión, guardas de ruta, navegación por rol y pruebas de permisos. |
| M4 — CRUD de incidencias | US-05 a US-10 | M | 8 | Formularios validados, listados por rol, detalle, edición condicionada y cancelación con confirmación e historial. |
| M5 — Flujo de estados y asignación | US-11 a US-16 | L | 13 | Nueve transiciones con actores y condiciones, reasignación, invariantes de Agente activo, confirmaciones y pruebas exhaustivas. |
| M6 — Comentarios e historial | US-17, US-18 | M | 5 | Hilo cronológico inmutable, eventos de actividad y renderizado de metadatos de cambios. |
| M7 — Búsqueda, filtros, orden y paginación | US-19 a US-21 | M | 8 | Normalización de texto, filtros combinables con alcance por rol, ordenación con desempates y paginación con reinicio de página. |
| M8 — Dashboard básico | US-22, US-23 | M | 5 | Agregaciones, formato de duración en español, actividad reciente y estados vacíos. |
| M9 — Administración de usuarios y categorías | US-24, US-25 | M | 5–8 | Gestión con credenciales hasheadas e integridad de usuarios/categorías; el desglose cierra en 8 SP. |
| M10 — Calidad, accesibilidad y E2E | ET-03 | M | 8 | Auditoría de teclado/accesibilidad, E2E críticos, prueba de carga, responsive y revisión de idioma. |
| **Total** | **25 US + 3 ET** | — | **71** | Rango inicial 68–71 SP; el desglose de historias cierra en 71 SP. |

### 14.3 Complejidad por etapa

| Etapa | Módulos | SP | Talla | Riesgo principal |
|---|---|---:|---|---|
| E0 | M1 | 3 | S | Bajo |
| E1 | M2 | 8 | M | Medio (persistencia y reglas puras) |
| E2 | M3 | 5 | M | Medio (seguridad simulada y autorización) |
| E3 | M4 | 8 | M | Medio (validaciones y permisos por estado) |
| E4 | M5 | 13 | L | Alto (máquina de estados e invariantes) |
| E5 | M6, M7 | 13 | L | Medio (combinación de filtros y rendimiento local) |
| E6 | M8, M9 | 10–13 | M–L | Medio (integridad de administración) |
| E7 | M10 | 8 | M | Medio (cobertura E2E y accesibilidad) |
| **Total** | — | **71** | — | — |

La etapa de mayor complejidad es **E4**, por la cantidad de transiciones, actores e invariantes; se mitigará con dominio puro y pruebas exhaustivas. E5 concentra dos módulos, por lo que deberá vigilarse su tamaño durante la ejecución y, si fuera necesario, dividirse en E5a (colaboración) y E5b (consulta) sin cambiar el alcance.

---

## 15. Convenciones de desarrollo y gobernanza Git/GitHub

### 15.1 Regla de idioma

- **Código 100 % en inglés:** nombres de carpetas y archivos, componentes, funciones, variables, tipos, interfaces, enumeraciones, servicios, repositorios, constantes, pruebas, ramas y commits.
- **Experiencia de usuario 100 % en español:** títulos de vistas, etiquetas, botones, placeholders, mensajes de validación y error, notificaciones, confirmaciones, estados vacíos y encabezados visibles.
- **Catálogo centralizado de mensajes:** todos los textos visibles se agruparán en un catálogo de mensajes en español (por ejemplo, `src/shared/i18n/es.ts` o la convención equivalente que se defina en E0/arquitectura). No se instalará una librería de i18n en esta versión.
- **Dominio en inglés:** entidades y propiedades en inglés (`Ticket`, `User`, `Comment`, `status`, `priority`); los valores visibles se traducen en presentación mediante mapas de etiquetas. El dominio no depende del idioma.
- **Pruebas en inglés:** nombres y descripciones de pruebas en inglés; las aserciones sobre texto visible verifican los mensajes en español.
- **Fechas y números:** formateados con `Intl` en `es-ES`; zona horaria local del navegador.
- **Documentación:** la documentación de producto y planificación se mantiene en español; los identificadores técnicos y nombres de código dentro de ella permanecen en inglés.

### 15.2 Arquitectura y organización del código

- Separación de capas: dominio (entidades, reglas y máquina de estados puras), aplicación (servicios/casos de uso y autorización), infraestructura (repositorios, persistencia local y servicios simulados) y presentación (componentes, vistas, rutas y catálogo de mensajes).
- El dominio no importa React ni APIs del navegador; la persistencia queda detrás de interfaces de repositorio.
- Las dependencias externas (reloj, generador de identificadores, almacenamiento) se inyectan para facilitar pruebas deterministas.
- La estructura definitiva de carpetas y herramientas se documentará en E0; no se anticipan abstracciones sin necesidad justificada.

### 15.3 Estrategia Git y GitHub

- **Rama principal:** `main`, protegida; sin commits directos una vez configurada la protección.
- **Ramas de trabajo:** `feat/US-xx-descripcion`, `fix/descripcion`, `docs/descripcion`, `chore/descripcion`, `test/descripcion`, `refactor/descripcion`, con descripción en inglés y en kebab-case.
- **Commits:** Conventional Commits en inglés (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`), con alcance opcional y referencia a la historia cuando aplique (por ejemplo, `feat(tickets): add ticket creation form (US-05)`).
- **Pull Requests:** todo cambio llega por PR; descripción con objetivo, alcance, referencias (US/RF/RN), evidencia de pruebas y riesgos. Se exige revisión (o autoevaluación documentada si el equipo es unipersonal) y checks en verde antes del merge.
- **Merge:** squash merge para mantener un historial legible; eliminar la rama remota tras integrar.
- **Trazabilidad:** issues de GitHub vinculadas a historias y tareas; etiquetas por tipo (`type:feature`, `type:bug`, `type:docs`, `type:test`), área (`area:auth`, `area:tickets`, `area:workflow`, `area:collab`, `area:query`, `area:dashboard`, `area:admin`, `area:quality`) y prioridad (`priority:must`, `priority:should`).
- **Hitos:** un hito por etapa (E0–E7) y hitos de release R1/R2.
- **Calidad automatizada:** en E0 se definirán los checks obligatorios de lint, typecheck y pruebas unitarias/integración; las pruebas E2E serán obligatorias antes de cerrar R2. No se ejecutan operaciones Git de push ni creación de commits sin autorización explícita del usuario.
- **Seguridad del repositorio:** sin secretos, credenciales reales, tokens ni archivos de entorno sensibles. Las credenciales demo del seed se documentan como tales y no son válidas para producción.

### 15.4 Control de cambios

- Toda funcionalidad nueva o modificación de alcance debe registrarse como solicitud de cambio con justificación, impacto en historias/reglas/estimación y aprobación.
- Los cambios aprobados actualizan este documento y su control de versiones antes de implementarse.
- Las correcciones de errores que no alteran reglas ni alcance no requieren modificar este documento, pero sí respetar DoD y trazabilidad.

---

## 16. Acuerdos aprobados, control de cambios y preguntas abiertas

### 16.1 Decisiones aprobadas durante la planificación

| Acuerdo | Decisión aprobada |
|---|---|
| Alcance de la primera versión | Intermedio: login simulado con roles, CRUD de incidencias, asignación, flujo de estados, comentarios con historial, filtros/búsqueda/orden y dashboard básico. |
| Actores y roles | Tres roles: Solicitante, Agente y Administrador. |
| Método de estimación | Puntos de historia Fibonacci y tallas S/M/L/XL. |
| Persistencia | `localStorage` encapsulado tras interfaces de repositorio y servicios simulados, con datos semilla y esquema versionado. |
| Fuera de alcance | Backend real, SLA, notificaciones, adjuntos, base de conocimiento, multitenencia, tiempo real, i18n y seguridad real. |
| Ciclo de vida | `Nueva → Asignada → En progreso → Resuelta → Cerrada`, con `Cancelada` como estado alternativo. |
| Reapertura y cancelación | Reapertura `Resuelta → En progreso` por Solicitante propietario o Administrador. Cancelación desde `Nueva` o `Asignada` por Solicitante propietario o Administrador. `Cerrada` es terminal. |
| Trazabilidad | Identificadores RF, RNF, US, RN, R y E; matriz de trazabilidad en el Anexo A. |
| Criterios y calidad | Criterios de aceptación en Gherkin, DoR/DoD, TypeScript estricto, pruebas unitarias/integración/componentes/E2E. |
| Idiomas | Código, identificadores y artefactos técnicos 100 % en inglés; vistas e interacciones con el usuario 100 % en español y centralizadas. |
| Registro de usuarios | Solo el Administrador crea usuarios y existen datos semilla; sin registro público. |
| Dashboard | Métricas: totales por estado, prioridad y categoría, sin asignar, abiertas, cerradas, canceladas, tiempo medio de resolución y actividad reciente. |
| Borrado | Sin borrado físico de incidencias, usuarios ni categorías; solo cancelación o desactivación lógica. |
| Releases | R1 MVP funcional (E0–E5) y R2 Completitud y endurecimiento (E6–E7). |

### 16.2 Preguntas abiertas

No existen preguntas abiertas. Las cuatro consultas pendientes de la planificación fueron resueltas y aprobadas: registro solo por Administrador, reglas de reapertura/cancelación/cierre, métricas del dashboard y ausencia de borrado físico. Cualquier decisión nueva deberá tramitarse mediante el control de cambios de la sección 15.4.

---

## 17. Glosario

| Término | Definición |
|---|---|
| Backlog | Lista priorizada de historias y tareas técnicas que componen el alcance. |
| Criterios de aceptación | Condiciones verificables que debe cumplir una historia para considerarse terminada. |
| DoD | Definition of Done: condiciones de calidad que cumple todo entregable terminado. |
| DoR | Definition of Ready: condiciones previas para que una historia pueda abordarse. |
| Gherkin | Sintaxis de escenarios Dado/Cuando/Entonces usada para expresar criterios de aceptación. |
| Historia de usuario | Necesidad funcional expresada como rol, acción y beneficio. |
| Incidencia / Ticket | Unidad de trabajo registrada en SupportDesk UI. |
| MoSCoW | Técnica de priorización: Must, Should, Could, Won't. |
| Persistencia local | Almacenamiento de datos en el navegador mediante `localStorage`. |
| Release | Hito de entrega funcional y verificable (R1, R2). |
| RF | Requisito funcional. |
| RNF | Requisito no funcional. |
| RN | Regla de negocio. |
| Seed | Conjunto de datos iniciales para operar la aplicación sin backend. |
| SLA | Acuerdo de nivel de servicio; fuera de alcance en esta versión. |
| SP | Punto de historia: unidad relativa de estimación. |
| Talla T-shirt | Clasificación cualitativa de complejidad S, M, L, XL. |
| US | Historia de usuario (User Story). |
| Vitest / Playwright | Herramientas propuestas para pruebas unitarias/integración y E2E; confirmación final en E0. |

---

## Anexo A: Matriz de trazabilidad

| RF | Requisito funcional (resumen) | US relacionadas | RN relacionadas | Etapa |
|---|---|---|---|---|
| RF-01 | Inicio de sesión simulado | US-01 | RN-13, RN-15 | E2 |
| RF-02 | Persistencia y restauración de sesión | US-02 | RN-15 | E2 |
| RF-03 | Cierre de sesión | US-03 | RN-15 | E2 |
| RF-04 | Protección de rutas por autenticación y rol | US-04 | RN-01, RN-15 | E2 |
| RF-05 | Visualización de identidad y rol | US-04 | RN-01 | E2 |
| RF-06 | Creación de incidencia | US-05 | RN-03, RN-12, RN-18 | E3 |
| RF-07 | Código correlativo `INC-AAAA-0001` | US-05 | RN-02 | E3 |
| RF-08 | Listado de incidencias por rol | US-06, US-07 | RN-01, RN-16 | E3 |
| RF-09 | Detalle de incidencia | US-08 | RN-01, RN-11 | E3 |
| RF-10 | Edición de incidencia | US-09 | RN-06, RN-12 | E3 |
| RF-11 | Cancelación de incidencia | US-10 | RN-07, RN-20 | E3 |
| RF-12 | Asignación de incidencia | US-11 | RN-04, RN-05 | E4 |
| RF-13 | Reasignación de incidencia | US-12 | RN-04, RN-05 | E4 |
| RF-14 | Inicio de trabajo | US-13 | RN-04, RN-05 | E4 |
| RF-15 | Resolución de incidencia | US-14 | RN-04, RN-05 | E4 |
| RF-16 | Reapertura de incidencia | US-15 | RN-04, RN-08 | E4 |
| RF-17 | Cierre de incidencia | US-16 | RN-04, RN-09, RN-20 | E4 |
| RF-18 | Agregar comentario | US-17 | RN-10, RN-12 | E5 |
| RF-19 | Visualizar comentarios cronológicos | US-08, US-17 | RN-10 | E5 |
| RF-20 | Historial inmutable de actividad | US-08, US-18 | RN-11 | E5 |
| RF-21 | Búsqueda por texto | US-19 | RN-16 | E5 |
| RF-22 | Filtros combinables | US-20 | RN-16 | E5 |
| RF-23 | Ordenación del listado | US-21 | RN-16 | E5 |
| RF-24 | Paginación del listado | US-21 | RN-16 | E5 |
| RF-25 | Limpieza de filtros y estados vacíos | US-06, US-19, US-20, US-21 | RN-16 | E3/E5 |
| RF-26 | Métricas globales del dashboard | US-22 | RN-01, RN-17 | E6 |
| RF-27 | Tiempo medio de resolución | US-23 | RN-17 | E6 |
| RF-28 | Actividad reciente | US-23 | RN-11, RN-17 | E6 |
| RF-29 | Administración de usuarios | US-24 | RN-13, RN-20 | E6 |
| RF-30 | Administración de categorías | US-25 | RN-14, RN-20 | E6 |

**Verificación de cobertura:** los 30 requisitos funcionales están cubiertos por al menos una historia de usuario y una etapa. Las 25 historias de usuario y las 3 tareas técnicas están asignadas a una etapa y a un release. Las 20 reglas de negocio están referenciadas por al menos una historia o requisito.

---

*Fin del documento.*
