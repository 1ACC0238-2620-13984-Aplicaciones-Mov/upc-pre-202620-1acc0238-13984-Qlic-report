# Capítulo V: Conclusiones, Bibliografía y Anexos

## 5.1. Conclusiones

### 5.1.1. Conclusiones y recomendaciones

**Conclusiones**

1. **Sobre el problema.** El Problem Statement planteaba que los responsables de PYMES y hogares de Lima solo advierten un consumo anormal cuando llega el recibo o cuando el daño ya es visible. Qlic responde a ese problema evaluando automáticamente cada lectura del medidor contra el umbral de su Water Point y notificando por push a todas las personas de la cuenta cuando el exceso se sostiene, sin que el usuario tenga que revisar la aplicación. Las sesiones de validación con el segmento de hogares confirmaron el punto de partida del problema: los participantes detectaban las anomalías solo por una facturación elevada o por humedad en las paredes; uno de ellos pagó durante dos meses recibos casi duplicados por una fuga silenciosa en el inodoro que tardó un fin de semana en ubicar. Ambos valoraron recibir la alerta con la ubicación del problema y recomendaciones aunque estuvieran fuera de casa.
2. **Sobre los assumptions de usuario y de negocio.** Se confirmaron los supuestos de que el usuario prefiere un registro simple del dispositivo y una lectura visual del consumo: el primer participante calificó la facilidad de uso con 7 de 7, identificó por sí mismo el plan adecuado para su vivienda en el Landing Page y manifestó su disposición a contratar el servicio; el segundo afirmó que contrataría el plan básico y que pasaría al avanzado si le muestra el gasto diario. Se confirmó también el supuesto de que más de una persona del hogar participa en las decisiones, porque el segundo participante pidió que las alertas lleguen también a su esposa. Aparecieron factores no previstos en los Business Assumptions: el costo de instalación del sensor, el precio del servicio y la precisión percibida de las alertas condicionan la decisión de compra, y deben comunicarse junto con el precio del plan.
3. **Sobre las hipótesis y sus criterios de éxito.** Los criterios de validación de las cinco hipótesis se expresan en métricas de uso posteriores al lanzamiento, como la retención anual, la atención de incidentes en menos de 24 horas, la reducción del consumo a los tres meses o el enlace de dispositivos en menos de 10 minutos. No pueden confirmarse dentro del ciclo académico, pero el producto ya registra buena parte de los datos necesarios para medirlas: cada alerta guarda su momento de detección, su estado y la acción con que se atendió (Hipótesis 2), los reportes comparan el consumo entre periodos (Hipótesis 3), los tanques registran su historial de nivel y la predicción de reabastecimiento (Hipótesis 4), y el registro por QR con asignación al Water Point permite medir el tiempo de instalación (Hipótesis 5).
4. **Sobre el producto implementado.** Al cierre del Sprint 3 el RESTful API cubre todas las historias del Product Backlog que requieren servicios (US05 a US38 y las historias técnicas TS01 a TS07) en siete bounded contexts, con 84 operaciones documentadas en OpenAPI y desplegadas en Render en la versión v1.5.0. Las aplicaciones Android nativa y Flutter consumen el mismo API, y el Landing Page muestra los planes leídos del API y el video About-the-Product.
5. **Sobre la arquitectura.** El diseño con Domain-Driven Design y eventos de dominio permitió agregar capacidades transversales sin modificar los contextos existentes: la detección automática de fugas, el aviso de medidor desconectado y las notificaciones push se incorporaron como reacciones a eventos publicados por Device Monitoring y Alerting. La cuenta tomada del token y los permisos `OWNER`, `OPERATOR` y `VIEWER` resolvieron el acceso compartido entre los miembros de un hogar o de un negocio.
6. **Sobre la calidad.** La suite de pruebas unitarias, de integración y de aceptación en Gherkin, ejecutada con Cucumber en cada build, permitió publicar cinco releases del API en el Sprint 3 sin romper las funcionalidades de los Sprints anteriores. El modo demostración de los medidores hizo posible validar el flujo completo de detección, notificación y atención de una fuga sin hardware físico.
7. **Sobre el proceso.** Scrum con tres Sprints, GitFlow, Conventional Commits y el tablero de Trello dieron trazabilidad entre las historias, las tareas, los commits y las releases. La principal dificultad fue la concentración de la integración de las aplicaciones en los últimos días de cada Sprint, que redujo el tiempo disponible para las sesiones de validación.

**Recomendaciones**

1. Completar la validación con al menos tres participantes por segmento, con prioridad en PYMES y comercios locales, y contrastar sus resultados con los User Personas y los Journey Maps del segmento.
2. Comunicar en el Landing Page y en los planes el costo de instalación del sensor, o evaluar incluirlo en el plan, porque junto con el precio del servicio fue lo que más condicionó la intención de compra.
3. Atender los hallazgos de la evaluación heurística (4.3.3): mostrar el gasto en soles en el panel principal, hacer visible desde la alerta la opción de compartirla con otra persona del hogar y simplificar los datos técnicos del panel en el plan Hogar.
4. Realizar un piloto con medidores físicos en un hogar y en una PYME para medir los criterios de éxito de las hipótesis con datos reales de uso. Para la Hipótesis 2, registrar además el momento en que se atiende cada alerta, de modo que el tiempo entre la detección y la atención se calcule directamente.
5. Distribuir la integración de las aplicaciones a lo largo de cada Sprint e integrar con mayor frecuencia los archivos compartidos del informe, para evitar acumular el trabajo al cierre de las entregas.
6. Antes de un lanzamiento comercial, incorporar al API límites de solicitudes por usuario, monitoreo de errores en producción y un plan del servicio de hosting que no suspenda el servidor por inactividad.

