# Capítulo IV: Product Implementation & Validation

## 4.1. Software Configuration Management

En esta sección el equipo establece las decisiones y convenciones que permiten mantener la consistencia de los productos de Qlic durante su ciclo de vida: el Landing Page, el RESTful API y las aplicaciones móviles nativa y multiplataforma. La gestión de configuración del software (Software Configuration Management, SCM) identifica los elementos que se versionan, controla sus cambios y registra su estado para que todo integrante pueda reproducir cualquier versión publicada (Institute of Electrical and Electronics Engineers [IEEE], 2012; Sommerville, 2016). Las decisiones se agrupan en cuatro frentes: el entorno de desarrollo, la gestión del código fuente, las guías de estilo y la configuración del despliegue.

### 4.1.1. Software Development Environment Configuration

El equipo definió un conjunto común de herramientas para cada actividad del proyecto, de modo que los artefactos producidos por un integrante puedan ser abiertos, revisados y modificados por cualquier otro sin conversiones adicionales. La selección respeta las restricciones tecnológicas establecidas para el proyecto: UXPressia para los artefactos de needfinding, Figma para wireframes, mock-ups y prototipos, LucidChart para wireflows y user flows, Structurizr y PlantUML como *diagram-as-code*, Spring Boot para los Web Services documentados con OpenAPI vía Swagger, Kotlin para la aplicación Android nativa, Flutter con Dart para la aplicación multiplataforma, y Trello y GitHub para la gestión del proyecto y del código fuente.

**Project Management**

| Herramienta | Propósito | Ruta de acceso |
|---|---|---|
| Trello | Tablero del Product Backlog y del Sprint Backlog, con estados por historia y responsables asignados. | https://trello.com |
| WhatsApp | Comunicación diaria del equipo y coordinación de revisiones. | https://web.whatsapp.com |
| GitHub | Alojamiento de repositorios, revisión de cambios e Insights de colaboración. | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov |

**Requirements Management y Product UX/UI Design**

| Herramienta | Propósito | Ruta de acceso |
|---|---|---|
| UXPressia | Elaboración de User Personas, Journey Maps e Impact Map. | https://uxpressia.com |
| Miro | Sesiones colaborativas de EventStorming y Context Mapping. | https://miro.com |
| Figma | Wireframes, mock-ups y prototipos de la aplicación móvil y del Landing Page, sobre la base de Material Design 3. | https://www.figma.com |
| LucidChart | Wireflow diagrams y user flow diagrams de la aplicación móvil. | https://www.lucidchart.com |

**Software Construction**

| Producto | Tecnología | Herramienta de desarrollo | Ruta de acceso |
|---|---|---|---|
| Landing Page | HTML5, CSS3 y JavaScript | Visual Studio Code | https://code.visualstudio.com |
| RESTful API | Kotlin 2.3 sobre Spring Boot 4.1 (Web MVC, Data JPA, Validation y Security OAuth2 Resource Server), con JVM 24 y Gradle Wrapper 9.7 (Kotlin DSL) | IntelliJ IDEA | https://www.jetbrains.com/idea |
| Mobile App (nativa) | Kotlin sobre Android | Android Studio | https://developer.android.com/studio |
| Mobile App (multiplataforma) | Flutter con Dart | Visual Studio Code o Android Studio con el plugin de Flutter | https://docs.flutter.dev/get-started |
| Base de datos | H2 en memoria para desarrollo local y PostgreSQL para producción | Consola H2 y cliente del proveedor de nube | https://www.postgresql.org |
| Modelado | PlantUML para diagramas UML y Structurizr DSL para C4 Model | Editor de texto y Structurizr | https://plantuml.com · https://structurizr.com |

El RESTful API se construye con el Gradle Wrapper incluido en el repositorio (`./gradlew bootRun`), por lo que cada integrante utiliza la misma versión de Gradle sin instalarla de forma manual. La versión de la JVM se fija mediante el toolchain de Gradle, lo que evita diferencias de compilación entre equipos (Gradle, s. f.).

**Software Testing**

| Herramienta | Propósito |
|---|---|
| JUnit 5 y kotlin-test | Pruebas unitarias de las reglas de dominio y de los manejadores de comandos del RESTful API. |
| Spring Test (MockMvc) y Spring Security Test | Pruebas de integración de los endpoints con el contexto completo de Spring, la base de datos en memoria y la seguridad por token. |
| Gherkin | Especificación de los criterios de aceptación de las User Stories en formato Dado/Cuando/Entonces, base de las pruebas de aceptación (Cucumber, s. f.). |
| Swagger UI | Ejecución manual de los endpoints documentados y verificación de los códigos de respuesta. |

**Software Deployment y Software Documentation**

| Herramienta | Propósito | Ruta de acceso |
|---|---|---|
| Docker | Empaquetado reproducible del RESTful API en una imagen de contenedor. | https://docs.docker.com |
| Render | Plataforma en la nube que ejecuta el contenedor del RESTful API y provee la base de datos PostgreSQL. | https://render.com |
| GitHub Pages | Publicación del Landing Page como sitio estático. | https://pages.github.com |
| Firebase App Distribution | Distribución de las aplicaciones móviles a usuarios de prueba durante la etapa de validación. | https://firebase.google.com/products/app-distribution |
| springdoc-openapi y Swagger UI | Generación de la especificación OpenAPI 3 del RESTful API y de su documentación interactiva. | https://springdoc.org |
| Markdown en GitHub | Redacción y versionado del Project Report. | https://docs.github.com |

### 4.1.2. Source Code Management

El código fuente de cada producto se gestiona en un repositorio independiente dentro de la organización de GitHub del equipo, con Git como sistema de control de versiones. Separar los repositorios por producto permite versionar y desplegar cada uno de forma autónoma, en coherencia con los containers definidos en la sección 2.5.3.2. El repositorio de los Web Services incluye, junto con el proyecto, las pruebas unitarias y de integración en `src/test/kotlin`.

**Organización de GitHub:** https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov

| Producto | Repositorio | Rama principal |
|---|---|---|
| Project Report | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/upc-pre-202620-1acc0238-13984-Qlic-report | `master` |
| RESTful API | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api | `main` |
| Landing Page | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-landing-page | `main` |
| Frontend Web | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-frontend-web | `main` |

**Modelo de ramas: GitFlow**

El equipo adopta el modelo GitFlow propuesto por Driessen (2010), que separa el código listo para producción del código en integración mediante dos ramas permanentes y tres tipos de ramas de soporte:

| Rama | Origen | Destino | Uso en Qlic |
|---|---|---|---|
| `master` / `main` | — | — | Contiene únicamente versiones publicadas; cada merge corresponde a un release etiquetado. El Project Report utiliza `master` y los repositorios de código, `main`. |
| `develop` | `master` / `main` | `release/*` | Integra las funcionalidades terminadas del Sprint en curso. |
| `feature/*` | `develop` | `develop` | Una rama por historia o grupo de historias, con nombre en *kebab-case* (por ejemplo, `feature/iam-authentication`, `feature/support-incidents` o `feature/chapter-4`). |
| `release/*` | `develop` | `master` / `main` y `develop` | Prepara una entrega: se ajustan versión, documentación y correcciones menores (por ejemplo, `release/v1.1.0`). |
| `hotfix/*` | `master` / `main` | `master` / `main` y `develop` | Corrige un error detectado en una versión publicada (por ejemplo, `hotfix/v1.1.1`). |

Los merges hacia `develop`, `release/*` y `master` / `main` se realizan con la opción `--no-ff`, de modo que cada integración conserva un commit de merge propio y el historial refleja qué cambios formaron parte de cada funcionalidad (Driessen, 2010).

**Versionado semántico**

Los releases se etiquetan siguiendo Semantic Versioning 2.0.0 con el formato `vMAJOR.MINOR.PATCH` (Preston-Werner, s. f.). Se incrementa MAJOR ante cambios incompatibles en el contrato del RESTful API, MINOR al incorporar funcionalidades compatibles —como los endpoints de un nuevo Sprint— y PATCH ante correcciones. En el Project Report, el número de versión de cada entrega se registra además en la sección Registro de Versiones del Informe.

**Mensajes de commit: Conventional Commits**

Los mensajes de commit siguen la especificación Conventional Commits 1.0.0, con la estructura `<tipo>(<alcance opcional>): <descripción>` (Conventional Commits, s. f.). Los tipos utilizados por el equipo son:

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat(iam): expose sign-up and sign-in endpoints (US05, US06)` |
| `fix` | Corrección de un error | `fix(alerting): return 404 when alert does not exist` |
| `docs` | Cambios en documentación o en el Project Report | `docs(chapter-4): add software configuration management` |
| `test` | Pruebas nuevas o corregidas | `test(iam): add unit tests for registration and authentication` |
| `refactor` | Cambio interno sin alterar el comportamiento | `refactor(monitoring): extract device resource assembler` |
| `chore` | Configuración, dependencias o tareas de mantenimiento | `chore(deploy): add Render Blueprint with managed PostgreSQL` |

La descripción se redacta en inglés, en modo imperativo y sin punto final, de modo que el historial pueda leerse como una secuencia de acciones sobre el producto.

### 4.1.3. Source Code Style Guide & Conventions

El equipo adopta guías de estilo publicadas por los responsables de cada lenguaje o plataforma, en lugar de definir reglas propias, para que el código resulte familiar a cualquier desarrollador que se incorpore al proyecto. Como regla general, todo identificador —clases, funciones, variables, endpoints y tablas— se escribe en inglés, mientras que la documentación dirigida al usuario y el Project Report se redactan en español.

**Kotlin (RESTful API y Mobile App nativa)**

Se aplican las Kotlin Coding Conventions (JetBrains, s. f.), la Android Kotlin Style Guide (Google, s. f.-c) en la aplicación Android y las convenciones de estructura de Spring Boot Features (Spring, s. f.-c) en el RESTful API:

- Clases, interfaces y objetos en *UpperCamelCase* (`AuthenticationController`); funciones y propiedades en *lowerCamelCase* (`handleRegister`); constantes en *SCREAMING_SNAKE_CASE* (`BEARER_SCHEME`).
- Paquetes en minúsculas y sin guiones bajos, bajo el paquete raíz `com.wasd.qlic`, con la clase principal `QlicBackendApiApplication` en ese paquete raíz, como recomienda Spring Boot.
- Sangría de cuatro espacios y longitud de línea no mayor a 120 caracteres.
- Uso de `val` por defecto y de `var` solo cuando el estado del objeto debe cambiar; inyección de dependencias por constructor.
- Uso de `data class` para comandos, consultas y recursos de entrada y salida.
- Configuración externa en `application.properties` y perfiles de Spring (`dev`, `prod`), sin valores sensibles en el código.
- En la aplicación Android, los textos visibles para el usuario se ubican en `res/values/strings.xml` (inglés, por defecto) y `res/values-b+es+419/strings.xml` (español latinoamericano).

**Organización del RESTful API**

El código se organiza por bounded context y, dentro de cada uno, por las cuatro capas definidas en la sección 2.6 (`domain`, `application`, `interfaces`, `infrastructure`), respetando los sufijos `Command`, `CommandHandler`, `Query`, `Controller`, `Resource`, `RepositoryImpl` y `Adapter`. Adicionalmente:

- Los endpoints se versionan y nombran con sustantivos en plural y en *kebab-case* bajo el prefijo `/api/v1` (por ejemplo, `/api/v1/devices/{id}/water-point`).
- Los verbos HTTP y los códigos de estado se utilizan según su semántica estándar (Fielding et al., 2022): `201 Created` al crear un recurso, `400 Bad Request` ante datos inválidos, `401 Unauthorized` ante credenciales ausentes o inválidas, `403 Forbidden` cuando el usuario autenticado no cuenta con el permiso requerido, `404 Not Found` cuando el recurso no existe o no pertenece a la cuenta, y `409 Conflict` ante un recurso duplicado o un cambio de estado no permitido.
- Los errores se devuelven con el formato *Problem Details for HTTP APIs* (`application/problem+json`), definido en el RFC 9457 (Nottingham et al., 2023).
- Las tablas y columnas de la base de datos se nombran en *snake_case* y en plural (`subscribers`, `password_hash`).
- La cuenta y el permiso del solicitante se obtienen del token de acceso y no de un parámetro enviado por el cliente; los endpoints de IAM, Consumption Analytics y Support incorporados en el Sprint 2 siguen esta regla, de modo que un usuario solo opera sobre la cuenta de su sesión.
- La integración entre bounded contexts se realiza mediante interfaces del dominio (por ejemplo, `PlanEntitlementProvider` o `AlertDataProvider`) implementadas por adaptadores de la capa de infraestructura (*anti-corruption layer*), sin que un contexto acceda a las clases de dominio de otro desde sus capas de dominio o aplicación.
- Los mensajes del API se escriben en inglés por defecto y se traducen al español latinoamericano en archivos de recursos (`messages.properties` y `messages_es_419.properties`), seleccionados según el encabezado `Accept-Language`.

**Dart (Mobile App multiplataforma)**

Se aplica la guía Effective Dart: Style (Dart, s. f.): tipos en *UpperCamelCase*, archivos y paquetes en *lowercase_with_underscores*, y variables y funciones en *lowerCamelCase*. El formato del código se normaliza con la herramienta `dart format` antes de cada commit.

**HTML, CSS y JavaScript (Landing Page)**

Se aplican la Google HTML/CSS Style Guide (Google, s. f.-b) y la HTML Style Guide and Coding Conventions de W3Schools (W3Schools, s. f.): etiquetas y atributos en minúsculas, sangría de dos espacios, uso de elementos semánticos (`header`, `nav`, `main`, `section`, `footer`) y clases CSS en *kebab-case*. Los elementos interactivos incorporan atributos ARIA, conforme a la Technical Story TS08.

**Gherkin (especificación de comportamiento)**

Los archivos `.feature` de las pruebas de aceptación se escriben en inglés con las palabras clave *Feature*, *Scenario*, *Given*, *When* y *Then* (Cucumber, s. f.), siguiendo las Gherkin Conventions for Readable Specifications (SpecFlow, s. f.): un único comportamiento por escenario, pasos redactados desde la perspectiva del usuario y en tiempo presente, y nombres de escenario que describen el resultado esperado. En el informe, los criterios de aceptación de las User Stories conservan su redacción en español (*Dado*, *Cuando*, *Entonces*). Las pruebas del RESTful API incluyen el identificador de la historia y del escenario en su `@DisplayName` (por ejemplo, `US05 - Scenario 2: an already registered email does not create a new account`), lo que permite trazar cada prueba con su criterio de aceptación.

### 4.1.4. Software Deployment Configuration

La configuración de despliegue define cómo cada producto pasa del repositorio a un entorno accesible por los usuarios. El equipo separa la configuración del código siguiendo el principio de *Config* de The Twelve-Factor App: los valores que cambian entre entornos —credenciales de base de datos, claves de firma o puertos— se leen de variables de entorno y no se versionan en el repositorio (Wiggins, s. f.).

La Figura 4.1 presenta el Deployment Diagram de C4 Model elaborado en la sección 2.5.3.3, que sirve de referencia para la configuración descrita a continuación: el Landing Page se publica en un proveedor de hosting estático, el RESTful API y la base de datos PostgreSQL se ejecutan en el proveedor de nube, y las aplicaciones móviles se instalan en los dispositivos de los suscriptores.

<img src="../images/c4/03_deployment_diagram.png" alt="Deployment Diagram de C4 Model de Qlic" width="800">

*Figura 4.1.* Deployment Diagram de C4 Model de la solución Qlic.

**Landing Page — GitHub Pages**

1. En el repositorio del Landing Page, la rama `main` contiene la versión publicada del sitio con el archivo `index.html` en la raíz.
2. En *Settings › Pages* se selecciona como fuente *Deploy from a branch*, con la rama `main` y la carpeta raíz (`/`).
3. GitHub publica el sitio en `https://1acc0238-2620-13984-aplicaciones-mov.github.io/qlic-landing-page/` y lo actualiza automáticamente con cada merge a `main` (GitHub, s. f.-a).

**RESTful API — Docker y Render**

El RESTful API se empaqueta como una imagen de Docker mediante un `Dockerfile` de dos etapas: la primera compila el proyecto con el Gradle Wrapper sobre una imagen JDK 24 (Alpine) y genera el ejecutable con `bootJar`; la segunda copia únicamente ese archivo sobre una imagen JRE 24 (Alpine) y lo inicia con el puerto asignado por la plataforma, lo que reduce el tamaño de la imagen final (Docker, s. f.).

La aplicación define dos perfiles de Spring Boot (Spring, s. f.-b):

| Perfil | Archivo | Base de datos | Uso |
|---|---|---|---|
| `dev` (por defecto) | `application-dev.properties` | H2 en memoria, con consola en `/h2-console` | Desarrollo y pruebas locales |
| `prod` | `application-prod.properties` | PostgreSQL administrado por el proveedor de nube | Entorno desplegado |

Desde el Sprint 2, la infraestructura del RESTful API en Render se declara como código en el archivo `render.yaml` (*Blueprint*) de la raíz del repositorio, que define el *Web Service* Docker y la base de datos PostgreSQL administrada y los enlaza mediante variables de entorno, sin versionar credenciales (Render, s. f.-a). Pasos de despliegue:

1. En Render, seleccionar *New › Blueprint* y elegir el repositorio `qlic-backend-api`; Render lee el `render.yaml` y muestra los recursos que creará: la base de datos `qlic-postgres` y el servicio `qlic-backend-api`.
2. Confirmar la creación. Render aprovisiona PostgreSQL e inyecta en el servicio su *host*, puerto, nombre de base, usuario y contraseña (`fromDatabase`), y genera un valor aleatorio para `JWT_SECRET` (`generateValue`).
3. Render construye la imagen a partir del `Dockerfile`, la ejecuta con el perfil `prod` y expone el servicio en `https://qlic-backend-api.onrender.com`; cada merge a `main` dispara un nuevo despliegue automático. El `Dockerfile` inicia la aplicación con el puerto de la variable `PORT` asignada por la plataforma (`-Dserver.port=${PORT:-8080}`).
4. Al iniciar contra una base vacía, Hibernate crea las tablas (`ddl-auto=update`) y el *seeder* de Support registra los técnicos y la versión vigente de los términos y condiciones.
5. Verificar el despliegue en `https://qlic-backend-api.onrender.com/swagger-ui.html`; Render utiliza `/v3/api-docs` como *health check* del servicio.

**Configuración del entorno `prod`**

| Variable | Origen | Valor |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `render.yaml` | `prod` |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | Base de datos de Render (`fromDatabase`) | Datos de conexión de PostgreSQL; el perfil `prod` construye con ellos la URL `jdbc:postgresql://<host>:<puerto>/<base>` |
| `SPRING_DATASOURCE_USERNAME` | Base de datos de Render | Usuario de la base de datos |
| `SPRING_DATASOURCE_PASSWORD` | Base de datos de Render | Contraseña de la base de datos |
| `SPRING_DATASOURCE_URL` | Opcional | Reemplaza la URL construida, por ejemplo, para usar una base externa |
| `JWT_SECRET` | Generado por Render | Clave de firma HS256 de al menos 32 caracteres |
| `JWT_EXPIRATION_MINUTES` | Opcional | Vigencia del token de acceso; por defecto, 1440 |
| `PASSWORD_RESET_EXPOSE_TOKEN` | `render.yaml` | `true` mientras no se integre un proveedor de correo: el token de restablecimiento (US07) se devuelve en la respuesta para la validación |

Dado que el plan gratuito de Render suspende el servicio tras un periodo de inactividad y limita la vigencia de la base de datos gratuita (Render, s. f.-b), la primera solicitud después de un periodo sin uso puede demorar algunos segundos; esta restricción es aceptable para la etapa de validación académica del producto.

**Mobile Apps — Firebase App Distribution**

1. Crear el proyecto de Qlic en Firebase Console y registrar la aplicación Android con su *package name*.
2. Generar el artefacto de la aplicación nativa desde Android Studio (*Build › Generate Signed App Bundle / APK*) y el de la aplicación multiplataforma con `flutter build apk --release`.
3. Configurar en ambas aplicaciones la URL base del RESTful API desplegado (`https://qlic-backend-api.onrender.com/api/v1`).
4. Cargar cada artefacto en *App Distribution*, asociar el grupo de testers del equipo y añadir notas de versión con el número de release (Firebase, s. f.).

## 4.2. Landing Page & Mobile Application Implementation

### 4.2.1. Sprint 1

#### 4.2.1.1. Sprint Planning 1

El Sprint 1 se desarrolló entre el 29 de septiembre y el 6 de octubre de 2026. Su planificación abarcó dos productos: el Landing Page, que presenta Qlic a los visitantes (US01–US04), y la primera versión del RESTful API, con el registro e inicio de sesión de suscriptores (US05, US06), la gestión de dispositivos IoT (US10–US12) y la detección y consulta de alertas de fuga (US15, US16). Se incluyeron además las Technical Stories TS01 (autenticación con token) y TS08 (internacionalización).

| Campo de planificación | Registro del Sprint 1 |
|---|---|
| Sprint # | Sprint 1 |
| **Sprint Planning Background** | |
| Date | 2026-09-29 |
| Time | 5:00 PM |
| Location | Reunión virtual mediante Discord |
| Prepared By | Avila Palacios, Aaron Alexander |
| Attendees (to planning meeting) | Avila Palacios, Aaron Alexander / Briceño Llanos, Ayrton Omar / Conde Huashuayo, Sebasthian Alex / Condori Lozano, Alessandro Ramiro |
| Sprint 0 Review Summary | No aplica: es el primer Sprint del proyecto. |
| Sprint 0 Retrospective Summary | No aplica: es el primer Sprint del proyecto. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | *Our focus is on* que los visitantes conozcan Qlic y sus planes desde el Landing Page, y en contar con el primer RESTful API desplegado que permita crear una cuenta, iniciar sesión, registrar un dispositivo y detectar una posible fuga. *We believe it delivers* una propuesta comprensible y una base técnica sobre la cual construir las aplicaciones móviles *to* responsables de PYMES y jefes de hogar. *This will be confirmed when* un visitante puede comparar los planes y contactar al equipo en el idioma que prefiera, y los endpoints de autenticación, dispositivos y alertas responden desde el servicio desplegado y documentado en Swagger. |
| Sprint 1 Velocity | 40 Story Points. Al ser el primer Sprint no existe una velocidad histórica; el equipo estimó su capacidad distribuyendo el Landing Page y el RESTful API entre sus integrantes. |
| Sum of Story Points | 40 |

| User Story | Título | Producto | Story Points |
|---|---|---|---:|
| US01 | Conocer la propuesta de valor de Qlic | Landing Page | 3 |
| US02 | Comparar los planes de suscripción disponibles | Landing Page | 2 |
| US03 | Contactar al equipo desde el Landing Page | Landing Page | 2 |
| US04 | Consultar el Landing Page en el idioma de preferencia | Landing Page | 2 |
| US05 | Registrar una cuenta de suscriptor | RESTful API | 3 |
| US06 | Iniciar sesión en la aplicación móvil | RESTful API | 2 |
| US10 | Registrar un dispositivo IoT mediante código QR | RESTful API | 5 |
| US11 | Asignar un dispositivo a un Water Point | RESTful API | 3 |
| US12 | Consultar el estado de los dispositivos registrados | RESTful API | 5 |
| US15 | Recibir una alerta de posible fuga | RESTful API | 8 |
| US16 | Comprender el contenido de una alerta | RESTful API | 5 |
| **Total** | | | **40** |

#### 4.2.1.2. Aspect Leaders and Collaborators

La matriz Leadership-and-Collaboration (LACX) del Sprint 1 indica el líder (`L`) y los colaboradores (`C`) de cada aspecto del trabajo. El líder coordina las tareas de su aspecto y responde por su evidencia; los colaboradores revisan los cambios y apoyan en las tareas compartidas.

| Team Member (Last Name, First Name) | GitHub Username | Planning & Backlog | SEO & Meta Tags | Landing Page US01–US04 | UX/UI & Design Artifacts | Development Evidence | Testing Evidence | Execution Evidence | Landing Deployment Evidence |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Avila Palacios, Aaron Alexander | `AaronAvilap` | **L** | **L** | **L** | C | C | C | C | **L** |
| Briceño Llanos, Ayrton Omar | `AyrtonBriceno` | C | C | C | C | **L** | **L** | C | C |
| Conde Huashuayo, Sebasthian Alex | `SebasthianCH` | C | C | C | **L** | C | C | **L** | C |
| Condori Lozano, Alessandro Ramiro | `AlessandroRCL` | C | C | C | C | C | C | C | C |

| Team Member (Last Name, First Name) | GitHub Username | Backend Device Monitoring & Alerting | Services Documentation / IAM / REST API & Swagger | Environment & API Deployment Configuration | Team Collaboration Insights | Versioning, PDF & Release |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Avila Palacios, Aaron Alexander | `AaronAvilap` | C | C | C | C | C |
| Briceño Llanos, Ayrton Omar | `AyrtonBriceno` | **L** | C | C | C | C |
| Conde Huashuayo, Sebasthian Alex | `SebasthianCH` | C | C | C | C | C |
| Condori Lozano, Alessandro Ramiro | `AlessandroRCL` | C | **L** | **L** | **L** | **L** |

**Distribución de responsabilidades del Sprint 1**

- **Avila Palacios, Aaron Alexander:** 3.1.2.3 SEO Tags and Meta Tags; 4.2.1.1 Sprint Planning 1; 4.2.1.2 Aspect Leaders and Collaborators; 4.2.1.3 Sprint Backlog 1 con Engineering Tasks de 4 a 8 horas; 4.2.1.8 Software Deployment Evidence; 4.2.1.9 Team Collaboration Insights during Sprint; Landing Page desplegado (US01, US02, US03 y US04).
- **Briceño Llanos, Ayrton Omar:** 4.2.1.4 Development Evidence; 4.2.1.5 Testing Suite Evidence; Backend Device Monitoring (US10, US11 y US12); Backend Alerting (US15 y US16); corrección y mejora de los Capítulos I y II; 5.1 Conclusiones; 5.2 Bibliografía.
- **Conde Huashuayo, Sebasthian Alex:** 3.1.1 Style Guidelines; 3.1.2.1 Organization Systems; 3.1.2.2 Labelling Systems; 3.1.2.4 Searching Systems; 3.1.2.5 Navigation Systems; 3.1.3.1 Landing Page Wireframe; 3.1.3.2 Landing Page Mock-up; 3.1.4.1 Mobile Applications Wireframes; 3.1.4.2 Mobile Applications Wireflow Diagrams; 3.1.4.3 Mobile Applications Mock-ups; 3.1.4.4 Mobile Applications User Flow Diagrams; 3.1.4.5 Mobile Applications Prototyping; aplicación nativa Kotlin (pantallas de autenticación y home); 4.2.1.6 Execution Evidence.
- **Condori Lozano, Alessandro Ramiro:** 4.1.1 Software Development Environment Configuration; 4.1.2 Source Code Management; 4.1.3 Source Code Style Guide & Conventions; 4.1.4 Software Deployment Configuration; 4.2.1.7 Services Documentation Evidence; Backend IAM (US05 y US06) y despliegue del RESTful API con Swagger; registro de versiones; Project Report Collaboration Insights; consolidación del informe, PDF y release.