### 5.1.2. Video App Validation

En esta sección se documenta la evaluación de la aplicación móvil de Qlic mediante pruebas con usuarios de los segmentos objetivo. La aplicación Android se distribuye a los participantes con **Firebase App Distribution**, lo que permite instalar la versión de prueba en el celular de cada participante sin publicarla en Google Play y recoger su retroalimentación antes del lanzamiento. Las sesiones siguen el diseño de la sección 4.3.1 (tareas T1 a T4 sobre los flujos F1, F2 y F3) y los problemas encontrados se clasifican con el formato de evaluación según heurísticas de la sección 4.3.3.

| Campo | Registro |
|---|---|
| Videos | Un video por sesión, registrados en 4.3.2. Registro de Entrevistas |
| Distribución de la aplicación | Firebase App Distribution (APK de release de la aplicación Android) |
| Participantes | 2 del segmento Hogares y familias: Diego Alonso Guzmán Vera y Dick Isuiza. Las sesiones del segmento PYMES y comercios locales quedan pendientes. |
| Duración | 02:56 (Diego Alonso Guzmán Vera) y 09:40 (Dick Isuiza) |
| Enlaces | Diego Alonso Guzmán Vera: https://acortar.link/00Av6A · Dick Isuiza: https://youtu.be/OZZ3BLNWCSU |

![Cuadro de la sesión de validación con Dick Isuiza](../images/interviews/entrevista-validacion-dick.png)

*Figura 5.1.* Cuadro de la sesión de validación con Dick Isuiza.

**Resumen de la validación.** Los dos participantes del segmento de hogares comprendieron la propuesta de Qlic desde el Landing Page, identificaron un plan adecuado para su vivienda y confirmaron que solo advertían las fugas por el recibo o por daños visibles. Valoraron el registro del sensor por código QR, la organización del Dashboard y, sobre todo, la alerta de fuga con la ubicación del problema, su urgencia y la recomendación para actuar; el primer participante calificó la facilidad de uso con 7 de 7. Los principales hallazgos fueron que la opción de compartir las alertas con otra persona del hogar no resultó visible, que el gasto en soles no aparece en el panel principal, que el panel muestra datos técnicos innecesarios para un hogar y que el costo de instalación no se informa en los planes. Estos hallazgos se detallan con su severidad y su recomendación en 4.3.3 y orientan las recomendaciones de 5.1.1.

### 5.1.3. Video About-the-Product

El video **About-the-Product** está dirigido tanto a los visitantes del **Landing Page** interesados en comprender el modelo de negocio y la propuesta de valor de **Qlic**, como a los **jefes de hogar y administradores de PYMES** que utilizan nuestras aplicaciones móviles para prevenir fugas y optimizar su consumo hídrico. Manteniendo el tono cercano, confiable y preventivo que caracteriza la identidad de la marca, la pieza audiovisual presenta la problemática del desperdicio silencioso de agua, explica nuestros planes de suscripción (Hogar y PYME) y demuestra el flujo operativo completo de la solución: vinculación de sensores IoT mediante código QR, monitoreo en tiempo real de caudal, presión y nivel de tanques, detección automática de anomalías con notificaciones push inmediatas y recomendaciones accionables para atender alertas. Asimismo, incorpora el testimonio positivo de un usuario participante en nuestras entrevistas de validación, quien destaca la utilidad de recibir alertas tempranas y visualizar el gasto estimado en soles para evitar sobrecostos.

*Pauta de secuencias de contenido.*

| Inicio (hh:mm:ss) | Sección | Contenido |
|---|---|---|
| `00:00:00` | **Propuesta de valor y problemática** | Presentación de Qlic, impacto de las fugas internas en hogares y PYMES, y explicación clara del modelo de negocio y planes disponibles. |
| `00:00:15` | **Onboarding y vinculación de dispositivos** | Demostración del registro de cuenta, aceptación de términos y escaneo de código QR para vincular sensores IoT a puntos de agua y tanques. |
| `00:00:30` | **Monitoreo, simulación de fuga y alerta push** | Visualización del dashboard en tiempo real, disparo de flujo anómalo, recepción de notificación push en el móvil y atención de la alerta con guía de cierre. |
| `00:00:50` | **Testimonio positivo de validación** | Intervención de usuario entrevistado destacando la facilidad de uso de la aplicación y el ahorro frente a fugas no detectadas. |
| `00:01:10` | **Cierre y llamado a la acción** | Resumen de beneficios clave, invitación a visitar el Landing Page y descarga de la aplicación móvil. |

| Campo | Registro |
|---|---|
| Archivo | `upc-pre-202620-1acc0238-13984-wasd-abouttheproduct-tb2.mp4` |
| Duración | 01:10 |
| Enlace (OneDrive) | https://acortar.link/wtBfPE |
| Enlace (YouTube, incrustado en el Landing Page) | https://www.youtube.com/watch?v=7ZnbcNBncN8 |

![Cuadro del video About-the-Product](../images/sprint3/product-video.png)

*Figura 5.2.* Cuadro representativo del video About-the-Product.

### 5.1.4. Video About-the-Team

El video **About-the-Team** presenta a los cuatro integrantes de la startup **WASD** (estudiantes de la carrera de Ingeniería de Software) y resume el proceso colaborativo desarrollado a lo largo del ciclo para concebir, diseñar, implementar y validar **Qlic**. La pieza audiovisual combina escenas de sesiones reales de planificación, seguimiento ágil de Sprints en Trello, desarrollo sobre los repositorios en GitHub y testimonios individuales ante cámara, donde cada miembro detalla las actividades ejecutadas, las competencias técnicas adquiridas y el logro del **ABET Student Outcome 7** mediante aprendizaje autónomo y continuo.

*Pauta de secuencias de contenido.*

| Inicio (hh:mm:ss) | Sección | Contenido |
|---|---|---|
| `00:00:00` | **Introducción y presentación de WASD** | Apertura con identidad visual de Qlic, voz en off sobre el propósito del equipo y escenas de trabajo colaborativo en Discord, Trello y GitHub. |
| `00:01:08` | **Testimonio: Avila Palacios, Aaron Alexander** | Exposición ante cámara sobre el liderazgo en planificación, diseño e implementación del Landing Page, desarrollo core de la app Android (Kotlin) y configuración de Firebase App Distribution. |
| `00:02:04` | **Testimonio: Briceño Llanos, Ayrton Omar** | Exposición ante cámara sobre el desarrollo de los bounded contexts de monitoreo, alertas y suscripciones en el RESTful API, pantallas de cuenta en Android Kotlin, automatización BDD con Cucumber y logro del Student Outcome 7. |
| `00:03:13` | **Testimonio: Condori Lozano, Alessandro Ramiro** | Exposición ante cámara sobre la arquitectura del backend, implementación de seguridad JWT e IAM, despliegue continuo en Render con PostgreSQL, documentación OpenAPI/Swagger y consolidación del informe. |
| `00:05:54` | **Testimonio: Conde Huashuayo, Sebasthian Alex** | Exposición ante cámara sobre el diseño UI/UX (wireframes, mock-ups y prototipos), desarrollo de la aplicación multiplataforma en Flutter y ejecución de entrevistas de validación con usuarios. |

| Campo | Registro |
|---|---|
| Archivo | `upc-pre-202620-1acc0238-13984-wasd-abouttheteam-tb2.mp4` |
| Enlace (Microsoft Stream) | https://acortar.link/3gsrgu |

![Cuadro del video About-the-Team](../images/sprint3/collage.png)

*Figura 5.3.* Cuadro representativo del video About-the-Team.

<div style="page-break-before: always;"></div>

## 5.2. Glosario

En esta sección se definen los términos clave del informe, agrupados por ámbito, para que lectores técnicos y no técnicos compartan el mismo significado. Los términos del dominio de Qlic se detallan con mayor amplitud en el Ubiquitous Language de la sección 2.3.6.

*Dominio del negocio*

| Término | Definición |
|---|---|
| Alerta de fuga | Aviso que Qlic emite cuando el caudal de un Water Point supera su umbral de forma sostenida, con su urgencia, el volumen y el costo estimados y la acción recomendada. |
| Caudal | Volumen de agua que circula por un punto en un intervalo de tiempo, expresado en litros por minuto. |
| Línea base | Consumo habitual de un Water Point, a partir del cual se calcula el umbral automático de las alertas. |
| Medidor inteligente (dispositivo IoT) | Sensor que mide el consumo, el caudal y la presión de un punto de la red de agua y envía sus lecturas a Qlic por internet. |
| Presión | Fuerza del agua en la tubería, expresada en bar. |
| PYME | Pequeña y mediana empresa; en Qlic, negocios como restaurantes, lavanderías o talleres que dependen del agua para operar. |
| Tanque | Depósito de agua del inmueble cuyo nivel Qlic monitorea para avisar cuando baja del nivel crítico y predecir cuándo se agotará. |
| Umbral de consumo | Límite de litros por hora a partir del cual el consumo de un Water Point se considera anómalo; puede definirlo el suscriptor o calcularlo el sistema. |
| Water Point (punto de agua) | Lugar del inmueble donde se mide el consumo, como la cocina, un baño, el jardín o la línea principal. |

*Experiencia de usuario y Lean UX*