Cada liderazgo se vincula con sus tareas en el Sprint Backlog 1 (sección 4.2.1.3) y con su evidencia en las secciones 4.2.1.4 a 4.2.1.9.

#### 4.2.1.3. Sprint Backlog 1

El objetivo del Sprint 1 es que los visitantes conozcan Qlic desde el Landing Page y que el RESTful API desplegado permita crear una cuenta, iniciar sesión, registrar dispositivos y detectar fugas. Las historias se descompusieron en tareas de 4 a 8 horas, asignadas según la matriz LACX de la sección 4.2.1.2. El tablero de Trello del equipo registra las tareas en las listas `To Do`, `In Progress`, `Review` y `Done`; al cierre del Sprint todas se encuentran en `Done`.

Tablero de Trello: https://trello.com/b/wttqMjUJ/grupo-03-dipos-moviles

| Sprint # | User Story Id | User Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---:|---|---|---|---|---|---:|---|---|
| 1 | US01 | Conocer la propuesta de valor de Qlic | T01 | Hero de propuesta de valor | Construir la sección principal con el problema, la propuesta de valor y el llamado a la acción | 6 | Avila Palacios, Aaron Alexander | Done |
| 1 | US02 | Comparar los planes de suscripción disponibles | T02 | Comparador de planes | Implementar la comparación de los planes con información legible | 6 | Avila Palacios, Aaron Alexander | Done |
| 1 | US03 | Contactar al equipo desde el Landing Page | T03 | Formulario de contacto | Implementar el formulario de contacto con validación de campos | 4 | Avila Palacios, Aaron Alexander | Done |
| 1 | US04 | Consultar el Landing Page en el idioma de preferencia | T04 | Selector de idioma | Incorporar el selector de español latinoamericano e inglés con los textos traducidos | 6 | Avila Palacios, Aaron Alexander | Done |
| 1 | US01–US04 | Historias del Landing Page | T05 | Guías visuales del Landing Page | Definir las guías de estilo, los wireframes y los mock-ups que sirven de base a la implementación responsive | 6 | Conde Huashuayo, Sebasthian Alex | Done |
| 1 | US01–US04 | Historias del Landing Page | T06 | SEO y metadatos | Añadir título, descripción, viewport, URL canónica y metadatos sociales | 4 | Avila Palacios, Aaron Alexander | Done |
| 1 | US01–US04 | Historias del Landing Page | T07 | Despliegue del Landing Page | Configurar el despliegue en GitHub Pages con GitHub Actions y verificar la URL de producción | 4 | Avila Palacios, Aaron Alexander | Done |
| 1 | US10–US16 | Base del RESTful API | T08 | Proyecto y modelo de dominio | Crear el proyecto Spring Boot con Kotlin, las entidades, agregados y la persistencia JPA | 6 | Briceño Llanos, Ayrton Omar | Done |
| 1 | US10, US11, US12 | Gestión de dispositivos | T09 | Endpoints de dispositivos | Implementar el registro por código QR, la asignación a un Water Point y la consulta del estado | 8 | Briceño Llanos, Ayrton Omar | Done |
| 1 | US15, US16 | Detección de fugas | T10 | Detección y consulta de alertas | Implementar la evaluación de lecturas sostenidas, la estimación de volumen y costo, y la consulta de alertas | 8 | Briceño Llanos, Ayrton Omar | Done |
| 1 | US10–US16 | Base del RESTful API | T11 | Pruebas y contenedor | Escribir las pruebas de la detección de anomalías y el Dockerfile multi-stage | 5 | Briceño Llanos, Ayrton Omar | Done |
| 1 | US05, US06 | Registro e inicio de sesión | T12 | Dominio y handlers de IAM | Modelar suscriptor y cuenta, e implementar el registro y la autenticación | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 1 | US05, US06 | Registro e inicio de sesión | T13 | Seguridad JWT e i18n | Exponer los endpoints de autenticación con token JWT (TS01) y mensajes en `en_US` y `es_419` (TS08) | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 1 | US05, US06 | Registro e inicio de sesión | T14 | Pruebas, documentación y perfiles | Escribir las pruebas unitarias y de integración de IAM, configurar OpenAPI y Swagger UI y separar los perfiles `dev` y `prod` | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 1 | — | Despliegue del API | T15 | Despliegue en Render | Desplegar el contenedor del RESTful API en Render con su base de datos PostgreSQL y verificar Swagger UI | 5 | Briceño Llanos, Ayrton Omar | Done |

#### 4.2.1.4. Development Evidence for Sprint Review

En el Sprint 1 se trabajó sobre dos repositorios. En el **Landing Page** (`qlic-landing-page`) se construyó el sitio bilingüe y responsive con la propuesta de valor, los planes y el formulario de contacto, y se configuró su despliegue en GitHub Pages. En el **RESTful API** (`qlic-backend-api`), desarrollado con Spring Boot y Kotlin bajo Clean Architecture y Domain-Driven Design, se implementaron los bounded contexts de **Device Monitoring** (US10–US12), **Alerting** (US15, US16) e **IAM** (US05, US06), con persistencia en PostgreSQL y documentación en OpenAPI / Swagger.

*Tabla 4.1. Commits de implementación del Sprint 1.*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| qlic-landing-page | `main` | `0c62a19` | chore: initialize qlic landing page | — | 2026-10-03 |
| qlic-landing-page | `main` | `a4b0ddf` | chore: clean standalone project ignores | — | 2026-10-03 |
| qlic-landing-page | `main` | `1740f4b` | feat: add qlic content and translations | — | 2026-10-03 |
| qlic-landing-page | `main` | `eb96836` | chore: allow esbuild installation | — | 2026-10-03 |
| qlic-landing-page | `main` | `d77a74a` | feat: build responsive bilingual qlic landing | — | 2026-10-03 |
| qlic-landing-page | `main` | `9ecf330` | style: format vite configuration | — | 2026-10-03 |
| qlic-landing-page | `main` | `e378c57` | fix: associate contact validation messages | — | 2026-10-03 |
| qlic-landing-page | `main` | `007acca` | chore: keep delivery project tool agnostic | — | 2026-10-03 |
| qlic-landing-page | `main` | `260430d` | fix: keep translated testimonial keys unique | — | 2026-10-03 |
| qlic-landing-page | `main` | `421870e` | ci: deploy qlic landing to github pages | — | 2026-10-03 |
| qlic-landing-page | `main` | `29e4694` | feat(landing): migrate to html css javascript and add seo metadata | — | 2026-10-06 |
| qlic-backend-api | `main` | `06681d1` | Initial commit | — | 2026-09-30 |
| qlic-backend-api | `main` | `eb62c83` | chore(project): initialize Spring Boot Kotlin project with Gradle wrapper and clean architecture base | — | 2026-10-01 |
| qlic-backend-api | `main` | `326934d` | feat(core): implement domain entities, aggregates, and JPA persistence adapters for Alerting and Monitoring | — | 2026-10-01 |
| qlic-backend-api | `main` | `7e2eca3` | feat(alerting): implement US15 and US16 for leak detection evaluation and account alert retrieval | — | 2026-10-01 |
| qlic-backend-api | `main` | `e7d8b17` | feat(monitoring): implement US10, US11, and US12 for QR device onboarding, water point linking, and telemetry status | — | 2026-10-01 |
| qlic-backend-api | `main` | `b97021f` | test(backend): add unit test suites for anomaly detection business logic and device management handlers | — | 2026-10-01 |
| qlic-backend-api | `main` | `c224c3f` | feat(docker): add multi-stage Dockerfile for cloud deployment | — | 2026-10-02 |
| qlic-backend-api | `feature/iam-authentication` | `dc5424d` | feat(iam): add domain layer for subscriber accounts (US05, US06) | — | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `21a5cc4` | feat(iam): implement sign-up and sign-in command handlers | — | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `64be58e` | feat(iam): expose authentication endpoints with JWT security (TS01) | — | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `efc8893` | feat(i18n): add en_US and es_419 message bundles for IAM responses | — | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `a77aefc` | docs(api): configure OpenAPI 3 and Swagger UI with bearer authentication | — | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `12a8cee` | test(iam): add unit and integration tests for registration and authentication | — | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `24c3ea1` | chore(config): add dev and prod profiles and project README | — | 2026-10-06 |

A continuación se presenta la evidencia de ejecución de los endpoints del RESTful API implementados en el Sprint.

##### Bounded Context: Device Monitoring

* **US10: Device registration via QR scan**
    * **Descripción:** Permite el enrolamiento de un dispositivo IoT de medición hídrica en el sistema mediante la lectura de su carga útil (payload QR), número de serie, modelo y cuenta de usuario asociada.
    * **Endpoint:** `POST /api/v1/devices`
    * **Código de respuesta:** `201 Created`
    * **Evidencia de ejecución (Postman / Swagger):**

![devices_POST.png](../images/postman_evidence/devices_POST.png)

---

* **US11: Water point assignment**
    * **Descripción:** Vincula lógicamente un dispositivo sensor previamente registrado con un punto de infraestructura hidráulica específico dentro del predio monitoreado.
    * **Endpoint:** `PATCH /api/v1/devices/{id}/water-point`
    * **Código de respuesta:** `200 OK`
    * **Evidencia de ejecución (Postman):**

![devices_PATCH.png](../images/postman_evidence/devices_PATCH.png)

---

* **US12: Device status monitoring**
    * **Descripción:** Consulta el inventario, estado operativo (`ONLINE`, `OFFLINE`, `LOW_BATTERY`), nivel de batería remanente y última marca de sincronización de los dispositivos vinculados a una cuenta.
    * **Endpoint:** `GET /api/v1/devices?accountId={accountId}`
    * **Código de respuesta:** `200 OK`
    * **Evidencia de ejecución (Postman):**

![devices_GET.png](../images/postman_evidence/devices_GET.png)

---

##### Bounded Context: Alerting

* **US15 & US16: Evaluación de lecturas anómalas, listado y consulta de detalle de alerta**
  * **Descripción:** Evalúa las lecturas de caudal de un Water Point y genera una alerta cuando el flujo supera el umbral de forma sostenida, con su urgencia, el volumen y el costo estimados y la acción recomendada; permite listar las alertas de la cuenta y consultar el detalle de cada una (`Alert Detail`).
  * **Endpoints:**
    * `POST /api/v1/alerts/evaluations` (`201 Created` / `204 No Content`)
    * `GET /api/v1/alerts?accountId={accountId}` (`200 OK`)
    * `GET /api/v1/alerts/{alertId}?accountId={accountId}` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger1.png](../images/postman_evidence/swagger1.png)

---

##### Evidencia de despliegue en la nube

El servicio backend fue contenerizado mediante un Dockerfile multi-stage con OpenJDK 24 y desplegado en la nube a través de **Render**, enlazado a una base de datos relacional administrada **PostgreSQL**.

* **Base de Datos:** PostgreSQL en Render (Gestión de esquemas automática con Hibernate JPA).
* **URL Base de Producción:** `https://qlic-backend-api.onrender.com`
* **Swagger UI:** `https://qlic-backend-api.onrender.com/swagger-ui/index.html`

![render_dashboard_evidence.png](../images/postman_evidence/render_dashboard_evidence.png)

![swagger_evidence.png](../images/postman_evidence/swagger_evidence.png)

---

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

Para garantizar la estabilidad del software y el cumplimiento estricto de las reglas de negocio bajo un enfoque BDD (Given-When-Then), se construyó una suite automatizada de pruebas unitarias implementada con **JUnit 5**, desacoplada de la base de datos física mediante repositorios en memoria (In-Memory Test Doubles).

##### Matriz de casos de prueba automatizados

| Bounded Context | Clase de prueba | User Story | Escenario verificado | Resultado |
|:--|:--|:--|:--|:--|
| **IAM** | `RegisterAccountCommandHandlerTest` | US05 | Un registro válido crea el suscriptor y la cuenta y publica `AccountCreatedEvent`. | **Passed** |
| **IAM** | `RegisterAccountCommandHandlerTest` | US05 | Un correo ya registrado no crea una nueva cuenta. | **Passed** |
| **IAM** | `RegisterAccountCommandHandlerTest` | US05 | La cuenta no se crea sin aceptar los términos del servicio ni con un correo de formato inválido. | **Passed** |
| **IAM** | `AuthenticateCommandHandlerTest` | US06 | Credenciales válidas inician la sesión y emiten un token. | **Passed** |
| **IAM** | `AuthenticateCommandHandlerTest` | US06 | Una contraseña incorrecta o un correo no registrado se rechazan con el mismo error. | **Passed** |
| **IAM** | `AuthenticationIntegrationTest` | US05, US06, TS01 | El registro responde 201 y un correo duplicado 409; el inicio de sesión devuelve un token Bearer y credenciales incorrectas 401; un recurso protegido sin token responde 401. | **Passed** |
| **IAM** | `AuthenticationIntegrationTest` | TS08 | Con `Accept-Language: es-419` el mensaje de error se devuelve en español latinoamericano. | **Passed** |
| **Monitoring** | `DeviceCommandHandlerTest` | US10 | El registro por código QR persiste el dispositivo con estado `ONLINE` y batería al 100 %. | **Passed** |
| **Monitoring** | `DeviceCommandHandlerTest` | US11 | La asignación de un Water Point actualiza la vinculación del dispositivo. | **Passed** |
| **Alerting** | `AnomalyDetectionServiceTest` | US15 | Un flujo sostenido por encima del umbral genera una alerta `CRITICAL` con volumen y costo estimados. | **Passed** |
| **Alerting** | `AnomalyDetectionServiceTest` | US15 | Una lectura aislada por encima del umbral no genera alerta, lo que previene falsos positivos. | **Passed** |
| **Alerting** | `AnomalyDetectionServiceTest` | US15 | Un consumo dentro del umbral normal no genera alerta. | **Passed** |

Las pruebas de las historias US17–US20 y US31–US34, implementadas en el Sprint 2, se presentan en la sección 4.2.2.5.

##### Evidencia de ejecución de pruebas

Se ejecutó la suite completa de pruebas unitarias desde el entorno de desarrollo, logrando un **100% de éxito (pass rate)** sin fallos ni omisiones en la lógica de dominio.

![6_6.png](../images/postman_evidence/6_6.png)

#### 4.2.1.6. Execution Evidence for Sprint Review

Durante el Sprint 1 el equipo implementó y desplegó dos de los productos de la solución. El Landing Page presenta la propuesta de valor, los planes, el formulario de contacto y el selector de idioma (US01 a US04), y se publica en GitHub Pages. El RESTful API expone los endpoints de registro e inicio de sesión (US05, US06), de registro y consulta de dispositivos (US10 a US12) y de alertas de posible fuga (US15, US16); su ejecución se evidencia mediante la documentación interactiva de la sección 4.2.1.7. Las pantallas core de la aplicación móvil para este Sprint (Sign in, Create account, Dashboard, Alerts, Alert detail, Devices, Add device y Assign Water Point) se presentan mediante los mock-ups de la sección 3.1.4.3 y el prototipo navegable de la sección 3.1.4.5.

*Tabla 4.2. Vistas implementadas en el Sprint 1.*

| Producto | Vista implementada | User Stories | Evidencia |
|---|---|---|---|
| Landing Page | Hero, propuesta de valor y planes (escritorio) | US01, US02 | Figura 4.2 |
| Landing Page | Contacto y selector de idioma (navegador móvil) | US03, US04 | Figura 4.3 |
| RESTful API | Endpoints de Authentication, device-controller y leak-alert-controller | US05, US06, US10 a US12, US15, US16 | Documentación de endpoints en la sección 4.2.1.7 |

![Landing Page desplegado en navegador de escritorio](../images/execution/landing-desktop.png)

*Figura 4.2.* Landing Page de Qlic en navegador de escritorio: sección Hero y planes de suscripción.

![Landing Page desplegado en navegador móvil](../images/execution/landing-mobile.png)

*Figura 4.3.* Landing Page de Qlic en navegador móvil: formulario de contacto y selector de idioma.

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

En esta sección se presenta la documentación de los servicios RESTful implementados durante el Sprint 1. La documentación se genera de forma automática a partir del código fuente en Kotlin con springdoc-openapi, que produce una especificación conforme a OpenAPI Specification 3 y la publica mediante Swagger UI (OpenAPI Initiative, 2021; springdoc, s. f.). De esta manera, la documentación se mantiene sincronizada con la implementación: cada cambio en un controller, en sus recursos de entrada o salida, o en sus anotaciones `@Operation`, `@ApiResponses` y `@Schema`, se refleja en la siguiente ejecución del servicio.

En este Sprint se documentaron siete endpoints agrupados en tres secciones de Swagger UI, una por controller: **Authentication** (bounded context IAM; US05, US06 y TS01), **device-controller** (Device Monitoring; US10, US11 y US12) y **leak-alert-controller** (Alerting; US15 y US16). Las operaciones de Authentication incluyen un resumen, una descripción, los códigos de respuesta posibles y valores de ejemplo para sus campos, de modo que el botón *Try it out* se presenta con datos de muestra precargados; las de Device Monitoring y Alerting se documentan a partir de las firmas de sus controllers y de sus recursos de entrada y salida. La interfaz de la documentación está en inglés, idioma por defecto del producto; los mensajes de error de IAM se devuelven en inglés y, al enviar el encabezado `Accept-Language: es-419`, en español latinoamericano.

La autenticación se implementa con tokens JWT firmados con HS256 (Jones et al., 2015): los endpoints de Authentication son públicos y los demás exigen el encabezado `Authorization: Bearer <token>`, según el esquema de uso de tokens Bearer (Jones & Hardt, 2012). La emisión y validación del token se configuran con el soporte de OAuth 2.0 Resource Server de Spring Security (Spring, s. f.-a), y las contraseñas se almacenan cifradas con BCrypt. El esquema se declara en la especificación como `bearerAuth`, por lo que Swagger UI ofrece el botón *Authorize* para probar los recursos protegidos. Los errores se devuelven con el formato *Problem Details for HTTP APIs* (Nottingham et al., 2023), que incluye el código HTTP, un título, un detalle legible y un código de error estable (`code`) para que las aplicaciones móviles puedan tratar cada caso.

**Acceso a la documentación**

| Recurso | URL |
|---|---|
| Swagger UI (entorno desplegado) | https://qlic-backend-api.onrender.com/swagger-ui.html |
| Especificación OpenAPI en JSON | https://qlic-backend-api.onrender.com/v3/api-docs |
| Swagger UI (entorno local) | http://localhost:8080/swagger-ui.html |
| Repositorio del RESTful API | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api |

**Endpoints documentados**

| Sección | Acción implementada | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuestas | Historia |
|---|---|---|---|---|---|---|
| Authentication | Registrar una cuenta de suscriptor | POST | `/api/v1/authentication/sign-up` | Body: `fullName`, `email`, `password` (8 a 72 caracteres), `phone` (opcional), `acceptTerms` | `201` cuenta creada · `400` datos inválidos o términos no aceptados · `409` correo ya registrado | US05 |
| Authentication | Iniciar sesión y obtener el token de acceso | POST | `/api/v1/authentication/sign-in` | Body: `email`, `password` | `200` token emitido · `400` solicitud incompleta · `401` credenciales inválidas | US06, TS01 |
| device-controller | Registrar un dispositivo IoT mediante código QR | POST | `/api/v1/devices` | Body: `qrCodePayload`, `serialNumber`, `model`, `accountId` | `201` dispositivo registrado (si el número de serie ya existe, devuelve el dispositivo registrado) · `400` cuerpo inválido · `401` sin token | US10 |
| device-controller | Asignar un dispositivo a un Water Point | PATCH | `/api/v1/devices/{id}/water-point` | Path: `id` (UUID) · Body: `waterPointId` | `200` dispositivo actualizado · `401` sin token · `404` dispositivo inexistente | US11 |
| device-controller | Consultar el estado de los dispositivos registrados | GET | `/api/v1/devices?accountId={accountId}` | Query: `accountId` (UUID) | `200` relación de dispositivos (vacía si no hay registros) · `401` sin token | US12 |
| leak-alert-controller | Evaluar una lectura de consumo y generar una alerta de posible fuga | POST | `/api/v1/alerts/evaluations` | Body: `accountId`, `waterPointId`, `currentFlowLitersPerHour`, `thresholdLimit`, `isSustained` | `201` alerta generada o escalada · `204` lectura sin anomalía · `400` cuerpo inválido · `401` sin token | US15 |
| leak-alert-controller | Consultar las alertas de una cuenta | GET | `/api/v1/alerts?accountId={accountId}` | Query: `accountId` (UUID) | `200` relación de alertas (vacía si no hay registros) · `401` sin token | US16 |

**Ejemplos de llamada y respuesta — Authentication**

*Registro de cuenta (US05 - Escenario 1).* La respuesta `201 Created` devuelve los identificadores del suscriptor y de su cuenta; la contraseña nunca se incluye en la respuesta.

```http
POST /api/v1/authentication/sign-up
Content-Type: application/json

{
  "fullName": "Claudia Morales",
  "email": "claudia.morales@example.com",
  "password": "Qlic2026!",
  "phone": "+51987654321",
  "acceptTerms": true
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "subscriberId": "8f2c6a1e-4b7d-4c1a-9e3f-2d5b7a9c1e40",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "email": "claudia.morales@example.com",
  "fullName": "Claudia Morales",
  "phone": "+51987654321",
  "accountName": "Claudia Morales's account",
  "createdAt": "2026-10-05T15:04:12.381Z"
}
```

*Correo ya registrado (US05 - Escenario 2).* El API no crea una nueva cuenta y responde `409 Conflict`.

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "The email claudia.morales@example.com is already registered.",
  "instance": "/api/v1/authentication/sign-up",
  "code": "iam.email.already-registered"
}
```

*Inicio de sesión (US06 - Escenario 1).* La respuesta `200 OK` incluye el token de acceso, su tipo y su fecha de expiración; la aplicación móvil lo envía en las siguientes solicitudes.

```http
POST /api/v1/authentication/sign-in
Content-Type: application/json

{
  "email": "claudia.morales@example.com",
  "password": "Qlic2026!"
}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "subscriberId": "8f2c6a1e-4b7d-4c1a-9e3f-2d5b7a9c1e40",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "email": "claudia.morales@example.com",
  "fullName": "Claudia Morales",
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJxbGljLWJhY2tlbmQtYXBpIiwic3ViIjoi...",
  "tokenType": "Bearer",
  "expiresAt": "2026-10-06T15:05:40.112Z"
}
```

*Credenciales inválidas (US06 - Escenario 2), solicitado en español latinoamericano.* El mensaje es el mismo cuando el correo no existe y cuando la contraseña es incorrecta, de modo que la respuesta no revela qué correos se encuentran registrados.

```http
POST /api/v1/authentication/sign-in
Accept-Language: es-419
Content-Type: application/json

{ "email": "claudia.morales@example.com", "password": "incorrecta" }
```

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/problem+json

{
  "type": "about:blank",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Las credenciales no son válidas.",
  "instance": "/api/v1/authentication/sign-in",
  "code": "iam.credentials.invalid"
}
```

**Ejemplos de llamada y respuesta — device-controller**

*Registro de un dispositivo (US10).* El dispositivo se registra con estado `ONLINE` y batería al 100 %; si el número de serie ya existe, el API devuelve el dispositivo registrado en lugar de crear un duplicado.

```http
POST /api/v1/devices
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{
  "qrCodePayload": "QLIC|SN-QLC-0001|FlowMeter",
  "serialNumber": "SN-QLC-0001",
  "model": "FlowMeter",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61"
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "5a9e2c7b-1d4f-4e8a-b3c6-7f2d9a1e5b80",
  "serialNumber": "SN-QLC-0001",
  "model": "FlowMeter",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "waterPointId": null,
  "status": "ONLINE",
  "batteryPercentage": 100,
  "lastSyncAt": "2026-10-05T10:15:03.204"
}
```

*Asignación a un Water Point (US11).* La respuesta `200 OK` devuelve el dispositivo con el `waterPointId` asignado; si el identificador del dispositivo no existe, el API responde `404 Not Found` sin cuerpo.

```http
PATCH /api/v1/devices/5a9e2c7b-1d4f-4e8a-b3c6-7f2d9a1e5b80/water-point
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{ "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13" }
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "5a9e2c7b-1d4f-4e8a-b3c6-7f2d9a1e5b80",
  "serialNumber": "SN-QLC-0001",
  "model": "FlowMeter",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13",
  "status": "ONLINE",
  "batteryPercentage": 100,
  "lastSyncAt": "2026-10-05T10:15:03.204"
}
```

*Consulta de dispositivos (US12).* La respuesta es la relación de dispositivos de la cuenta con su estado, nivel de batería y última sincronización.

```http
GET /api/v1/devices?accountId=c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "id": "5a9e2c7b-1d4f-4e8a-b3c6-7f2d9a1e5b80",
    "serialNumber": "SN-QLC-0001",
    "model": "FlowMeter",
    "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
    "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13",
    "status": "ONLINE",
    "batteryPercentage": 100,
    "lastSyncAt": "2026-10-05T10:15:03.204"
  }
]
```

**Ejemplos de llamada y respuesta — leak-alert-controller**

*Evaluación de una lectura (US15).* Un caudal sostenido de 120 L/h frente a un umbral de 50 L/h supera el umbral en más de 80 %, por lo que el API abre una alerta `CRITICAL` con el volumen y el costo estimados y la acción recomendada. Si la lectura no es sostenida o está dentro del umbral, responde `204 No Content` y no genera alerta.

```http
POST /api/v1/alerts/evaluations
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13",
  "currentFlowLitersPerHour": 120.0,
  "thresholdLimit": 50.0,
  "isSustained": true
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "e18b4c2d-6a7f-4b3e-9d1c-0f5a2b8c7d64",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13",
  "state": "ACTIVE",
  "urgency": "CRITICAL",
  "detectedAt": "2026-10-05T10:20:41.517",
  "estimatedVolumeLiters": 180.00,
  "estimatedCostSoles": 0.90000,
  "recommendedAction": "Cierre la llave de paso general inmediatamente y verifique roturas en tuberia empotrada."
}
```