| Término | Definición |
|---|---|
| Evaluación heurística | Revisión de una interfaz con base en principios reconocidos de usabilidad, arquitectura de información y diseño inclusivo, que clasifica cada problema según su severidad. |
| Hypothesis Statement | Enunciado verificable que relaciona una funcionalidad con el resultado que se espera lograr en un segmento, y el criterio con el que se confirmará. |
| Lean UX | Enfoque de diseño que formula supuestos e hipótesis y los valida con usuarios en ciclos cortos, en lugar de producir documentación extensa. |
| Needfinding | Proceso de descubrir las necesidades reales de los usuarios a partir de entrevistas y observación. |
| User Flow | Secuencia de pantallas y acciones que sigue un usuario para cumplir un objetivo en la aplicación. |
| User Persona | Arquetipo de usuario construido a partir de las entrevistas, que representa los objetivos, frustraciones y hábitos de un segmento. |
| Wireframe, mock-up y prototipo | Representaciones de una interfaz con fidelidad creciente: estructura sin estilo visual, diseño visual estático y simulación navegable. |

*Ingeniería de software y Domain-Driven Design*

| Término | Definición |
|---|---|
| Aggregate | Conjunto de objetos de dominio que se modifica como una unidad y protege sus reglas de negocio. |
| Anti-Corruption Layer (ACL) | Capa que traduce la información de un bounded context al modelo de otro, para que no dependan de sus modelos internos. |
| Bounded Context | Límite dentro del cual un modelo de dominio y su lenguaje tienen un significado único; en Qlic, por ejemplo, Alerting o Subscriptions. |
| C4 Model | Notación para representar la arquitectura de software en cuatro niveles: contexto, contenedores, componentes y código. |
| Domain-Driven Design (DDD) | Enfoque de diseño de software que organiza el código alrededor del dominio del negocio y de su lenguaje. |
| EventStorming | Técnica colaborativa para descubrir el dominio a partir de los eventos que ocurren en él. |
| Ubiquitous Language | Lenguaje común entre el equipo y el negocio que se usa igual en las conversaciones, en los documentos y en el código. |

*Desarrollo, pruebas y despliegue*

| Término | Definición |
|---|---|
| APK | Archivo de instalación de una aplicación Android. |
| Conventional Commits | Convención para redactar los mensajes de commit con un tipo y un alcance, por ejemplo `feat(alerting): ...`. |
| Endpoint | Dirección de un RESTful API que, combinada con un método HTTP, expone una operación del servicio. |
| ETag | Identificador de la versión de una respuesta HTTP que permite a la aplicación saber si la copia que guardó sigue vigente. |
| Firebase App Distribution | Servicio de Google para distribuir versiones de prueba de una aplicación a un grupo de testers. |
| Firebase Cloud Messaging (FCM) | Servicio de Google para enviar notificaciones push a los dispositivos móviles. |
| Flutter | Framework de Google para crear aplicaciones multiplataforma desde un solo código en Dart. |
| Gherkin | Lenguaje para describir escenarios de aceptación con la estructura Dado / Cuando / Entonces, usado en archivos `.feature`. |
| GitFlow | Modelo de ramas de Git con `main`, `develop`, `feature/*`, `release/*` y `hotfix/*`. |
| Jetpack Compose | Kit de herramientas de Android para construir interfaces de forma declarativa con Kotlin. |
| JWT (JSON Web Token) | Token firmado que identifica al usuario de la sesión y la cuenta en la que trabaja, enviado en cada solicitud al API. |
| Material Design 3 | Sistema de diseño de Google que define componentes, colores, tipografía y comportamiento de las interfaces. |
| OpenAPI / Swagger UI | Especificación estándar para describir un RESTful API y la interfaz web que permite probar sus endpoints. |
| Problem Details | Formato estándar (RFC 9457) para las respuestas de error de un API, con su título, estado, detalle y código. |
| Render | Plataforma en la nube donde se despliegan el RESTful API y su base de datos PostgreSQL. |
| RESTful API | Servicio web que expone recursos mediante URLs y métodos HTTP siguiendo los principios REST. |
| Spring Boot | Framework para construir servicios web en la JVM; en Qlic se usa con Kotlin. |

*Gestión ágil*

| Término | Definición |
|---|---|
| LACX (Leadership-and-Collaboration Matrix) | Matriz que indica, por Sprint, qué integrante lidera y quiénes colaboran en cada aspecto del trabajo. |
| Product Backlog | Lista priorizada de todas las historias que forman el producto. |
| Sprint | Periodo de trabajo con un objetivo definido al final del cual se entrega un incremento del producto. |
| Story Point | Unidad relativa con la que el equipo estima el esfuerzo de una historia. |
| User Story, Technical Story y Spike | Requisito expresado desde el usuario, requisito técnico expresado desde el desarrollador e investigación acotada para reducir una incertidumbre técnica. |
| Velocity | Cantidad de Story Points que el equipo completa en un Sprint. |

<div style="page-break-before: always;"></div>

## 5.3. Bibliografía

Badger Meter. (s. f.). *Smart water solutions and BEACON Software as a Service (SaaS)*. Recuperado el 15 de septiembre de 2026, de https://www.badgermeter.com/

Banco Interamericano de Desarrollo [BID]. (2023). *Agua y saneamiento en América Latina y el Caribe: Eficiencia hídrica y reducción de agua no facturada*. Publicaciones BID. https://publications.iadb.org/

Docker Inc. (2026). *Multi-stage builds in Docker Documentation*. https://docs.docker.com/build/building/multi-stage/

Itron. (s. f.). *Smart water metering and leak detection analytics*. Recuperado el 15 de septiembre de 2026, de https://www.itron.com/

JetBrains. (2026). *Kotlin server-side development with Spring Boot*. Kotlin Documentation. https://kotlinlang.org/docs/jvm-get-started-spring-boot.html

Ministerio de Vivienda, Construcción y Saneamiento [MVCS]. (2024). *Plan Nacional de Saneamiento y brechas de infraestructura hídrica en el Perú*. Gobierno del Perú. https://www.gob.pe/vivienda

OpenAPI Initiative. (2026). *OpenAPI Specification v3.1.0*. Linux Foundation. https://spec.openapis.org/oas/latest.html

OptiRTC. (s. f.). *Continuous monitoring and adaptive control (CMAC) for water infrastructure*. Recuperado el 15 de septiembre de 2026, de https://optirtc.com/

PostgreSQL Global Development Group. (2026). *PostgreSQL 16/17 Official Documentation*. https://www.postgresql.org/docs/

SmartBear Software. (2026). *SpringDoc OpenAPI 3 and Swagger UI Documentation*. https://springdoc.org/

Superintendencia Nacional de Servicios de Saneamiento [SUNASS]. (2025). *Informe de benchmarking regulatorio de las empresas prestadoras de servicios de saneamiento (EPS)*. SUNASS. https://www.gob.pe/sunass

VMware. (2026). *Spring Boot Reference Documentation*. Spring IO. https://docs.spring.io/spring-boot/index.html

Wint Water Intelligence. (s. f.). *AI-powered water management and commercial leak mitigation*. Recuperado el 15 de septiembre de 2026, de https://wint.ai/

### 5.3.1. Dominio de negocio y competidores

Badger Meter. (s. f.). *BlueEdge Suite of Scalable Solutions*. https://www.badgermeter.com/blueedge/

Banco Interamericano de Desarrollo. (2025). *Peril and promise: Tackling climate change in Latin America and the Caribbean*. https://publications.iadb.org/publications/english/document/Peril-and-Promise-Tackling-Climate-Change-in-Latin-America-and-the-Caribbean.pdf

Itron. (s. f.). *Smart Water Solutions*. https://emea.itron.com/categories/smart-water-solutions

Ministerio de Vivienda, Construcción y Saneamiento. (2024). *¡Cifra histórica! Casi 600 mil peruanos accedieron al servicio de agua potable durante el último año con obras del MVCS*. https://www.gob.pe/institucion/vivienda/noticias/954978-cifra-historica-casi-600-mil-peruanos-accedieron-al-servicio-de-agua-potable-durante-el-ultimo-ano-con-obras-del-mvcs

Opti. (s. f.). *The Opti Solution*. https://www.optirtc.com/solution

Superintendencia Nacional de Servicios de Saneamiento. (2023). *El buen dato Sunass: El impacto del agua potable y saneamiento en la calidad de vida*. https://www.gob.pe/institucion/sunass/colecciones/47085-el-buen-dato-sunass

Superintendencia Nacional de Servicios de Saneamiento. (2025). *Agua no facturada en el Perú: Un desafío de gestión para las empresas prestadoras de servicios de agua potable*. https://cdn.www.gob.pe/uploads/document/file/8960946/7375591-agua-no-facturada-en-el-peru-un-desafio-de-gestion-para-las-empresas-prestadoras-de-servicios-de-agua-potable.pdf

U.S. Environmental Protection Agency. (2024). *The WaterSense current: Winter 2024*. https://www.epa.gov/watersense/watersense-current-winter-2024

Zipdo. (2025). *Water crisis statistics*. https://zipdo.co/water-crisis-statistics/

Wint. (s. f.). *Commercial Water Management & Leak Prevention Solutions*. https://wint.ai/

### 5.3.2. Métodos y técnicas de ingeniería de software

Colegio de Ingenieros del Perú. (2018). *Código de ética del Colegio de Ingenieros del Perú*. https://www.cip.org.pe/publicaciones/reglamentosCNCD2018/codigo_de_etica_del_cip.pdf

Congreso de la República del Perú. (2011). *Ley N.° 29733, Ley de Protección de Datos Personales*. https://www.gob.pe/institucion/congreso-de-la-republica/normas-legales/243470-29733

Conventional Commits. (s. f.). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org/en/v1.0.0/

Cucumber. (s. f.). *Gherkin reference*. https://cucumber.io/docs/gherkin/reference/

Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/

Fielding, R., Nottingham, M., & Reschke, J. (Eds.). (2022). *HTTP semantics* (RFC 9110). RFC Editor. https://doi.org/10.17487/RFC9110

Gotterbarn, D., Miller, K., & Rogerson, S. (1999). Software engineering code of ethics is approved. *Communications of the ACM, 42*(10), 102–107. https://cacm.acm.org/magazines/1999/10/7800-software-engineering-code-of-ethics-is-approved/fulltext

Gothelf, J. (s. f.). *Lean UX Canvas*. https://jeffgothelf.com/blog/leanuxcanvas/