*Consulta de alertas (US16).* La respuesta `200 OK` es la relación de alertas de la cuenta con la misma estructura del ejemplo anterior.

```http
GET /api/v1/alerts?accountId=c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

*Recurso protegido sin token (TS01 - Escenario 3).* Cualquier endpoint de device-controller o leak-alert-controller invocado sin token responde `401 Unauthorized`.

```http
GET /api/v1/alerts?accountId=c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61

HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
```

**Commits relacionados con la documentación de servicios**

| Repositorio | Branch | Commit ID | Mensaje del commit | Fecha |
|---|---|---|---|---|
| qlic-backend-api | `main` | `7e2eca3` | feat(alerting): implement US15 and US16 for leak detection evaluation and account alert retrieval | 2026-10-01 |
| qlic-backend-api | `main` | `e7d8b17` | feat(monitoring): implement US10, US11, and US12 for QR device onboarding, water point linking, and telemetry status | 2026-10-01 |
| qlic-backend-api | `main` | `c224c3f` | feat(docker): add multi-stage Dockerfile for cloud deployment | 2026-10-02 |
| qlic-backend-api | `feature/iam-authentication` | `dc5424d` | feat(iam): add domain layer for subscriber accounts (US05, US06) | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `21a5cc4` | feat(iam): implement sign-up and sign-in command handlers | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `64be58e` | feat(iam): expose authentication endpoints with JWT security (TS01) | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `efc8893` | feat(i18n): add en_US and es_419 message bundles for IAM responses | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `a77aefc` | docs(api): configure OpenAPI 3 and Swagger UI with bearer authentication | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `12a8cee` | test(iam): add unit and integration tests for registration and authentication | 2026-10-06 |
| qlic-backend-api | `feature/iam-authentication` | `24c3ea1` | chore(config): add dev and prod profiles and project README | 2026-10-06 |

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

El Landing Page de Qlic se publica como sitio estático mediante GitHub Pages. La configuración de Pages utiliza GitHub Actions como fuente de despliegue, publica la rama `main` y mantiene activada la opción **Enforce HTTPS**. La evidencia confirma que el sitio está disponible públicamente y que el último despliegue fue realizado por `AaronAvilap`.

| Elemento de despliegue | Registro verificable |
|---|---|
| Producto | Landing Page estático |
| Proveedor | GitHub Pages, organización `1ACC0238-2620-13984-Aplicaciones-Mov` |
| Fuente de publicación | GitHub Actions, workflow `Deploy Qlic to GitHub Pages` |
| Rama publicada | `main` |
| URL pública | https://1acc0238-2620-13984-aplicaciones-mov.github.io/qlic-landing-page/ |
| Commit publicado | `29e4694` — `feat(landing): migrate to html css javascript and add seo metadata` |
| Seguridad de transporte | HTTPS forzado por el dominio predeterminado de GitHub Pages |
| Responsable del último despliegue | `AaronAvilap` |

![Configuración de GitHub Pages del Landing Page de Qlic](../images/deployment/github-pages-qlic.png)

*Figura 4.4.* Configuración de GitHub Pages: URL pública, fuente GitHub Actions, último despliegue y HTTPS forzado.

La evidencia corresponde al repositorio `qlic-landing-page` y permite comprobar que US01, US02, US03 y US04 están disponibles en la versión desplegada.

En el mismo Sprint se desplegó la primera versión del RESTful API. El servicio se empaqueta con el `Dockerfile` multi-stage del repositorio (OpenJDK 24) y se ejecuta en Render conectado a una base de datos PostgreSQL administrada, con el perfil `prod` y el secreto del token JWT definidos como variables de entorno. Su URL pública es https://qlic-backend-api.onrender.com y su documentación está disponible en https://qlic-backend-api.onrender.com/swagger-ui/index.html. La evidencia de este despliegue se presenta en la sección 4.2.1.4.

#### 4.2.1.9. Team Collaboration Insights during Sprint

Durante el Sprint 1 el equipo se organizó con GitHub, GitFlow, Trello y WhatsApp, siguiendo la matriz LACX de la sección 4.2.1.2: Aaron lideró la planificación, el backlog y el desarrollo y despliegue del Landing Page; Ayrton, la base del RESTful API con los bounded contexts de Device Monitoring y Alerting y su despliegue; Sebasthian, los artefactos de diseño UX/UI; y Alessandro, el bounded context IAM, la documentación de servicios, la configuración y la consolidación del informe.

*Tabla 4.3. Commits por integrante y repositorio en el Sprint 1 (2026-09-29 a 2026-10-06, sin commits de merge).*

| Integrante | qlic-landing-page | qlic-backend-api | Informe | Total |
|---|---:|---:|---:|---:|
| Avila Palacios, Aaron Alexander | 11 | 0 | 27 | 38 |
| Briceño Llanos, Ayrton Omar | 0 | 8 | 3 | 11 |
| Conde Huashuayo, Sebasthian Alex | 0 | 0 | 3 | 3 |
| Condori Lozano, Alessandro Ramiro | 0 | 7 | 12 | 19 |
| **Total** | **11** | **15** | **45** | **71** |

![GitHub Insights del Landing Page en el Sprint 1](../images/sprint1/insights-landing.png)

*Figura 4.5.* Contribuciones al repositorio `qlic-landing-page` durante el Sprint 1.

![GitHub Insights del RESTful API en el Sprint 1](../images/sprint1/insights-backend.png)

*Figura 4.6.* Contribuciones al repositorio `qlic-backend-api` durante el Sprint 1.

**Interpretación.** El Landing Page fue desarrollado íntegramente por Aaron y el RESTful API se repartió entre Ayrton (Device Monitoring, Alerting y despliegue) y Alessandro (IAM, seguridad y documentación). La participación de Sebasthian se concentró en los artefactos de diseño del Capítulo III, cuyos commits se registran en el informe. Como oportunidad de mejora, el equipo identificó que la implementación de los productos debía repartirse entre más integrantes, lo que se aplicó en el Sprint 2 con la incorporación de las aplicaciones móviles.

### 4.2.2. Sprint 2

#### 4.2.2.1. Sprint Planning 2

El Sprint 2 se desarrolló entre el 7 de octubre y el 12 de noviembre de 2026, a continuación de la entrega TB1. Su planificación partió de dos condiciones: el RESTful API ya contaba con autenticación, registro de dispositivos y detección de fugas (Sprint 1), y la solución todavía no tenía una aplicación móvil que lo consumiera. Por ello el equipo priorizó, junto con las historias del backlog, la construcción de la aplicación nativa en Kotlin y la base de la aplicación en Flutter, integradas con el API desplegado.

Durante el Sprint el equipo ajustó el alcance respecto de la asignación inicial del Product Backlog: se adelantaron las historias de suscripciones (US31–US34), soporte (US35–US38) y gestión de la cuenta (US07–US09), que la aplicación móvil necesitaba para completar sus flujos principales, y se trasladaron al Sprint 3 las historias de reportes (US21–US23), tanques (US28 y US29) y organización por local (US13). La sección 2.4.3 refleja esta redistribución.

| Campo de planificación | Registro del Sprint 2 |
|---|---|
| Sprint # | Sprint 2 |
| **Sprint Planning Background** | |
| Date | 2026-10-07 |
| Time | 5:00 PM |
| Location | Reunión virtual mediante Discord |
| Prepared By | Avila Palacios, Aaron Alexander |
| Attendees (to planning meeting) | Avila Palacios, Aaron Alexander / Briceño Llanos, Ayrton Omar / Conde Huashuayo, Sebasthian Alex / Condori Lozano, Alessandro Ramiro |
| Sprint 1 Review Summary | El Sprint 1 entregó el Landing Page desplegado en GitHub Pages con la propuesta de valor, los planes, el formulario de contacto y el selector de idioma (US01–US04), y el RESTful API desplegado en Render con siete endpoints documentados en Swagger: registro e inicio de sesión con token JWT (US05, US06, TS01), registro y asignación de dispositivos (US10–US12) y detección y consulta de alertas de fuga (US15, US16). Quedó pendiente la aplicación móvil, sin la cual las historias del API no podían ser utilizadas por los segmentos objetivo. |
| Sprint 1 Retrospective Summary | El equipo identificó como acierto la separación del backend por bounded contexts y el uso de Conventional Commits. Como oportunidades de mejora señaló que la mayor parte de los commits se concentró en los días previos a la entrega, que las tarjetas de Trello no se actualizaron durante el Sprint y que algunos cambios se integraron directamente en `main`. Se acordó trabajar cada historia en una rama `feature/*`, integrarla en `develop` mediante pull request y distribuir el avance a lo largo del Sprint. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | *Our focus is on* llevar Qlic al celular del suscriptor con una aplicación conectada al API, y en darle control sobre sus alertas, su plan, el acceso de otras personas y la atención de incidencias. *We believe it delivers* autonomía para gestionar el monitoreo del agua sin depender del equipo de Qlic *to* responsables de PYMES y jefes de hogar. *This will be confirmed when* un suscriptor puede, desde la aplicación Android, iniciar sesión, registrar un dispositivo, configurar el umbral de una alerta, contratar o cambiar su plan, invitar a otro usuario y registrar una incidencia contra el API desplegado. |
| Sprint 2 Velocity | 57 Story Points. El equipo tomó como referencia la capacidad demostrada en el Sprint 1 y la amplió al incorporar el desarrollo de las aplicaciones móviles en paralelo con el backend. |
| Sum of Story Points | 57 |

*Tabla 4.4. User Stories del Sprint 2.*

| User Story | Título | Producto | Story Points |
|---|---|---|---:|
| US07 | Recuperar el acceso a la cuenta | RESTful API | 3 |
| US08 | Compartir el acceso con otro usuario | RESTful API y app Kotlin | 5 |
| US09 | Actualizar los datos del perfil | RESTful API | 2 |
| US17 | Configurar el umbral de consumo | RESTful API y app Kotlin | 5 |
| US18 | Limitar la frecuencia de las notificaciones | RESTful API y app Kotlin | 3 |
| US19 | Notificar la alerta a los usuarios autorizados | RESTful API y app Kotlin | 3 |
| US20 | Confirmar la atención de una alerta | RESTful API y app Kotlin | 3 |
| US24 | Identificar consumo en horarios sin actividad | RESTful API y app Kotlin | 5 |
| US31 | Contratar un plan de suscripción | RESTful API y app Kotlin | 5 |
| US32 | Acceder a un periodo de prueba | RESTful API y app Kotlin | 3 |
| US33 | Cambiar o cancelar el plan contratado | RESTful API y app Kotlin | 5 |
| US34 | Consultar el historial de pagos | RESTful API y app Kotlin | 2 |
| US35 | Registrar una incidencia | RESTful API y app Kotlin | 3 |
| US36 | Solicitar una visita técnica | RESTful API | 5 |
| US37 | Hacer seguimiento a una incidencia | RESTful API y app Kotlin | 3 |
| US38 | Consultar los términos y condiciones del servicio | RESTful API | 2 |
| **Total** | | | **57** |

Además de estas historias, el Sprint incluyó la integración en la aplicación Kotlin de las historias del Sprint 1 que ya estaban disponibles en el API (US05, US06, US10–US12, US15 y US16), la base de la aplicación Flutter con su flujo de autenticación, y las Technical Stories TS03 (ingesta de lecturas), TS04 (endpoints de alertas y umbrales) y TS07 (endpoints de suscripciones). Estos ítems no suman Story Points adicionales porque sus historias ya fueron estimadas en el Sprint en que se implementó su backend.

#### 4.2.2.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 2 corresponden a los bounded contexts que se ampliaron en el RESTful API, a las dos aplicaciones móviles y a las actividades de despliegue, documentación y validación. Cada líder coordina las tareas de su aspecto en el Sprint Backlog 2 (sección 4.2.2.3) y es responsable de su evidencia; los colaboradores revisan los cambios e intervienen en las tareas compartidas.

*Tabla 4.5. Leadership-and-Collaboration Matrix (LACX) del Sprint 2.*

| Team Member (Last Name, First Name) | GitHub Username | IAM y acceso compartido (US07–US09) | Alertas configurables (US17–US20) | Suscripciones (US31–US34) | Soporte (US35–US38) | Consumo fuera de horario (US24, TS03) | App Android Kotlin | App Flutter | Despliegue y documentación de servicios | Evidencias de desarrollo y testing | Validación y evaluación heurística |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Avila Palacios, Aaron Alexander | `AaronAvilap` | C | C | C | C | C | **L** | C | C | C | C |
| Briceño Llanos, Ayrton Omar | `AyrtonBriceno` | C | **L** | **L** | C | C | C | C | C | **L** | C |
| Conde Huashuayo, Sebasthian Alex | `SebasthianCH` | C | C | C | C | C | C | **L** | C | C | **L** |
| Condori Lozano, Alessandro Ramiro | `AlessandroRCL` | **L** | C | C | **L** | **L** | C | C | **L** | C | C |

#### 4.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 es que el suscriptor pueda gestionar desde la aplicación Android sus alertas, su plan, el acceso compartido y sus incidencias contra el API desplegado. Las historias se descompusieron en tareas de 4 a 8 horas, asignadas según la matriz LACX de la sección 4.2.2.2. El tablero de Trello del Sprint registra las tareas en las listas `To Do`, `In Progress`, `To Review` y `Done`; al cierre del Sprint todas se encuentran en `Done`.

Tablero de Trello del Sprint 2: https://trello.com/b/wttqMjUJ/grupo-03-dipos-moviles

![Tablero de Trello del Sprint 2](../images/sprint2/trello-sprint2.png)

*Figura 4.7.* Tablero de Trello del Sprint 2 al cierre del Sprint.

*Tabla 4.6. Sprint Backlog 2.*

| Sprint # | User Story Id | User Story Title | Work-Item / Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---:|---|---|---|---|---|---:|---|---|
| 2 | US17 | Configurar el umbral de consumo | T2-01 | Umbral propio y automático | Modelar el umbral por Water Point con valor propio o calculado (+25 % sobre la línea base) y su handler | 6 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US18 | Limitar la frecuencia de las notificaciones | T2-02 | Preferencias de notificación | Implementar la ventana de agrupación y la urgencia mínima que habilita el envío push | 4 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US19 | Notificar la alerta a los usuarios autorizados | T2-03 | Destinatarios de alertas | Registrar, listar y habilitar o deshabilitar destinatarios de las alertas de la cuenta | 5 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US20 | Confirmar la atención de una alerta | T2-04 | Confirmación de atención | Registrar la acción realizada y cambiar la alerta a `ACKNOWLEDGED` | 4 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US17–US20 | Alertas configurables | T2-05 | Endpoints y pruebas de alertas | Exponer los endpoints de umbrales, preferencias, destinatarios y confirmación con pruebas JUnit 5 (TS04) | 6 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US31 | Contratar un plan de suscripción | T2-06 | Contratación y pago | Activar el plan con pago confirmado y registrar el rechazo sin activar la suscripción | 6 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US32 | Acceder a un periodo de prueba | T2-07 | Periodo de prueba | Otorgar el periodo de prueba una sola vez y restringir funciones al vencer | 4 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US33 | Cambiar o cancelar el plan contratado | T2-08 | Cambio y cancelación de plan | Programar el cambio para el siguiente periodo y cancelar manteniendo el acceso pagado | 5 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US34 | Consultar el historial de pagos | T2-09 | Historial de pagos y endpoints | Listar los pagos con fecha, monto, plan y estado y exponer los endpoints de suscripciones (TS07) | 4 | Briceño Llanos, Ayrton Omar | Done |
| 2 | US07–US09 | Gestión de la cuenta | T2-10 | Categorías de error y claims JWT | Mapear las excepciones de dominio a 400, 403, 404 y 409 y obtener cuenta y permiso desde el token | 4 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US07 | Recuperar el acceso a la cuenta | T2-11 | Restablecimiento de contraseña | Emitir un enlace de validez limitada, de un solo uso, sin revelar si el correo existe | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US08 | Compartir el acceso con otro usuario | T2-12 | Invitaciones y permisos | Invitar usuarios con permiso `VIEWER` u `OPERATOR` según el límite del plan, aceptar y revocar el acceso | 8 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US09 | Actualizar los datos del perfil | T2-13 | Perfil de la cuenta | Consultar y actualizar el perfil y el nombre del local con validación de campos obligatorios | 4 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US07–US09 | Gestión de la cuenta | T2-14 | Endpoints IAM y pruebas | Exponer los endpoints con mensajes en `en_US` y `es_419` y pruebas unitarias y de integración | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US35 | Registrar una incidencia | T2-15 | Registro de incidencias | Registrar la incidencia por dispositivo, Water Point o alerta activa en estado `PENDING` | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US36 | Solicitar una visita técnica | T2-16 | Visita técnica | Solicitar la visita con ventana de disponibilidad y asignar un técnico con fecha programada | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US37, US38 | Seguimiento y términos | T2-17 | Consultas de soporte | Listar las incidencias con su estado y publicar los términos y condiciones vigentes | 5 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US35–US38 | Soporte | T2-18 | Endpoints de soporte y pruebas | Exponer los endpoints de soporte con ACL hacia Alerting, Monitoring y Subscriptions y sus pruebas | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | TS03 | Endpoint de ingesta de lecturas | T2-19 | Ingesta de lecturas | Registrar las lecturas de consumo de cada dispositivo asociadas a su Water Point | 5 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | US24 | Identificar consumo en horarios sin actividad | T2-20 | Reporte fuera de horario | Declarar el horario de actividad y separar el consumo dentro y fuera de él, con sus pruebas | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | — | Despliegue | T2-21 | Render Blueprint con PostgreSQL | Definir el servicio Docker y la base PostgreSQL administrada con credenciales inyectadas por variables de entorno | 5 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | — | Documentación de servicios | T2-22 | OpenAPI del Sprint 2 | Documentar en Swagger los endpoints del Sprint y registrar la sección 4.2.2.7 | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | — | App Android | T2-23 | Proyecto Android y diseño | Crear el proyecto Kotlin con Jetpack Compose, tema Material 3, navegación y selector de idioma | 6 | Avila Palacios, Aaron Alexander | Done |
| 2 | US05, US06 | Registro e inicio de sesión | T2-24 | Autenticación móvil | Implementar registro e inicio de sesión con sesión cifrada en Android Keystore | 8 | Avila Palacios, Aaron Alexander | Done |
| 2 | — | App Android | T2-25 | Cliente API autenticado | Configurar Retrofit con el token Bearer y el manejo de errores del API | 4 | Avila Palacios, Aaron Alexander | Done |
| 2 | US10–US12 | Gestión de dispositivos | T2-26 | Dispositivos en la app | Listar y registrar dispositivos con lectura de código QR y asignarlos a un Water Point | 8 | Avila Palacios, Aaron Alexander | Done |
| 2 | US15–US20 | Alertas | T2-27 | Alertas en la app | Listar, filtrar y confirmar alertas y configurar umbrales, preferencias y destinatarios | 8 | Avila Palacios, Aaron Alexander | Done |
| 2 | US31–US34 | Suscripciones | T2-28 | Suscripción en la app | Contratar, iniciar la prueba, cambiar o cancelar el plan y consultar el historial de pagos | 8 | Avila Palacios, Aaron Alexander | Done |
| 2 | — | App Android | T2-29 | Dashboard y accesibilidad | Consolidar las métricas disponibles en el dashboard y completar localización y accesibilidad | 6 | Avila Palacios, Aaron Alexander | Done |
| 2 | US24, US35, US08 | Consumo, soporte y acceso compartido | T2-30 | Pantallas complementarias | Agregar las pantallas de horario de actividad, incidencias y acceso compartido | 8 | Condori Lozano, Alessandro Ramiro | Done |
| 2 | — | App Flutter | T2-31 | Base de la app Flutter | Configurar el proyecto, el cliente API, el tema, la sesión y los textos en inglés y español | 8 | Conde Huashuayo, Sebasthian Alex | Done |
| 2 | US05, US06 | Registro e inicio de sesión | T2-32 | Autenticación en Flutter | Implementar el repositorio de autenticación y las pantallas de inicio de sesión y registro | 6 | Conde Huashuayo, Sebasthian Alex | Done |
| 2 | — | Validación | T2-33 | Diseño de la validación | Definir participantes, tareas, métricas y guion de las entrevistas de validación (4.3.1) | 5 | Conde Huashuayo, Sebasthian Alex | Done |
| 2 | — | Validación | T2-34 | Evaluación heurística | Registrar la evaluación según heurísticas de la aplicación y del Landing Page (4.3.3) | 5 | Conde Huashuayo, Sebasthian Alex | Done |
| 2 | — | Evidencias | T2-35 | Evidencias de desarrollo y testing | Consolidar los commits, la matriz de pruebas y las capturas del Sprint | 5 | Briceño Llanos, Ayrton Omar | Done |

#### 4.2.2.4. Development Evidence for Sprint Review

En el Sprint 2 se trabajó sobre tres repositorios de producto. En el **RESTful API** (`qlic-backend-api`) se implementaron los bounded contexts de gestión de la cuenta (US07–US09), alertas configurables (US17–US20), suscripciones (US31–US34), soporte (US35–US38) y consumo fuera de horario (US24), además de la ingesta de lecturas (TS03) y el Blueprint de despliegue en Render con PostgreSQL. En la **aplicación Android** (`qlic-fronted-kotlin`), desarrollada con Kotlin, Jetpack Compose y Material 3, se construyeron el registro e inicio de sesión con sesión cifrada, la gestión de dispositivos con lectura de código QR, la gestión de alertas, los flujos de suscripción, el dashboard y las pantallas de consumo, soporte y acceso compartido. En la **aplicación Flutter** (`qlic-fronted-flutter`) se configuró la base del proyecto y el flujo de autenticación. El Landing Page no tuvo cambios en este Sprint.

*Tabla 4.7. Commits de implementación del Sprint 2.*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| qlic-backend-api | `feature/alerting-management` | `32ed811` | feat(alerting): implement US17, US18, US19, and US20 with JUnit 5 unit tests | — | 2026-11-03 |
| qlic-backend-api | `feature/subscriptions-context` | `0aede0a` | feat(subscriptions): implement US31, US32, US33, and US34 with JUnit 5 test suite | — | 2026-11-03 |
| qlic-backend-api | `feature/iam-account-management` | `a1a5bdb` | feat(shared): add HTTP-mapped domain exception categories and JWT claim helpers | — | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `831aa72` | feat(iam): add domain model for password reset, invitations and authorized users (US07, US08, US09) | — | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `1a25142` | feat(iam): implement password reset, invitation, shared sign-in and profile handlers | — | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `ac0365e` | feat(iam): persist access management, plan entitlement ACL and VIEWER write restriction | — | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `dd280a7` | feat(support): add incident, technical visit and terms of service domain model (US35-US38) | — | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `02ff499` | feat(iam): expose password reset, shared access and profile endpoints with i18n messages | — | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `045cf4f` | feat(support): implement incident registration, visit request, technician assignment and queries | — | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `ab4d5ff` | test(iam): add unit and integration tests for US07, US08 and US09 | — | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `39d2409` | feat(support): persist incidents, add ACL adapters to alerting, monitoring and subscriptions and seed reference data | — | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `1784567` | feat(support): expose incidents, support staff and terms of service endpoints with i18n messages | — | 2026-11-10 |
| qlic-backend-api | `feature/consumption-off-hours` | `8cca8da` | feat(monitoring): add consumption reading ingestion per Water Point | — | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `491fe8a` | test(support): add unit and integration tests for US35, US36, US37 and US38 | — | 2026-11-10 |
| qlic-backend-api | `feature/consumption-off-hours` | `901d92e` | feat(consumption): implement activity schedule and off-hours consumption report (US24) | — | 2026-11-10 |
| qlic-backend-api | `feature/render-postgresql` | `ea93052` | chore(deploy): add Render Blueprint with managed PostgreSQL and document Sprint 2 endpoints | — | 2026-11-10 |
| qlic-backend-api | `feature/consumption-off-hours` | `b8d142f` | test(consumption): add aggregation and integration tests for US24 | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `8efa2dd` | chore(android): scaffold native Qlic application | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `941c197` | feat(design-system): add Qlic Material theme and controls | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `a314a2d` | feat(localization): add persistent English and Spanish switching | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `2a19981` | feat(navigation): add localized application shell | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `cfbd430` | feat(auth): add validated authentication domain | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `0d2ef50` | feat(auth): integrate API and encrypted session storage | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `9c65c89` | feat(auth): add localized sign-in and registration flow | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `69278ad` | docs: document native app setup and security | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `51ad02a` | fix(auth): harden release serialization and session lifecycle | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `c3648f5` | chore: ignore local worktrees | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `6396816` | docs: define mobile backend integration | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `7578145` | feat(auth): persist session identity | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `5cf28d8` | feat(network): add authenticated API client | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `476ff39` | feat(devices): add backend repository | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `8bdfc7f` | feat(devices): add native device management UI | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `6bce97d` | feat(alerts): add backend repository | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `2765d66` | feat(alerts): add native alert management UI | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `fafbe18` | test(alerts): verify urgency card semantics | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `761f2f0` | feat(subscriptions): add native billing flows | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `32827fb` | feat(dashboard): aggregate supported backend metrics | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `a961ea4` | feat(app): wire backend screens and account sign-out | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `5e1b155` | feat(ui): complete localization and accessibility | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `798707a` | fix(dashboard): restore visible Qlic brand | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `a5fb782` | docs: document mobile integration and safe demo scope | — | 2026-11-12 |
| qlic-fronted-kotlin | `feature/us24-us35-us08-app-screens` | `74d7f4b` | feat(app): add consumption, incident and shared-access screens (US24, US35, US08) | - Reports tab now shows the activity schedule form and the last 7 days of consumption inside and outside activity hours (US24). - Support screen registers incidents for a device and lists them (US35, US37). - New Share access screen invites users, accepts invitations and revokes access (US08). - English and Spanish strings, view model unit tests and navigation wiring. | 2026-11-12 |
| qlic-fronted-flutter | `develop` | `3efd608` | chore: initialize flutter project | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `ebf488a` | feat(config): añade configuración base de la aplicación | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `f98ca6d` | feat(network): añade cliente API y excepciones | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `c9d75a5` | feat(theme): configura el tema global de la aplicación | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `414140f` | feat(session): implementa modelos, store y notifier de sesión | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `05a66e1` | feat(l10n): añade textos de la aplicación en inglés y español | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `977d231` | feat(iam): añade repositorio de autenticación | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `63fbf25` | feat(iam): añade pantallas de inicio de sesión y registro | — | 2026-11-11 |
| qlic-fronted-flutter | `develop` | `1d7c3d4` | feat(core): añade formato de fechas y vista de error | — | 2026-11-11 |

##### Evidencia de ejecución de los endpoints del Sprint 2

Las siguientes capturas muestran la ejecución en Swagger UI de los endpoints de alertas configurables y suscripciones implementados en el Sprint 2. Las capturas de los endpoints de gestión de la cuenta, soporte y consumo se presentan en la sección 4.2.2.7.

###### Bounded Context: Alerting

* **US17: Configurar el umbral de consumo**
  * **Descripción:** Permite al suscriptor definir un umbral personalizado (`USER_DEFINED`) para un Water Point y periodo específico. En caso de no definir un valor manual (`customLimitLitersPerHour = null`), el dominio calcula automáticamente un umbral de protección (`SYSTEM_CALCULATED`) equivalente al +25% sobre la línea base histórica del punto de agua.
  * **Endpoints:**
    * `PUT /api/v1/alerts/thresholds` (`200 OK`)
    * `GET /api/v1/alerts/thresholds?accountId={accountId}` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger2.png](../images/postman_evidence/swagger2.png)

---

* **US18: Limitar la frecuencia de notificaciones**
  * **Descripción:** Permite configurar la ventana temporal de agrupación de anomalías (`groupingWindowMinutes`) y el nivel mínimo de urgencia (`INFORMATIONAL`, `MODERATE`, `CRITICAL`) requerido para emitir notificaciones push, evitando la saturación de alertas ante variaciones menores.
  * **Endpoints:**
    * `PUT /api/v1/alerts/preferences` (`200 OK`)
    * `GET /api/v1/alerts/preferences?accountId={accountId}` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger3.png](../images/postman_evidence/swagger3.png)

---

* **US19: Notificar a usuarios autorizados**
  * **Descripción:** Permite al titular de la cuenta registrar usuarios adicionales (familiares o encargados de local), habilitar o deshabilitar su recepción de alertas y despachar notificaciones push a cada destinatario activo cuando se detecta una fuga.
  * **Endpoints:**
    * `POST /api/v1/alerts/recipients` (`201 Created`)
    * `GET /api/v1/alerts/recipients?accountId={accountId}` (`200 OK`)
    * `PATCH /api/v1/alerts/recipients/{recipientId}/toggle` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger4.png](../images/postman_evidence/swagger4.png)

---

* **US20: Confirmar la atención de una alerta**
  * **Descripción:** Permite marcar una alerta activa como atendida (`ACKNOWLEDGED`), registrando en el historial la acción correctiva ejecutada por el suscriptor y preservando la trazabilidad en caso de reaparición de la anomalía.
  * **Endpoint:**
    * `PATCH /api/v1/alerts/{alertId}/acknowledge` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger5.png](../images/postman_evidence/swagger5.png)

---

###### Bounded Context: Subscriptions

* **US31: Contratar un plan de suscripción**
  * **Descripción:** Procesa la contratación de planes para los segmentos Hogares (`HOME_BASIC`, `HOME_PRO`) y PYMES (`PYME_BUSINESS`, `PYME_ENTERPRISE`). Si el pago es confirmado, activa la suscripción por 30 días y habilita el límite correspondiente de Water Points (`201 Created`); si el medio de pago es rechazado, registra el intento fallido y mantiene restringidas las funciones sin activar el plan (`402 Payment Required`).
  * **Endpoint:** `POST /api/v1/subscriptions`
  * **Evidencia de ejecución:**

![swagger6.png](../images/postman_evidence/swagger6.png)

---

* **US32: Acceder a un periodo de prueba**
  * **Descripción:** Otorga por única vez un periodo de prueba gratuito (`TRIAL_ACTIVE`) de 14 días para suscriptores nuevos, indicando su fecha de término. Si el suscriptor intenta solicitar un segundo periodo de prueba, el dominio rechaza la operación (`409 Conflict`). Al concluir el periodo sin contratar un plan, el estado pasa a `TRIAL_EXPIRED` y restringe las funcionalidades pagadas.
  * **Endpoints:**
    * `POST /api/v1/subscriptions/trial` (`201 Created` / `409 Conflict`)
    * `GET /api/v1/subscriptions/current?accountId={accountId}` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger7y.png](../images/postman_evidence/swagger7y.png)

---

* **US33: Cambiar o cancelar el plan contratado**
  * **Descripción:** Permite programar el cambio hacia un nuevo plan aplicable a partir del siguiente ciclo de facturación (`nextBillingPlan`), o solicitar la cancelación de la suscripción (`CANCELLED_PENDING_EXPIRATION`), desactivando cobros futuros (`autoRenew = false`) pero manteniendo el acceso activo hasta la fecha de término del periodo pagado.
  * **Endpoints:**
    * `PATCH /api/v1/subscriptions/{subscriptionId}/plan` (`200 OK`)
    * `POST /api/v1/subscriptions/{subscriptionId}/cancel` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger8.1.png](../images/postman_evidence/swagger8.1.png)

![swagger8.png](../images/postman_evidence/swagger8.png)

---

* **US34: Consultar el historial de pagos**
  * **Descripción:** Recupera el listado cronológico de transacciones del suscriptor, detallando fecha de operación, monto en soles (PEN), plan asociado, medio de pago y estado (`CONFIRMED` o `REJECTED`).
  * **Endpoint:** `GET /api/v1/subscriptions/payments?accountId={accountId}` (`200 OK`)
  * **Evidencia de ejecución:**

![swagger9.png](../images/postman_evidence/swagger9.png)

---

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

La suite del Sprint 2 combina pruebas unitarias y de integración del RESTful API con pruebas unitarias e instrumentadas de la aplicación Android. En el API, las pruebas unitarias ejercitan los command handlers y servicios de dominio con dobles de prueba en memoria, y las pruebas de integración levantan el contexto de Spring Boot con una base H2 y recorren los endpoints con MockMvc, incluido el token JWT. Cada prueba registra en su `@DisplayName` la historia y el escenario de aceptación que verifica (por ejemplo, `US08 - Scenario 2: ...`), de modo que el resultado se traza con los criterios Dado/Cuando/Entonces de la sección 2.4.1. Los archivos `.feature` en Gherkin con sus Step Definitions se incorporan en el Sprint 3, a partir de estos mismos escenarios.

Repositorio de pruebas del API: https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api/tree/develop/src/test/kotlin/com/wasd/qlic

*Tabla 4.8. Pruebas unitarias del RESTful API en el Sprint 2.*

| Bounded Context | Clase de prueba | Clase probada | Comportamiento verificado | User Story |
|---|---|---|---|---|
| Alerting | `AlertManagementCommandHandlerTest` | `AlertManagementCommandHandler` | Un umbral propio se aplica como `USER_DEFINED`; sin umbral propio se calcula +25 % sobre la línea base (`SYSTEM_CALCULATED`) | US17 |
| Alerting | `AlertManagementCommandHandlerTest` | `NotificationPreference` | No se envía push cuando la urgencia es menor a la mínima configurada | US18 |
| Alerting | `AlertManagementCommandHandlerTest` | `AlertManagementCommandHandler` | Solo los destinatarios habilitados reciben la alerta | US19 |
| Alerting | `AlertManagementCommandHandlerTest` | `LeakAlert` | La confirmación cambia la alerta a `ACKNOWLEDGED` y guarda la acción realizada | US20 |
| Subscriptions | `SubscriptionCommandHandlerTest` | `SubscriptionCommandHandler` | El pago confirmado activa el plan; el rechazado no lo activa y registra el motivo | US31 |
| Subscriptions | `SubscriptionCommandHandlerTest` | `SubscriptionCommandHandler` | El periodo de prueba se otorga una sola vez y al vencer restringe las funciones pagadas | US32 |
| Subscriptions | `SubscriptionCommandHandlerTest` | `Subscription` | El cambio de plan se programa para el siguiente periodo y la cancelación mantiene el acceso pagado | US33 |
| Subscriptions | `SubscriptionCommandHandlerTest` | `SubscriptionCommandHandler` | El historial devuelve fecha, monto, plan y estado de cada pago | US34 |
| IAM | `PasswordResetCommandHandlerTest` | `RequestPasswordResetCommandHandler`, `ConfirmPasswordResetCommandHandler` | El enlace tiene validez limitada y un solo uso; un correo no registrado recibe la misma respuesta; un enlace vencido se rechaza | US07 |
| IAM | `SharedAccessCommandHandlerTest` | `InviteUserCommandHandler`, `AcceptInvitationCommandHandler`, `RevokeAuthorizedUserCommandHandler` | Solo el titular invita; el plan limita los usuarios; el invitado ingresa con `VIEWER`; tras revocar ya no puede ingresar | US08 |
| IAM | `UpdateProfileCommandHandlerTest` | `UpdateProfileCommandHandler` | Los datos válidos se registran; un campo obligatorio vacío no registra cambios; solo el titular renombra el local | US09 |
| Support | `SupportCommandHandlersTest` | `RegisterIncidentCommandHandler`, `RequestTechnicalVisitCommandHandler` | La incidencia nace en `PENDING`, exige un activo de la cuenta y se asocia a la alerta activa; la visita requiere un plan que la cubra y la asignación notifica la fecha | US35, US36, US37 |
| Consumption | `ConsumptionAggregationServiceTest` | `ConsumptionAggregationService` | El consumo se separa dentro y fuera del horario, sin horario solo se informa el total y un horario que cruza la medianoche se atribuye al día correcto | US24 |

*Tabla 4.9. Pruebas de integración del RESTful API en el Sprint 2.*

| Clase de prueba | Escenario de aceptación verificado contra los endpoints | User Story |
|---|---|---|
| `AccountManagementIntegrationTest` | El token de restablecimiento define una nueva contraseña y no se puede reutilizar | US07 |
| `AccountManagementIntegrationTest` | Un usuario invitado con `VIEWER` consulta los dispositivos pero recibe 403 al modificarlos | US08 |
| `AccountManagementIntegrationTest` | El perfil se actualiza y un nombre vacío se rechaza con 400 | US09 |
| `SupportIntegrationTest` | Los términos vigentes son públicos e indican su fecha de actualización | US38 |
| `SupportIntegrationTest` | Se registra una incidencia, se solicita la visita, se asigna un técnico y se consulta su estado | US35, US36, US37 |
| `ConsumptionReportIntegrationTest` | El reporte separa el consumo registrado mientras el local está cerrado | US24 |

En la aplicación Android, las pruebas unitarias (`app/src/test`) verifican los repositorios contra respuestas simuladas del API y los ViewModels de cada pantalla, y las pruebas instrumentadas con Compose (`app/src/androidTest`) verifican la presentación de las vistas en un dispositivo.

*Tabla 4.10. Pruebas de la aplicación Android en el Sprint 2.*

| Tipo | Clase de prueba | Comportamiento verificado | User Stories |
|---|---|---|---|
| Unitaria | `ApiCallTest`, `AuthInterceptorTest` | El cliente envía el token Bearer y traduce los errores del API | US06, TS01 |
| Instrumentada | `AuthScreenTest`, `AndroidKeystoreTokenCipherTest` | Formularios de registro e inicio de sesión y cifrado de la sesión | US05, US06 |
| Unitaria e instrumentada | `DeviceRepositoryImplTest`, `DevicesViewModelTest`, `DevicesScreenTest` | Listado y registro de dispositivos y sus estados | US10, US11, US12 |
| Unitaria e instrumentada | `AlertRepositoryImplTest`, `AlertsViewModelTest`, `AlertsScreenTest` | Listado de alertas y semántica de urgencia de cada tarjeta | US15, US16, US20 |
| Unitaria e instrumentada | `SubscriptionRepositoryImplTest`, `SubscriptionViewModelTest`, `SubscriptionScreenTest` | Contratación, periodo de prueba, cambio de plan e historial de pagos | US31, US32, US33, US34 |
| Unitaria e instrumentada | `DashboardViewModelTest`, `DashboardScreenTest`, `AccountScreenTest` | Métricas del dashboard y cierre de sesión | US06, US12 |
| Unitaria | `ConsumptionViewModelTest`, `SupportViewModelTest`, `SharingViewModelTest` | Horario de actividad, registro de incidencias y acceso compartido | US24, US35, US08 |

Al cierre del Sprint la suite del API se ejecutó con `gradlew clean build` sin fallos.

![Ejecución de la suite de pruebas del Sprint 2](../images/sprint2/tests-backend.png)

*Figura 4.8.* Resultado de la suite de pruebas del RESTful API al cierre del Sprint 2.

*Tabla 4.11. Commits relacionados con testing en el Sprint 2.*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| qlic-backend-api | `feature/alerting-management` | `32ed811` | feat(alerting): implement US17, US18, US19, and US20 with JUnit 5 unit tests | — | 2026-11-03 |
| qlic-backend-api | `feature/subscriptions-context` | `0aede0a` | feat(subscriptions): implement US31, US32, US33, and US34 with JUnit 5 test suite | — | 2026-11-03 |
| qlic-backend-api | `feature/iam-account-management` | `ab4d5ff` | test(iam): add unit and integration tests for US07, US08 and US09 | — | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `491fe8a` | test(support): add unit and integration tests for US35, US36, US37 and US38 | — | 2026-11-10 |
| qlic-backend-api | `feature/consumption-off-hours` | `b8d142f` | test(consumption): add aggregation and integration tests for US24 | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `0d2ef50` | feat(auth): integrate API and encrypted session storage | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `9c65c89` | feat(auth): add localized sign-in and registration flow | — | 2026-11-10 |
| qlic-fronted-kotlin | `main` | `5cf28d8` | feat(network): add authenticated API client | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `476ff39` | feat(devices): add backend repository | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `8bdfc7f` | feat(devices): add native device management UI | — | 2026-11-11 |
| qlic-fronted-kotlin | `main` | `6bce97d` | feat(alerts): add backend repository | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `2765d66` | feat(alerts): add native alert management UI | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `fafbe18` | test(alerts): verify urgency card semantics | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `761f2f0` | feat(subscriptions): add native billing flows | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `32827fb` | feat(dashboard): aggregate supported backend metrics | — | 2026-11-12 |
| qlic-fronted-kotlin | `main` | `a961ea4` | feat(app): wire backend screens and account sign-out | — | 2026-11-12 |
| qlic-fronted-kotlin | `feature/us24-us35-us08-app-screens` | `74d7f4b` | feat(app): add consumption, incident and shared-access screens (US24, US35, US08) | - Reports tab now shows the activity schedule form and the last 7 days of consumption inside and outside activity hours (US24). - Support screen registers incidents for a device and lists them (US35, US37). - New Share access screen invites users, accepts invitations and revokes access (US08). - English and Spanish strings, view model unit tests and navigation wiring. | 2026-11-12 |

#### 4.2.2.6. Execution Evidence for Sprint Review

Al cierre del Sprint 2 la aplicación Android de Qlic se conecta al RESTful API desplegado y permite recorrer los flujos principales del suscriptor: crear una cuenta e iniciar sesión, revisar el dashboard, registrar un dispositivo por código QR y asignarlo a un Water Point, consultar y confirmar alertas, configurar umbrales y destinatarios, gestionar el plan, registrar incidencias y compartir el acceso. La interfaz está disponible en inglés y español latinoamericano. Las capturas se tomaron con la cuenta de demostración «Taller Azul Demo», con datos ficticios. La aplicación Flutter cuenta con su flujo de inicio de sesión y registro.

*Tabla 4.12. Vistas implementadas en el Sprint 2.*

| Producto | Vista implementada | User Stories | Evidencia |
|---|---|---|---|
| App Android | Registro e inicio de sesión | US05, US06 | Figura 4.9 |
| App Android | Dashboard | US12 | Figura 4.10 |
| App Android | Dispositivos y registro por código QR | US10, US11, US12 | Figura 4.11 |
| App Android | Alertas, detalle y configuración | US15–US20 | Figura 4.12 |
| App Android | Suscripción e historial de pagos | US31–US34 | Figura 4.13 |
| App Android | Soporte e incidencias | US35, US37 | Figura 4.14 |
| App Android | Acceso compartido | US08 | Figura 4.15 |

![Inicio de sesión en la aplicación Android](../images/sprint2/app-login.png)

*Figura 4.9.* Registro e inicio de sesión.

![Dashboard de la aplicación Android](../images/sprint2/app-dashboard.png)

*Figura 4.10.* Dashboard del suscriptor.

![Dispositivos en la aplicación Android](../images/sprint2/app-devices.png)

*Figura 4.11.* Dispositivos registrados y registro por código QR.

![Alertas en la aplicación Android](../images/sprint2/app-alerts.png)

*Figura 4.12.* Alertas de fuga y su configuración.

![Suscripción en la aplicación Android](../images/sprint2/app-subscription.png)

*Figura 4.13.* Plan contratado e historial de pagos.

![Soporte en la aplicación Android](../images/sprint2/app-support.png)

*Figura 4.14.* Registro y seguimiento de incidencias.

![Acceso compartido en la aplicación Android](../images/sprint2/app-sharing.png)

*Figura 4.15.* Invitación y revocación del acceso compartido.

Video de navegación del Sprint 2: [COMPLETAR: enlace al video `upc-pre-202620-1acc0238-13984-wasd-productnavigation-av2.mp4`]

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

En esta sección se presenta la documentación de los servicios RESTful implementados durante el Sprint 2. Al igual que en el Sprint 1, la especificación OpenAPI 3 se genera a partir del código fuente en Kotlin con springdoc-openapi y se publica mediante Swagger UI, por lo que se mantiene sincronizada con la implementación (OpenAPI Initiative, 2021; springdoc, s. f.). En este Sprint, el RESTful API pasa de tres a seis bounded contexts: se completan IAM (US07, US08 y US09), Alerting (US16 a US20) y Subscriptions (US31 a US34), y se incorporan Consumption Analytics (US24), la ingesta de lecturas de consumo en Device Monitoring y Support (US35 a US38). Los nuevos controllers de IAM, Consumption Analytics y Support documentan en Swagger UI el resumen, la descripción, los códigos de respuesta y valores de ejemplo de cada operación.

Dos decisiones de diseño del Sprint 2 se reflejan en la documentación. Primero, los endpoints nuevos de IAM, Consumption Analytics y Support obtienen la cuenta y el permiso del solicitante a partir del token de acceso, por lo que no reciben un `accountId` en la solicitud: el token emitido al iniciar sesión incluye las *claims* `accountId`, `permission` (`OWNER`, `OPERATOR` o `VIEWER`) y `scope` (Jones et al., 2015). Segundo, el acceso compartido de US08 se aplica en la cadena de filtros de Spring Security (Spring, s. f.-a): las solicitudes `POST`, `PUT`, `PATCH` y `DELETE` sobre dispositivos, alertas, consumo, incidencias y suscripciones exigen el *scope* `account:write`, que no se otorga a los usuarios con permiso `VIEWER`; en ese caso el API responde `403 Forbidden` con el formato *Problem Details for HTTP APIs* (Nottingham et al., 2023).

**Acceso a la documentación**

| Recurso | URL |
|---|---|
| Swagger UI (entorno desplegado) | https://qlic-backend-api.onrender.com/swagger-ui.html |
| Especificación OpenAPI en JSON | https://qlic-backend-api.onrender.com/v3/api-docs |
| Swagger UI (entorno local) | http://localhost:8080/swagger-ui.html |
| Repositorio del RESTful API | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api |

**Endpoints documentados en el Sprint 2**

| Sección | Acción implementada | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuestas | Historia |
|---|---|---|---|---|---|---|
| Authentication | Iniciar sesión en la cuenta propia o en una cuenta compartida | POST | `/api/v1/authentication/sign-in` | Body: `email`, `password`, `accountId` (opcional) | `200` token con `permission` · `401` credenciales inválidas · `403` cuenta no compartida con el suscriptor | US06, US08 |
| Password Reset | Solicitar un enlace de restablecimiento de contraseña | POST | `/api/v1/authentication/password-reset/request` | Body: `email` | `202` solicitud aceptada (misma respuesta si el correo no existe) · `400` solicitud incompleta | US07 |
| Password Reset | Definir una nueva contraseña con el token del enlace | POST | `/api/v1/authentication/password-reset/confirm` | Body: `token`, `newPassword` (8 a 72 caracteres) | `204` contraseña actualizada · `400` token vencido, usado o inexistente | US07 |
| Shared Access | Invitar a un usuario a la cuenta | POST | `/api/v1/invitations` | Body: `email`, `permission` (`VIEWER` u `OPERATOR`) | `201` invitación registrada y notificada · `403` el solicitante no es el titular · `409` límite del plan alcanzado o persona ya invitada | US08 |
| Shared Access | Consultar las invitaciones emitidas por la cuenta | GET | `/api/v1/invitations` | — | `200` relación de invitaciones con su estado | US08 |
| Shared Access | Consultar las invitaciones recibidas pendientes | GET | `/api/v1/invitations/received` | — | `200` relación de invitaciones dirigidas al correo de la sesión | US08 |
| Shared Access | Aceptar una invitación | POST | `/api/v1/invitations/{invitationId}/acceptance` | Path: `invitationId` | `201` acceso otorgado · `403` invitación dirigida a otro correo · `409` invitación vencida o ya utilizada | US08 |
| Shared Access | Consultar los usuarios autorizados de la cuenta | GET | `/api/v1/authorized-users` | — | `200` relación de usuarios con su nivel de permiso | US08 |
| Shared Access | Revocar el acceso de un usuario autorizado | DELETE | `/api/v1/authorized-users/{authorizedUserId}` | Path: `authorizedUserId` | `204` acceso revocado · `403` el solicitante no es el titular · `404` usuario inexistente en la cuenta | US08 |
| Accounts | Consultar las cuentas compartidas con el suscriptor | GET | `/api/v1/accounts/shared-with-me` | — | `200` relación de cuentas con el permiso otorgado | US08 |
| Accounts | Consultar el perfil y la cuenta de la sesión | GET | `/api/v1/accounts/me` | — | `200` perfil, nombre del local y permiso | US09 |
| Accounts | Actualizar los datos del perfil | PUT | `/api/v1/accounts/me` | Body: `fullName`, `phone` (opcional), `accountName` (opcional, solo titular) | `200` perfil actualizado · `400` dato obligatorio vacío, indicado en `errors` · `403` renombrar el local sin ser titular | US09 |
| leak-alert-controller | Consultar el detalle de una alerta | GET | `/api/v1/alerts/{alertId}?accountId={accountId}` | Path: `alertId` · Query: `accountId` | `200` alerta · `404` alerta inexistente | US16 |
| leak-alert-controller | Configurar el umbral de consumo de un Water Point | PUT | `/api/v1/alerts/thresholds` | Body: `accountId`, `waterPointId`, `period`, `customLimitLitersPerHour` (opcional), `baselineLitersPerHour` | `200` umbral `USER_DEFINED` o `SYSTEM_CALCULATED` | US17 |
| leak-alert-controller | Consultar los umbrales de la cuenta | GET | `/api/v1/alerts/thresholds?accountId={accountId}` | Query: `accountId` | `200` relación de umbrales | US17 |
| leak-alert-controller | Configurar las preferencias de notificación | PUT | `/api/v1/alerts/preferences` | Body: `accountId`, `groupingWindowMinutes`, `minimumUrgency` | `200` preferencias registradas | US18 |
| leak-alert-controller | Consultar las preferencias de notificación | GET | `/api/v1/alerts/preferences?accountId={accountId}` | Query: `accountId` | `200` preferencias | US18 |
| leak-alert-controller | Registrar un destinatario de alertas | POST | `/api/v1/alerts/recipients` | Body: `accountId`, `fullName`, `email`, `devicePushToken`, `enabled` | `201` destinatario registrado | US19 |
| leak-alert-controller | Consultar los destinatarios de alertas | GET | `/api/v1/alerts/recipients?accountId={accountId}` | Query: `accountId` | `200` relación de destinatarios | US19 |
| leak-alert-controller | Habilitar o deshabilitar un destinatario | PATCH | `/api/v1/alerts/recipients/{recipientId}/toggle` | Path: `recipientId` · Body: `enabled` | `200` destinatario actualizado | US19 |
| leak-alert-controller | Confirmar la atención de una alerta | PATCH | `/api/v1/alerts/{alertId}/acknowledge` | Path: `alertId` · Body: `accountId`, `actionTaken` | `200` alerta en estado `ACKNOWLEDGED` | US20 |
| subscription-controller | Contratar un plan de suscripción | POST | `/api/v1/subscriptions` | Body: `accountId`, `plan`, `paymentMethod`, `simulatePaymentRejected` | `201` suscripción activa · `402` pago rechazado | US31 |
| subscription-controller | Activar el periodo de prueba | POST | `/api/v1/subscriptions/trial` | Body: `accountId` | `201` prueba activa · `409` prueba ya utilizada | US32 |
| subscription-controller | Consultar la suscripción vigente | GET | `/api/v1/subscriptions/current?accountId={accountId}` | Query: `accountId` | `200` suscripción · `404` sin suscripción | US32 |
| subscription-controller | Cambiar el plan para el siguiente periodo | PATCH | `/api/v1/subscriptions/{subscriptionId}/plan` | Path: `subscriptionId` · Body: `newPlan` | `200` cambio programado | US33 |
| subscription-controller | Cancelar la suscripción | POST | `/api/v1/subscriptions/{subscriptionId}/cancel` | Path: `subscriptionId` | `200` acceso vigente hasta el fin del periodo | US33 |
| subscription-controller | Consultar el historial de pagos | GET | `/api/v1/subscriptions/payments?accountId={accountId}` | Query: `accountId` | `200` pagos con fecha, monto, plan y estado | US34 |
| Consumption Readings | Registrar una lectura de consumo de un dispositivo | POST | `/api/v1/consumption-readings` | Body: `deviceId`, `volumeLiters`, `recordedAt` (opcional) | `201` lectura registrada · `404` dispositivo inexistente en la cuenta · `409` dispositivo sin Water Point | US24 |
| Consumption Reports | Declarar el horario de actividad del local | PUT | `/api/v1/consumption/activity-schedule` | Body: `openingTime`, `closingTime`, `activeDays` | `200` horario registrado · `400` horario inválido | US24 |
| Consumption Reports | Consultar el horario de actividad del local | GET | `/api/v1/consumption/activity-schedule` | — | `200` horario · `404` horario no declarado | US24 |
| Consumption Reports | Consultar el consumo dentro y fuera del horario de actividad | GET | `/api/v1/consumption/reports/activity-hours?from={fecha}&to={fecha}` | Query: `from`, `to` (ISO 8601) | `200` reporte del periodo · `400` periodo inválido | US24 |
| Incidents | Registrar una incidencia | POST | `/api/v1/incidents` | Body: `description`, `deviceId`, `waterPointId` o `alertId` | `201` incidencia en estado `PENDING` · `400` sin descripción o sin activo afectado · `404` dispositivo o alerta de otra cuenta · `409` alerta no activa | US35 |
| Incidents | Consultar las incidencias de la cuenta | GET | `/api/v1/incidents` | — | `200` incidencias con fecha de registro, dispositivo y estado | US37 |
| Incidents | Consultar el detalle de una incidencia | GET | `/api/v1/incidents/{incidentId}` | Path: `incidentId` | `200` incidencia · `404` incidencia inexistente en la cuenta | US37 |
| Incidents | Solicitar una visita técnica | POST | `/api/v1/incidents/{incidentId}/technical-visit` | Path: `incidentId` · Body: `preferredDate`, `fromTime`, `toTime`, `notes` (opcional) | `201` incidencia en `VISIT_REQUESTED` · `403` plan sin cobertura · `409` incidencia no pendiente | US36 |
| Support Staff | Asignar un técnico a la visita | POST | `/api/v1/incidents/{incidentId}/technical-visit/assignment` | Path: `incidentId` · Body: `technicianId` (opcional), `scheduledAt` | `200` incidencia en `IN_PROGRESS` y suscriptor notificado · `409` sin visita solicitada | US36 |
| Support Staff | Registrar la resolución de una incidencia | POST | `/api/v1/incidents/{incidentId}/resolution` | Path: `incidentId` · Body: `description` | `200` incidencia en `RESOLVED` · `409` incidencia ya resuelta | US37 |
| Support Staff | Consultar los técnicos activos | GET | `/api/v1/technicians` | — | `200` relación de técnicos | US36 |
| Terms of Service | Consultar los términos y condiciones vigentes | GET | `/api/v1/terms-of-service/current` | Header: `Accept-Language` (opcional) | `200` documento con versión y fecha de actualización | US38 |

Todos los endpoints de la tabla, salvo los de Password Reset y Terms of Service, exigen el encabezado `Authorization: Bearer <token>` y responden `401 Unauthorized` sin él (TS01).

**Ejemplos de llamada y respuesta — IAM**

*Solicitud de restablecimiento (US07 - Escenario 1).* El API emite un token de un solo uso con 30 minutos de vigencia y envía el enlace al correo. La respuesta es la misma cuando el correo no está registrado, de modo que no revela qué cuentas existen. Mientras no se integre un proveedor de correo, el token se incluye en la respuesta para la validación del flujo.

```http
POST /api/v1/authentication/password-reset/request
Content-Type: application/json

{ "email": "claudia.morales@example.com" }
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "message": "If the email belongs to a Qlic account, a reset link valid for a limited time was sent to it.",
  "resetToken": "Jx2f9QmKc7bV1sT0aLwE4nR8yP6uZ3dH5gN-oY1iK2A",
  "expiresAt": "2026-11-10T21:45:00Z"
}
```

*Enlace vencido (US07 - Escenario 2).* El API rechaza la operación e indica que se debe solicitar un nuevo enlace.

```http
POST /api/v1/authentication/password-reset/confirm
Accept-Language: es-419
Content-Type: application/json

{ "token": "Jx2f9QmKc7bV1sT0aLwE4nR8yP6uZ3dH5gN-oY1iK2A", "newPassword": "NuevaClave2026!" }
```

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "El enlace de restablecimiento venció. Solicite un nuevo enlace para definir su contraseña.",
  "instance": "/api/v1/authentication/password-reset/confirm",
  "code": "iam.reset-token.expired"
}
```

*Invitación de un usuario adicional (US08 - Escenario 1).* Solo el titular puede invitar; la cantidad de usuarios adicionales depende del plan vigente (uno en el periodo de prueba y en Home Basic, tres en Home Pro, cinco en PYME Business y diez en PYME Enterprise).

```http
POST /api/v1/invitations
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{ "email": "jorge.quispe@example.com", "permission": "VIEWER" }
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "0b6f3d2a-8e1c-4a7b-9f2d-6c5e4a3b2d10",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "accountName": null,
  "invitedEmail": "jorge.quispe@example.com",
  "permission": "VIEWER",
  "state": "PENDING",
  "createdAt": "2026-11-10T20:30:00Z",
  "expiresAt": "2026-11-17T20:30:00Z"
}
```

*Acceso de solo consulta (US08 - Escenario 2).* El invitado acepta la invitación e inicia sesión en la cuenta compartida enviando su `accountId`; el token emitido lleva `permission: VIEWER`. Con ese token puede consultar los dispositivos, pero al intentar modificar su configuración el API rechaza la operación.

```http
POST /api/v1/authentication/sign-in
Content-Type: application/json

{ "email": "jorge.quispe@example.com", "password": "Qlic2026!", "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61" }
```

```http
PATCH /api/v1/devices/5a9e2c7b-1d4f-4e8a-b3c6-7f2d9a1e5b80/water-point
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...(token VIEWER)
Content-Type: application/json

{ "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13" }
```

```http
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json

{
  "type": "about:blank",
  "title": "Forbidden",
  "status": 403,
  "detail": "You do not have the permission required for this operation.",
  "instance": "/api/v1/devices/5a9e2c7b-1d4f-4e8a-b3c6-7f2d9a1e5b80/water-point",
  "code": "iam.permission.denied"
}
```

*Actualización del perfil (US09 - Escenarios 1 y 2).* Los cambios se reflejan en las siguientes consultas de `GET /api/v1/accounts/me`. Si el nombre completo se envía vacío, el API no registra los cambios e indica el dato pendiente en `errors`.

```http
PUT /api/v1/accounts/me
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{ "fullName": "Claudia Morales Ríos", "phone": "+51912345678", "accountName": "Bodega Morales - Surco" }
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "subscriberId": "8f2c6a1e-4b7d-4c1a-9e3f-2d5b7a9c1e40",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "email": "claudia.morales@example.com",
  "fullName": "Claudia Morales Ríos",
  "phone": "+51912345678",
  "accountName": "Bodega Morales - Surco",
  "permission": "OWNER",
  "memberSince": "2026-10-05T15:04:12.381Z"
}
```

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "One or more fields are not valid.",
  "instance": "/api/v1/accounts/me",
  "code": "error.validation",
  "errors": { "fullName": "Full name is required." }
}
```

**Ejemplos de llamada y respuesta — Consumption Analytics**

*Consumo fuera del horario de actividad (US24 - Escenario 1).* El suscriptor declara el horario del local (de 08:00 a 20:00, de lunes a sábado). El reporte agrega las lecturas del periodo por Water Point y diferencia el volumen registrado dentro y fuera de ese horario; los Water Points se ordenan por el consumo fuera de horario, de modo que el desperdicio más relevante aparece primero. Si el local no declaró su horario, el reporte devuelve solo los totales (`scheduleDefined: false`).

```http
PUT /api/v1/consumption/activity-schedule
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{
  "openingTime": "08:00",
  "closingTime": "20:00",
  "activeDays": ["MONDAY", "TUESDAY", "WEDNESDAY", "THURSDAY", "FRIDAY", "SATURDAY"]
}
```

```http
GET /api/v1/consumption/reports/activity-hours?from=2026-11-02&to=2026-11-08
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "from": "2026-11-02",
  "to": "2026-11-08",
  "scheduleDefined": true,
  "schedule": {
    "openingTime": "08:00",
    "closingTime": "20:00",
    "activeDays": ["MONDAY", "TUESDAY", "WEDNESDAY", "THURSDAY", "FRIDAY", "SATURDAY"],
    "updatedAt": null
  },
  "totalLiters": 1250.00,
  "withinActivityLiters": 1010.00,
  "outsideActivityLiters": 240.00,
  "outsideActivityPercentage": 19.20,
  "byWaterPoint": [
    {
      "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13",
      "totalLiters": 820.00,
      "withinActivityLiters": 640.00,
      "outsideActivityLiters": 180.00
    },
    {
      "waterPointId": "2c8e5f1a-3b7d-4e9c-a6f2-1d4b8c7e9a05",
      "totalLiters": 430.00,
      "withinActivityLiters": 370.00,
      "outsideActivityLiters": 60.00
    }
  ]
}
```

**Ejemplos de llamada y respuesta — Support**

*Registro de una incidencia desde una alerta (US35 - Escenario 2).* Al enviar el `alertId` de una alerta activa, la incidencia se crea en estado `PENDING`, con origen `ALERT_DERIVED` y asociada al Water Point de la alerta. Sin dispositivo, Water Point ni alerta, el API responde `400` con el código `support.incident.asset-required`.

```http
POST /api/v1/incidents
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{
  "description": "Confirmed leak under the kitchen sink.",
  "alertId": "e18b4c2d-6a7f-4b3e-9d1c-0f5a2b8c7d64"
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "9c1d7e4b-2a6f-4c8d-b5e3-7f0a1b2c3d48",
  "accountId": "c41d8e7a-2f6b-4a9d-8c3e-5b1a7f9d2e61",
  "description": "Confirmed leak under the kitchen sink.",
  "deviceId": null,
  "waterPointId": "7d3f1b2a-9c4e-4f6a-8b1d-2e5c7a9f0b13",
  "alertId": "e18b4c2d-6a7f-4b3e-9d1c-0f5a2b8c7d64",
  "origin": "ALERT_DERIVED",
  "state": "PENDING",
  "registeredAt": "2026-11-10T20:41:05Z",
  "updatedAt": "2026-11-10T20:41:05Z",
  "technicalVisit": null,
  "resolution": null,
  "resolvedAt": null
}
```

*Solicitud de visita técnica (US36 - Escenario 1).* La incidencia debe estar en estado `PENDING` y el plan vigente debe cubrir la visita; la incidencia pasa a `VISIT_REQUESTED`.

```http
POST /api/v1/incidents/9c1d7e4b-2a6f-4c8d-b5e3-7f0a1b2c3d48/technical-visit
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{ "preferredDate": "2026-11-13", "fromTime": "09:00", "toTime": "13:00", "notes": "Ask for Claudia at the store." }
```

*Asignación del técnico (US36 - Escenario 2).* El personal de soporte registra la fecha programada; si no indica el técnico, se asigna el de menor carga de visitas en atención. El API notifica al suscriptor y la incidencia pasa a `IN_PROGRESS`; la respuesta se muestra en extracto.

```http
POST /api/v1/incidents/9c1d7e4b-2a6f-4c8d-b5e3-7f0a1b2c3d48/technical-visit/assignment
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{ "scheduledAt": "2026-11-13T10:00:00" }
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "9c1d7e4b-2a6f-4c8d-b5e3-7f0a1b2c3d48",
  "state": "IN_PROGRESS",
  "technicalVisit": {
    "id": "4e2a9b7c-1f3d-4a6e-8c5b-0d9f2e1a7b36",
    "preferredDate": "2026-11-13",
    "fromTime": "09:00",
    "toTime": "13:00",
    "notes": "Ask for Claudia at the store.",
    "state": "ASSIGNED",
    "technicianId": "a3f1c8e2-5b7d-4d9a-b2e6-8c1f0a4d7e93",
    "technicianName": "Miguel Torres",
    "scheduledAt": "2026-11-13T10:00",
    "requestedAt": "2026-11-10T20:45:12Z"
  }
}
```

*Seguimiento de incidencias (US37 - Escenario 1).* `GET /api/v1/incidents` devuelve las incidencias de la cuenta, de la más reciente a la más antigua, con su fecha de registro (`registeredAt`), dispositivo asociado (`deviceId`) y estado actual (`PENDING`, `VISIT_REQUESTED`, `IN_PROGRESS` o `RESOLVED`), con la misma estructura del ejemplo anterior.

*Términos y condiciones (US38 - Escenario 1).* El endpoint es público, porque el documento se muestra en el Landing Page y en la pantalla Create account antes de que exista una sesión; devuelve la versión vigente y su fecha de actualización en el idioma solicitado.

```http
GET /api/v1/terms-of-service/current
Accept-Language: es-419
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "version": "1.0",
  "language": "es",
  "title": "Términos y condiciones de Qlic",
  "content": "1. Aceptación de los términos. Al crear una cuenta de Qlic usted acepta estos Términos y Condiciones...",
  "updatedOn": "2026-10-06"
}
```

**Commits relacionados con la documentación de servicios**

| Repositorio | Branch | Commit ID | Mensaje del commit | Fecha |
|---|---|---|---|---|
| qlic-backend-api | `feature/alerting-management` | `32ed811` | feat(alerting): implement US17, US18, US19, and US20 with JUnit 5 unit tests | 2026-11-03 |
| qlic-backend-api | `feature/subscriptions-context` | `0aede0a` | feat(subscriptions): implement US31, US32, US33, and US34 with JUnit 5 test suite | 2026-11-03 |
| qlic-backend-api | `feature/iam-account-management` | `a1a5bdb` | feat(shared): add HTTP-mapped domain exception categories and JWT claim helpers | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `831aa72` | feat(iam): add domain model for password reset, invitations and authorized users (US07, US08, US09) | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `1a25142` | feat(iam): implement password reset, invitation, shared sign-in and profile handlers | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `ac0365e` | feat(iam): persist access management, plan entitlement ACL and VIEWER write restriction | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `02ff499` | feat(iam): expose password reset, shared access and profile endpoints with i18n messages | 2026-11-10 |
| qlic-backend-api | `feature/iam-account-management` | `ab4d5ff` | test(iam): add unit and integration tests for US07, US08 and US09 | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `dd280a7` | feat(support): add incident, technical visit and terms of service domain model (US35-US38) | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `045cf4f` | feat(support): implement incident registration, visit request, technician assignment and queries | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `39d2409` | feat(support): persist incidents, add ACL adapters to alerting, monitoring and subscriptions and seed reference data | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `1784567` | feat(support): expose incidents, support staff and terms of service endpoints with i18n messages | 2026-11-10 |
| qlic-backend-api | `feature/support-incidents` | `491fe8a` | test(support): add unit and integration tests for US35, US36, US37 and US38 | 2026-11-10 |
| qlic-backend-api | `feature/consumption-off-hours` | `8cca8da` | feat(monitoring): add consumption reading ingestion per Water Point | 2026-11-10 |
| qlic-backend-api | `feature/consumption-off-hours` | `901d92e` | feat(consumption): implement activity schedule and off-hours consumption report (US24) | 2026-11-10 |
| qlic-backend-api | `feature/consumption-off-hours` | `b8d142f` | test(consumption): add aggregation and integration tests for US24 | 2026-11-10 |
| qlic-backend-api | `feature/render-postgresql` | `ea93052` | chore(deploy): add Render Blueprint with managed PostgreSQL and document Sprint 2 endpoints | 2026-11-10 |

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

En el Sprint 2 el RESTful API se desplegó en Render conectado a una base de datos PostgreSQL administrada, de modo que los datos registrados desde la aplicación móvil se conservan entre reinicios y nuevos despliegues. Ambos recursos se encuentran en el workspace de Render del equipo y se crearon en la región Oregon. Además, se agregó al repositorio el archivo `render.yaml` (Render Blueprint), que describe el servicio web y la base de datos con sus variables de entorno, para que el entorno pueda recrearse sin configuración manual. El Landing Page se mantuvo publicado en GitHub Pages sin cambios.

*Tabla 4.13. Configuración de despliegue del RESTful API en el Sprint 2.*

| Elemento | Configuración |
|---|---|
| Proveedor | Render, región Oregon |
| Servicio web | `qlic-backend-api`, runtime Docker con el `Dockerfile` multi-stage del repositorio |
| Rama desplegada | `main`, con despliegue automático en cada integración |
| Base de datos | `qlic-postgres-db`, PostgreSQL 18 administrado por Render (base `qlic_postgres_db`, puerto 5432) |
| Conexión | Hostname interno de Render; el servicio web accede a la base sin exponerla a internet |
| Perfil de Spring | `SPRING_PROFILES_ACTIVE=prod`; Hibernate actualiza el esquema al iniciar |
| Credenciales | Usuario, contraseña y URL de la base, y `JWT_SECRET`, se definen como variables de entorno del servicio. Ningún secreto se guarda en el repositorio. |
| Infraestructura como código | `render.yaml` (Render Blueprint), commit `ea93052` en `feature/render-postgresql` |
| URL pública | https://qlic-backend-api.onrender.com |
| Documentación | https://qlic-backend-api.onrender.com/swagger-ui/index.html |

Los pasos realizados fueron los siguientes:

1. Se creó en Render la base de datos PostgreSQL `qlic-postgres-db` en la región Oregon.
2. Se configuró el servicio web `qlic-backend-api` con el `Dockerfile` del repositorio y la rama `main`, y se registraron como variables de entorno los datos de conexión de la base y el secreto del token JWT.
3. Se ajustó `application-prod.properties` para construir la URL JDBC desde `DB_HOST`, `DB_PORT` y `DB_NAME` y limitar el pool de conexiones a cinco, y se agregó el archivo `render.yaml` con esa misma configuración.
4. Se verificó que el servicio iniciara con el perfil `prod`, que Hibernate creara las tablas en PostgreSQL y que los endpoints del Sprint respondieran desde Swagger UI y desde la aplicación Android con datos persistidos.

![Servicio web y base de datos en Render](../images/sprint2/render-dashboard.png)

*Figura 4.16.* Servicio web `qlic-backend-api` (Docker, Deployed) y base de datos `qlic-postgres-db` (PostgreSQL 18, Available) en el panel de Render.

![Datos de conexión de la base PostgreSQL en Render](../images/sprint2/render-database.png)

*Figura 4.17.* Datos de conexión de la base `qlic-postgres-db`, con la contraseña y las URL de conexión ocultas.

La aplicación Android se compila desde Android Studio y apunta al API desplegado mediante el campo `API_BASE_URL` de `BuildConfig`. Su distribución a los participantes de las entrevistas mediante Firebase App Distribution se realiza en el Sprint 3.

#### 4.2.2.9. Team Collaboration Insights during Sprint

Durante el Sprint 2 el equipo trabajó en paralelo sobre cuatro repositorios, coordinado mediante Trello y WhatsApp, siguiendo la matriz LACX de la sección 4.2.2.2. Cada integrante lideró un producto o un conjunto de bounded contexts y colaboró en la revisión de los demás.

*Tabla 4.14. Commits por integrante y repositorio en el Sprint 2 (2026-10-07 a 2026-11-12, sin commits de merge).*

| Integrante | qlic-backend-api | qlic-fronted-kotlin | qlic-fronted-flutter | Informe | Total |
|---|---:|---:|---:|---:|---:|
| Avila Palacios, Aaron Alexander | 0 | 24 | 0 | 1 | 25 |
| Briceño Llanos, Ayrton Omar | 2 | 0 | 0 | 4 | 6 |
| Conde Huashuayo, Sebasthian Alex | 0 | 0 | 9 | 3 | 12 |
| Condori Lozano, Alessandro Ramiro | 15 | 1 | 0 | 3 | 19 |
| **Total** | **17** | **25** | **9** | **11** | **62** |

![GitHub Insights del RESTful API](../images/sprint2/insights-backend.png)

*Figura 4.18.* Contribuciones al repositorio `qlic-backend-api` durante el Sprint 2.

![GitHub Insights de la aplicación Android](../images/sprint2/insights-kotlin.png)

*Figura 4.19.* Contribuciones al repositorio `qlic-fronted-kotlin` durante el Sprint 2.

![GitHub Insights de la aplicación Flutter](../images/sprint2/insights-flutter.png)

*Figura 4.20.* Contribuciones al repositorio `qlic-fronted-flutter` durante el Sprint 2.

![GitHub Insights del informe](../images/sprint2/insights-report.png)

*Figura 4.21.* Contribuciones al repositorio del informe durante el Sprint 2.

**Interpretación.** Los analíticos muestran que cada producto tuvo un responsable principal: Aaron concentró el desarrollo de la aplicación Android, Sebasthian el de la aplicación Flutter, Alessandro los bounded contexts de gestión de la cuenta, soporte y consumo del API, y Ayrton los de alertas configurables y suscripciones, además de las evidencias de desarrollo y testing del informe. Todos los integrantes contribuyeron al informe. Los commits de Ayrton en el API son menos numerosos, pero cada uno incluye un bounded context completo con sus pruebas (US17–US20 y US31–US34). Como oportunidad de mejora, la mayor parte de la actividad se concentró en la última semana del Sprint (del 3 al 12 de noviembre) y la aplicación Android integró sus cambios directamente en `main`. Para el Sprint 3 el equipo acordó crear la rama `develop` en los repositorios de las aplicaciones, integrar mediante pull request y repartir la implementación de las aplicaciones entre más integrantes.

### 4.2.3. Sprint 3

#### 4.2.3.1. Sprint Planning 3

El Sprint 3 se desarrolló entre el 24 y el 30 de noviembre de 2026 con el objetivo de completar el 100% del Product Backlog y habilitar una demostración funcional de extremo a extremo. En el RESTful API (`qlic-backend-api`) se cerraron los recursos restantes de locales y Water Points (**US13**), el panel de monitoreo con soporte sin conexión (**US12, US14**), los reportes de consumo, tarifas y metas (**US21–US23, US25–US27**), los tanques con alerta de nivel bajo y predicción de reabastecimiento (**US28–US30**), las notificaciones push con Firebase Cloud Messaging (**TS06**), el catálogo público de planes (**TS07**) y el historial de incidencias (**US37**), culminando en la versión `v1.5.0` con evaluación automática de fugas, simulador de medidores, detección de desconexión, acceso compartido de miembros (**US08**) y pruebas de aceptación BDD con Cucumber. En paralelo, se completó la integración de la aplicación nativa Android (`qlic-fronted-kotlin`), el desarrollo de vistas conectadas en la aplicación multiplataforma (`qlic-fronted-flutter`) y la conexión dinámica del Landing Page (`qlic-landing-page`) con el API y Formspree.

| Campo de planificación | Registro del Sprint 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| :--- |:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint #** | Sprint 3                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Sprint Planning Background** | Cierre del Product Backlog e integración integral entre el RESTful API (`v1.5.0`), las aplicaciones móviles (Kotlin y Flutter) y el Landing Page para la entrega final (TB2).                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Date** | 2026-11-24                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Time** | 6:00 PM                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Location** | Reunión virtual mediante Zoom                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Prepared By** | Briceño Llanos, Ayrton Omar                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Attendees (to planning meeting)** | Avila Palacios, Aaron Alexander / Briceño Llanos, Ayrton Omar / Conde Huashuayo, Sebasthian Alex / Condori Lozano, Alessandro Ramiro                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Sprint 2 Review Summary** | Se completó el despliegue en producción del RESTful API con seguridad JWT (`TS01`), los bounded contexts de *Alerting* (`US17–US20`) y *Subscriptions* (`US31–US34`), las bases de las aplicaciones móviles en Kotlin y Flutter y las entrevistas iniciales de validación.                                                                                                                                                                                                                                                                                                           |
| **Sprint 2 Retrospective Summary** | El equipo acordó trabajar mediante ramas `develop` y Pull Requests en los repositorios móviles, redistribuir pantallas de la app Kotlin entre más integrantes para acelerar la integración con el API y automatizar los escenarios de aceptación en Gherkin/Cucumber.                                                                                                                                                                                                                                                                                                                |
| **Sprint Goal & User Stories** | Completar las historias restantes del Product Backlog (`US07–US09`, `US12–US15`, `US21–US23`, `US25–US30`, `US35–US38`, `TS02`, `TS06`, `TS07`) y validar el flujo completo de monitoreo, simulación de fugas, notificación push y atención desde las aplicaciones móviles.                                                                                                                                                                                                                                                                                                          |
| **Sprint 3 Goal** | *Our focus is on* completar el alcance del Product Backlog y llevar Qlic a una demostración de punta a punta entre el simulador de medidores, el RESTful API en Render y las aplicaciones móviles. *We believe it delivers* una plataforma integral de prevención de fugas y control hídrico con alertas accionables en tiempo real *to* responsables de PYMES y jefes de hogar. *This will be confirmed when* el medidor reporta una anomalía, el API genera la alerta, la notificación push llega al dispositivo móvil y el usuario la atiende registrando su acción desde la app. |
| **Sprint 3 Velocity** | 45 Story Points. Considerando el ritmo alcanzado en los Sprints 1 y 2 y el trabajo paralelo sobre cuatro repositorios, el equipo planificó el cierre total de las historias pendientes.                                                                                                                                                                                                                                                                                                                                                                                              |
| **Sum of Story Points** | 45                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

| User Story / Technical Story | Título | Producto | Story Points |
| :--- | :--- | :--- | :---: |
| **US07 / US09** | Recuperar acceso a la cuenta y gestionar perfil del suscriptor | App Kotlin | 3 |
| **US08** | Compartir acceso de monitoreo con miembros de la cuenta | RESTful API / App Kotlin | 3 |
| **US12 / US14** | Consultar estado de dispositivos y dashboard en modo sin conexión | RESTful API / App Kotlin | 5 |
| **US13** | Organizar dispositivos por locales y Water Points | RESTful API / App Kotlin | 5 |
| **US15 / TS02** | Detección automática de fugas, simulador de medidor y aviso de desconexión | RESTful API / App Kotlin | 5 |
| **US21–US23, US25–US27** | Reportes de consumo, comparación, costo estimado, recomendaciones y metas | RESTful API / App Kotlin | 8 |
| **US28–US30** | Monitoreo de nivel de tanques, alerta de nivel bajo y predicción de recarga | RESTful API / App Kotlin | 5 |
| **US35–US38** | Registro e historial de incidencias, visitas técnicas y términos de servicio | RESTful API / App Kotlin | 5 |
| **TS06 / TS07** | Notificaciones push con Firebase Cloud Messaging y catálogo público de planes | RESTful API / Landing / Apps | 6 |
| **Total** | | | **45** |

### 4.2.3.2. Aspect Leaders and Collaborators

La matriz Leadership-and-Collaboration (`LACX`) del Sprint 3 define el líder (`L`) y los colaboradores (`C`) de cada aspecto técnico y documental para el cierre del proyecto.

| Team Member (Last Name, First Name) | GitHub Username | Planning & Backlog | App Kotlin Core (Monitoreo, Alertas, Tanques) | App Kotlin Cuenta (`US07`, `US08`, `US09`, `US38`) | App Flutter (`qlic-fronted-flutter`) | Landing Page & Firebase App Distribution |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Avila Palacios, Aaron Alexander | `AaronAvilap` | **L** | **L** | **C** | **C** | **L** |
| Briceño Llanos, Ayrton Omar | `AyrtonBriceno` | **C** | **C** | **L** | **C** | **C** |
| Conde Huashuayo, Sebasthian Alex | `SebasthianCH` | **C** | **C** | **C** | **L** | **C** |
| Condori Lozano, Alessandro Ramiro | `AlessandroRCL` | **C** | **C** | **C** | **C** | **C** |

| Team Member (Last Name, First Name) | GitHub Username | RESTful API (`v1.5.0`) & Despliegue Render | Acceptance Tests (Gherkin / Cucumber) | Development & Testing Evidence | Validation Interviews & Videos | Keynote, Student Outcome TB2 & Release |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Avila Palacios, Aaron Alexander | `AaronAvilap` | **C** | **C** | **C** | **C** | **C** |
| Briceño Llanos, Ayrton Omar | `AyrtonBriceno` | **C** | **L** | **L** | **C** | **L** |
| Conde Huashuayo, Sebasthian Alex | `SebasthianCH` | **C** | **C** | **C** | **L** | **C** |
| Condori Lozano, Alessandro Ramiro | `AlessandroRCL` | **L** | **C** | **C** | **C** | **C** |

**Distribución de responsabilidades del Sprint 3**

* **Avila Palacios, Aaron Alexander:** Liderazgo de planificación (`4.2.3.1`, `4.2.3.2`), desarrollo principal de la aplicación nativa Android en Kotlin (`qlic-fronted-kotlin`: monitoreo, reportes, tanques, escaneo QR y alertas), mejoras finales del Landing Page (`qlic-landing-page`), configuración de Firebase App Distribution y evidencias de despliegue (`4.2.3.8`).
* **Briceño Llanos, Ayrton Omar:** Redacción de escenarios de aceptación en Gherkin (`.feature`) y *Step Definitions* en Kotlin con Cucumber, verificación del despliegue en Render (`v1.5.0`), implementación de pantallas de cuenta en Android Kotlin (`US07`, `US09`, `US38`), documentación de evidencias móviles y de pruebas (`4.2.3.4`, `4.2.3.5`), entrevistas de validación, aporte en Student Outcome TB2 y coordinación de la Keynote y videos finales.
* **Conde Huashuayo, Sebasthian Alex:** Desarrollo de la aplicación multiplataforma en Flutter (`qlic-fronted-flutter`: navegación inferior, inicio, perfil, alertas y dispositivos conectados al API), ejecución de entrevistas de validación con el flujo de demostración y evidencia de ejecución (`4.2.3.6`).
* **Condori Lozano, Alessandro Ramiro:** Implementación de los bounded contexts restantes del RESTful API (`v1.4.0` y `v1.5.0`), documentación OpenAPI/Swagger, gestión del Sprint Backlog 3 (`4.2.3.3`), métricas de colaboración en repositorios (`4.2.3.9`) y consolidación final del informe.

Cada liderazgo se vincula con sus tareas asignadas en el Sprint Backlog 3 (sección `4.2.3.3`) y con su evidencia verificable en las secciones `4.2.3.4` a `4.2.3.9`.
#### 4.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 es completar el alcance del Product Backlog y llevar Qlic a una demostración de punta a punta: el medidor reporta, el API detecta la fuga y la notificación llega a los celulares de las personas de la cuenta, que la atienden desde la aplicación. Las historias se descompusieron en tareas de 3 a 8 horas. El tablero de Trello registra las tareas en las listas `To Do`, `In Progress`, `To Review` y `Done`.

Tablero de Trello vigente del Sprint 3: https://trello.com/b/820hIWGe/sprint-backlog-3

El tablero contiene las 30 tareas del Sprint 3, organizadas en las listas *To Do*, *In Progress*, *To Review* y *Done*. Al momento de la actualización, 18 tareas se encuentran en *Done* y 12 en *In Progress*, de acuerdo con el avance registrado en la planificación.

*Figura 4.22.* Tablero de Trello del Sprint 3.

![trello tablero.png](../images/sprint3/trello%20tablero.png)

*Tabla 4.15. Sprint Backlog 3.*

| Sprint # | User Story Id | User Story Title | Work-Item / Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---:|---|---|---|---|---|---:|---|---|
| 3 | US13 | Organizar los dispositivos por local | T3-01 | Locales y Water Points | Registrar locales y Water Points con el límite del plan y filtrar dispositivos y lecturas por local | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US12, US14 | Panel de monitoreo | T3-02 | Panel de monitoreo | Consolidar el consumo del día y del mes, el caudal, la presión y el estado de los dispositivos por Water Point | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US14 | Consultar el panel de monitoreo sin conexión | T3-03 | Panel sin conexión | Responder con `ETag` y `Last-Modified` y devolver 304 cuando la copia de la aplicación sigue vigente | 4 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US21–US23 | Reportes de consumo | T3-04 | Reporte, comparación y costo | Calcular el consumo del periodo por Water Point, la variación frente al periodo anterior y el costo estimado según la tarifa | 8 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US25–US27 | Recomendaciones, compartir y metas | T3-05 | Recomendaciones y metas | Generar recomendaciones de ahorro sobre la línea base, el texto para compartir y el avance de la meta mensual | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US28–US30 | Tanques de agua | T3-06 | Tanques y predicción | Registrar tanques y niveles, publicar `TankLevelLowEvent` al cruzar el nivel crítico y predecir el reabastecimiento | 8 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | SP02, TS06 | Notificaciones push | T3-07 | Firebase Cloud Messaging | Registrar los celulares, enviar las notificaciones de alertas y tanques y registrar cada intento de envío | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | TS07 | Endpoints de planes | T3-08 | Catálogo público de planes | Publicar los planes con su precio, segmento y límites sin requerir token | 3 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | TS02 | Gestión de dispositivos | T3-09 | Actualización de dispositivos | Renombrar, reasignar y desasignar dispositivos con `PUT /devices/{id}` | 3 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US37 | Hacer seguimiento a una incidencia | T3-10 | Historial de incidencias | Registrar cada cambio de estado de la incidencia con su fecha y detalle | 3 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | TS01 | Seguridad del API | T3-11 | Cuenta tomada del token | Obtener la cuenta desde el token en todos los endpoints y verificar la pertenencia de cada recurso | 5 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | TS05 | Documentación del API | T3-12 | OpenAPI completo | Describir las operaciones con ejemplos de solicitudes y de errores Problem Details y verificarlo con una prueba | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US15 | Recibir una alerta de posible fuga | T3-13 | Detección automática de fugas | Evaluar cada lectura registrada contra el umbral del Water Point y generar la alerta ante un caudal sostenido | 6 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US15, TS06 | Validación sin medidores físicos | T3-14 | Modo demostración | Generar lecturas simuladas `NORMAL` o `LEAK` por el mismo flujo de ingesta que un medidor real | 5 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US12, TS06 | Estado de los dispositivos | T3-15 | Aviso de medidor desconectado | Marcar `OFFLINE` los dispositivos sin lecturas por 60 minutos y notificar una sola vez por desconexión | 4 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US08 | Compartir el acceso con otro usuario | T3-16 | Sesión del miembro | Listar las cuentas compartidas al iniciar sesión y abrir una sesión sobre ellas sin repetir la contraseña | 4 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | — | Integración con las aplicaciones | T3-17 | Errores uniformes y guía | Responder 401 y 409 en Problem Details, fijar la zona horaria de Lima y publicar la guía de integración móvil | 5 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | — | Despliegue | T3-18 | Releases v1.1.0 a v1.5.0 | Publicar cada versión con GitFlow, tag y despliegue automático en Render | 4 | Condori Lozano, Alessandro Ramiro | Done |
| 3 | US05, US06, US10, US11, US13 | Instalación del servicio | T3-19 | Flujo de instalación en Android | Guiar el registro del local, del Water Point y del medidor leído por QR en la aplicación Kotlin | 8 | Avila Palacios, Aaron Alexander | In Progress |
| 3 | US15, US16, US29, TS06 | Notificaciones en Android | T3-20 | Push en Android | Registrar el token FCM y abrir la alerta, el tanque o el medidor desde la notificación | 6 | Avila Palacios, Aaron Alexander | In Progress |
| 3 | US21–US23, US28–US30 | Reportes y tanques en Android | T3-21 | Pantallas de reportes y tanques | Mostrar el reporte del periodo, la comparación, el costo y el nivel y la predicción de los tanques | 8 | Avila Palacios, Aaron Alexander | In Progress |
| 3 | US08 | Acceso compartido en Android | T3-22 | Miembros y modo demostración | Invitar y revocar miembros y activar el modo demostración de un medidor | 6 | Avila Palacios, Aaron Alexander | In Progress |
| 3 | US05, US06, US08 | Sesión en Flutter | T3-23 | Cuentas y permisos en Flutter | Abrir la sesión de la cuenta correspondiente y adaptar las pantallas al permiso del usuario | 6 | Conde Huashuayo, Sebasthian Alex | In Progress |
| 3 | US12, US14 | Panel en Flutter | T3-24 | Dashboard sin conexión | Mostrar el panel con la copia guardada y la revalidación con `If-None-Match` | 6 | Conde Huashuayo, Sebasthian Alex | In Progress |
| 3 | US15, US16, US20, TS06 | Alertas en Flutter | T3-25 | Alertas y push en Flutter | Listar y atender alertas y recibir las notificaciones push | 8 | Conde Huashuayo, Sebasthian Alex | In Progress |
| 3 | US21, US28 | Consumo en Flutter | T3-26 | Consumo y tanques en Flutter | Mostrar el consumo del periodo y el nivel de los tanques | 6 | Conde Huashuayo, Sebasthian Alex | In Progress |
| 3 | — | Testing | T3-27 | Acceptance tests en Gherkin | Escribir los escenarios `.feature` de las historias del Sprint y su matriz de trazabilidad | 6 | Briceño Llanos, Ayrton Omar | In Progress |
| 3 | — | Validación | T3-28 | Sesiones de validación | Ejecutar las entrevistas de validación con el flujo de demostración y registrar sus resultados | 6 | Briceño Llanos, Ayrton Omar / Conde Huashuayo, Sebasthian Alex | In Progress |
| 3 | — | Comunicación | T3-29 | Landing Page con videos | Incrustar los videos About-the-Product y About-the-Team en el Landing Page | 4 | Avila Palacios, Aaron Alexander | In Progress |
| 3 | — | Comunicación | T3-30 | Videos y presentación | Producir los videos About-the-Product y About-the-Team y la presentación final | 8 | Conde Huashuayo, Sebasthian Alex / Briceño Llanos, Ayrton Omar | In Progress |

#### 4.2.3.4. Development Evidence for Sprint Review

El Sprint 3 se ejecutó del 24 al 30 de noviembre de 2026 (4.2.3.1). Para reflejar todo el trabajo incluido en la entrega TB2, las tablas de esta sección consideran también los commits realizados entre el cierre del Sprint 2 (12 de noviembre) y el inicio del Sprint 3, dedicados a preparar las aplicaciones, y los del 1 de diciembre, día de cierre de la entrega.

Se trabajó sobre cuatro repositorios de producto:

- **RESTful API** (`qlic-backend-api`). Se completó el alcance del Product Backlog: la cuenta pasó a tomarse del token en todos los endpoints (TS01) y se incorporaron los locales y Water Points (US13), el panel de monitoreo con caudal, presión y modo sin conexión (US12, US14), los reportes de consumo con comparación, costo, recomendaciones y metas (US21–US23, US25–US27), los tanques con alerta de nivel bajo y predicción de reabastecimiento (US28–US30), las notificaciones push con Firebase Cloud Messaging (TS06), el catálogo público de planes (TS07) y el historial de incidencias (US37). La release v1.5.0 añadió la detección automática de fugas en cada lectura, el modo demostración de los medidores, el aviso de medidor desconectado y la sesión del miembro sobre la cuenta compartida. Al cierre se agregaron los escenarios Gherkin del Sprint con sus step definitions.
- **Aplicación Android** (`qlic-fronted-kotlin`). Se integraron los endpoints del Sprint 3, los flujos de la cuenta y el acceso compartido alineados con los roles del API, la recuperación de contraseña, el registro para notificaciones push con Firebase, la configuración de tarifas y metas mensuales, los reportes de consumo y el inventario de tanques, con la identidad visual de Qlic.
- **Aplicación Flutter** (`qlic-fronted-flutter`). Se construyeron la navegación inferior, el inicio y el perfil; el registro de dispositivos y su asignación a un Water Point (US10, US11); la consulta, configuración del umbral y atención de alertas (US17, US20); el resumen de reportes; los términos y condiciones desde el API (US38) y el selector de idioma, con el logo e ícono de la aplicación.
- **Landing Page** (`qlic-landing-page`). Se conectó el formulario de contacto a Formspree, se mostraron los planes del API y las fotos del equipo, se mejoraron la navegación móvil y la accesibilidad por teclado y se incrustó el video About-the-Product.

*Tabla 4.16. Commits de implementación del Sprint 3 (13 de noviembre al 1 de diciembre de 2026).*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| qlic-backend-api | `feature/account-id-from-token` | `657c749` | feat(shared): add i18n messages for resources not found in the account of the session | — | 2026-11-24 |
| qlic-backend-api | `feature/account-id-from-token` | `a9f520b` | fix(monitoring): take the account from the access token and verify device ownership (US10-US12) | — | 2026-11-24 |
| qlic-backend-api | `feature/account-id-from-token` | `054af3a` | fix(alerting): take the account from the access token in every alert endpoint (US15-US20) | — | 2026-11-24 |
| qlic-backend-api | `feature/account-id-from-token` | `d2b46d3` | fix(subscriptions): take the account from the access token and verify ownership (US31-US34) | — | 2026-11-24 |
| qlic-backend-api | `feature/account-id-from-token` | `05fc5b7` | test(security): verify account isolation and update integration tests to token-based accounts | — | 2026-11-24 |
| qlic-backend-api | `hotfix/v1.2.1` | `7a61041` | chore(release): bump API version to v1.2.1 | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `8db62c0` | feat(monitoring): add locations and Water Points catalog with plan limit (US13) | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `515d4c0` | test(monitoring): cover Water Points, plan limit and readings by location (US13) | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `4a6e8e9` | feat(monitoring): add monitoring dashboard with flow, pressure and device status | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `ef28f46` | test(monitoring): cover dashboard consolidation, telemetry validation and device status | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `3f721f4` | feat(consumption): add period report, comparison, cost, recommendations, sharing and goals (US21-US23, US25-US27) | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `37a24f6` | test(consumption): cover reports, comparison, recommendations, tariff and goals | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `43916cf` | feat(monitoring): add water tanks with level, low level alert and replenishment prediction (US28-US30) | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `64ee394` | test(monitoring): cover tank level, low level alert and replenishment prediction | — | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `ee5381d` | feat(notifications): send push notifications with Firebase Cloud Messaging (TS06) | — | 2026-11-25 |
| qlic-backend-api | `feature/water-points` | `5904da0` | test(notifications): cover delivery record, invalid token and push flow from domain events | — | 2026-11-25 |
| qlic-backend-api | `release/v1.3.0` | `b893990` | chore(release): bump version to v1.3.0 | — | 2026-11-25 |
| qlic-backend-api | `hotfix/v1.3.1` | `93e254a` | chore(release): bump version to v1.3.1 and stop tracking patch files | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `66cce63` | feat(subscriptions): add public plan catalog with prices and limits (TS07) | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `968058c` | test(subscriptions): cover public plan catalog, filters and unknown plan | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `caa8f63` | feat(monitoring): update device name and Water Point with PUT /devices/{id} (TS02) | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `524f2a1` | test(monitoring): cover device rename, reassignment and unassignment | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `372b63d` | feat(support): record and expose the status history of incidents (US37) | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `8dc5414` | test(support): cover incident status history in domain and REST | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `3df534e` | feat(monitoring): support offline dashboard copy with ETag and Last-Modified (US14) | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `adc46a3` | test(monitoring): cover dashboard revalidation with If-None-Match | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `44154d1` | docs(api): add field examples and Problem Details error responses to the OpenAPI document | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `75f17d3` | docs(api): describe every operation with its rules, parameters and responses | — | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `b73fedf` | test(api): verify operation descriptions and request and error examples | — | 2026-11-25 |
| qlic-backend-api | `release/v1.4.0` | `4bf2c1e` | chore(release): bump version to v1.4.0 | — | 2026-11-25 |
| qlic-backend-api | `feature/sprint3-experience` | `60b1b87` | feat(alerting): evaluate every registered reading for leaks automatically | — | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `17c9c48` | feat(monitoring): add meter simulator and push when a device goes offline | — | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `ebee47d` | feat(iam): open sessions over shared accounts for the member app | — | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `ec97b35` | docs(api): document the 201 responses of the creation endpoints | — | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `3260f3f` | test(acceptance): run Gherkin features with Cucumber in the test task | — | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `c21b02f` | fix(api): answer 401 and the repeated trial in Problem Details format | — | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `5d95264` | chore(deploy): run the API in the Lima time zone | — | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `ddbba99` | docs: add the integration guide for the mobile applications | — | 2026-11-26 |
| qlic-backend-api | `release/v1.5.0` | `b072154` | chore(release): bump version to v1.5.0 | — | 2026-11-26 |
| qlic-backend-api | `main` | `77e8ae0` | test(acceptance): add Sprint 3 Gherkin features and Cucumber step definitions | — | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `31efddb` | feat(ui): add Qlic branding and native welcome screen | — | 2026-11-25 |
| qlic-fronted-kotlin | `develop` | `c4a36f1` | feat(monitoring): add consumption reports and tank inventory | — | 2026-11-25 |
| qlic-fronted-kotlin | `develop` | `8057653` | feat(app): integrate Sprint 3 backend and account workflows | — | 2026-11-25 |
| qlic-fronted-kotlin | `develop` | `182f3c1` | test(app): cover live account and shared access flows | — | 2026-11-25 |
| qlic-fronted-kotlin | `develop` | `79d8283` | docs(android): document API integration and local verification | — | 2026-11-25 |
| qlic-fronted-kotlin | `feature/api-v15-roles` | `9dcd543` | feat(app): align account sessions with API roles | — | 2026-11-30 |
| qlic-fronted-kotlin | `feature/api-v15-roles` | `d7a0035` | fix(devices): support safe device removal | — | 2026-11-30 |
| qlic-fronted-kotlin | `feature/api-v15-roles` | `c740406` | docs(evidence): add mobile execution walkthrough | — | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `04ba472` | docs: define Sprint 3 completion scope | — | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `38698ae` | docs: plan remaining Sprint 3 mobile flows | — | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `e8bbced` | feat(auth): add password recovery flow | — | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `5cc2705` | feat(reports): configure tariffs and monthly goals | — | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `c19247e` | feat(notifications): configure Firebase push registration | — | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `c3cb425` | docs: document Sprint 3 mobile setup | — | 2026-11-30 |
| qlic-fronted-flutter | `develop` | `05b2a90` | feat(l10n): añade textos de navegación, alertas y dispositivos | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `103b635` | feat(alerting): añade modelo y API de alertas | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `39cd86d` | feat(alerting): añade controlador y pantalla de alertas | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `3db3cd6` | feat(monitoring): añade modelo y API de dispositivos | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `2b76f4e` | feat(monitoring): añade controlador y pantalla de dispositivos | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `90ea1b8` | feat(home): añade pantalla de inicio, perfil y navegación inferior | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `8ec8bc7` | feat(app): conecta sesión, alertas y dispositivos con la navegación | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `23dce7b` | test: ajusta el test de ejemplo | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `70508cf` | chore: actualiza archivos generados de plugins | — | 2026-11-17 |
| qlic-fronted-flutter | `develop` | `aea2396` | feat(branding): añade logo e ícono de la aplicación | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `6af86b1` | feat(android): añade permiso de internet, nombre de la app e íconos | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `cb1812d` | feat(iam): muestra el logo en las pantallas de autenticación | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `192b1d9` | feat(core): añade PUT al cliente API y textos de las nuevas funciones | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `c3f9b1b` | feat(monitoring): registra dispositivos y asigna punto de agua (US10, US11) | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `4efa39d` | feat(alerting): añade API de confirmación de alertas y umbrales | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `c359706` | feat(alerting): añade pantalla de umbral de consumo (US17) | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `3c0595b` | feat(alerting): permite marcar alertas como atendidas (US20) | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `6b61a03` | style(app): simplifica el parámetro no usado del builder | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `de7a847` | feat(home): muestra el logo en la pantalla de inicio | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `e341382` | feat(core): añade tarjeta de resumen compartida y textos de reportes y perfil | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `95766a3` | feat(consumption): añade resumen de alertas por periodo en Reportes | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `4cf68cc` | feat(home): mejora la pantalla de perfil y conecta Reportes | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `f8ee24e` | chore: añade url_launcher para abrir enlaces externos | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `d6209a1` | feat(core): añade enlace de privacidad, apertura de enlaces y textos de idioma y legales | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `d1ad25d` | feat(support): añade pantalla de términos y condiciones desde el backend (US38) | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `8feb435` | feat(iam): añade lectura de términos y política de privacidad en el registro | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `c01727a` | feat(l10n): añade idioma elegido por el usuario y registra términos en la app | — | 2026-11-29 |
| qlic-fronted-flutter | `develop` | `0e70de5` | feat(home): añade selector de idioma y sección legal en el perfil | — | 2026-11-29 |
| qlic-landing-page | `main` | `4abf0c5` | feat(landing): connect contact form to Formspree | — | 2026-11-26 |
| qlic-landing-page | `main` | `74e6591` | feat(landing): improve hero and mobile navigation | — | 2026-11-26 |
| qlic-landing-page | `main` | `5aef6c1` | fix(pages): include LFS images in the deployment | — | 2026-11-26 |
| qlic-landing-page | `main` | `d737116` | feat(landing): show API plans and include selection in contact | — | 2026-11-26 |
| qlic-landing-page | `main` | `a728071` | feat(landing): improve keyboard access and social previews | — | 2026-11-26 |
| qlic-landing-page | `main` | `0d8da49` | feat(landing): display Qlic team portraits | — | 2026-11-26 |
| qlic-landing-page | `main` | `b0a0cd2` | feat(landing): add About the Product video | — | 2026-12-01 |
| qlic-landing-page | `main` | `c797041` | feat(landing): add Qlic tab icon | — | 2026-12-01 |
| qlic-landing-page | `main` | `242beed` | feat(landing): embed published product video | — | 2026-12-01 |
| qlic-landing-page | `main` | `189c2f3` | style(landing): format embedded video markup | — | 2026-12-01 |

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

En el Sprint 3 la suite del RESTful API se amplió con las pruebas de los nuevos bounded contexts y recursos, y se incorporaron los **acceptance tests en Gherkin**, ejecutados con Cucumber como parte de la misma tarea de pruebas. Las pruebas unitarias ejercitan los command handlers, servicios y agregados con dobles de prueba en memoria; las de integración levantan el contexto de Spring Boot con H2 y recorren los endpoints con MockMvc y el token JWT; y los archivos `.feature` expresan en español los criterios Dado/Cuando/Entonces de las historias, con Step Definitions en Kotlin que usan las mismas reglas de dominio que el API.

Repositorio de pruebas del API: https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api/tree/develop/src/test

*Tabla 4.17. Pruebas unitarias del RESTful API en el Sprint 3.*

| Bounded Context | Clase de prueba | Clase probada | Comportamiento verificado | User Story |
|---|---|---|---|---|
| Device Monitoring | `WaterPointCommandHandlerTest` | `WaterPointCommandHandler`, `LocationCommandHandler` | Un Water Point se registra en un local de la cuenta; el plan limita su número; no se elimina un local con Water Points ni un Water Point con dispositivos | US13 |
| Device Monitoring | `MonitoringDashboardQueryHandlerTest` | `MonitoringDashboardQueryHandler` | El panel consolida el consumo del día y del mes, la telemetría y el estado de los dispositivos, también filtrado por local | US12, US13 |
| Device Monitoring | `DeviceCommandHandlerTest` | `DeviceCommandHandler` | Un dispositivo se renombra, se reasigna o se desasigna; uno de otra cuenta o un nombre de más de 60 caracteres se rechaza | TS02, US13 |
| Device Monitoring | `WaterTankCommandHandlerTest` | `WaterTankCommandHandler`, `ReplenishmentPredictionService` | El nivel se conserva con los litros disponibles; cruzar el nivel crítico publica `TankLevelLowEvent` una sola vez; se predice el reabastecimiento con historial suficiente | US28, US29, US30 |
| Device Monitoring | `DeviceConnectivityMonitorTest` | `DeviceConnectivityMonitor` | Un dispositivo sin lecturas por más de 60 minutos pasa a `OFFLINE` y se notifica una sola vez; uno reciente no cambia; una nueva lectura lo vuelve a `ONLINE` | US12, TS06 |
| Device Monitoring | `ConsumptionReadingFlowTest` | `ConsumptionReading`, `MeterSimulator` | El caudal por hora usa el caudal reportado o el volumen desde la lectura anterior; el escenario `NORMAL` queda bajo el umbral por defecto y `LEAK` sobre él a cualquier hora | US15 |
| Consumption Analytics | `ReportServicesTest` | Servicios de reportes | El costo aplica la tarifa por metro cúbico; la variación se expresa en volumen y porcentaje; sin historial no hay comparación ni recomendación; la meta se cumple al cerrar el mes bajo el objetivo | US22, US23, US25, US27 |
| Notifications | `PushNotificationServiceTest` | `PushNotificationService` | El proveedor acepta el mensaje y el envío se registra; un token rechazado deja de usarse; los destinatarios reciben la alerta sin duplicados | TS06, US19 |
| Support | `IncidentStatusHistoryTest` | `Incident` | La incidencia inicia su historial en `PENDING`; la visita, el técnico y la resolución se registran en orden; una transición inválida se rechaza | US37 |
| Subscriptions | `SubscriptionCommandHandlerTest` | `SubscriptionCommandHandler` | El periodo de prueba se otorga una sola vez y el segundo intento responde con el código `subscriptions.trial.already-used` | US32 |

*Tabla 4.18. Pruebas de integración del RESTful API en el Sprint 3.*

| Clase de prueba | Escenario de aceptación verificado contra los endpoints | User Story |
|---|---|---|
| `AccountIsolationIntegrationTest` | Otra cuenta no ve, asigna ni vuelve a registrar los dispositivos del titular, ni modifica sus destinatarios de alertas ni su suscripción | TS01 |
| `WaterPointIntegrationTest` | Los dispositivos y lecturas de un local se devuelven por separado; un Water Point no puede ser leído ni asignado por otra cuenta | US13 |
| `MonitoringDashboardIntegrationTest` | Una lectura con caudal, presión y batería se refleja en el panel y en el estado del dispositivo; con `If-None-Match` vigente el API responde 304 | US12, US14 |
| `ConsumptionAnalyticsIntegrationTest` | El reporte del periodo, la comparación, el costo, las recomendaciones, el texto para compartir y la meta se calculan a partir de las lecturas | US21–US23, US25–US27 |
| `WaterTankIntegrationTest` | Nivel del tanque, alerta única de nivel bajo y predicción de reabastecimiento; otra cuenta no puede leer el tanque | US28–US30 |
| `NotificationIntegrationTest` | Un celular registrado recibe la notificación de prueba y la alerta de nivel bajo de un tanque | TS06, US29 |
| `PlanIntegrationTest` | El catálogo de planes es público, se ordena por precio y se filtra por segmento; un plan inexistente responde 400 | TS07 |
| `SupportIntegrationTest` | Se registra una incidencia, se solicita la visita, se asigna un técnico y se consulta su historial de estados | US35–US37 |
| `LeakAutoDetectionIntegrationTest` | Un pico aislado se ignora y un caudal sostenido sobre el umbral genera una sola alerta crítica; un medidor en modo `LEAK` termina en una alerta; sin Water Point responde 409 | US15 |
| `MemberSessionIntegrationTest` | El miembro invitado ve la cuenta en `sharedAccounts`, abre una sesión sobre ella con su permiso y no puede modificarla; una persona ajena recibe 403; sin token o con un token inválido el API responde 401 en Problem Details | US08, TS01 |
| `OpenApiDocumentationIntegrationTest` | Todas las operaciones tienen resumen y descripción, las solicitudes y errores tienen ejemplos y las operaciones de creación documentan 201 | TS05 |

**Acceptance tests en Gherkin**

Los escenarios se encuentran en `src/test/resources/features` y sus Step Definitions en `src/test/kotlin/com/wasd/qlic/acceptance`. La clase `AcceptanceFeaturesTest` ejecuta Cucumber durante `gradlew test`, de modo que un escenario fallido detiene el build, y genera el reporte HTML `build/reports/cucumber/qlic-acceptance.html`.

*Tabla 4.19. Acceptance tests en Gherkin del Sprint 3.*

| User Story | Archivo | Escenario | Datos verificados |
|---|---|---|---|
| US15 | `deteccion_automatica_de_fugas.feature` | Un pico aislado no genera alerta | Sin lectura previa reciente, 360 L/h no generan alerta |
| US15 | `deteccion_automatica_de_fugas.feature` | Un caudal sostenido dentro del umbral no genera alerta | Lectura anterior de 100 L/h y actual de 110 L/h con umbral de 125 L/h |
| US15, US16 | `deteccion_automatica_de_fugas.feature` | Un caudal sostenido sobre el umbral genera una alerta según el exceso (esquema con 3 ejemplos) | 140 L/h → `INFORMATIONAL`, 170 L/h → `MODERATE`, 360 L/h → `CRITICAL` |
| US12, TS06 | `medidor_desconectado.feature` | Un medidor sin reportar por más de 60 minutos se marca desconectado y se avisa una sola vez | Tras 90 minutos queda `OFFLINE` y una segunda revisión no repite el aviso |
| US12 | `medidor_desconectado.feature` | Un medidor que reportó hace poco sigue conectado | Tras 10 minutos sigue `ONLINE` sin avisos |

Ejemplo del archivo `deteccion_automatica_de_fugas.feature`:

```gherkin
# language: es
Característica: Detección automática de fugas (US15)
  Como titular de un hogar o de un negocio
  Quiero que Qlic evalúe cada lectura que envía mi medidor
  Para enterarme de una fuga sin tener que revisar la aplicación

  Antecedentes:
    Dado un punto de agua con un umbral de 125 litros por hora

  Esquema del escenario: Un caudal sostenido sobre el umbral genera una alerta según el exceso
    Dado que la lectura anterior reportó <caudal> litros por hora
    Cuando el medidor reporta un caudal de <caudal> litros por hora
    Entonces se genera una alerta con urgencia "<urgencia>"

    Ejemplos:
      | caudal | urgencia      |
      | 140    | INFORMATIONAL |
      | 170    | MODERATE      |
      | 360    | CRITICAL      |
```

Al cierre del Sprint la suite del API se ejecutó con `gradlew clean test` sin fallos.


*Figura 4.23.* Resultado de la suite de pruebas del RESTful API al cierre del Sprint 3.

![pruebas unitarias.png](../images/sprint3/pruebas%20unitarias.png)

*Figura 4.24.* Reporte HTML de Cucumber con los escenarios en Gherkin aprobados.

![Build.png](../images/sprint3/Build.png)

*Tabla 4.20. Commits relacionados con testing en el Sprint 3.*

| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|---|---|---|---|---|
| qlic-backend-api | `feature/account-id-from-token` | `a9f520b` | fix(monitoring): take the account from the access token and verify device ownership (US10-US12) | 2026-11-24 |
| qlic-backend-api | `feature/account-id-from-token` | `d2b46d3` | fix(subscriptions): take the account from the access token and verify ownership (US31-US34) | 2026-11-24 |
| qlic-backend-api | `feature/account-id-from-token` | `05fc5b7` | test(security): verify account isolation and update integration tests to token-based accounts | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `515d4c0` | test(monitoring): cover Water Points, plan limit and readings by location (US13) | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `ef28f46` | test(monitoring): cover dashboard consolidation, telemetry validation and device status | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `37a24f6` | test(consumption): cover reports, comparison, recommendations, tariff and goals | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `64ee394` | test(monitoring): cover tank level, low level alert and replenishment prediction | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `5904da0` | test(notifications): cover delivery record, invalid token and push flow from domain events | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `968058c` | test(subscriptions): cover public plan catalog, filters and unknown plan | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `524f2a1` | test(monitoring): cover device rename, reassignment and unassignment | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `8dc5414` | test(support): cover incident status history in domain and REST | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `adc46a3` | test(monitoring): cover dashboard revalidation with If-None-Match | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `b73fedf` | test(api): verify operation descriptions and request and error examples | 2026-11-25 |
| qlic-backend-api | `feature/sprint3-experience` | `3260f3f` | test(acceptance): run Gherkin features with Cucumber in the test task | 2026-11-26 |
| qlic-backend-api | `main` | `77e8ae0` | test(acceptance): add Sprint 3 Gherkin features and Cucumber step definitions | 2026-11-30 |
| qlic-fronted-kotlin | `develop` | `182f3c1` | test(app): cover live account and shared access flows | 2026-11-25 |
| qlic-fronted-flutter | `develop` | `23dce7b` | test: ajusta el test de ejemplo | 2026-11-17 |

#### 4.2.3.6. Execution Evidence for Sprint Review

Las siguientes evidencias se capturaron durante el recorrido de la aplicación Android nativa instalada en un dispositivo físico. El recorrido utiliza datos de demostración de una cuenta de prueba y evidencia la integración con el API desplegado, desde el acceso hasta la configuración de los recursos de monitoreo.

![Inicio de sesión y dashboard de Qlic en Android](../images/sprint3/mobile-auth-dashboard.png)

*Figura 4.25.* Pantallas de bienvenida y dashboard con consumo, caudal, presión y alertas activas.

![Locales, Water Points y resumen del dashboard](../images/sprint3/mobile-locations-dashboard.png)

*Figura 4.26.* Selector de locales y Water Points, seguido del dashboard con telemetría y estado de los dispositivos.

![Reportes de consumo y alertas](../images/sprint3/mobile-reports-alerts.png)

*Figura 4.27.* Reporte de consumo del periodo, comparación con el periodo anterior y listado de alertas de fuga.

![Soporte, perfil y acceso compartido](../images/sprint3/mobile-support-profile-access.png)

*Figura 4.28.* Registro de incidencias, perfil de la cuenta y pantalla de gestión del acceso compartido.

![Dispositivos y tanques](../images/sprint3/mobile-devices-tanks.png)

*Figura 4.29.* Administración de dispositivos conectados y consulta del nivel de los tanques registrados.

![Planes y visita técnica](../images/sprint3/mobile-plans.png)

*Figura 4.30.* Catálogo de planes, contratación o cambio de plan y solicitud de visita técnica.

![Configuración de dispositivos y alertas](../images/sprint3/mobile-device-alert-settings.png)

*Figura 4.31.* Asignación de dispositivos a Water Points, preferencias de notificación y configuración de umbrales de consumo.

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

En el Sprint 3 el RESTful API completó el alcance del Product Backlog. Se agregaron los recursos de locales, Water Points, panel de monitoreo, reportes de consumo, tanques, notificaciones push y catálogo de planes, y se ampliaron los de dispositivos, lecturas e incidencias. La especificación OpenAPI 3 se sigue generando desde el código fuente con springdoc-openapi y se publica en Swagger UI. La versión desplegada al cierre del Sprint es la **v1.5.0**, con **84 operaciones** organizadas en 21 grupos.

En este Sprint se aplicaron además cinco mejoras transversales a la documentación, a la seguridad y a la integración con las aplicaciones:

1. **Cuenta tomada del token.** Ningún endpoint recibe el identificador de la cuenta en la solicitud: el API lo obtiene del token de acceso y responde 404 cuando un recurso pertenece a otra cuenta. Con ello se corrigió el riesgo de que un suscriptor consultara o modificara datos ajenos enviando otro `accountId`, presente en los endpoints de dispositivos, alertas y suscripciones de los Sprints anteriores.
2. **Descripción y ejemplos en todas las operaciones.** Cada una de las 84 operaciones tiene un resumen y una descripción con sus reglas, y los campos de las solicitudes y respuestas tienen valores de ejemplo realistas. Las respuestas de error 400, 403, 404 y 409 incluyen un ejemplo en formato Problem Details (RFC 9457) con el código y el mensaje que devuelve el API. Una prueba automatizada verifica que ninguna operación quede sin descripción.
3. **Catálogo público.** Los endpoints de planes, términos y autenticación no requieren token; el resto exige `Authorization: Bearer <token>`, y las operaciones de escritura se rechazan con 403 para los usuarios invitados con permiso `VIEWER`.
4. **Errores uniformes.** Todas las respuestas de error, incluidas las de 401 por token ausente o vencido (`iam.token.required` e `iam.token.invalid`), usan Problem Details con un campo `code` estable, que las aplicaciones usan para decidir la navegación, y un `detail` ya traducido según `Accept-Language`. Las operaciones de creación documentan su respuesta 201.
5. **Guía de integración móvil.** El repositorio incluye `docs/frontend-integration.md`, que explica a los equipos de Kotlin y Flutter los flujos de sesión del titular y del miembro, los permisos de cada tipo de usuario, los códigos de error, el contenido de las notificaciones push, el panel sin conexión y el modo demostración.

**Comportamiento automático incorporado en la v1.5.0**

- **Detección automática de fugas (US15).** Cada lectura registrada en `POST /api/v1/consumption-readings` publica `ConsumptionReadingRegisteredEvent`, y Alerting la evalúa contra el umbral del Water Point sin que la aplicación tenga que llamar a `POST /api/v1/alerts/evaluations`. Dos lecturas consecutivas sobre el umbral en 30 minutos generan o escalan la alerta y envían la notificación push.
- **Modo demostración.** `PUT /api/v1/devices/{id}/simulation` hace que el API registre lecturas simuladas del dispositivo cada dos minutos, por el mismo flujo de un medidor real. Con el escenario `LEAK`, la alerta crítica y la notificación llegan en unos cuatro minutos; así se valida la solución con usuarios sin hardware.
- **Aviso de medidor desconectado.** Cada cinco minutos el API marca `OFFLINE` los dispositivos que llevan 60 minutos sin reportar y envía una notificación por cada desconexión.
- **Sesión del miembro (US08).** El inicio de sesión devuelve las cuentas compartidas con el usuario en `sharedAccounts`, y `POST /api/v1/accounts/{accountId}/sessions` emite un token sobre una de ellas sin volver a pedir la contraseña.

**Acceso a la documentación**

| Recurso | URL |
|---|---|
| Swagger UI (entorno desplegado) | https://qlic-backend-api.onrender.com/swagger-ui/index.html |
| Especificación OpenAPI en JSON | https://qlic-backend-api.onrender.com/v3/api-docs |
| Repositorio del RESTful API | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api |

**Endpoints documentados en el Sprint 3**

| Sección | Acción implementada | Verbo HTTP | Sintaxis de llamada | Parámetros | Respuestas | Historia |
|---|---|---|---|---|---|---|
| Locations | Registrar un local de la cuenta | POST | `/api/v1/locations` | Body: `name`, `address` (opcional) | `201` local creado · `400` nombre vacío | US13 |
| Locations | Listar los locales con su número de Water Points | GET | `/api/v1/locations` | — | `200` relación de locales | US13 |
| Locations | Consultar un local | GET | `/api/v1/locations/{locationId}` | Path: `locationId` | `200` local · `404` local de otra cuenta | US13 |
| Locations | Cambiar el nombre o la dirección de un local | PUT | `/api/v1/locations/{locationId}` | Path: `locationId` · Body: `name`, `address` | `200` local actualizado · `404` | US13 |
| Locations | Eliminar un local sin Water Points ni tanques | DELETE | `/api/v1/locations/{locationId}` | Path: `locationId` | `204` eliminado · `409` el local aún tiene Water Points o tanques | US13 |
| Water Points | Registrar un Water Point en un local | POST | `/api/v1/water-points` | Body: `locationId`, `name`, `type` (`KITCHEN`, `BATHROOM`, `LAUNDRY`, `GARDEN`, `TANK_INLET`, `MAIN_LINE`, `PRODUCTION` u `OTHER` por defecto) | `201` creado · `404` local inexistente · `409` límite de Water Points del plan alcanzado | US13 |
| Water Points | Listar los Water Points, opcionalmente de un local | GET | `/api/v1/water-points` | Query: `locationId` (opcional) | `200` relación con su local y número de dispositivos | US13 |
| Water Points | Consultar un Water Point | GET | `/api/v1/water-points/{waterPointId}` | Path: `waterPointId` | `200` · `404` | US13 |
| Water Points | Cambiar el nombre, el tipo o el local de un Water Point | PUT | `/api/v1/water-points/{waterPointId}` | Path: `waterPointId` · Body: `locationId`, `name`, `type` | `200` actualizado · `404` | US13 |
| Water Points | Eliminar un Water Point sin dispositivos | DELETE | `/api/v1/water-points/{waterPointId}` | Path: `waterPointId` | `204` eliminado · `409` tiene dispositivos asignados | US13 |
| Devices | Listar los dispositivos, opcionalmente de un local | GET | `/api/v1/devices` | Query: `locationId` (opcional) | `200` dispositivos con su estado efectivo (`OFFLINE` tras 60 minutos sin reportar) | US12, US13 |
| Devices | Consultar un dispositivo | GET | `/api/v1/devices/{id}` | Path: `id` | `200` · `404` dispositivo de otra cuenta | US12 |
| Devices | Cambiar el nombre y el Water Point de un dispositivo | PUT | `/api/v1/devices/{id}` | Path: `id` · Body: `name` (hasta 60 caracteres), `waterPointId` (`null` lo desasigna) | `200` actualizado · `400` nombre demasiado largo · `404` | TS02 |
| Devices | Activar o desactivar el modo demostración de un dispositivo | PUT | `/api/v1/devices/{id}/simulation` | Path: `id` · Body: `enabled`, `scenario` (`NORMAL` o `LEAK`) | `200` dispositivo con `simulationScenario` · `404` · `409` el dispositivo no tiene Water Point | US15, TS06 |
| Devices | Desvincular un dispositivo de la cuenta | DELETE | `/api/v1/devices/{id}` | Path: `id` | `204` desvinculado; sus lecturas se conservan · `404` | TS02 |
| Consumption Readings | Registrar una lectura con caudal, presión y batería | POST | `/api/v1/consumption-readings` | Body: `deviceId`, `volumeLiters`, `flowRateLitersPerMinute`, `pressureBar`, `batteryPercentage` (0–100) (opcionales los tres últimos) | `201` lectura registrada; la lectura se evalúa automáticamente y puede generar una alerta de fuga · `400` valores fuera de rango | TS03, US12, US15 |
| Consumption Readings | Consultar el historial de lecturas de un periodo | GET | `/api/v1/consumption-readings` | Query: `from`, `to` (hasta 92 días), `locationId`, `waterPointId` (opcionales) | `200` lecturas del periodo · `400` periodo inválido | US13 |
| Monitoring Dashboard | Consultar el panel de monitoreo | GET | `/api/v1/monitoring/dashboard` | Query: `locationId` (opcional) · Header: `If-None-Match` (opcional) | `200` consumo de hoy y del mes, caudal, presión, estado de los dispositivos y telemetría por Water Point, con `ETag` y `Last-Modified` · `304` la copia guardada por la aplicación sigue vigente | US12, US13, US14 |
| Consumption Analytics | Reporte de consumo de un periodo | GET | `/api/v1/consumption/reports/period` | Query: `from`, `to` | `200` total, consumo por Water Point, costo estimado, recomendaciones de ahorro y avance de la meta del mes | US21, US23, US25, US27 |
| Consumption Analytics | Comparar el consumo con el periodo anterior | GET | `/api/v1/consumption/reports/comparison` | Query: `from`, `to` | `200` variación porcentual y tendencia (`INCREASED`, `DECREASED` o `STABLE` dentro de ±5 %) | US22 |
| Consumption Analytics | Resumen del reporte para compartir | GET | `/api/v1/consumption/reports/period/share` | Query: `from`, `to` | `200` título y texto listos para el menú de compartir del celular | US26 |
| Consumption Analytics | Consultar la tarifa aplicada al costo estimado | GET | `/api/v1/consumption/tariff` | — | `200` categoría y precio por metro cúbico | US23 |
| Consumption Analytics | Definir la categoría del servicio y un precio propio | PUT | `/api/v1/consumption/tariff` | Body: `category` (`DOMESTIC` o `COMMERCIAL`), `customPricePerCubicMeter` (opcional) | `200` tarifa actualizada · `400` precio inválido | US23 |
| Consumption Analytics | Definir la meta de reducción de un mes | PUT | `/api/v1/consumption/goals/{month}` | Path: `month` (`yyyy-MM`) · Body: `reductionPercentage` (1 a 90 % respecto del mes anterior) | `200` meta registrada · `400` porcentaje fuera de rango · `409` no hay consumo del mes anterior como referencia | US27 |
| Consumption Analytics | Consultar el avance de la meta de un mes | GET | `/api/v1/consumption/goals/{month}` | Path: `month` | `200` consumo acumulado, porcentaje y estado · `404` sin meta para el mes | US27 |
| Water Tanks | Registrar un tanque en un local | POST | `/api/v1/tanks` | Body: `locationId`, `name`, `capacityLiters`, `criticalLevelPercentage` (20 por defecto), `deviceId` (opcional) | `201` tanque creado · `404` local o dispositivo inexistente | US28 |
| Water Tanks | Listar los tanques con su nivel actual | GET | `/api/v1/tanks` | Query: `locationId` (opcional) | `200` tanques con nivel, litros disponibles y estado | US28 |
| Water Tanks | Consultar un tanque y su predicción de reabastecimiento | GET | `/api/v1/tanks/{tankId}` | Path: `tankId` | `200` tanque con la fecha estimada en que llegará al nivel crítico | US28, US30 |
| Water Tanks | Actualizar los datos de un tanque | PUT | `/api/v1/tanks/{tankId}` | Path: `tankId` · Body: igual al registro | `200` actualizado · `404` | US28 |
| Water Tanks | Eliminar un tanque y su historial | DELETE | `/api/v1/tanks/{tankId}` | Path: `tankId` | `204` eliminado · `404` | US28 |
| Water Tanks | Registrar el nivel reportado por el dispositivo del tanque | POST | `/api/v1/tanks/{tankId}/levels` | Path: `tankId` · Body: `levelPercentage` (0–100), `recordedAt` (opcional) | `201` nivel registrado; si baja del nivel crítico se publica la alerta y se envía la notificación push · `404` | US28, US29 |
| Water Tanks | Consultar el historial de niveles | GET | `/api/v1/tanks/{tankId}/levels` | Path: `tankId` · Query: `from`, `to` (hasta 92 días) | `200` niveles del periodo · `400` periodo inválido | US28 |
| Push Notifications | Registrar el celular para recibir notificaciones | POST | `/api/v1/notifications/device-tokens` | Body: `token` (FCM), `platform` (`ANDROID`, `IOS` o `WEB`) | `201` celular registrado; si ya existía, pasa a la cuenta de la sesión | TS06 |
| Push Notifications | Listar los celulares registrados de la cuenta | GET | `/api/v1/notifications/device-tokens` | — | `200` tokens enmascarados con su estado | TS06 |
| Push Notifications | Dar de baja un celular (cierre de sesión) | DELETE | `/api/v1/notifications/device-tokens` | Query: `token` | `204` dado de baja · `404` token de otra cuenta | TS06 |
| Push Notifications | Enviar una notificación de prueba | POST | `/api/v1/notifications/test` | — | `200` resultado de cada envío | TS06 |
| Push Notifications | Consultar los últimos intentos de envío | GET | `/api/v1/notifications/deliveries` | — | `200` envíos con su resultado (`SENT`, `INVALID_TOKEN`, `FAILED` o `DISABLED`) | TS06 |
| Authentication | Iniciar sesión e informar las cuentas compartidas | POST | `/api/v1/authentication/sign-in` | Body: `email`, `password`, `accountId` (opcional) | `200` token, permiso y `sharedAccounts` · `401` credenciales inválidas | US06, US08 |
| Accounts | Abrir una sesión sobre una cuenta propia o compartida | POST | `/api/v1/accounts/{accountId}/sessions` | Path: `accountId` | `200` token con el permiso del usuario en esa cuenta · `403` la cuenta no está compartida con el usuario | US08 |
| Plans | Listar el catálogo de planes (público) | GET | `/api/v1/plans` | Query: `segment` (`HOME` o `BUSINESS`), `includeTrial` (opcionales) | `200` planes ordenados por precio con sus límites | TS07, US31 |
| Plans | Consultar un plan (público) | GET | `/api/v1/plans/{plan}` | Path: `plan` | `200` plan · `400` código de plan inexistente | TS07 |
| Incidents | Consultar el historial de estados de una incidencia | GET | `/api/v1/incidents/{incidentId}/history` | Path: `incidentId` | `200` cambios de estado con su fecha y detalle · `404` | US37 |

**Evidencia de ejecución en Swagger UI**

Las siguientes capturas muestran la documentación publicada y la ejecución de los endpoints principales del Sprint con una cuenta de prueba.

![Swagger UI de la versión v1.5.0](../images/sprint3/swagger-overview.png)

*Figura 4.32.* Swagger UI del RESTful API en la versión v1.5.0, con los grupos de endpoints del Sprint 3.

![Ejecución del panel de monitoreo en Swagger UI](../images/sprint3/swagger-dashboard.png)

*Figura 4.33.* Respuesta de `GET /api/v1/monitoring/dashboard` con el consumo, el caudal, la presión y el estado de los dispositivos.

![Ejecución del reporte del periodo en Swagger UI](../images/sprint3/swagger-report.png)

*Figura 4.34.* Respuesta de `GET /api/v1/consumption/reports/period` con el consumo por Water Point, el costo estimado y las recomendaciones de ahorro.

![Ejecución del detalle de un tanque en Swagger UI](../images/sprint3/swagger-tank.png)

*Figura 4.35.* Respuesta de `GET /api/v1/tanks/{tankId}` con el nivel actual y la predicción de reabastecimiento.

![Historial de lecturas en Swagger UI](../images/sprint3/swagger-readings.png)

*Figura 4.36.* Respuesta de `GET /api/v1/consumption-readings` con las lecturas del periodo, su caudal y su presión.

![Registro de una lectura en Swagger UI](../images/sprint3/swagger-reading-post.png)

*Figura 4.37.* Registro de una lectura con `POST /api/v1/consumption-readings` y su respuesta 201.

![Activación del modo demostración en Swagger UI](../images/sprint3/swagger-simulation.png)

*Figura 4.38.* Respuesta de `PUT /api/v1/devices/{id}/simulation` con el escenario `LEAK` activado.

![Sesión del miembro sobre la cuenta compartida en Swagger UI](../images/sprint3/swagger-session.png)

*Figura 4.39.* Respuesta de `POST /api/v1/accounts/{accountId}/sessions` con el token y el permiso del miembro.

![Ejemplo de error documentado en Swagger UI](../images/sprint3/swagger-error-example.png)

*Figura 4.40.* Ejemplo de respuesta de error en formato Problem Details documentado para una operación.

**Commits relacionados con la documentación de servicios**

| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|---|---|---|---|---|
| qlic-backend-api | `feature/water-points` | `8db62c0` | feat(monitoring): add locations and Water Points catalog with plan limit (US13) | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `4a6e8e9` | feat(monitoring): add monitoring dashboard with flow, pressure and device status | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `3f721f4` | feat(consumption): add period report, comparison, cost, recommendations, sharing and goals (US21-US23, US25-US27) | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `43916cf` | feat(monitoring): add water tanks with level, low level alert and replenishment prediction (US28-US30) | 2026-11-24 |
| qlic-backend-api | `feature/water-points` | `ee5381d` | feat(notifications): send push notifications with Firebase Cloud Messaging (TS06) | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `66cce63` | feat(subscriptions): add public plan catalog with prices and limits (TS07) | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `caa8f63` | feat(monitoring): update device name and Water Point with PUT /devices/{id} (TS02) | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `372b63d` | feat(support): record and expose the status history of incidents (US37) | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `3df534e` | feat(monitoring): support offline dashboard copy with ETag and Last-Modified (US14) | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `44154d1` | docs(api): add field examples and Problem Details error responses to the OpenAPI document | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `75f17d3` | docs(api): describe every operation with its rules, parameters and responses | 2026-11-25 |
| qlic-backend-api | `feature/api-completion` | `b73fedf` | test(api): verify operation descriptions and request and error examples | 2026-11-25 |
| qlic-backend-api | `feature/sprint3-experience` | `60b1b87` | feat(alerting): evaluate every registered reading for leaks automatically | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `17c9c48` | feat(monitoring): add meter simulator and push when a device goes offline | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `ebee47d` | feat(iam): open sessions over shared accounts for the member app | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `ec97b35` | docs(api): document the 201 responses of the creation endpoints | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `c21b02f` | fix(api): answer 401 and the repeated trial in Problem Details format | 2026-11-26 |
| qlic-backend-api | `feature/sprint3-experience` | `ddbba99` | docs: add the integration guide for the mobile applications | 2026-11-26 |

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

En el Sprint 3 el RESTful API se publicó mediante releases de GitFlow. Cada release se integró en `main` con un merge `--no-ff` y su tag de versión, y Render la desplegó automáticamente sobre el mismo servicio y la misma base PostgreSQL del Sprint 2 (sección 4.2.2.8). Hibernate actualizó el esquema de la base al iniciar cada versión, creando las tablas nuevas sin perder los datos existentes. La versión publicada se verifica en el campo `info.version` de la especificación OpenAPI y en el título de Swagger UI.

*Releases del RESTful API publicadas en el Sprint 3.*

| Versión | Fecha | Tipo | Contenido |
|---|---|---|---|
| v1.1.0 | 2026-11-24 | Release | Publicación en producción de los endpoints del Sprint 2: gestión de la cuenta, soporte, consumo fuera de horario y Blueprint de Render. |
| v1.2.0 | 2026-11-24 | Release | La cuenta se obtiene del token en dispositivos, alertas y suscripciones, con verificación de pertenencia y pruebas de aislamiento entre cuentas. |
| v1.2.1 | 2026-11-24 | Hotfix | Versión del API actualizada en la configuración y en Swagger UI. |
| v1.3.0 | 2026-11-25 | Release | Locales y Water Points, panel de monitoreo con caudal y presión, reportes de consumo, tanques y notificaciones push. |
| v1.3.1 | 2026-11-25 | Hotfix | Versión actualizada y limpieza del repositorio. |
| v1.4.0 | 2026-11-25 | Release | Catálogo público de planes, actualización de dispositivos, historial de incidencias, panel sin conexión con `ETag` y documentación completa de las 82 operaciones. |
| v1.5.0 | 2026-11-27 | Release | Detección automática de fugas en cada lectura, modo demostración de los medidores, aviso de medidor desconectado, sesión del miembro sobre la cuenta compartida, errores 401 en Problem Details, zona horaria de Lima, acceptance tests con Cucumber y guía de integración móvil. |

Los pasos de cada release fueron los siguientes:

1. Se integró la rama `feature/*` en `develop` con un merge `--no-ff`, después de ejecutar `gradlew clean build` con todas las pruebas aprobadas.
2. Se creó la rama `release/vX.Y.Z` desde `develop` y se actualizó la versión en `build.gradle.kts` y en la configuración de OpenAPI.
3. Se integró la release en `main` con un merge `--no-ff`, se creó el tag anotado `vX.Y.Z` y se subieron `main` y el tag.
4. Render detectó el cambio en `main`, construyó la imagen Docker y reemplazó el servicio sin interrumpir la base de datos.
5. Se integró la release de vuelta en `develop` y se eliminó la rama `release/*`.
6. Se verificó en `/v3/api-docs` la versión publicada y la presencia de los endpoints nuevos.

Para las notificaciones push, el servicio lee la clave de la cuenta de servicio de Firebase desde la variable de entorno `FIREBASE_CREDENTIALS_BASE64` (codificada en base64), definida en Render y nunca guardada en el repositorio. Si la variable no está configurada, el API continúa funcionando y registra los envíos con el estado `DISABLED`.

La v1.5.0 incorporó tareas programadas y una zona horaria explícita. Sus valores por defecto ya son los adecuados para producción, por lo que no fue necesario definirlas en Render; se documentan porque permiten ajustar el comportamiento sin cambiar el código.

*Tabla 4.21. Variables de entorno incorporadas en la v1.5.0.*

| Variable | Valor por defecto | Efecto |
|---|---|---|
| `QLIC_TIMEZONE` | `America/Lima` | Zona horaria de las fechas sin desfase y del "hoy" del panel y de los reportes. |
| `QLIC_SCHEDULING_ENABLED` | `true` | Activa el simulador de medidores y la revisión de conexión de los dispositivos. |
| `QLIC_SIMULATOR_INTERVAL_MS` | `120000` | Intervalo entre lecturas simuladas (2 minutos). |
| `QLIC_CONNECTIVITY_CHECK_INTERVAL_MS` | `300000` | Intervalo de la revisión de dispositivos desconectados (5 minutos). |

Al iniciar, la v1.5.0 elimina la restricción `CHECK` que Hibernate había creado en PostgreSQL para la categoría de las notificaciones, porque `ddl-auto=update` no actualiza esas restricciones y rechazaría la nueva categoría `DEVICE_OFFLINE`.

![Releases y tags del RESTful API en GitHub](../images/sprint3/github-tags.png)

*Figura 4.41.* Tags de versión del repositorio `qlic-backend-api`.

![ultimo-deploy-render.png](../images/sprint3/ultimo-deploy-render.png)

*Figura 4.42.* Historial de despliegues del servicio `qlic-backend-api` en Render con la versión v1.5.0.

![Versión publicada en Swagger UI](../images/sprint3/swagger-version.png)

*Figura 4.43.* Swagger UI mostrando la versión v1.5.0 del RESTful API.

![Instalación de Qlic desde Firebase App Distribution](../images/sprint3/firebase-app-distribution-installation.jpeg)

*Figura 4.44.* Instalación de la aplicación Android Qlic distribuida mediante Firebase App Distribution en un dispositivo físico.

#### 4.2.3.9. Team Collaboration Insights during Sprint

Durante el Sprint 3 el equipo trabajó en paralelo sobre cinco repositorios, coordinado mediante Trello y WhatsApp. A diferencia del Sprint 2, las aplicaciones Android y Flutter integraron su trabajo en la rama `develop`, y el RESTful API publicó cada incremento como release o hotfix siguiendo GitFlow (v1.1.0 a v1.5.0). Así, las aplicaciones consumieron siempre una versión estable desplegada en Render. Igual que en 4.2.3.4, el conteo abarca del 13 de noviembre al 1 de diciembre de 2026 y coincide con el periodo de las capturas de GitHub Insights.

*Tabla 4.22. Commits por integrante y repositorio en el Sprint 3 (13 de noviembre al 1 de diciembre de 2026, sin commits de merge).*

| Integrante | qlic-backend-api | qlic-fronted-kotlin | qlic-fronted-flutter | qlic-landing-page | Informe | Total |
|---|---:|---:|---:|---:|---:|---:|
| Avila Palacios, Aaron Alexander | 0 | 14 | 0 | 10 | 7 | 31 |
| Briceño Llanos, Ayrton Omar | 1 | 0 | 0 | 0 | 5 | 6 |
| Conde Huashuayo, Sebasthian Alex | 0 | 0 | 28 | 0 | 0 | 28 |
| Condori Lozano, Alessandro Ramiro | 39 | 0 | 0 | 0 | 18 | 57 |
| **Total** | **40** | **14** | **28** | **10** | **30** | **122** |

![GitHub Insights del RESTful API en el Sprint 3](../images/sprint3/insights-backend.png)

*Figura 4.45.* Contribuciones al repositorio `qlic-backend-api` durante el Sprint 3.

![GitHub Insights de la aplicación Android en el Sprint 3](../images/sprint3/insights-kotlin.png)

*Figura 4.46.* Contribuciones al repositorio `qlic-fronted-kotlin` durante el Sprint 3.

![GitHub Insights de la aplicación Flutter en el Sprint 3](../images/sprint3/insights-flutter.png)

*Figura 4.47.* Contribuciones al repositorio `qlic-fronted-flutter` durante el Sprint 3.

![GitHub Insights del Landing Page en el Sprint 3](../images/sprint3/insights-landing.png)

*Figura 4.48.* Contribuciones al repositorio `qlic-landing-page` durante el Sprint 3.

![GitHub Insights del informe en el Sprint 3](../images/sprint3/insights-report.png)

*Figura 4.49.* Contribuciones al repositorio del informe durante el Sprint 3.

**Interpretación.** Cada producto mantuvo un responsable principal. Alessandro completó los bounded contexts restantes del RESTful API, sus releases y la mayor parte de la documentación técnica del informe. Aaron integró el API en la aplicación Android, alineó sus sesiones con los roles del API y renovó el Landing Page con el video About-the-Product. Sebasthian amplió la aplicación Flutter con el registro de dispositivos, la atención de alertas, los reportes y los términos y condiciones. Ayrton incorporó los escenarios Gherkin con sus step definitions al RESTful API y documentó el Sprint Planning, la matriz de responsabilidades y la validación con el segmento de hogares. El número de commits del API es mayor porque cada funcionalidad se registró en un commit de implementación y otro de pruebas, y cada versión en un commit de release. Las gráficas muestran que la actividad se concentró en la semana del Sprint (24 al 30 de noviembre), con un primer bloque de trabajo en la aplicación Flutter durante la semana del 16 de noviembre. Como oportunidad de mejora, el equipo identificó que distribuir la integración de las aplicaciones a lo largo del Sprint, en lugar de concentrarla en los últimos días, habría dejado más tiempo para las sesiones de validación con usuarios.

### 4.3. Validation Interviews

En esta sección se registran las sesiones de validación realizadas con representantes de los segmentos objetivo, quienes interactúan con el Landing Page y con la aplicación móvil de Qlic para cumplir los User Goals definidos en el capítulo 3. El propósito es comprobar, con evidencia de uso real, si el producto permite completar las tareas principales sin ayuda y detectar problemas de usabilidad, arquitectura de información y diseño inclusivo antes de la entrega final.

#### 4.3.1. Diseño de Entrevistas

**Objetivo de las sesiones.** Verificar que usuarios de los segmentos PYMES y Hogares pueden completar de forma autónoma los flujos F1, F2 y F3 del prototipo y de la aplicación (crear una cuenta e iniciar sesión, atender una alerta de posible fuga y registrar un dispositivo con código QR), y que entienden la propuesta de valor presentada en el Landing Page.

##### Participantes y muestra

| Segmento | Perfil de participación | Sesiones en esta entrega | Sesiones previstas hasta el TB2 | Modalidad |
|---|---|---:|---:|---|
| **PYMES y comercios locales** | Propietario, administrador o responsable de mantenimiento de una PYME que participa en las decisiones sobre el consumo de agua. | 1 | 3 a 5 | Presencial en el negocio o videollamada, con autorización de grabación. |
| **Hogares y familias** | Persona adulta que paga, revisa o decide sobre el recibo y el mantenimiento del agua del hogar. | 1 | 3 a 5 | Presencial o videollamada, con autorización de grabación. |

Los participantes pueden ser personas que ya intervinieron en las entrevistas de Needfinding, lo que permite contrastar sus necesidades declaradas con su comportamiento frente al producto.

##### Elementos incluidos en la sesión

| Producto | Qué se muestra | Dispositivo |
|---|---|---|
| Landing Page | Versión desplegada, en su vista para navegador móvil y de escritorio. | Computadora o celular del participante. |
| Aplicación móvil | APK instalado y conectado al API desplegado, distribuido mediante Firebase App Distribution. | Celular físico (el del participante o el del equipo). |

##### User Flows incluidos en la validación

| Flujo | User Goal | User Stories | Ruta esperada (happy path) |
|---|---|---|---|
| F1 | Acceder a la aplicación para monitorear el consumo | US05, US06 | Sign in → Create account → aceptar términos → Dashboard |
| F2 | Actuar a tiempo ante una fuga | US15, US16, US20 | Notificación push → Alert detail → marcar la alerta como atendida |
| F3 | Registrar un dispositivo nuevo | US10, US11, US12 | Add device (código QR) → Assign Water Point → Devices |

##### Tareas de la sesión

Las consignas se redactan sin nombrar botones ni pantallas, para observar si el participante encuentra el camino por sí mismo. El escenario se adapta a cada segmento: en PYMES, "administras una lavandería y quieres controlar el agua de tu local"; en Hogares, "eres quien paga el recibo de agua de tu casa".

| Id | Producto | Flujo | Consigna al participante | Criterio de éxito |
|---|---|---|---|---|
| T1 | Landing Page | — (US01, US02) | "Entra a esta página y cuéntame con tus palabras qué hace Qlic y cuál plan elegirías." | Explica correctamente el propósito del servicio e identifica un plan. |
| T2 | Aplicación | F1 | "Crea una cuenta para usar Qlic y entra a la aplicación." | Completa el registro, acepta los términos y llega al Dashboard sin ayuda. |
| T3 | Aplicación | F3 | "Acaban de instalar un sensor nuevo. Regístralo en tu cuenta e indica en qué punto de agua está." | El dispositivo queda vinculado y asignado a un Water Point en menos de 10 minutos y sin ayuda. |
| T4 | Aplicación | F2 | "Te llega esta notificación. Cuéntame qué está pasando y qué harías." | Identifica dónde ocurre el problema, qué tan grave es y la acción recomendada, y marca la alerta como atendida. |

La tarea T3 contrasta directamente la Hipótesis 3 (más del 85 % de los usuarios vincula su dispositivo en menos de 10 minutos sin asistencia técnica). La tarea T4 evalúa la comprensión de la alerta que pidieron los entrevistados en el Needfinding; la hipótesis sobre su atención en 24 horas solo puede comprobarse con uso prolongado y no en una sesión.

##### Qué se mide

| Medida | Cómo se registra |
|---|---|
| Resultado de cada tarea | Completó sin ayuda · Completó con ayuda · No completó. |
| Tiempo por tarea | Cronometrado por el anotador desde que termina la consigna. |
| Errores y dudas | Anotados por el anotador con el minuto del video. |
| Facilidad percibida | Pregunta final de cada tarea: "Del 1 (muy difícil) al 7 (muy fácil), ¿qué tan fácil fue?" |
| Problemas de usabilidad | Se puntúan con la escala de severidad de 1 a 4 del formato de evaluación según heurísticas (4.3.3). |

Los problemas se clasifican según tres grupos de criterios: heurísticas de usabilidad (visibilidad del estado del sistema, consistencia, prevención de errores, control del usuario, ayuda para reconocer errores), arquitectura de información (si el contenido es fácil de encontrar y de usar) y diseño inclusivo (experiencias comparables, texto alternativo, contraste y tamaño de los elementos táctiles).

##### Guion de la sesión (15 a 20 minutos)

1. **Bienvenida y consentimiento (1 min).** Se explica que se prueba el producto y no a la persona, y se pide autorización para grabar.
2. **Contexto (2 min).** "¿Cómo controlas hoy el consumo de agua en tu negocio u hogar?" y "¿Qué usas habitualmente en tu celular?"
3. **Tareas T1 a T4 (10 a 12 min).** La persona piensa en voz alta. El moderador no explica la interfaz; solo interviene si el participante lleva más de dos minutos bloqueado.
4. **Preguntas finales (3 min).**
  - ¿Qué fue lo más difícil o confuso?
  - ¿Qué cambiarías o agregarías?
  - ¿Qué tan clara te resultó la alerta?
  - ¿Usarías Qlic en tu negocio u hogar? ¿Qué te haría dudar?
5. **Cierre (1 min).** Se agradece y se confirma el uso del video.

##### Preparación previa

- El API desplegado debe estar activo y respondiendo antes de empezar.
- El APK debe estar instalado en el celular de la sesión.
- Debe haber un código QR de sensor disponible, impreso o en pantalla, para T3.
- La alerta de fuga de T4 debe haberse generado antes en la cuenta del participante.
- La sesión se graba en video (pantalla del celular y rostro del participante), con un moderador y un anotador.
- Cada video se edita a 3 a 5 minutos por entrevista, con título que indique el nombre del participante, el segmento y la fecha, y se consolida en el archivo `upc-pre-202620-1acc0238-13984-qlic-validation-av2.mp4`.

#### 4.3.2. Registro de Entrevistas

| Campo                         | Registro                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nombre y apellidos            | Diego Alonso Guzman Vera                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Edad                          | 28                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Distrito                      | Villa Maria del Triunfo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Segmento                      | Hogares y familias                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Fecha                         | 16 Noviembre 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Inicio y duración en el video | 00:00 - 02:56                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Enlace del video (OneDrive)   | https://acortar.link/00Av6A                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Captura del video             | ![entrevista validacion1.png](../images/interviews/entrevista%20validacion1.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Resumen                       | El entrevistado, perteneciente al segmento Hogares y familias, indicó que actualmente solo detecta anomalías de consumo al recibir una facturación elevada de Sedapal o al evidenciar humedad en las paredes. Tras revisar la propuesta en el Landing Page, comprendió el propósito del servicio e identificó el plan Hogar Básico como el adecuado para su vivienda. Asimismo, valoró positivamente la simplicidad del registro de sensores mediante código QR, la organización visual del Dashboard y la utilidad de recibir notificaciones push inmediatas con recomendaciones de cierre para actuar a tiempo cuando se encuentra fuera de casa. Calificó la facilidad de uso e intuición de la aplicación con 7/7 y confirmó su disposición a contratar el servicio, señalando como único factor previo a evaluar el costo de instalación del sensor |

| Campo | Registro |
|---|---|
| Nombre y apellidos | Dick Isuiza |
| Edad | 26 |
| Distrito | San Juan de Lurigancho |
| Segmento | Hogares y familias |
| Fecha | 1 de diciembre de 2026 |
| Inicio y duración en el video | 00:00 - DURACION_DEL_VIDEO |
| Enlace del video | https://youtu.be/OZZ3BLNWCSU |
| Captura del video | ![Entrevista de validación con Dick Isuiza](../images/interviews/entrevista-validacion-dick.png) |
| Resumen | El entrevistado, del segmento Hogares y familias, también participó en el Needfinding, lo que permitió contrastar sus necesidades declaradas con su reacción frente a Qlic. Confirmó que controla el agua solo con el monto del recibo y recordó la fuga silenciosa en el tanque del inodoro, que tardó un fin de semana en ubicar. En la consulta del consumo, pidió verlo en la pantalla principal, comparado con meses anteriores y expresado en soles. Frente a la alerta de fuga, valoró que indique el lugar del problema y señaló que, además, debería mostrar desde cuándo se detecta, qué tan urgente es y cuánto dinero se pierde si no se atiende. Destacó la conversión del consumo a dinero para organizar el presupuesto familiar y comprobar si agrupar las lavadas le genera ahorro. Consideró necesario que las alertas también lleguen a su esposa y, al final, lo propuso como mejora, aunque la aplicación ya lo permite mediante la invitación de miembros, por lo que la opción no le resultó visible. Pidió información simple, sin datos técnicos, y un historial del consumo diario y mensual. Afirmó que usaría Qlic en su hogar con un plan básico, y que pasaría al avanzado si muestra el gasto diario; sus dudas son el precio y la precisión de las alertas. |

#### 4.3.3. Evaluaciones según heurísticas

**UX Heuristics & Principles Evaluation**
Usability · Inclusive Design · Information Architecture

| Campo | Detalle |
|---|---|
| **CARRERA** | Ingeniería de Software |
| **CURSO** | 1ACC0238 Aplicaciones para Dispositivos Móviles |
| **NRC** | 13984 |
| **PROFESOR** | Quevedo Velasco, David Gerardo |
| **AUDITOR** | WASD |
| **CLIENTE(S)** |  |

**SITE o APP A EVALUAR:** Qlic – Landing Page y aplicación móvil (Android).


**TAREAS A EVALUAR**

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. T1. Conocer la propuesta de valor y los planes en el Landing Page.
2. T2. Crear una cuenta e iniciar sesión (F1).
3. T3. Registrar un dispositivo con código QR y asignarlo a un Water Point (F3).
4. T4. Atender una alerta de posible fuga (F2).

No están incluidas en esta versión de la evaluación las siguientes tareas: **[AJUSTAR a lo que realmente no se probó, por ejemplo: contratar un plan, compartir el acceso con otro usuario, consultar reportes de consumo, solicitar una visita técnica]**.

**ESCALA DE SEVERIDAD**

| Nivel | Descripción |
|---|---|
| 1 | **Problema superficial:** el usuario lo supera con facilidad y ocurre con muy poca frecuencia. No necesita corregirse salvo que haya tiempo disponible. |
| 2 | **Problema menor:** ocurre con algo más de frecuencia o es un poco más difícil de superar. Se le asigna prioridad baja para el siguiente lanzamiento. |
| 3 | **Problema mayor:** ocurre con frecuencia o los usuarios no logran resolverlo. Es importante corregirlo y se le asigna prioridad alta. |
| 4 | **Problema muy grave:** impide al usuario continuar con el uso de la herramienta. Debe corregirse antes del lanzamiento. |

**TABLA RESUMEN**

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
|---:|---|---:|---|
| 1 |  |  |  |
| 2 | |  |  |
| 3 |  |  |  |

**DESCRIPCIÓN DE PROBLEMAS**

##### PROBLEMA #1: [título corto]

- **Severidad:** 
- **Heurística violada:** 
- **Tarea y participante:** 
- **Problema:** 
- **Captura:** 
- **Recomendación:** 

*(Repetir el bloque por cada problema de la tabla resumen.)*

**Criterios de referencia para clasificar**

| Grupo | Heurísticas y principios considerados |
|---|---|
| Usability | Visibilidad del estado del sistema · Coincidencia con el mundo real · Libertad y control del usuario · Consistencia y estándares · Prevención de errores · Reconocer antes que recordar · Ayuda para reconocer y corregir errores |
| Inclusive Design | Proporciona experiencias comparables · Texto alternativo en imágenes · Contraste y tamaño de los elementos táctiles · Considera distintas situaciones de uso |
| Information Architecture | Is it findable? · Is it usable? · Etiquetas claras (Labelling) · Navegación coherente |

### 4.3.4 Video About-the-Product

El video **About-the-Product** está dirigido tanto a los visitantes del **Landing Page** interesados en comprender el modelo de negocio y la propuesta de valor de **Qlic**, como a los **jefes de hogar y administradores de PYMES** que utilizan nuestras aplicaciones móviles para prevenir fugas y optimizar su consumo hídrico. Manteniendo el tono cercano, confiable y preventivo que caracteriza la identidad de la marca, la pieza audiovisual presenta la problemática del desperdicio silencioso de agua, explica nuestros planes de suscripción (Hogar y PYME) y demuestra el flujo operativo completo de la solución: vinculación de sensores IoT mediante código QR, monitoreo en tiempo real de caudal, presión y nivel de tanques, detección automática de anomalías con notificaciones push inmediatas y recomendaciones accionables para atender alertas. Asimismo, incorpora el testimonio positivo de un usuario participante en nuestras entrevistas de validación, quien destaca la utilidad de recibir alertas tempranas y visualizar el gasto estimado en soles para evitar sobrecostos.

* **Duración total (Timing):** `00:01:10`
* **Enlace en OneDrive (repositorio del docente):** `https://acortar.link/wtBfPE`
* **Enlace en YouTube (incrustado en Landing Page):** `https://www.youtube.com/watch?v=7ZnbcNBncN8`

#### Pauta de secuencias del video

| Tiempo de inicio (`hh:mm:ss`) | Sección / Escena                                | Descripción del contenido                                                                                                                                    |
|:-----------------------------:|:------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------|
|          `00:00:00`           | **Propuesta de valor y problemática**           | Presentación de Qlic, impacto de las fugas internas en hogares y PYMES, y explicación clara del modelo de negocio y planes disponibles.                      |
|          `00:00:15`           | **Onboarding y vinculación de dispositivos**    | Demostración del registro de cuenta, aceptación de términos y escaneo de código QR para vincular sensores IoT a puntos de agua y tanques.                    |
|          `00:00:30`           | **Monitoreo, simulación de fuga y alerta push** | Visualización del dashboard en tiempo real, disparo de flujo anómalo, recepción de notificación push en el móvil y atención de la alerta con guía de cierre. |
|          `00:00:50`           | **Testimonio positivo de validación**           | Intervención de usuario entrevistado destacando la facilidad de uso de la aplicación y el ahorro frente a fugas no detectadas.                               |
|          `00:01:10`           | **Cierre y llamado a la acción**                | Resumen de beneficios clave, invitación a visitar el Landing Page y descarga de la aplicación móvil.                                                         |

*Tabla 4.34. Pauta de secuencias de contenido del video About-the-Product.*

![product-video.png](../images/sprint3/product-video.png)

### 4.3.5 Video About-The-Team

El video **About-The-Team** presenta a los cuatro integrantes de la startup **WASD** (estudiantes de la carrera de Ingeniería de Software) y resume el proceso colaborativo desarrollado a lo largo del ciclo para concebir, diseñar, implementar y validar **Qlic**. La pieza audiovisual combina escenas de sesiones reales de planificación, seguimiento ágil de Sprints en Trello, desarrollo sobre los repositorios en GitHub y testimonios individuales ante cámara, donde cada miembro detalla las actividades ejecutadas, las competencias técnicas adquiridas y el logro del **ABET Student Outcome 7** mediante aprendizaje autónomo y continuo.

* **Enlace en Microsoft Stream:** `https://acortar.link/3gsrgu`

#### Pauta de secuencias del video

| Tiempo de inicio (`hh:mm:ss`) | Sección / Escena                                  | Descripción del contenido                                                                                                                                                                                                         |
|:-----------------------------:|:--------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|          `00:00:00`           | **Introducción y presentación de WASD**           | Apertura con identidad visual de Qlic, voz en off sobre el propósito del equipo y escenas de trabajo colaborativo en Discord, Trello y GitHub.                                                                                    |
|          `00:01:08`           | **Testimonio: Avila Palacios, Aaron Alexander**   | Exposición ante cámara sobre el liderazgo en planificación, diseño e implementación del Landing Page, desarrollo core de la app Android (Kotlin) y configuración de Firebase App Distribution.                                    |
|          `00:02:04`           | **Testimonio: Briceño Llanos, Ayrton Omar**       | Exposición ante cámara sobre el desarrollo de los bounded contexts de monitoreo, alertas y suscripciones en el RESTful API, pantallas de cuenta en Android Kotlin, automatización BDD con Cucumber y logro del Student Outcome 7. |
|          `00:03:13`           | **Testimonio: Condori Lozano, Alessandro Ramiro** | Exposición ante cámara sobre el diseño UI/UX (wireframes, mock-ups y prototipos), desarrollo de la aplicación multiplataforma en Flutter y ejecución de entrevistas de validación con usuarios.                                   |
|          `00:05:54`           | **Testimonio: Conde Huashuayo, Sebasthian Alex**  | Exposición ante cámara sobre la arquitectura del backend, implementación de seguridad JWT e IAM, despliegue continuo en Render con PostgreSQL, documentación OpenAPI/Swagger y consolidación del informe.                         |

*Tabla 4.35. Pauta de secuencias de contenido del video About-The-Team.*

![collage.png](../images/sprint3/collage.png)