Gothelf, J., & Seiden, J. (2021). *Lean UX: Creating great products with agile teams* (3.ª ed.). O'Reilly Media.

Institute of Electrical and Electronics Engineers. (2012). *IEEE standard for configuration management in systems and software engineering* (IEEE Std 828-2012). https://doi.org/10.1109/IEEESTD.2012.6170935

Jones, M., Bradley, J., & Sakimura, N. (2015). *JSON Web Token (JWT)* (RFC 7519). RFC Editor. https://doi.org/10.17487/RFC7519

Jones, M., & Hardt, D. (2012). *The OAuth 2.0 authorization framework: Bearer token usage* (RFC 6750). RFC Editor. https://doi.org/10.17487/RFC6750

Laubheimer, P. (2016, 27 de noviembre). *Wireflows: A UX deliverable for workflows and apps*. Nielsen Norman Group. https://www.nngroup.com/articles/wireflows/

Nottingham, M., Wilde, E., & Dalal, S. (2023). *Problem details for HTTP APIs* (RFC 9457). RFC Editor. https://doi.org/10.17487/RFC9457

OpenAPI Initiative. (2021). *OpenAPI Specification v3.1.0*. https://spec.openapis.org/oas/v3.1.0

Preston-Werner, T. (s. f.). *Semantic Versioning 2.0.0*. https://semver.org/spec/v2.0.0.html

Sommerville, I. (2016). *Software engineering* (10.ª ed.). Pearson.

SpecFlow. (s. f.). *Gherkin conventions for readable specifications*. https://specflow.org/gherkin/gherkin-conventions-for-readable-specifications/

Universidad Peruana de Ciencias Aplicadas. (2026). *Trabajo Final 1ACC0238 202620: Rúbrica y lineamientos del proyecto* [Documento del curso].

Wiggins, A. (s. f.). *The twelve-factor app: III. Config*. https://12factor.net/config

### 5.3.3. Herramientas y documentación técnica

Dart. (s. f.). *Effective Dart: Style*. https://dart.dev/effective-dart/style

Docker. (s. f.). *Multi-stage builds*. https://docs.docker.com/build/building/multi-stage/

Figma. (s. f.). *Guide to prototyping in Figma*. https://help.figma.com/hc/en-us/articles/360040314193-Guide-to-prototyping-in-Figma

Firebase. (s. f.). *Firebase App Distribution*. https://firebase.google.com/docs/app-distribution

GitHub. (s. f.-a). *Configuring a publishing source for your GitHub Pages site*. https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

GitHub. (s. f.-b). *GitHub documentation*. https://docs.github.com/

Google. (s. f.-a). *Android Developers documentation*. https://developer.android.com/

Google. (s. f.-b). *Google HTML/CSS style guide*. https://google.github.io/styleguide/htmlcssguide.html

Google. (s. f.-c). *Kotlin style guide*. Android Developers. https://developer.android.com/kotlin/style-guide

Google. (s. f.-d). *Navigation bar*. Material Design 3. https://m3.material.io/components/navigation-bar/overview

Gradle. (s. f.). *Toolchains for JVM projects*. https://docs.gradle.org/current/userguide/toolchains.html

JetBrains. (s. f.). *Coding conventions*. Kotlin Documentation. https://kotlinlang.org/docs/coding-conventions.html

Render. (s. f.-a). *Blueprint YAML reference*. https://render.com/docs/blueprint-spec

Render. (s. f.-b). *Deploy for free*. https://render.com/docs/free

Spring. (s. f.-a). *OAuth 2.0 Resource Server JWT*. Spring Security Reference. https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html

Spring. (s. f.-b). *Profiles*. Spring Boot Reference Documentation. https://docs.spring.io/spring-boot/reference/features/profiles.html

Spring. (s. f.-c). *Spring Boot features*. Spring Boot Reference Documentation. https://docs.spring.io/spring-boot/docs/current/reference/html/features.html

springdoc. (s. f.). *springdoc-openapi*. https://springdoc.org/

W3Schools. (s. f.). *HTML style guide and coding conventions*. https://www.w3schools.com/html/html5_syntax.asp

## 5.4. Anexos

Cada anexo inicia en una nueva página y se identifica con una letra mayúscula. Los anexos reúnen los recursos que, por su extensión o naturaleza, complementan el cuerpo del informe: recursos gráficos, videos de exposición, enlaces a los artefactos y productos, y los términos y condiciones del servicio.

<div style="page-break-before: always;"></div>

### Anexo A. Recursos gráficos del análisis competitivo

Los logos utilizados en el landscape corresponden al apartado **2.1.1. Análisis competitivo** del Capítulo II.

![Logo de Badger Meter](../images/competitors/badger-meter.jpg)

![Logo de OptiRTC](../images/competitors/optirtc.jpg)

![Logo de Itron](../images/competitors/itron.jpg)

![Logo de Qlic](../images/competitors/qlic.jpg)

**Nota.** Logotipos reproducidos con fines académicos. Fuentes: Badger Meter (s. f.), Opti (s. f.) e Itron (s. f.); el logotipo de Qlic es elaboración propia.

<div style="page-break-before: always;"></div>

### Anexo B. Videos de Exposiciones

En este anexo se registran los enlaces privados a los videos de exposición de cada entrega, conforme a las indicaciones del curso. Cada video tiene una duración máxima de 15 minutos, inicia con la presentación de cada integrante ante cámara y se publica en el OneDrive facilitado por el docente.

| Entrega | Archivo | Contenido | Enlace |
|---|---|---|---|
| AV1 | `upc-pre-202620-1acc0238-13984-wasd-expo-av1.mp4` | Startup Profile, Solution Profile, entrevistas, needfinding y diseño de la solución (Capítulos I y II) | [COMPLETAR: enlace al video de AV1] |
| TB1 | `upc-pre-202620-1acc0238-13984-wasd-expo-tb1.mp4` | Solution UI/UX Design (Capítulo III) e implementación del Sprint 1 (Capítulo IV) | [COMPLETAR: enlace al video de TB1] |
| AV2 | `upc-pre-202620-1acc0238-13984-wasd-expo-av2.mp4` | Implementación del Sprint 2 (Capítulo IV), Validation Interviews (4.3) y avance de las aplicaciones móviles | [COMPLETAR: enlace al video de AV2] |
| TB2 | `upc-pre-202620-1acc0238-13984-wasd-expo-tb2.mp4` | Implementación del Sprint 3 (Capítulo IV), validación del producto (4.3), videos About-the-Product y About-the-Team, y conclusiones del ciclo | [COMPLETAR: enlace al video de TB2] |

Adicionalmente, el informe referencia los siguientes videos de evidencia, también publicados en el OneDrive del curso:

| Video | Archivo | Sección del informe | Enlace |
|---|---|---|---|
| Entrevistas de needfinding | `upc-pre-202620-1acc0238-13984-wasd-needfinding-av1.mp4` | 2.2.2. Registro de entrevistas | Un enlace por entrevista en 2.2.2 |
| Navegación del prototipo | `upc-pre-202620-1acc0238-13984-wasd-prototypenavigation-tb1.mp4` | 3.1.4.5. Mobile Applications Prototyping | [COMPLETAR: enlace] |
| Navegación del producto | `upc-pre-202620-1acc0238-13984-wasd-productnavigation-tb1.mp4` | 4.2.1.6. Execution Evidence for Sprint Review | [COMPLETAR: enlace] |
| About the Team | `upc-pre-202620-1acc0238-13984-wasd-abouttheteam-av2.mp4` | Presentación del equipo WASD y de su forma de trabajo; enlazado también desde la sección About the Team del Landing Page | [COMPLETAR: enlace] |
| Entrevistas de validación | `upc-pre-202620-1acc0238-13984-qlic-validation-av2.mp4` | 4.3.2. Registro de Entrevistas | https://acortar.link/00Av6A · https://youtu.be/OZZ3BLNWCSU |
| App Validation | `upc-pre-202620-1acc0238-13984-wasd-appvalidation-tb2.mp4` | 5.1.2. Video App Validation | Videos de las sesiones de validación (4.3.2) |
| About the Product | `upc-pre-202620-1acc0238-13984-wasd-abouttheproduct-tb2.mp4` | 5.1.3. Video About-the-Product | https://acortar.link/wtBfPE |
| About the Team (versión final) | `upc-pre-202620-1acc0238-13984-wasd-abouttheteam-tb2.mp4` | 5.1.4. Video About-the-Team | https://acortar.link/3gsrgu |

<div style="page-break-before: always;"></div>

### Anexo C. Artefactos, repositorios y productos desplegados

Este anexo centraliza los enlaces a los artefactos elaborados en las herramientas indicadas para el proyecto, a los repositorios de código fuente y a los productos desplegados, de modo que cada artefacto incluido como imagen en el informe pueda consultarse en su formato original.

**Artefactos de diseño y modelado**

| Artefacto | Herramienta | Sección del informe | Enlace |
|---|---|---|---|
| User Personas, Journey Maps, Empathy Maps e Impact Map | UXPressia | 2.3 y 2.4.2 | [COMPLETAR: enlace al proyecto de UXPressia] |
| Big Picture EventStorming y Context Mapping | Miro | 2.3.5, 2.5.1 y 2.5.2 | [COMPLETAR: enlace al tablero de Miro] |
| Diagramas C4 (Context, Container, Deployment y Component) | Structurizr DSL | 2.5.3 y 2.6 | [COMPLETAR: enlace al workspace de Structurizr] |
| Diagramas de clases y de base de datos | PlantUML | 2.6.x.6 | Código fuente incluido en el Capítulo II |
| Wireframes, mock-ups y prototipo del Landing Page y de la aplicación móvil | Figma | 3.1.3 y 3.1.4 | [COMPLETAR: enlace al archivo de Figma] |
| Wireflow y User Flow diagrams | LucidChart | 3.1.4.2 y 3.1.4.4 | [COMPLETAR: enlace al documento de LucidChart] |
| Product Backlog y Sprint Backlog | Trello | 2.4.3, 4.2.1.3 y 4.2.2.3 | https://trello.com/invite/b/6aa1e6966e4df21cb3a4eef9/ATTIe6a46d0c84f618e9bccb9c4de3ce13f711448192/product-backlog-qlic |

**Repositorios y productos desplegados**

| Producto | Repositorio | URL desplegada |
|---|---|---|
| Project Report | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/upc-pre-202620-1acc0238-13984-Qlic-report | No aplica |
| Landing Page | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-landing-page | https://1acc0238-2620-13984-aplicaciones-mov.github.io/qlic-landing-page/ |
| RESTful API | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api | https://qlic-backend-api.onrender.com/swagger-ui.html |
| Especificación OpenAPI del RESTful API | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-backend-api | https://qlic-backend-api.onrender.com/v3/api-docs |
| Frontend Web | https://github.com/1ACC0238-2620-13984-Aplicaciones-Mov/qlic-frontend-web | https://qlic-frontend-web-13984.web.app |

<div style="page-break-before: always;"></div>

### Anexo D. Términos y condiciones del servicio

Los términos y condiciones de Qlic se exponen mediante un enlace en el footer del Landing Page y en la pantalla Create account de la aplicación móvil, donde el suscriptor debe aceptarlos para registrar su cuenta (US05 y US38). Su redacción aplica los principios del Software Engineering Code of Ethics and Professional Practice de ACM e IEEE Computer Society, en particular los de interés público, cliente y empleador, y producto (Gotterbarn et al., 1999); los deberes de veracidad y de responsabilidad profesional del Código de Ética del Colegio de Ingenieros del Perú (Colegio de Ingenieros del Perú, 2018); y los principios de consentimiento, finalidad y seguridad de la Ley N.° 29733, Ley de Protección de Datos Personales (Congreso de la República del Perú, 2011). En consecuencia, el texto describe con veracidad el alcance del servicio, no promete resultados que el producto no garantiza y explica qué datos se recopilan y con qué finalidad.

El texto se publica en inglés, idioma por defecto del producto, y se muestra en español latinoamericano cuando el usuario selecciona ese idioma. Desde el Sprint 2, el RESTful API expone la versión vigente del documento y su fecha de actualización en el endpoint público `GET /api/v1/terms-of-service/current` (US38), que el Landing Page y la pantalla Create account consultan según el encabezado `Accept-Language`.

**Qlic Terms and Conditions**

*Last updated: October 2026*

**1. Acceptance of the terms.** By creating a Qlic account you accept these Terms and Conditions. If you do not agree with them, you must not use the service. Qlic is provided by WASD, a startup formed by students of the Universidad Peruana de Ciencias Aplicadas.

**2. The service.** Qlic is a water monitoring service for homes and small businesses. It combines IoT measurement devices installed at Water Points, a mobile application and a web platform to show water consumption, detect unusual consumption and possible leaks, and send alerts and reports.

**3. Account and security.** You must provide accurate information when you register and keep it up to date. You are responsible for keeping your password confidential and for all activity in your account. Passwords are stored encrypted and are never shown to Qlic staff. Notify us immediately at the contact address below if you suspect unauthorized access.

**4. Authorized users.** The account holder may invite other people to access the account with the permission level they choose. The account holder is responsible for the people they invite and may revoke their access at any time. The number of authorized users depends on the subscription plan.

**5. Devices and installation.** Measurements depend on the correct installation, power supply and connectivity of the devices. You must not tamper with the devices or use them for purposes other than water monitoring.

**6. Alerts and limitations.** Alerts, estimates of volume and cost, and recommendations are informative and are based on the readings received from your devices. Qlic does not close valves or act on your installation, and it does not guarantee that every leak will be detected or that damage or costs will be avoided. In an emergency, act according to the recommended action and contact a qualified technician.

**7. Personal data.** Qlic collects your name, email, phone number, the data of your devices and Water Points, and your consumption readings. This data is used only to provide the service: showing consumption, generating alerts and reports, and providing support. Qlic does not sell your data and does not share it with third parties, except with the providers needed to operate the service, such as push notification and payment providers, which receive only the minimum data required. Push notifications do not include sensitive account data. You may request access to, correction of or deletion of your data at any time, in accordance with Peruvian Law N.° 29733 on Personal Data Protection.

**8. Plans and payments.** Paid plans are billed according to the conditions shown before contracting them. You may change or cancel your plan from the application; the cancellation takes effect at the end of the current billing period.

**9. Availability.** We work to keep the service available, but it may be interrupted for maintenance, failures of third-party providers or causes beyond our control. Planned maintenance will be announced in advance whenever possible.

**10. Intellectual property.** The Qlic brand, the application and its content belong to WASD. Your consumption data belongs to you.

**11. Termination.** You may delete your account at any time. We may suspend accounts that breach these terms or use the service fraudulently, after notifying the account holder whenever possible.

**12. Changes to these terms.** We will notify you of relevant changes through the application or by email before they take effect. Continuing to use the service after that date means that you accept the new terms.

**13. Applicable law and contact.** These terms are governed by the laws of Peru. For questions or requests about these terms or your personal data, contact us at [COMPLETAR: correo de contacto del equipo].

