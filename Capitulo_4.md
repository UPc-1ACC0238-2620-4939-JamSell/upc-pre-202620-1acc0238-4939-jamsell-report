# Capítulo IV: Product Implementation & Validation

## 4. Product Implementation & Validation

Este capítulo documenta la implementación y validación de Gethics Mobile a lo largo de los Sprints de desarrollo. Se parte del Software Configuration Management del equipo: las herramientas de colaboración, el esquema de control de versiones con GitFlow, las convenciones de código y la configuración de despliegue que mantienen consistentes los tres productos de la solución: Landing Page, Web Services (backend) y la aplicación móvil. Sobre esa base, el capítulo reúne las evidencias de avance por Sprint (implementación, pruebas y despliegue de cada producto) junto con los resultados de las validaciones realizadas con los segmentos de usuario definidos en el Capítulo I, que permiten verificar que la solución responde a las necesidades identificadas para ganaderos, veterinarios y técnicos agropecuarios.

## 4.1. Software Configuration Management

Esta sección documenta las decisiones y convenciones que el equipo JamSell adopta para mantener la consistencia del proyecto Gethics Mobile durante todo su ciclo de vida: qué herramientas se usan para colaborar, cómo se organiza el versionado del código fuente, qué convenciones de estilo se siguen al programar y cómo se configura el despliegue de cada producto.

### 4.1.1. Software Development Environment Configuration

A continuación se especifica cada producto de software utilizado por el equipo para colaborar en el ciclo de vida de Gethics Mobile, agrupado por tipo de actividad. Para cada uno se indica su propósito dentro del proyecto y su ruta de referencia (herramientas SaaS) o de descarga (herramientas instaladas en el computador de cada miembro del equipo).

| Tipo de actividad | Producto | Propósito en el proyecto | Ruta de referencia / descarga |
|---|---|---|---|
| Project Management | Trello | Tablero Kanban del equipo (To Do / In Progress / Done) para organizar y dar seguimiento a las tareas de cada Sprint. | https://trello.com |
| Requirements Management | Trello | Mismo tablero del equipo, utilizado también para registrar y priorizar el backlog de historias de usuario del producto. | https://trello.com |
| Product UX/UI Design | Figma | Diseño de los wireframes y mock-ups de las pantallas de la aplicación móvil y del Landing Page, y definición del Design System (Style Guidelines: color, tipografía, iconografía) del equipo. | https://www.figma.com |
| Software Development | Android Studio | IDE utilizado para el desarrollo de las aplicaciones móviles (Kotlin y Jetpack Compose, y Flutter/Dart), su ejecución en emulador y la compilación con Gradle. | https://developer.android.com/studio |
| Software Development | Kotlin y Jetpack Compose | Lenguaje y herramienta de interfaz con los que se construye la aplicación móvil Android nativa de Gethics (`gethics-mobile-app`). | https://developer.android.com/compose |
| Software Development | Flutter SDK | Framework para la aplicación móvil multiplataforma de Gethics, actualmente en desarrollo. | https://flutter.dev |
| Software Development | IntelliJ IDEA | IDE utilizado para el desarrollo del backend (Java 21 y Spring Boot) y la ejecución de sus pruebas con Maven. | https://www.jetbrains.com/idea |
| Software Development | Docker | Contenedor `gethics-db` con PostgreSQL 16 para el entorno de desarrollo local del backend. | https://www.docker.com |
| Software Development | PostgreSQL | Motor de base de datos relacional del backend, donde se persiste la información del hato, los usuarios y los eventos sanitarios. | https://www.postgresql.org |
| Software Development | GitHub | Control de versiones y colaboración sobre el código fuente de los tres productos del equipo (Landing Page, Web Services y Mobile App). | https://github.com |
| Software Testing | Postman | Pruebas manuales y colecciones de pruebas sobre los endpoints del backend (Web Services), antes de integrarlos con la aplicación móvil. | https://www.postman.com |
| Software Deployment | Vercel | Despliegue del Landing Page como sitio estático. | https://vercel.com |
| Software Deployment | Render | Despliegue del backend (Web Services) y de la base de datos PostgreSQL gestionada. | https://render.com |
| Software Documentation | Swagger UI (OpenAPI) | Documentación interactiva de los Web Services, usada también para probar los endpoints antes de integrarlos en las aplicaciones móviles. | https://swagger.io/tools/swagger-ui |
| Software Documentation | GitHub | Repositorio del informe del proyecto, redactado en Markdown y versionado junto con el resto de productos del equipo. | https://github.com |

Como se observa, el equipo prioriza herramientas de modelo SaaS (Trello, Figma, GitHub, Postman, Vercel, Render) para facilitar la colaboración remota entre los miembros del equipo, reservando las instalaciones locales (Android Studio, Flutter SDK, PostgreSQL) a los productos que efectivamente requieren ejecutarse en el computador de cada desarrollador.

### 4.1.2. Source Code Management

Para la gestión y seguimiento de modificaciones del código fuente de **Gethics**, el equipo utiliza **GitHub** como plataforma de alojamiento de repositorios y **Git** como sistema de control de versiones.

La solución se encuentra distribuida en repositorios independientes de acuerdo con los principales productos de software desarrollados por el equipo: Landing Page, aplicación móvil, Web Services y documentación del proyecto.

### Repositories

| Product | Repository |
|---|---|
| Project Report | https://github.com/UPc-1ACC0238-2620-4939-JamSell/upc-pre-202620-1acc0238-4939-jamsell-report |
| Landing Page | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-landing-page.git |
| Mobile Application | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app.git |
| Web Services / Backend | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-backend.git |

El repositorio correspondiente a **Web Services / Backend** contendrá tanto el código fuente de los servicios como los archivos relacionados con las pruebas unitarias y las pruebas de integración o aceptación desarrolladas durante la implementación.

A continuación, se presenta la organización actual de los repositorios del equipo en GitHub.

![Gethics GitHub Repositories](images/gethics-github-repositories.png)

### GitFlow

Para organizar el desarrollo colaborativo del proyecto se aplicará **GitFlow** como modelo de ramificación.

El flujo de trabajo considera las siguientes ramas principales:

- `main`: contendrá las versiones estables y preparadas para entrega o despliegue.
- `develop`: funcionará como rama de integración para los cambios desarrollados durante cada Sprint.

Actualmente, el repositorio del Project Report cuenta con las ramas `main` y `develop`, utilizando `develop` como rama de integración para los avances del informe.

A partir de estas ramas principales se utilizarán ramas temporales de acuerdo con el tipo de modificación realizada.

#### Feature Branches

Cada nueva funcionalidad será desarrollada en una rama independiente creada a partir de `develop`.

La convención establecida será:

```text
feature/<user-story>-<short-description>
```

### 4.1.3. Source Code Style Guide & Conventions

Esta sección define las convenciones que el equipo JamSell sigue al escribir y versionar el código de Gethics. Su objetivo es que los tres productos (Web Services, aplicación móvil y Landing Page) sean legibles y consistentes sin importar qué integrante los modifique. Las reglas se describen tal como se aplican hoy en los repositorios e indican cuáles se verifican de forma automática y cuáles dependen de la revisión en los Pull Requests.

#### Convenciones generales

| Aspecto | Convención |
|---|---|
| Idioma del código | Identificadores (clases, métodos, variables, paquetes) en inglés. |
| Idioma de mensajes al usuario | Español, con tono serio y directo, como se define en los Style Guidelines. |
| Codificación y fin de archivo | UTF-8; todo archivo termina con un salto de línea. |
| Organización | Un contexto de negocio por paquete (`iam`, `livestock`, `sanitary`, `veterinary`, `finance`, `analytics`, `subscription`, `shared`), el mismo en backend y móvil. |
| Integración | Los cambios se integran a `develop` mediante Pull Request, y `main` se reserva para versiones estables. |

#### Web Services / Backend (Java 21, Spring Boot)

**Arquitectura.** El backend sigue Domain-Driven Design. Cada bounded context se organiza en cuatro capas:

```text
<contexto>/
├── domain/          # aggregates, entities, value objects, commands, queries, services, exceptions
├── application/     # command services, query services, event handlers, outbound services
├── infrastructure/  # repositorios JPA e integraciones técnicas
└── interfaces/      # REST (controllers, resources, transform), ACL y scheduling
```

**Nombres.**

| Elemento | Regla | Ejemplo |
|---|---|---|
| Paquetes | minúsculas, sin guiones bajos | `com.jamsell.gethics.sanitary` |
| Clases | `PascalCase`; el sufijo indica el rol | `ClinicalHistory`, `SanitaryEventController`, `ClinicalHistoryQueryServiceImpl` |
| Comandos y consultas | verbo + sustantivo, en `domain/model/commands` y `queries` | `RegisterSanitaryEventCommand`, `GetClinicalHistoryQuery` |
| Métodos y variables | `camelCase` | `registerEvent`, `scheduledDate` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_ATTEMPTS` |
| Endpoints REST | prefijo `/api/v1`, recursos en plural y en minúsculas con guiones | `/api/v1/animals/{animalId}/sanitary-events`, `/api/v1/sanitary-calendar` |
| Pruebas | clase `<ClaseProbada>Test`, en el mismo paquete que la clase probada | `ReminderTest`, `SanitaryCalendarControllerTest` |

**Buenas prácticas aplicadas.** Los aggregates exponen constructores protegidos (`@NoArgsConstructor(access = AccessLevel.PROTECTED)`) y encapsulan sus reglas de negocio; se usa Lombok para evitar código repetitivo; las referencias entre bounded contexts se hacen por identificador (sin llaves foráneas físicas entre contextos); y los errores de negocio se representan con excepciones de dominio, traducidas a respuestas HTTP por un `ExceptionHandler` por contexto.

**Verificación automática (Checkstyle).** El archivo `checkstyle.xml` del repositorio se ejecuta en la fase `validate` de Maven y en el pipeline de CI; si hay una violación, el build falla. Las reglas activas son:

| Regla | Qué verifica |
|---|---|
| `NewlineAtEndOfFile` | Todo archivo termina con un salto de línea. |
| `UnusedImports` / `RedundantImport` | No hay imports sin usar ni repetidos. |
| `EmptyStatement` | No hay sentencias vacías. |
| `EqualsHashCode` | Quien sobrescribe `equals` también sobrescribe `hashCode`. |
| `MissingSwitchDefault` | Todo `switch` tiene `default`. |
| `TypeName`, `MethodName`, `MemberName`, `ConstantName`, `LocalVariableName`, `PackageName` | Los identificadores respetan las convenciones de nombres. |

#### Aplicación móvil (Kotlin, Jetpack Compose)

**Arquitectura.** La aplicación usa el patrón MVVM con Repository. Igual que en el backend, el código se agrupa por contexto de negocio y, dentro de cada uno, por capa:

```text
com.jamsell.gethics/
├── <contexto>/
│   ├── presentation/<pantalla>/   # <Pantalla>Screen.kt y <Pantalla>ViewModel.kt
│   ├── data/                      # <Contexto>Service (Retrofit), repository/, local/ (Room)
│   └── domain/model/              # modelos de dominio
└── shared/
    ├── ui/components/             # componentes reutilizables (GethicsButton, GethicsCard, ...)
    ├── ui/theme/                  # Color.kt, Type.kt, Theme.kt (Design System)
    ├── navigation/                # Routes, BottomNavItem, GethicsNavHost
    ├── data/ (remote, local)      # ApiClient, SessionStorage, AppDatabase
    ├── common/                    # Resource, UIState, Constants
    └── di/                        # AppContainer, ViewModelFactory
```

**Nombres.**

| Elemento | Regla | Ejemplo |
|---|---|---|
| Paquetes de pantalla | minúsculas con guion bajo | `register_event`, `animal_list` |
| Pantallas y componentes | funciones `@Composable` en `PascalCase`; las pantallas terminan en `Screen` | `RegisterEventScreen` |
| Componentes propios | prefijo `Gethics` | `GethicsButton`, `GethicsTextField`, `GethicsCard` |
| ViewModels | `<Pantalla>ViewModel` | `RegisterEventViewModel` |
| Acceso a datos | `<Contexto>Service` (interfaz Retrofit) y `<Contexto>Repository` | `SanitaryService`, `SanitaryRepository` |
| Resultados de red | el repositorio devuelve `Resource` (éxito o error con mensaje) y la UI lo traduce a `UIState` | `Resource.Success` |
| Pruebas unitarias | clase `<ClaseProbada>Test`; métodos con nombre descriptivo entre acentos graves | `` `201 devuelve Success` `` |

**Criterios de diseño.** Los colores, la tipografía (Roboto) y el espaciado salen exclusivamente de `shared/ui/theme`, de modo que la aplicación respeta los Style Guidelines de la sección 3.1.1. Las dependencias se centralizan en `gradle/libs.versions.toml` (Version Catalog). Las dependencias se crean en `AppContainer` y los ViewModels se construyen con `ViewModelFactory`, lo que permite inyectar dobles de prueba (por ejemplo, un `Clock` fijo para probar validaciones de fecha).

#### Landing Page (HTML, CSS y JavaScript)

El Landing Page es un sitio estático sin frameworks ni paso de compilación, organizado en `index.html` (estructura y contenido), `styles.css` (estilos, animaciones y breakpoints, con el punto de corte móvil en `max-width: 768px`) y `script.js` (menú, header y animaciones de aparición). Los recursos se guardan en `assets/`, con nombres en minúsculas y separados por guiones (`gethics-icon.png`). Los colores y la tipografía replican los definidos en los Style Guidelines, y se respeta la preferencia `prefers-reduced-motion` del usuario.

#### Control de versiones

**Ramas.** Se aplica GitFlow con `main` (versiones estables) y `develop` (integración). Cada tarea se desarrolla en una rama creada desde `develop`:

| Tipo | Patrón | Ejemplos reales |
|---|---|---|
| Funcionalidad | `feature/<historia>-<descripción-corta>` | `feature/US01-US02-auth`, `feature/sanitary-us11-register-event` |
| Tarea técnica | `feature/<TSxx>-<descripción-corta>` | `feature/TS03-cicd-cloud-deployment`, `feature/TS06-role-access` |
| Corrección | `fix/<TSxx>-<descripción-corta>` | `fix/TS03-mvnw-permissions` |

Se usan minúsculas, guiones para separar palabras y el identificador de la historia (`US..`) o tarea técnica (`TS..`) del Product Backlog, de modo que cada rama se pueda rastrear hasta el Sprint Backlog.

**Commits.** Se siguen los Conventional Commits, con el formato `tipo(contexto): descripción en infinitivo`:

| Tipo | Uso | Ejemplo real |
|---|---|---|
| `feat` | nueva funcionalidad | `feat(sanitary): implement US-12 sanitary calendar` |
| `fix` | corrección de un error | `fix(sanitary): complete US-13 vaccination reminder flow` |
| `test` | pruebas | `test(finance): add financial management aggregate tests` |
| `style` | formato sin cambio de comportamiento | `style(veterinary): fix Checkstyle NewlineAtEndOfFile violations` |
| `chore` | configuración, CI, estructura | `chore(ci): add lint check` |

**Pull Requests.** El trabajo de cada rama se integra a `develop` mediante Pull Request. El pipeline de CI (Checkstyle, compilación y pruebas) se ejecuta automáticamente sobre cada Pull Request, y el equipo se compromete a no integrar cambios cuyo pipeline falle.

---

### 4.1.4. Software Deployment Configuration

#### Resumen de componentes desplegados

| Componente | Repositorio | Tecnología | Plataforma de despliegue | Estado |
| --- | --- | --- | --- | --- |
| Landing Page | `gethics-landing-page` | HTML, CSS y JavaScript (sin framework ni build step) | Vercel | Desplegado: https://gethics-landing-page.vercel.app |
| Backend | `gethics-backend` | Java 21, Spring Boot 4.1.1, Spring Data JPA, Maven | Render | Desplegado en staging: https://gethics-backend-staging-7qth.onrender.com (Swagger UI: https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html) |
| Base de datos | `gethics-backend` | PostgreSQL 16 | Docker Compose (local) y Supabase en la nube | Local operativo y desplegado en Supabase: https://supabase.com/dashboard/project/xlcjmzvfdpggluhwkpfp |
| Aplicación Móvil | `gethics-mobile-app` | Android nativo (Kotlin, Jetpack Compose, Gradle Kotlin DSL) | GitHub Releases (APK) | Publicada: versión v1.0.0, https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/tag/v1.0.0 |

#### 4.1.4.1. Landing Page

La Landing Page es un sitio estático compuesto por `index.html`, `styles.css`, `script.js` y la carpeta `assets/`. Al no requerir compilación, su despliegue consiste en publicar el contenido del repositorio tal como está.

**Configuración en Vercel**

| Parámetro | Valor |
| --- | --- |
| Repositorio conectado | `UPc-1ACC0238-2620-4939-JamSell/gethics-landing-page` |
| Rama de producción | `main` |
| Framework Preset | Other |
| Build Command | Ninguno |
| Output Directory | Raíz del repositorio (`/`) |
| URL de producción | https://gethics-landing-page.vercel.app |

**Proceso de despliegue**

1. Se importa el repositorio desde el panel de Vercel mediante la integración con GitHub.
2. Se deja vacío el comando de build y se mantiene la raíz del repositorio como directorio de salida.
3. Cada `push` a la rama `main` dispara un nuevo despliegue de producción de forma automática.
4. El enlace de producción se referencia en el repositorio como sitio web del proyecto.

#### 4.1.4.2. Backend

El backend sigue una arquitectura DDD organizada en los bounded contexts `iam`, `livestock`, `sanitary`, `veterinary`, `finance`, `analytics`, `subscription` y `shared`, y expone la API REST en el puerto `8080`.

**Entornos**

| Entorno | Perfil Spring | Base de datos | Uso |
| --- | --- | --- | --- |
| Desarrollo | `dev` | PostgreSQL 16 en contenedor Docker (`localhost:5432`) | Trabajo local de cada integrante |
| Producción | `prod` | PostgreSQL gestionado en Supabase | Servicio desplegado en Render y consumido por la app móvil |

**Variables de entorno**

La configuración sensible no se versiona. El repositorio incluye un archivo `.env.example` que cada integrante copia como `.env`; el archivo `.env` está excluido mediante `.gitignore`.

| Variable | Descripción | Valor en desarrollo |
| --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | Perfil activo (`dev` o `prod`) | `dev` |
| `DB_URL` | URL JDBC de PostgreSQL | `jdbc:postgresql://localhost:5432/gethics` |
| `DB_USER` | Usuario de la base de datos | `gethics` |
| `DB_PASSWORD` | Contraseña de la base de datos | Definida en `.env` |

En producción estas variables se configuran como *secrets* o variables de entorno de la plataforma de hosting, con credenciales distintas a las de desarrollo.

**Base de datos local con Docker Compose**

El archivo `docker-compose.yml` levanta un contenedor `gethics-db` basado en la imagen `postgres:16`, con la base de datos `gethics`, el puerto `5432` expuesto y un volumen persistente `gethics-data` para conservar la información entre reinicios.

```bash
docker compose up -d
```

**Compilación y ejecución**

```bash
# Ejecución en desarrollo
./mvnw spring-boot:run

# Generación del artefacto para despliegue
./mvnw clean package -DskipTests

# Ejecución del artefacto
java -jar target/*.jar
```

**Proceso de despliegue en la nube**

1. Se conecta el repositorio `gethics-backend` a Render como Web Service.
2. Se configuran `SPRING_PROFILES_ACTIVE=prod`, `DB_URL` (cadena JDBC de la base de datos en Supabase), `DB_USER`, `DB_PASSWORD` y `JWT_SECRET` como variables de entorno en Render.
3. La compilación (`./mvnw -B package -DskipTests`) y el inicio (`java -jar app.jar`) se definen en el `Dockerfile` del repositorio.
4. Se verifica que la API responde en https://gethics-backend-staging-7qth.onrender.com (`/actuator/health`) y que la documentación está disponible en Swagger UI: https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html.

#### 4.1.4.3. Aplicación Móvil

La aplicación móvil es un proyecto Android nativo construido con Gradle (Kotlin DSL), Kotlin y Jetpack Compose, que utiliza KSP para el procesamiento de anotaciones. Consume la API REST del backend.

**Generación del artefacto**

```bash
# APK de depuración
./gradlew assembleDebug

# APK de lanzamiento
./gradlew assembleRelease
```

**Distribución**

1. La aplicación se distribuye como APK mediante GitHub Releases. La versión v1.0.0 se publicó el 11/11/2026 a partir de la rama `develop` (commit `4db53eb`), con el archivo `gethics-v1.0.apk`: https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/tag/v1.0.0
2. La URL base del backend es https://gethics-backend-staging-7qth.onrender.com/, definida en la constante `BASE_URL` de `Constants.kt`.
3. Los botones "Descargar app" de la Landing Page descargan directamente el APK de la release: https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/download/v1.0.0/gethics-v1.0.apk (Pull Request #2 de `gethics-landing-page`, 11/11/2026).

#### 4.1.4.4. Flujo general de despliegue

El flujo de entrega sigue la estrategia de ramas definida en la sección 4.1.2: el trabajo se realiza en ramas `feature/<contexto>-<tarea>`, se integra mediante Pull Request hacia `develop` y la rama `main` se mantiene como rama estable desde la que se despliega a producción.

| Etapa | Landing Page | Backend | Aplicación Móvil |
| --- | --- | --- | --- |
| Integración | Pull Request hacia `main` | Pull Request hacia `develop` | Pull Request hacia `develop` |
| Construcción | No requiere | `./mvnw clean package` | `./gradlew assemble<Variante>` |
| Publicación | Despliegue automático de Vercel | Despliegue del servicio de staging en Render a partir del `Dockerfile`, con las variables de entorno del perfil `prod` y la base de datos en Supabase | APK generado desde Android Studio y publicado como release en GitHub Releases (versión v1.0.0) |
| Verificación | Revisión de la URL pública | `GET /actuator/health` con estado `UP` y prueba de los endpoints en Swagger UI | Descarga del APK desde la release y ejecución de la aplicación contra los Web Services de staging |
---

## 4.2. Landing Page & Mobile Application Implementation

En esta sección se presenta el avance realizado durante la implementación de los principales componentes de Gethics, considerando el desarrollo del Landing Page, los Web Services y la aplicación móvil. Asimismo, se documenta el trabajo realizado durante cada Sprint, incluyendo la planificación, distribución de actividades, evidencias de desarrollo, pruebas, ejecución, documentación de servicios y colaboración del equipo.

### 4.2.1. Sprint 1

El Sprint 1 representa la primera iteración de implementación de Gethics. Durante este periodo, el equipo JamSell organizó el desarrollo de las User Stories y Technical Stories definidas en el Product Backlog, distribuyendo las responsabilidades entre los integrantes según los módulos asignados.

El trabajo del Sprint estuvo orientado a establecer una primera base funcional de la solución, incluyendo componentes relacionados con autenticación, gestión de animales y granjas, sanidad y calendario, gestión veterinaria y financiera, analítica, notificaciones e infraestructura técnica. Para el seguimiento de las actividades se utilizó Trello, mientras que la gestión del código fuente y la integración de los cambios se realizó mediante Git y GitHub.

#### 4.2.1.1. Sprint Planning 1

El Sprint Planning correspondiente al Sprint 1 se realizó con la participación de todos los integrantes de JamSell. Durante la reunión se revisó el Product Backlog, se organizaron las User Stories y Technical Stories a desarrollar y se distribuyeron las responsabilidades de acuerdo con los módulos asignados a cada integrante.

La planificación permitió establecer el objetivo general del Sprint y definir la capacidad de trabajo del equipo en términos de Story Points. Debido a que este corresponde al primer Sprint del proyecto, no se cuenta con información previa de velocidad ni con resultados de un Sprint anterior que puedan ser utilizados como referencia.

A continuación, se presenta el resumen del Sprint Planning Meeting.

| Sprint Planning Background | Detalle |
|---|---|
| **Sprint #** | Sprint 1 |
| **Date** | 01/10/2026 |
| **Time** | 8:00 p. m. |
| **Location** | Reunión virtual mediante Google Meet |
| **Prepared By** | Meza Huanacune, Juan josé |
| **Attendees (to planning meeting)** | Mauricio Sebastian Castillo Yataco / Mateo Paolo Salazar Miranda / Juan Jose Meza Huanacune / Luis Angel Pillaca Vidal / Nadhim Abigail Raymundo Villarroel |
| **Sprint 0 Review Summary** | No aplica. Este corresponde al primer Sprint del proyecto. |
| **Sprint 0 Retrospective Summary** | No aplica. Este corresponde al primer Sprint del proyecto. |
| **Sprint Goal & User Stories** | Durante el Sprint 1 se planificó el desarrollo de las User Stories y Technical Stories distribuidas entre los cinco integrantes del equipo, abarcando funcionalidades de autenticación, gestión ganadera, sanidad, gestión veterinaria y financiera, analítica, notificaciones, IoT e infraestructura técnica. |
| **Sprint 1 Goal** | Desarrollar una primera versión funcional de los principales módulos de Gethics, estableciendo una base técnica que permita validar la arquitectura, la persistencia de datos y los principales servicios definidos para la solución. |
| **Sprint 1 Velocity** | Al tratarse del primer Sprint, no existe una velocidad histórica del equipo. Como capacidad planificada se consideran 125 Story Points. |
| **Sum of Story Points** | 125 Story Points |


#### 4.2.1.2. Aspect Leaders and Collaborators
Para garantizar un flujo de trabajo ágil, transparente y con líneas claras de responsabilidad durante el Sprint 1, el equipo JamSell definió la matriz de liderazgo y colaboración **Leadership-and-Collaboration Matrix (LACX)**. Este artefacto asigna de manera explícita a un integrante del equipo como Líder (L) de un aspecto técnico o funcional específico, acompañado por uno o varios Colaboradores (C), optimizando así la toma de decisiones y la comunicación interna.

Para el Sprint 1, los aspectos considerados corresponden a las áreas clave dentro del alcance de la solución Gethics:

1. **Identity & Access Management (IAM) / Auth & Subscriptions:** Comprende las funcionalidades de registro, inicio de sesión (JWT), gestión de perfiles, recuperación de contraseñas, roles/autorización y planes de suscripción.
2. **Domain Architecture & Core Animal Management:** Involucra el modelado de datos, las migraciones iniciales de la base de datos y las operaciones principales para el registro, búsqueda y gestión del inventario ganadero.
3. **Veterinary & Sanitary Management:** Abarca el seguimiento sanitario de los animales, registro de diagnósticos, vacunas, tratamientos y el control del historial clínico veterinario.
4. **Analytics, Financials & Notifications:** Incluye el análisis de métricas operativas/financieras, reportes de rentabilidad y el sistema de alertas/notificaciones.
5. **IoT Monitoring & Technical Infrastructure:** Comprende la configuración inicial de la arquitectura base, repositorios, pipelines de despliegue, manejo global de errores/logging e integración con dispositivos IoT para monitoreo.

A continuación, se presenta la matriz **Leadership-and-Collaboration Matrix (LACX)** correspondiente al Sprint 1:

| Team Member (Last Name, First Name) | GitHub Username | Identity & Access Management (IAM) / Auth & Subscriptions | Domain Architecture & Core Animal Management | Veterinary & Sanitary Management | Analytics, Financials & Notifications | IoT Monitoring & Technical Infrastructure |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Castillo Yataco, Mauricio Sebastian | M4uricioCastillo | **L** | C | C | C | C |
| Salazar Miranda, Mateo Paolo | mateossm | C | **L** | C | C | C |
| Meza Huanacune, Juan Jose | JuanMHZ12 | C | C | **L** | C | C |
| Pillaca Vidal, Luis Angel | luispillacavidal | C | C | C | **L** | C |
| Raymundo Villarroel, Nadhim Abigail | AbigailRV | C | C | C | C | **L** |

*Leyenda: **L** = Leader (Líder del aspecto) | **C** = Collaborator (Colaborador)*

La distribución definida en la matriz guarda directa concordancia con la asignación de User Stories y Technical Stories registradas en el Sprint Backlog 1, asegurando que cada integrante lidere las tareas centrales de su respectivo aspecto.

#### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog correspondiente al Sprint 1 reúne las User Stories y Technical Stories seleccionadas por el equipo JamSell para el desarrollo de la primera iteración de Gethics. La planificación considera funcionalidades relacionadas con autenticación y seguridad, gestión de animales y granjas, sanidad, gestión veterinaria y financiera, analítica, notificaciones, IoT e infraestructura técnica.

Para organizar y dar seguimiento al trabajo se utilizó Trello como herramienta de gestión. El tablero permite identificar las historias y tareas técnicas planificadas, los responsables asignados, sus estimaciones mediante Story Points y su estado dentro del flujo de trabajo definido por el equipo.

El tablero se organiza mediante las columnas **Product Backlog**, **En proceso** y **Hecho**, permitiendo visualizar el avance de las actividades durante el Sprint.

![Sprint Backlog del Sprint 1](images/sprint-1-backlog-board.png)

**Trello Board:** [JamSell - Backlog & Sprints - 4939](https://trello.com/invite/b/6abbfed00c437e902d9811f6/ATTI228a577e76ea799efc4fc42ab8619a372B80494F/jamsell-backlog-sprints-4939)

La distribución del Sprint Backlog se realizó considerando una carga planificada de aproximadamente 25 Story Points por integrante, alcanzando un total de 125 Story Points para el Sprint 1.

| Integrante | User Stories / Technical Stories | Story Points |
|---|---|---:|
| Mauricio Sebastian Castillo Yataco | TS01, US01, US02, US03, US04, TS06, TS05, US24 | 25 |
| Mateo Paolo Salazar Miranda | TS02, US05, US06, US08, US09, US10, TS04 | 25 |
| Juan Jose Meza Huanacune | US11, US12, US13, US14, US21 | 25 |
| Luis Angel Pillaca Vidal | US15, US17, US18, US19, TS03 | 25 |
| Nadhim Abigail Raymundo Villarroel | US22, US20, US23, US16, US07 | 25 |
| **Total** | **30 User Stories / Technical Stories** | **125** |

A continuación, se presenta el detalle de los elementos considerados en el Sprint Backlog. Debido a que las estimaciones registradas por el equipo en Trello se realizaron mediante Story Points, no se realiza una conversión arbitraria a horas. La columna **Estimation (Hours)** se mantiene como no definida hasta que el equipo establezca una equivalencia o estimación específica para los work-items.

| Sprint # | Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---|---|---|---|
| Sprint 1 | — | — | TS01 | Configurar repositorio, arquitectura y entornos | Configurar la estructura inicial del repositorio, arquitectura y entornos necesarios para el desarrollo del proyecto. | N/D - 3 SP | Equipo JamSell | To-do |
| Sprint 1 | US01 | Registrar un usuario | US01-T01 | Implementación de registro de usuario | Desarrollar y validar la funcionalidad definida para el registro de usuarios mediante la API. | N/D - 3 SP | Mauricio Sebastian Castillo Yataco | To-do |
| Sprint 1 | US02 | Iniciar sesión | US02-T01 | Implementación de inicio de sesión | Desarrollar y validar el proceso de autenticación mediante JWT. | N/D - 2 SP | Mauricio Sebastian Castillo Yataco | To-do |
| Sprint 1 | US03 | Recuperar la contraseña | US03-T01 | Implementación de recuperación de contraseña | Desarrollar y validar el flujo correspondiente a la recuperación de contraseña. | N/D - 3 SP | Mauricio Sebastian Castillo Yataco | To-do |
| Sprint 1 | US04 | Editar el perfil | US04-T01 | Implementación de edición de perfil | Desarrollar la funcionalidad que permita modificar la información del perfil del usuario. | N/D - 2 SP | Mauricio Sebastian Castillo Yataco | To-do |
| Sprint 1 | — | — | TS06 | Autorizar el acceso por rol (ganadero / veterinario) | Implementar la gestión de roles y autorización requerida para diferenciar las operaciones disponibles para ganaderos y veterinarios. | N/D - 3 SP | Mauricio Sebastian Castillo Yataco | To-do |
| Sprint 1 | — | — | TS05 | Manejar errores, logs y validaciones de forma global | Implementar mecanismos comunes para manejo de errores, registro de eventos y validaciones dentro de los servicios. | N/D - 3 SP | Mauricio Sebastian Castillo Yataco | To-do |
| Sprint 1 | US24 | Contratar planes de suscripción in-app | US24-T01 | Implementación de planes de suscripción | Desarrollar la funcionalidad correspondiente a la visualización y gestión de planes de suscripción dentro de la aplicación. | N/D - 6 SP | Mauricio Sebastian Castillo Yataco | To-do |
| Sprint 1 | — | — | TS02 | Definir el modelo de datos y las migraciones de base de datos | Definir y preparar el modelo de datos y la estructura necesaria para la persistencia de la solución. | N/D - 5 SP | Mateo Paolo Salazar Miranda | To-do |
| Sprint 1 | US05 | Registrar un animal | US05-T01 | Implementación de registro de animal | Desarrollar y validar la funcionalidad para registrar un animal dentro del sistema. | N/D - 5 SP | Mateo Paolo Salazar Miranda | To-do |
| Sprint 1 | US06 | Listar y buscar animales | US06-T01 | Implementación de listado y búsqueda | Desarrollar la consulta y búsqueda de animales registrados en el sistema. | N/D - 5 SP | Mateo Paolo Salazar Miranda | To-do |
| Sprint 1 | US08 | Dar de baja un animal | US08-T01 | Implementación de baja de animal | Implementar la eliminación lógica de un animal registrado. | N/D - 2 SP | Mateo Paolo Salazar Miranda | To-do |
| Sprint 1 | US09 | Registrar una granja | US09-T01 | Implementación de registro de granja | Desarrollar la funcionalidad para registrar una granja en el sistema. | N/D - 3 SP | Mateo Paolo Salazar Miranda | To-do |
| Sprint 1 | US10 | Asociar animales a una granja | US10-T01 | Implementación de asociación animal-granja | Permitir la asociación de animales registrados con una granja. | N/D - 3 SP | Mateo Paolo Salazar Miranda | To-do |
| Sprint 1 | — | — | TS04 | Documentar la API (OpenAPI/Swagger) | Documentar los servicios desarrollados utilizando OpenAPI/Swagger. | N/D - 2 SP | Mateo Paolo Salazar Miranda | To-do |
| Sprint 1 | US11 | Registrar un evento sanitario | US11-T01 | Implementación de registro sanitario | Desarrollar el registro de vacunas, tratamientos o enfermedades dentro del historial sanitario de un animal. | N/D - 5 SP | Juan Jose Meza Huanacune | To-do |
| Sprint 1 | US12 | Consultar el calendario sanitario | US12-T01 | Implementación de calendario sanitario | Desarrollar la consulta de eventos sanitarios programados mediante un calendario organizado por periodo. | N/D - 5 SP | Juan Jose Meza Huanacune | To-do |
| Sprint 1 | US13 | Recibir recordatorios de vacunación (push) | US13-T01 | Implementación de recordatorio de vacunación | Implementar el mecanismo backend encargado de identificar vacunaciones próximas y generar su correspondiente recordatorio. | N/D - 5 SP | Juan Jose Meza Huanacune | To-do |
| Sprint 1 | US14 | Consultar el historial clínico por animal | US14-T01 | Implementación de historial clínico | Desarrollar la consulta cronológica de los eventos sanitarios asociados a un animal. | N/D - 5 SP | Juan Jose Meza Huanacune | To-do |
| Sprint 1 | US21 | Recibir alertas automáticas por tendencias | US21-T01 | Implementación del mecanismo de alertas | Implementar la base de Analytics & Alerts para registrar tendencias clasificadas y generar alertas de acuerdo con una política configurable. | N/D - 5 SP | Juan Jose Meza Huanacune | To-do |
| Sprint 1 | US15 | Registrar ingresos y egresos | US15-T01 | Implementación de ingresos y egresos | Desarrollar el registro de operaciones económicas asociadas a la gestión del ganado. | N/D - 5 SP | Luis Angel Pillaca Vidal | To-do |
| Sprint 1 | US17 | Consultar los clientes asignados (veterinario) | US17-T01 | Implementación de clientes asignados | Desarrollar la consulta de los clientes asociados a un veterinario. | N/D - 5 SP | Luis Angel Pillaca Vidal | To-do |
| Sprint 1 | US18 | Consultar los pacientes de un cliente (veterinario) | US18-T01 | Implementación de consulta de pacientes | Desarrollar la consulta de animales asociados a un cliente del veterinario. | N/D - 5 SP | Luis Angel Pillaca Vidal | To-do |
| Sprint 1 | US19 | Registrar la atención veterinaria | US19-T01 | Implementación de atención veterinaria | Desarrollar el registro de una atención realizada por el veterinario a un paciente. | N/D - 5 SP | Luis Angel Pillaca Vidal | To-do |
| Sprint 1 | — | — | TS03 | Configurar CI/CD y desplegar en la nube | Configurar el proceso de integración continua, validación automática y despliegue de los servicios. | N/D - 5 SP | Luis Angel Pillaca Vidal | To-do |
| Sprint 1 | US22 | Recibir notificaciones push generales | US22-T01 | Implementación de notificaciones push | Implementar el mecanismo requerido para gestionar notificaciones generales de la aplicación. | N/D - 3 SP | Nadhim Abigail Raymundo Villarroel | To-do |
| Sprint 1 | US20 | Consultar reportes y estadísticas del ganado | US20-T01 | Implementación de reportes y estadísticas | Desarrollar la funcionalidad para consultar reportes y estadísticas relacionados con la gestión del ganado. | N/D - 8 SP | Nadhim Abigail Raymundo Villarroel | To-do |
| Sprint 1 | US23 | Integrar dispositivos IoT | US23-T01 | Implementación de integración IoT | Preparar la integración de Gethics con dispositivos IoT según las funcionalidades establecidas para el producto. | N/D - 8 SP | Nadhim Abigail Raymundo Villarroel | To-do |
| Sprint 1 | US16 | Consultar el balance económico del ganado | US16-T01 | Implementación de balance económico | Desarrollar la consulta del balance económico a partir de los ingresos y egresos registrados. | N/D - 3 SP | Nadhim Abigail Raymundo Villarroel | To-do |
| Sprint 1 | US07 | Editar un animal | US07-T01 | Implementación de edición de animal | Desarrollar la funcionalidad que permita modificar la información de un animal registrado. | N/D - 3 SP | Nadhim Abigail Raymundo Villarroel | To-do |

El Sprint Backlog permite establecer una referencia común para el trabajo del equipo y facilita el seguimiento de las responsabilidades asumidas durante la iteración. Cada integrante desarrolla las funcionalidades asignadas mediante ramas independientes en Git, integrando posteriormente los cambios mediante Pull Requests hacia la rama `develop`.

Los estados mostrados en esta tabla corresponden al estado inicial de planificación del Sprint, en el cual las tarjetas se encuentran dentro del Product Backlog. Durante el desarrollo, estas actividades deben desplazarse progresivamente entre los estados **To-do**, **In-Process**, **To-Review** y **Done**, de acuerdo con su avance y validación.

#### 4.2.1.4. Development Evidence for Sprint Review

##### Web Services / Backend

El repositorio `gethics-backend` concentra el mayor avance del Sprint. Se establecieron la estructura DDD por bounded contexts, el pipeline de CI/CD y los contextos de sanidad, analítica, finanzas y veterinaria.

| Historia / Tarea | Descripción | Autor | Fecha | Commit | Pull Request |
|---|---|---|---|---|---|
| TS01 | Estructura inicial DDD con bounded contexts | Luis Angel Pillaca Vidal | 01/10/2026 | `adca824` | — |
| TS03 | Pipeline de build y test, corrección de permisos de `mvnw` y dockerización | Luis Angel Pillaca Vidal | 01/10/2026 | `f940003`, `f2f6f41`, `f288e67` | #1 |
| US11 | Registro de evento sanitario | Juan José Meza Huanacune | 02/10/2026 | `32d2c26` | #3 |
| US12 | Calendario sanitario | Juan José Meza Huanacune | 02/10/2026 | `7e880f2` | #4 |
| US13 | Recordatorios de vacunación | Juan José Meza Huanacune | 03/10/2026 | `c343c3b`, `825fc7f` | #5, #14 |
| US14 | Historial clínico por animal | Juan José Meza Huanacune | 03/10/2026 | `5cdd75d` | #6 |
| US21 | Alertas automáticas por tendencias | Juan José Meza Huanacune | 03/10/2026 – 04/10/2026 | `825dcc7`, `4d932f4` | #7, #15 |
| TS03 | Lint con Checkstyle, health endpoint, perfil de producción y ajustes de seguridad | Luis Angel Pillaca Vidal | 03/10/2026 | `9266e60`, `f71b289`, `e8800ce` | #8 |
| US15 | Registro de ingresos y egresos (`/api/v1/finances`) | Luis Angel Pillaca Vidal | 03/10/2026 | `82c90bd`, `b620fba`, `26656d6` | integrado a `develop` |
| US17 | Clientes asignados al veterinario (`/api/v1/vet/clients`) | Luis Angel Pillaca Vidal | 03/10/2026 | `8fc3177`, `ef18c33`, `6e32e3c` | integrado a `develop` |
| US18 | Consulta de pacientes de un cliente | Luis Angel Pillaca Vidal | 03/10/2026 | `5746c2f`, `671ec02`, `45d640b` | integrado a `develop` |

Los commits se identifican con su hash abreviado de GitHub.

<div align="center">
  <p><b>Gráfico</b>: Historial de commits de la rama develop — gethics-backend</p>
  <img src="images/backend-commits.png" alt="Commits del backend" width="800">
  <p><i><b>Fuente</b>: GitHub, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Gráfico</b>: Pull Requests integrados a develop — gethics-backend</p>
  <img src="images/backend-pull-requests.png" alt="Pull Requests del backend" width="800">
  <p><i><b>Fuente</b>: GitHub, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Gráfico</b>: Ramas de funcionalidad del backend</p>
  <img src="images/backend-branches.png" alt="Ramas del backend" width="800">
  <p><i><b>Fuente</b>: GitHub, repositorio gethics-backend.</i></p>
</div>

##### Funcionalidades en ramas pendientes de integración

Al cierre del registro de evidencias, las siguientes funcionalidades del módulo de Identity & Access Management y Subscription cuentan con una rama de trabajo propia, con su código implementado, que aún se encuentra pendiente de integración a `develop` mediante Pull Request:

| Historia / Tarea | Descripción | Rama | Autor |
|---|---|---|---|
| US01, US02 | Registro de usuario, inicio de sesión y seguridad con JWT | `feature/US01-US02-auth` | Mauricio Castillo Yataco |
| US03 | Recuperación de contraseña | `feature/US03-forgot-password` | Mauricio Castillo Yataco |
| US04 | Gestión de perfil y foto | `feature/US04-user-profile` | Mauricio Castillo Yataco |
| TS05 | Manejo global de errores y configuración base | `feature/TS05-error-handling` | Mauricio Castillo Yataco |
| TS06 | Anotaciones de acceso por rol | `feature/TS06-role-access` | Mauricio Castillo Yataco |
| US24 | Planes de suscripción | `feature/US24-subscription-plans` | Mauricio Castillo Yataco |

##### Aplicación móvil

El repositorio `gethics-mobile-app` establece la base de la aplicación en Kotlin con Jetpack Compose: estructura por contextos, Design System (colores, tipografía y componentes reutilizables), navegación con barra inferior, capa de red con Retrofit y persistencia local con Room para el modo offline. Como primera funcionalidad completa se implementó el registro de evento sanitario (US11), conectada al servicio del backend.

| Elemento | Descripción | Autor | Fecha | Commit | Pull Request |
|---|---|---|---|---|---|
| Base del proyecto | Estructura Android, navegación, tema, componentes compartidos y esqueleto de todos los contextos | Juan José Meza Huanacune | 04/10/2026 | `aa2af6d` | — |
| US11 | Pantalla y lógica de registro de evento sanitario, con validación de fecha y pruebas unitarias | Juan José Meza Huanacune | 04/10/2026 | `896d9eb` | #1 |

Las demás pantallas (autenticación, inventario, calendario sanitario, historial clínico, módulo veterinario, finanzas, reportes y planes) se encuentran creadas en la estructura del proyecto con un componente provisional, a la espera de su implementación en los siguientes Sprints.

<div align="center">
  <p><b>Gráfico</b>: Historial de commits de la rama develop — gethics-mobile-app</p>
  <img src="images/mobile-commits.png" alt="Commits de la app móvil" width="800">
  <p><i><b>Fuente</b>: GitHub, repositorio gethics-mobile-app.</i></p>
</div>

<div align="center">
  <p><b>Gráfico</b>: Pantalla de registro de evento sanitario (US11) en ejecución</p>
  <img src="images/mobile-us11.png" alt="Pantalla US11 en la app móvil" width="260">
  <p><i><b>Fuente</b>: Elaboración propia, emulador de Android Studio.</i></p>
</div>

##### Landing Page

El repositorio `gethics-landing-page` contiene el sitio estático de Gethics, que implementa el diseño definido en la sección 3.1.3 con contenido tomado de los Capítulos I y II: propuesta de valor, segmentos objetivo, funcionalidades, modelo de negocio y equipo. Fue desarrollado por Nadhim Abigail Raymundo Villarroel en tres versiones sucesivas el 04/10/2026.

<div align="center">
  <p><b>Gráfico</b>: Historial de commits — gethics-landing-page</p>
  <img src="images/landing-commits.png" alt="Commits del Landing Page" width="800">
  <p><i><b>Fuente</b>: GitHub, repositorio gethics-landing-page.</i></p>
</div>

---

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

##### Estrategia de pruebas

| Producto | Herramientas | Tipos de prueba | Ejecución |
|---|---|---|---|
| Web Services | JUnit, Mockito, Spring Boot Test (`@DataJpaTest`, `@WebMvcTest`, `@SpringBootTest`) y base PostgreSQL 16 | Unitarias de dominio, de servicios de aplicación, de controladores (capa web), de persistencia y de flujo completo | `./mvnw verify` y GitHub Actions |
| Aplicación móvil | JUnit 4 | Unitarias de ViewModel y de Repository, con dobles de prueba para el servicio de red | `./gradlew test` |

##### Pipeline de integración continua

El workflow `CI` del repositorio `gethics-backend` se ejecuta en cada Pull Request y en cada push a `develop` o `main`. Levanta un contenedor de PostgreSQL 16 y realiza tres pasos en orden: configuración de Java 21, verificación de estilo con Checkstyle (`./mvnw -B checkstyle:check`) y compilación con ejecución de todas las pruebas (`./mvnw -B verify`). Si alguno de estos pasos falla, el Pull Request no debe integrarse.

<div align="center">
  <p><b>Gráfico</b>: Ejecución del pipeline de CI en GitHub Actions — gethics-backend</p>
  <img src="images/github-actions.png" alt="GitHub Actions del backend" width="800">
  <p><i><b>Fuente</b>: GitHub Actions, repositorio gethics-backend.</i></p>
</div>

##### Suite de pruebas del backend

En la rama `develop` el backend cuenta con **37 clases de prueba y 223 casos de prueba**, distribuidos por bounded context de la siguiente manera:

| Bounded context | Clases de prueba | Casos de prueba | Qué cubre |
|---|---:|---:|---|
| Sanitary Tracking | 19 | 132 | Historial clínico, eventos sanitarios, calendario, recordatorios de vacunación (agregado, servicios, controladores, persistencia y flujo completo) |
| Analytics & Alerts | 13 | 75 | Análisis de tendencias, generación y envío de alertas, configuración y trabajo periódico |
| Veterinary Care | 3 | 10 | Asignación veterinario-cliente y consulta de clientes y pacientes |
| Financial Management | 1 | 5 | Agregado de gestión financiera y registro de transacciones |
| Aplicación (arranque) | 1 | 1 | Carga del contexto de Spring |
| **Total** | **37** | **223** | |

Las pruebas se organizan en cuatro niveles: pruebas de dominio, que verifican las reglas de negocio de los aggregates y entidades (por ejemplo, `ClinicalHistoryTest` y `ReminderTest`); pruebas de servicios de aplicación (`ClinicalHistoryCommandServiceImplTest`, `SanitaryCalendarQueryServiceImplTest`); pruebas de controladores (`SanitaryEventControllerTest`, `SanitaryCalendarControllerTest`); y pruebas de persistencia y de flujo completo (`VaccinationReminderEndToEndTest`, `AlertFlowTest`).

<div align="center">
  <p><b>Gráfico</b>: Resultado de la ejecución de las pruebas del backend (./mvnw verify)</p>
  <img src="images/backend-test.png" alt="Resultado de pruebas del backend" width="800">
  <p><i><b>Fuente</b>: Elaboración propia, terminal.</i></p>
</div>

##### Suite de pruebas de la aplicación móvil

La aplicación móvil cuenta con **2 clases de prueba y 9 casos de prueba** correspondientes a la funcionalidad US11:

| Clase de prueba | Casos | Qué verifica |
|---|---:|---|
| `RegisterEventViewModelTest` | 5 | La fecha de ayer y de hoy son válidas; la fecha de mañana es rechazada; la fecha se envía al backend en formato ISO con segundos; si la fecha es futura, se muestra el mensaje de error y no se llama al backend. |
| `SanitaryRepositoryTest` | 4 | Una respuesta 201 devuelve éxito; una respuesta 400 muestra el mensaje del backend; un cuerpo no interpretable devuelve un mensaje genérico con el código HTTP; la falta de conexión devuelve un mensaje de error. |

Estas pruebas cubren las validaciones de la pantalla de registro y el manejo de errores de red, que son los puntos más sensibles del uso en campo con conectividad limitada. Aún no se cuenta con pruebas de interfaz (instrumentadas) ni con pruebas para los demás módulos, que se incorporarán conforme se implementen sus pantallas.

<div align="center">
  <p><b>Gráfico</b>: Resultado de las pruebas unitarias de la aplicación móvil</p>
  <img src="images/mobile-test.png" alt="Resultado de pruebas de la app móvil" width="800">
  <p><i><b>Fuente</b>: Elaboración propia, Android Studio.</i></p>
</div>

##### Verificación de estilo

El análisis estático con Checkstyle se ejecuta como paso independiente del pipeline antes de las pruebas, por lo que un Pull Request con violaciones de estilo (por ejemplo, un archivo sin salto de línea final) falla sin llegar a compilar. Durante el Sprint esto permitió detectar y corregir violaciones, como en el commit `5154f8b`: `style(veterinary): fix Checkstyle NewlineAtEndOfFile violations`.


#### 4.2.1.6. Execution Evidence for Sprint Review
En esta sección se presentan las evidencias de la ejecución y correcto funcionamiento de los productos digitales que integran la solución **Gethics** durante la revisión del Sprint. Se valida el cumplimiento de las Historias de Usuario priorizadas a través de capturas de pantalla de la **Aplicación Móvil**, la **Landing Page** y los **Web Services**.

---

#### 1. Evidencias de Ejecución de la Aplicación Móvil

Se verifica la ejecución de la aplicación móvil desarrollada en **Kotlin y Jetpack Compose** en un entorno de emulación/dispositivo físico Android, mostrando el flujo de interacción de los principales módulos.

* **Autenticación e Inicio de Sesión:** Pantalla de ingreso de credenciales para usuarios registrados (ganaderos y veterinarios).
* **Gestión del Hato (Livestock):** Vista de listado de bovinos registrados con detalle de estado de salud y ficha individual.
* **Registro de Eventos Sanitarios:** Formulario dinámico para el registro de vacunaciones, tratamientos y controles médicos.


---

#### 2. Evidencias de Ejecución de la Landing Page

Se confirma la disponibilidad pública de la **Landing Page** alojada en Vercel, verificando la maquetación responsive, navegación entre secciones informativas y acceso a la descarga del APK.


---

#### 3. Evidencias de Ejecución de Pruebas en Postman (Backend)

Ejecución exitosa de la colección de pruebas automatizadas sobre la API REST desplegada en Render, asegurando el correcto procesamiento de las peticiones HTTP y códigos de respuesta (`200 OK`, `201 Created`).


---

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

La API REST de Gethics está documentada con OpenAPI 3 (springdoc) y se publica con Swagger UI en `/docs` (JSON en `/v3/api-docs`). Una prueba automática (`OpenApiDocumentationTest`) falla si algún endpoint queda sin resumen, etiqueta o respuestas documentadas. A continuación se listan los **46 endpoints** vigentes, agrupados por módulo, con los códigos HTTP que puede devolver cada uno.

Nota: los endpoints `/api/v1/**` aún no exigen token JWT (historia TS08, a cargo de Mauricio); hasta entonces el dueño o el veterinario se indican como parámetro o en el cuerpo de la petición.

##### Auth

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| POST | `/auth/reset-password` | **Restablecer la contrasena.** US-03: define una nueva contrasena con el token recibido por correo. | 200, 400 |
| POST | `/auth/register` | **Registrar un usuario.** US-01: crea una cuenta con rol GANADERO o VETERINARIO. La contrasena se guarda cifrada. | 201, 400, 409 |
| POST | `/auth/login` | **Iniciar sesion.** US-02: valida las credenciales y devuelve un token JWT para usar como Bearer en el resto de endpoints. | 200, 400, 401 |
| POST | `/auth/forgot-password` | **Solicitar recuperacion de contrasena.** US-03: envia al correo un enlace de restablecimiento con vigencia limitada. | 200, 400, 404 |

##### Users

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| GET | `/users/me` | **Consultar mi perfil.** US-04: datos del usuario autenticado. | 200, 401, 404 |
| PUT | `/users/me` | **Editar mi perfil.** US-04: actualiza nombre y telefono del usuario autenticado. | 200, 400, 401 |
| GET | `/users/me/photo` | **Obtener mi foto de perfil.** Devuelve los bytes de la imagen con su content-type. | 200, 401, 404 |
| PUT | `/users/me/photo` | **Actualizar mi foto de perfil.** US-04: sube la imagen (multipart, parte file; maximo 2 MB). | 200, 400, 401 |

##### Livestock

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| PUT | `/api/v1/farms/{id}` | **Editar una granja.** US-32: actualiza nombre, ubicacion y tamano (tamano ausente = sin registrar). El nombre no puede repetirse entre las granjas del mismo dueno. | 200, 400, 404, 409 |
| GET | `/api/v1/animals/{id}` | **Obtener un animal.** Devuelve el animal sin importar su estado, para precargar el detalle o la edicion. | 200, 404 |
| PUT | `/api/v1/animals/{id}` | **Editar un animal.** Actualiza nombre, raza, sexo, fecha de nacimiento, peso, foto y, opcionalmente, la granja. No cambia el arete ni el QR. Solo se puede editar un animal ACTIVE. | 200, 400, 404, 409 |
| DELETE | `/api/v1/animals/{id}` | **Dar de baja un animal (baja logica).** Cambia el estado a INACTIVE sin borrar el registro ni su historial sanitario, y cancela sus eventos sanitarios programados. Responde 409 si el animal ya no esta ACTIVE. | 204, 404, 409 |
| PUT | `/api/v1/animals/{animalId}/farm` | **Asignar o mover un animal de granja.** Idempotente: repetir la misma granja no cambia nada. Cada cambio queda en el historial. | 200, 404 |
| GET | `/api/v1/farms` | **Listar granjas del dueno.** Devuelve las granjas del dueno ordenadas por nombre. | 200, 400 |
| POST | `/api/v1/farms` | **Registrar una granja.** Crea una granja para el dueno indicado. | 201, 400, 409 |
| GET | `/api/v1/animals` | **Listar y buscar animales.** Busca por arete, nombre o raza. Por defecto solo devuelve animales ACTIVE; usa status para ver otros estados. | 200, 400 |
| POST | `/api/v1/animals` | **Registrar un animal.** Crea un animal ACTIVE con arete unico y genera su codigo QR. | 201, 400, 404, 409 |
| POST | `/api/v1/animals/{id}/sale` | **Registrar la venta de un animal.** US-30: marca el animal como SOLD con su precio y fecha, conserva su historial, cancela sus eventos sanitarios programados y registra un ingreso (categoria 'Venta de ganado') en Finance. El dueno sale de la granja del animal; si no tiene granja, hay que enviar ownerId. | 201, 400, 404, 409 |
| GET | `/api/v1/farms/{farmId}/animals` | **Listar animales de una granja.** Por defecto solo animales ACTIVE; usa status para ver otros estados. | 200, 400, 404 |
| GET | `/api/v1/animals/{animalId}/farm-history` | **Historial de granjas del animal.** Cambios de granja del mas antiguo al mas reciente. | 200, 404 |
| GET | `/api/v1/animals/qr/{code}` | **Buscar un animal por su codigo QR.** US-29: devuelve el animal cuyo QR tiene ese codigo (sin distinguir mayusculas ni espacios), sin importar su estado. | 200, 404 |

##### Sanitary

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| POST | `/api/v1/animals/{animalId}/sanitary-events` | **Registrar un evento sanitario.** US-11: registra un evento ya ocurrido (vacuna, tratamiento, enfermedad, chequeo u otro). Con clientRequestId es idempotente (US-35): el primer envio responde 201 y un reintento identico 200. | 200, 201, 400, 409 |
| POST | `/api/v1/animals/{animalId}/sanitary-events/{eventId}/complete` | **Completar un evento programado.** Registra como aplicado el mismo evento programado (SCHEDULED a COMPLETED) sin crear uno nuevo. | 200, 400, 404, 409 |
| POST | `/api/v1/animals/{animalId}/sanitary-events/{eventId}/cancel` | **Cancelar un evento programado.** US-33: cambia el evento de SCHEDULED a CANCELLED sin borrarlo; queda en el historial clinico y sale del calendario y de los recordatorios. | 200, 404, 409 |
| POST | `/api/v1/animals/{animalId}/sanitary-events/scheduled` | **Programar un evento sanitario.** US-12/US-13: programa un evento futuro; genera recordatorios de vacunacion. Con clientRequestId es idempotente (US-35). | 200, 201, 400, 409 |
| GET | `/api/v1/sanitary-calendar` | **Calendario sanitario del mes.** US-12: eventos sanitarios programados del mes indicado. | 200, 400 |
| GET | `/api/v1/animals/{animalId}/clinical-history` | **Consultar el historial clinico de un animal.** US-14: todos los eventos sanitarios del animal en orden cronologico (incluye programados y cancelados). Se conserva aunque el animal haya sido dado de baja (US-08). Sin eventos devuelve 200 con un mensaje de sin registros. | 200, 400 |

##### Veterinary

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| POST | `/api/v1/vet/patients/{patientId}/care` | **Registrar una atencion veterinaria.** US-19 / TS07: valida que el paciente exista, este activo y sea de un cliente asignado al veterinario; guarda la atencion, la agrega al historial clinico del animal (visible para el ganadero) y, si trae proximo control futuro, lo programa como CHECKUP en el calendario sanitario. Es idempotente por clientRequestId: 201 la primera vez y 200 en un reintento identico. | 200, 201, 400, 403, 404, 409, 503 |
| POST | `/api/v1/vet/care/sync` | **Sincronizar atenciones veterinarias en lote.** US-19 / US-35: procesa hasta 100 atenciones registradas sin conexion. Cada item devuelve su resultado (CREATED, DUPLICATE, CONFLICT, REJECTED por regla de negocio, o FAILED si el historial no se pudo actualizar y hay que reintentar); un item fallido no detiene al resto. | 200, 400 |
| POST | `/api/v1/vet/assignments` | **Asignar un cliente a un veterinario.** US-17: vincula un ganadero (cliente) con un veterinario. | 201, 400, 409 |
| GET | `/api/v1/vet/clients` | **Listar los clientes asignados a un veterinario.** US-17: clientes con asignacion activa. Sin clientes devuelve 200 con un mensaje. | 200, 400 |
| GET | `/api/v1/vet/clients/{clientId}/animals` | **Consultar los pacientes de un cliente.** US-18 / TS07: animales activos del cliente (datos reales del modulo de ganaderia) con el resumen de su historial clinico. Los animales dados de baja no aparecen. El cliente debe estar asignado al veterinario. | 200, 403 |

##### Veterinary Assignments

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| DELETE | `/api/v1/vet/assignments/{id}` | **Desvincular un cliente del veterinario.** US-34: desvincula al cliente (la asignacion pasa a INACTIVE); el cliente deja de aparecer en la lista de clientes activos del veterinario. No borra animales ni su historial clinico. | 204, 404 |

##### Finance

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| GET | `/api/v1/finances` | **Balance economico del ganadero.** Devuelve ingresos, egresos, saldo y movimientos activos. Sin from/to usa todo el historial; con from y to filtra el periodo. Los movimientos anulados no cuentan. Si no hay movimientos devuelve 200 con un mensaje. | 200, 400 |
| POST | `/api/v1/finances` | **Registrar un ingreso o egreso.** Crea un movimiento financiero del ganadero (INCOME o EXPENSE) con monto, fecha y categoria. | 201, 400 |
| POST | `/api/v1/finances/{id}/void` | **Anular un movimiento financiero.** US-31: marca el movimiento como anulado sin borrarlo; deja de sumar en el balance. | 204, 400 |

##### IoT

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| POST | `/api/v1/devices/{code}/readings` | **Registrar una lectura del sensor.** Ingesta HTTP de una lectura (metrica y valor) para un dispositivo ya vinculado, identificado por su codigo. | 201, 400, 404 |
| POST | `/api/v1/devices/link` | **Vincular un dispositivo IoT.** US-23: vincula un dispositivo compatible a un ganadero mediante su codigo unico. | 201, 400, 409 |
| GET | `/api/v1/devices` | **Listar los dispositivos de un ganadero.** Devuelve los dispositivos del ganadero con su estado actual (CONNECTED o DISCONNECTED). | 200, 400 |
| GET | `/api/v1/devices/{id}/readings` | **Consultar las lecturas de un dispositivo.** US-37: lecturas paginadas, de la mas reciente a la mas antigua. Sin lecturas devuelve 200 con content vacio. | 200, 400, 404 |

##### Analytics

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| GET | `/api/v1/reports` | **Reporte y estadisticas del ganado.** US-20: indicadores de salud, productividad y finanzas del ganadero en el rango from-to (formato yyyy-MM-dd). | 200, 400, 404 |
| GET | `/api/v1/reports/export` | **Exportar el reporte del ganado en CSV.** US-39: descarga el mismo reporte del periodo como archivo CSV (text/csv, UTF-8) con Content-Disposition attachment. | 200, 400, 404 |
| GET | `/api/v1/alerts` | **Listar las alertas de tendencia del ganadero.** US-21: alertas automaticas generadas por tendencias, de la mas reciente a la mas antigua. Un ownerId sin alertas devuelve la lista vacia. | 200, 400 |

##### Notifications

| Método | Ruta | Descripción | Códigos HTTP |
|---|---|---|---|
| GET | `/api/v1/users/{userId}/notification-preference` | **Consultar la preferencia de notificaciones push.** Indica si el usuario tiene habilitadas las notificaciones push. | 200, 400 |
| PUT | `/api/v1/users/{userId}/notification-preference` | **Actualizar la preferencia de notificaciones push.** Activa o desactiva las notificaciones push del usuario. | 200, 400 |
| POST | `/api/v1/notifications` | **Enviar una notificacion push.** US-22: envia una notificacion al usuario si tiene las push habilitadas; si no, responde 201 con el resultado SKIPPED_DISABLED; si el proveedor falla, DELIVERY_FAILED. | 201, 400 |


#### 4.2.1.8. Software Deployment Evidence for Sprint Review
Durante el presente Sprint, el equipo llevó a cabo el aprovisionamiento, configuración e integración del entorno de despliegue continuo para los tres productos digitales principales que conforman la solución **Gethics**: la **Landing Page**, los **Web Services (Backend)** y la **Aplicación Móvil**.

Las actividades realizadas abarcaron desde la gestión de cuentas y creación de proyectos en las plataformas cloud correspondientes, hasta la configuración de variables de entorno, pipelines de compilación automática y distribución de los artefactos ejecutables.

---

#### 1. Despliegue de la Landing Page

Para la Landing Page se utilizó **Vercel** como proveedor de hosting cloud, debido a su integración nativa con repositorios de GitHub y su capacidad de despliegue continuo (CD) ante eventos de push en la rama principal.

* **Paso 1:** Vinculación del repositorio del proyecto en Vercel y selección de la rama principal (`main`).
* **Paso 2:** Configuración de los parámetros de build (Framework Preset: HTML/CSS/JS) y directorio raíz.
* **Paso 3:** Ejecución del pipeline automático y verificación de disponibilidad mediante el dominio público generado por la plataforma.

![Despliegue de Landing Page en Vercel](images/landingdeploy.png)
*Figura 4.X. Estado del despliegue exitoso de la Landing Page en Vercel y confirmación de la URL pública de producción.*

---

#### 2. Despliegue de los Web Services (Backend)

El backend, desarrollado en **Spring Boot** con Java 21, se desplegó en **Render** integrando una base de datos PostgreSQL gestionada. Se configuró un entorno de producción optimizado mediante el perfil `prod` y variables de entorno para resguardar las credenciales de conexión.

* **Paso 1:** Creación del Web Service en Render y vinculación directa con el repositorio `gethics-backend` en la rama `main` / `develop`.
* **Paso 2:** Configuración de las variables de entorno dentro del panel del Cloud Provider:
  * `SPRING_PROFILES_ACTIVE`: `prod`
  * `DB_URL`: `jdbc:postgresql://<host-render>:<port>/<database>`
  * `DB_USER`: `<usuario-bd>`
  * `DB_PASSWORD`: `<password-bd>`
* **Paso 3:** Definición del comando de compilación (`./mvnw clean package -DskipTests`) y comando de inicio (`java -jar target/*.jar`).
* **Paso 4:** Verificación de la compilación exitosa, despliegue de contenedores y prueba de disponibilidad de los endpoints mediante la especificación OpenAPI / Swagger.

![Configuración y Estado del Backend en Render](images/backenddeploy.png)
*Figura 4.X. Panel de control en Render mostrando los logs de compilación exitosa y la ejecución activa de los Web Services.*

---

#### 3. Distribución de la Aplicación Móvil (Android)

La aplicación móvil desarrollada en **Kotlin y Jetpack Compose** fue compilada en su variante de lanzamiento (`release`) para la generación del paquete instalable (`.apk`).

* **Paso 1:** Configuración de la URL base del backend de producción dentro de la capa de datos de la aplicación (`BASE_URL`).
* **Paso 2:** Ejecución del comando de construcción del paquete ejecutable:
  ```bash
  ./gradlew assembleRelease
  ```

#### 4.2.1.9. Team Collaboration Insights during Sprint
Durante el desarrollo del presente Sprint, el equipo **JamSell** mantuvo una dinámica de trabajo altamente colaborativa y distribuida de manera equitativa entre los tres productos digitales principales de la solución **Gethics**: la **Landing Page**, los **Web Services (Backend)** y la **Aplicación Móvil**.

Para garantizar la transparencia, trazabilidad y sincronización en la ejecución de las tareas, la gestión del código fuente y el flujo de integración se respaldaron mediante analíticos de colaboración, métricas de commits y Pull Requests dentro de los repositorios de GitHub.

#### 1. Analíticos de Colaboración y Commits en GitHub

Las métricas e historial de commits reflejan la participación activa y constante de los integrantes del equipo en los repositorios de cada producto digital durante las fases de desarrollo, integración y despliegue del Sprint.

![Historial de Commits - Landing Page](images/CommitsLanding.png)
*Figura 4.X. Historial de commits y contribuciones en el repositorio de la Landing Page.*

![Historial de Commits - Web Services (Backend)](images/CommitsBackend.png)
*Figura 4.X. Historial de commits y flujo de integración en el repositorio del Backend (Spring Boot).*

![Historial de Commits - Aplicación Móvil](images/CommitsAppMobile.png)
*Figura 4.X. Historial de commits y desarrollo de funcionalidades en el repositorio de la Aplicación Móvil (Android).*

---

#### 2. Interpretación de los Analíticos por Integrante

A partir de los analíticos y registros registrados en las plataformas de control de versiones, se detalla el aporte específico de cada miembro del equipo en los distintos frentes de trabajo:

| Integrante | Código Student | Responsabilidades y Aportes en la Implementación |
| :--- | :--- | :--- |
| **Castillo Yataco, Mauricio Sebastian** | U202113229 | Lideró la maquetación responsive, estructuración HTML/CSS y despliegue continuo de la **Landing Page** en Vercel, asegurando la alineación con la propuesta de valor y las secciones informativas. |
| **Pillaca Vidal, Luis Angel** | U202315654 | Estructuró los pipelines de **Deployment**, aprovisionamiento de servicios cloud (Render), configuración de variables de entorno de producción y apoyo en la arquitectura del **Backend Spring Boot**. |
| **Salazar Miranda, Mateo Paolo** | U202315171 | Implementó las capas del **Backend (Web Services)** en Spring Boot, incluyendo controladores REST, servicios y persistencia de datos con PostgreSQL para los módulos de ganado y eventos sanitarios. |
| **Raymundo Villarroel, Nadhim Abigail** | U202318001 | Desarrolló vistas y componentes UI en la **Aplicación Móvil (Kotlin & Jetpack Compose)**, integrando la navegación principal, consumo de API REST y manejo de estados del cliente. |
| **Meza Huanacune, Juan José** | U202320574 | Diseñó la lógica de negocio y validaciones en la **Aplicación Móvil**, la generación del paquete ejecutable (`.apk`) y la configuración del flujo de releases en GitHub. |

---

#### 3. Conclusión del Desempeño del Equipo

El análisis cuantitativo de los repositorios evidencia un trabajo sinérgico y equilibrado. Se logró cumplir con los criterios de aceptación establecidos en el Sprint Backlog mediante la integración fluida entre el frontend, backend y la aplicación móvil, garantizando la estabilidad de las entregas y la correcta implementación de las funcionalidades planificadas.

---

## 4.2.2. Sprint 2

Esta sección presenta el desarrollo correspondiente al segundo Sprint del proyecto **Gethics**. Se documentan la planificación de la iteración, la distribución de responsabilidades entre los integrantes del equipo, el Sprint Backlog, las evidencias de desarrollo y pruebas, la ejecución de las funcionalidades implementadas, la documentación de los servicios, el despliegue del software y las evidencias de colaboración del equipo durante el Sprint.

### 4.2.2.1. Sprint Planning 2

| Sprint Planning Background | Detalle |
|---|---|
| **Sprint #** | Sprint 2 |
| **Date** | 05/11/2026 |
| **Meeting Duration** | Aproximadamente 4 minutos y 30 segundos |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Meza Huanacune, Juan José |
| **Attendees (to planning meeting)** | Mauricio Sebastian Castillo Yataco / Mateo Paolo Salazar Miranda / Juan Jose Meza Huanacune / Luis Angel Pillaca Vidal / Nadhim Abigail Raymundo Villarroel |
| **Sprint 1 Review Summary** | Durante el Sprint 1 se estableció la base técnica y funcional de Gethics, avanzando en los principales bounded contexts del backend y en las primeras funcionalidades de la aplicación móvil. También se configuraron los repositorios, el flujo de integración continua, la documentación inicial de servicios y el Landing Page. Algunas funcionalidades quedaron implementadas en ramas independientes o parcialmente integradas, por lo que debían continuar durante el Sprint 2. |
| **Sprint 1 Retrospective Summary** | El equipo identificó la necesidad de mejorar la coordinación de las dependencias entre User Stories, mantener actualizada la rama `develop` antes de iniciar nuevas funcionalidades y evitar duplicar componentes compartidos entre distintas ramas. También se acordó continuar utilizando feature branches y Pull Requests para integrar los avances de forma controlada. |
| **Sprint Goal & User Stories** | Durante el Sprint 2 se planificó continuar con las User Stories asignadas a cada integrante, priorizando la implementación de las funcionalidades móviles, la integración con los Web Services ya desarrollados, la finalización de funcionalidades pendientes y la preparación de evidencias de desarrollo, pruebas, ejecución y despliegue para el Sprint Review. |
| **Sprint 2 Goal** | Completar e integrar las principales funcionalidades core de Gethics en la aplicación móvil y los Web Services, validar su funcionamiento mediante pruebas automatizadas y ejecución real, y preparar una versión suficientemente integrada de la solución para su revisión y validación durante la AV2. |
| **Sprint 2 Velocity** | El Sprint 2 toma como referencia el trabajo realizado durante el Sprint 1. La velocidad definitiva del Sprint se determinará a partir de las User Stories completadas e integradas al cierre de la iteración. |
| **Sum of Story Points** | Se mantienen como referencia las estimaciones registradas en el Product Backlog para las User Stories trabajadas durante la iteración. El detalle de Story Points se presenta en el Sprint Backlog 2. |

#### Distribución general del trabajo para el Sprint 2

La distribución del trabajo mantuvo como referencia los módulos y responsabilidades establecidos desde el Sprint anterior. Las User Stories desarrolladas durante esta iteración se distribuyeron entre los integrantes de acuerdo con las funcionalidades que cada uno venía trabajando y con las dependencias existentes entre los diferentes módulos del producto.

| Integrante | Área principal de trabajo durante Sprint 2 |
|---|---|
| Mauricio Sebastian Castillo Yataco | Identity & Access Management: registro, autenticación, recuperación de contraseña, perfil, roles y funcionalidades relacionadas con IAM. |
| Mateo Paolo Salazar Miranda | Gestión de ganado y granjas: registro, listado, búsqueda, edición, eliminación y asociación de animales con granjas. |
| Juan Jose Meza Huanacune | Gestión sanitaria y analítica: eventos sanitarios, calendario, recordatorios, historial clínico y alertas automáticas por tendencias. |
| Luis Angel Pillaca Vidal | Gestión financiera y módulo veterinario: transacciones, balance económico, clientes, pacientes y atención veterinaria. |
| Nadhim Abigail Raymundo Villarroel | Reportes, estadísticas, notificaciones, integración IoT y funcionalidades transversales de la aplicación móvil. |

Durante la ejecución del Sprint, algunas responsabilidades fueron ajustándose de acuerdo con el avance real de las ramas y las dependencias entre funcionalidades. Por esta razón, el detalle definitivo de las User Stories desarrolladas, su responsable, estado, Story Points y evidencias de implementación se presenta en las secciones **4.2.2.3. Sprint Backlog 2** y **4.2.2.4. Development Evidence for Sprint Review**.

---

## 4.2.2.2. Aspect Leaders and Collaborators

Para garantizar un flujo de trabajo ágil, transparente y con líneas claras de responsabilidad durante el Sprint 2, el equipo JamSell mantuvo la matriz de liderazgo y colaboración Leadership-and-Collaboration Matrix (LACX). Este artefacto asigna de manera explícita a un integrante del equipo como Líder (L) de un aspecto técnico o funcional específico, acompañado por uno o varios Colaboradores (C), optimizando así la toma de decisiones y la comunicación interna.

Para el Sprint 2, los aspectos considerados corresponden a las áreas clave dentro del alcance de la solución Gethics:

Identity & Access Management (IAM) / Auth & Subscriptions: Comprende el registro de usuarios, el inicio de sesión (JWT), la protección de endpoints con JWT, el control de acceso por rol, el cierre de sesión, la recuperación de contraseñas y la edición de perfil.
Domain Architecture & Core Animal Management: Involucra la baja lógica y edición de animales, la documentación de la API con Swagger y las pantallas de gestión del inventario ganadero en la aplicación.
Veterinary & Sanitary Management: Abarca el calendario sanitario, el registro de eventos, el historial clínico, las alertas por tendencia y la integración del veterinario con animales y sanidad (clientes asignados, pacientes y atención veterinaria).
Analytics, Financials & Notifications: Incluye el balance financiero, los reportes y estadísticas del ganado, la exportación del reporte y el sistema de notificaciones push.
IoT Monitoring & Technical Infrastructure: Comprende el versionado de la base de datos con Flyway, el despliegue en la nube, el release v1.0.0, el CI/CD y la integración de dispositivos IoT para la consulta de lecturas.

A continuación, se presenta la matriz Leadership-and-Collaboration Matrix (LACX) correspondiente al Sprint 2:

| Team Member (Last Name, First Name) | GitHub Username | Identity & Access Management (IAM) / Auth & Subscriptions | Domain Architecture & Core Animal Management | Veterinary & Sanitary Management | Analytics, Financials & Notifications | IoT Monitoring & Technical Infrastructure |
|---|---|---|---|---|---|---|
| Castillo Yataco, Mauricio Sebastian | M4uricioCastillo | L | C | C | C | C |
| Salazar Miranda, Mateo Paolo | mateossm | C | L | C | C | C |
| Meza Huanacune, Juan Jose | JuanMHZ12 | C | C | L | C | C |
| Pillaca Vidal, Luis Angel | luispillacavidal | C | C | C | C | L |
| Raymundo Villarroel, Nadhim Abigail | AbigailRV | C | C | C | L | C |

Leyenda: L = Leader (Líder del aspecto) | C = Collaborator (Colaborador)

La distribución definida en la matriz guarda directa concordancia con la asignación de User Stories y Technical Stories registradas en el Sprint Backlog 2, asegurando que cada integrante lidere las tareas centrales de su respectivo aspecto.

### 4.2.2.3. Sprint Backlog 2

**Responsable:** Mateo Paolo Salazar Miranda

En esta sección se documentará el Sprint Backlog correspondiente al Sprint 2, incluyendo las User Stories, Technical Stories, tareas, responsables, prioridades, Story Points y estado de avance de cada elemento seleccionado para la iteración.

### 4.2.2.4. Development Evidence for Sprint Review

Durante el Sprint 2, el equipo JamSell continuó con la implementación e integración de las funcionalidades de **Gethics**, tomando como punto de partida la arquitectura y los módulos desarrollados durante el Sprint anterior.

El desarrollo se realizó utilizando ramas de funcionalidad creadas a partir de `develop`, manteniendo la estrategia GitFlow definida por el equipo. Los cambios completados se integraron mediante Pull Requests, mientras que aquellas funcionalidades que todavía dependían de otros módulos permanecieron en sus respectivas feature branches hasta completar su integración.

Las principales evidencias de desarrollo correspondientes a esta iteración se encuentran distribuidas entre los repositorios de **Web Services / Backend** y **Mobile Application**.

#### Web Services / Backend

Durante el Sprint 2 se continuó ampliando el backend desarrollado con **Java 21 y Spring Boot**, manteniendo la organización mediante bounded contexts y la arquitectura Domain-Driven Design definida para el proyecto.

Uno de los principales avances realizados durante esta iteración fue la extensión de la funcionalidad correspondiente a **US21 - Alertas automáticas por tendencias**, perteneciente al bounded context `analytics`.

La implementación previa de US21 permitía representar tendencias y alertas dentro del dominio. Durante el Sprint 2 se agregó el flujo necesario para consultar las alertas almacenadas asociadas a un propietario mediante un endpoint REST.

| Historia | Descripción | Autor | Branch | Commit | Pull Request | Estado |
|---|---|---|---|---|---|---|
| US21 | Consulta de alertas automáticas generadas a partir de tendencias registradas | Juan José Meza Huanacune | `feature/US21-trend-alerts` | `923d60d` | #27 | Integrado a `develop` |

La funcionalidad incorporó el siguiente endpoint:

```http
GET /api/v1/alerts?ownerId={uuid}
```
El servicio permite recuperar las alertas asociadas a un propietario determinado. Cada alerta contiene información sobre la tendencia que la originó, su nivel de riesgo, estado, mensaje y fecha de creación.

Entre los principales elementos incorporados se encuentran:

- `GetAlertsByOwnerQuery`, utilizado para representar la consulta de alertas por propietario.
- `AlertQueryService`, encargado de definir las operaciones de consulta del bounded context.
- `AlertQueryServiceImpl`, responsable de recuperar y ordenar las alertas.
- `AlertController`, encargado de exponer el servicio mediante REST.
- `AlertResource`, representación individual de una alerta.
- `AlertListResource`, representación de la respuesta completa del endpoint.
- `AlertResourceAssembler`, encargado de transformar las entidades del dominio en recursos REST.
- Ajustes en los repositories para permitir la consulta de alertas mediante `ownerId`.
- Uso de `@EntityGraph` para recuperar la tendencia asociada a cada alerta y evitar inconvenientes relacionados con carga diferida.

La respuesta del endpoint mantiene la siguiente estructura:

```json
{
  "alerts": [
    {
      "id": "uuid",
      "trendId": "uuid",
      "trendType": "FINANCIAL",
      "riskLevel": "CRITICAL",
      "message": "Mensaje asociado a la alerta",
      "status": "PENDING",
      "createdAt": "2026-11-02T10:00:00Z"
    }
  ],
  "message": null
}
```

Cuando un propietario no posee alertas registradas, el servicio mantiene una respuesta HTTP `200 OK` y devuelve una colección vacía:

```json
{
  "alerts": [],
  "message": "No hay alertas registradas."
}
```

Asimismo, se incorporaron validaciones para los parámetros enviados al endpoint. La ausencia de `ownerId` o el uso de un identificador con formato inválido produce una respuesta HTTP `400 Bad Request`.

El desarrollo quedó registrado mediante el commit:

```text
923d60d feat(analytics): expose trend alerts endpoint
```

Posteriormente, la funcionalidad fue integrada a la rama `develop` mediante el **Pull Request #27**.

<div align="center">
  <p><b>Figura 4.X.</b> Pull Request #27 correspondiente a US21 integrado a develop.</p>
  <img src="images/sprint2-us21-backend-pr.png" alt="Pull Request US21 Backend Sprint 2" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-backend.</i></p>
</div>

Como parte de la documentación de los servicios, el endpoint también quedó disponible dentro de la documentación interactiva generada mediante **OpenAPI / Swagger UI**, permitiendo visualizar sus parámetros y ejecutar solicitudes directamente contra el backend.

<div align="center">
  <p><b>Figura 4.X.</b> Endpoint GET /api/v1/alerts documentado mediante Swagger UI.</p>
  <img src="images/sprint2-us21-swagger.png" alt="Swagger endpoint US21 alerts" width="800">
  <p><i><b>Fuente:</b> Swagger UI del backend de Gethics.</i></p>
</div>

#### Aplicación móvil

Durante el Sprint 2 también se avanzó con la implementación del flujo móvil correspondiente a **US21 - Alertas automáticas por tendencias** dentro de la aplicación desarrollada en **Kotlin y Jetpack Compose**.

La funcionalidad fue desarrollada en la rama:

```text
feature/US21-trend-alerts
```

El principal avance quedó registrado mediante el commit:

```text
0a2a785 feat(analytics): implement trend alerts mobile flow
```

| Historia | Descripción | Autor | Branch | Commit | Estado |
|---|---|---|---|---|---|
| US21 | Flujo móvil para consultar y visualizar alertas por tendencias | Juan José Meza Huanacune | `feature/US21-trend-alerts` | `0a2a785` | Implementado en feature branch; integración final pendiente |

La implementación respeta la arquitectura **MVVM con Repository** utilizada en la aplicación móvil, separando las responsabilidades correspondientes a acceso a datos, comunicación con la API, manejo de estado y presentación.

Los principales artefactos desarrollados fueron:

| Artefacto | Responsabilidad |
|---|---|
| `AlertListResponse.kt` | Define la estructura de respuesta recibida desde el backend y la información correspondiente a cada alerta. |
| `AlertService.kt` | Define mediante Retrofit la operación `GET /api/v1/alerts`. |
| `AlertRepository.kt` | Gestiona la comunicación con el servicio y transforma la respuesta en resultados utilizables por la aplicación. |
| `AlertsViewModel.kt` | Gestiona los estados de carga, éxito, error y ausencia de alertas. |
| `AlertsScreen.kt` | Implementa la interfaz gráfica destinada a visualizar las alertas. |
| `AlertFormat.kt` | Centraliza las funciones utilizadas para formatear información antes de mostrarla en la interfaz. |
| `ic_bell.xml` | Recurso gráfico utilizado para representar el acceso a las alertas. |
| `ic_alert_octagon.xml` | Recurso gráfico utilizado para alertas con niveles de riesgo altos. |
| `ic_alert_triangle.xml` | Recurso gráfico utilizado para alertas preventivas. |

La pantalla desarrollada contempla los principales estados que pueden producirse durante el consumo del servicio:

- Carga de información.
- Listado exitoso de alertas.
- Ausencia de alertas.
- Error durante la consulta.
- Reintento de la operación.

Cada alerta permite visualizar información relacionada con:

- Tipo de tendencia.
- Mensaje de la alerta.
- Nivel de riesgo.
- Estado de la alerta.
- Fecha de creación.

La representación visual diferencia los niveles de riesgo mediante iconografía. Los niveles `HIGH` y `CRITICAL` utilizan un indicador de mayor severidad, mientras que los niveles `LOW`, `MEDIUM` o desconocidos utilizan un indicador preventivo.

El diseño fue adaptado tomando como referencia los componentes visuales existentes en Figma para la sección de alertas recientes de Gethics, manteniendo coherencia con las tarjetas, bordes, tipografía, espaciado e iconografía empleados en las demás pantallas de la aplicación.

También se preparó el punto de acceso a la funcionalidad desde la pantalla de inventario mediante el callback opcional `onOpenAlerts`.

Esta decisión permitió mantener la funcionalidad desacoplada de los componentes compartidos de navegación mientras otros integrantes continuaban desarrollando modificaciones sobre dichos componentes.

#### Estado de integración de US21

Al momento de registrar esta evidencia, la implementación backend de US21 se encuentra integrada en la rama `develop` y disponible dentro de los Web Services del proyecto.

La implementación móvil se encuentra desarrollada y publicada en su feature branch. Su integración final depende de componentes compartidos de navegación, sesión y configuración que están siendo modificados paralelamente dentro del repositorio móvil.

Por esta razón, durante la implementación inicial se evitó modificar anticipadamente los siguientes componentes compartidos:

- `AppContainer`.
- `Routes`.
- `GethicsNavHost`.
- `SessionStorage`.
- `Constants`.

Una vez integradas las ramas que contienen dichas modificaciones, la funcionalidad podrá incorporarse a la navegación principal de la aplicación, obtener el `ownerId` correspondiente a la sesión activa y consumir directamente el endpoint desplegado del backend.

#### Consolidación de evidencias del Sprint 2

Al cierre del registro de evidencias, el equipo integró a `develop` los cambios de los cinco integrantes mediante Pull Requests. La siguiente tabla resume, por integrante, las funcionalidades integradas en los Web Services (`gethics-backend`), en la aplicación móvil (`gethics-mobile-app`) y en el Landing Page (`gethics-landing-page`) durante el Sprint 2 (desde el 05/11/2026), con sus commits y Pull Requests. La columna Integración indica la fecha en que cada Pull Request se integró a `develop`; en el Landing Page, que se publica desde `main`, indica la fecha de integración a `main`.

| Integrante | Producto | Funcionalidad | Commit | Pull Request | Integración |
|---|---|---|---|---|---|
| Castillo Yataco, Mauricio Sebastian | Web Services | IAM: registro, inicio de sesión con JWT y control de acceso por rol (US01, US02, TS06) | `159af0d` | #28 | 08/11/2026 |
| Castillo Yataco, Mauricio Sebastian | Aplicación móvil | Recuperación de contraseña y edición de perfil conectadas al backend (US03, US04) | `918304a` | #18 | 09/11/2026 |
| Salazar Miranda, Mateo Paolo | Web Services | Baja lógica de animales (US08) | `02ef731` | #37 | 10/11/2026 |
| Salazar Miranda, Mateo Paolo | Web Services | Venta de un animal, búsqueda por código QR y edición de granja (US29, US30, US32) | `e524dfc` | #40 | 10/11/2026 |
| Salazar Miranda, Mateo Paolo | Web Services | Integración del veterinario con animales y sanidad mediante fachadas ACL (TS07) | `b8910bd`, `81db4bb` | #40 | 10/11/2026 |
| Salazar Miranda, Mateo Paolo | Web Services | Documentación OpenAPI de todos los controllers y Swagger UI en `/docs` (TS04), configuración de pruebas y verificación de Flyway al arrancar (TS09) | `1c19887`, `5feb349`, `97b798e` | #40 | 10/11/2026 |
| Salazar Miranda, Mateo Paolo | Aplicación móvil | Baja de animal con diálogo de confirmación y textos ES / EN en las pantallas de animales (US08) | `7a8cdaa`, `3f5ce10`, `031db5d` | #24 | 10/11/2026 |
| Meza Huanacune, Juan José | Web Services | Alertas por tendencias (US21) | `923d60d` | #27 | 07/11/2026 |
| Meza Huanacune, Juan José | Web Services | Ajustes del módulo IAM: preservar el acceso a la API durante la migración a JWT y respaldo del servicio de correo | `8585d16`, `682952c`, `9c27f22` | #28, #29 | 08/11/2026 |
| Meza Huanacune, Juan José | Web Services | Cancelación de eventos sanitarios (US33) | `8dddcb9` | #35 | 09/11/2026 |
| Meza Huanacune, Juan José | Web Services | Registro idempotente de eventos sanitarios para la sincronización sin conexión (US35) | `5406844` | #36 | 09/11/2026 |
| Meza Huanacune, Juan José | Aplicación móvil | Flujo de alertas por tendencias (US21) | `0a2a785`, `d6aedfa` | #17 | 08/11/2026 |
| Meza Huanacune, Juan José | Aplicación móvil | Cancelación de eventos sanitarios (US33) | `0ed374d` | #19 | 09/11/2026 |
| Meza Huanacune, Juan José | Aplicación móvil | Sincronización de eventos sanitarios sin conexión (US35) | `94d6c97` | #20 | 10/11/2026 |
| Pillaca Vidal, Luis Angel | Web Services | Anulación de movimientos financieros (US31) y configuración de Flyway y de la conexión a la base de datos en la nube | `c588934`, `c7f843f` | #33 | 09/11/2026 |
| Pillaca Vidal, Luis Angel | Web Services | Desasignación de clientes del veterinario (US34) | `96af8c9` | #38 | 10/11/2026 |
| Pillaca Vidal, Luis Angel | Web Services | Versionado de la base de datos con Flyway y script inicial de migración (TS09) | `8f559ff` | #39 | 10/11/2026 |
| Pillaca Vidal, Luis Angel | Aplicación móvil | Desasignación de clientes del veterinario (US34) | `a97b71c` | #22 | 10/11/2026 |
| Pillaca Vidal, Luis Angel | Aplicación móvil | Anulación de movimientos financieros (US31) | `e5a9032` | #23 | 10/11/2026 |
| Raymundo Villarroel, Nadhim Abigail | Web Services | Edición de animal, balance económico por periodo, reportes y estadísticas, notificaciones push e integración IoT (US07, US16, US20, US22, US23) | `66c2bff`, `1e07fa3`, `fa1d5ba`, `a1257cc`, `3c391eb` | #21 a #25 | 06/11/2026 |
| Raymundo Villarroel, Nadhim Abigail | Web Services | Lecturas de un dispositivo con paginación (US37) y exportación del reporte en CSV (US39) | `5423cdf`, `304ecf1` | #34 | 09/11/2026 |
| Raymundo Villarroel, Nadhim Abigail | Aplicación móvil | Navegación, idiomas (ES / EN), ajustes de notificaciones, finanzas y reportes (US15, US16, US20, US22) | `fc6b276`, `0c229d0`, `06fe970` | #14, #15, #16 | 08/11/2026 |
| Raymundo Villarroel, Nadhim Abigail | Aplicación móvil | Dispositivos IoT con lecturas paginadas (US23, US37) y exportación del reporte en CSV (US39) | `39bc722`, `52cc396` | #21 | 10/11/2026 |
| Raymundo Villarroel, Nadhim Abigail | Landing Page | Rediseño de la versión publicada: portada a todo el ancho con degradado oscuro, logo en alta resolución, legibilidad y proporciones de las secciones y menú móvil a todo el ancho | `0f48602`, `01a9a18`, `e0d0f95`, `cb7c425`, `5d6f7ca`, `06de857` | #1 | 11/11/2026 |
| Raymundo Villarroel, Nadhim Abigail | Landing Page | Botones "Descargar app" conectados con el APK de la versión v1.0.0 publicada en GitHub Releases | `f943300` | #2 | 11/11/2026 |

Las pantallas de registro de usuario, inicio de sesión, registro, listado y edición de animales, calendario sanitario, historial clínico y registro de eventos sanitarios se integraron a `develop` al cierre del Sprint 1 (05/10/2026), y durante el Sprint 2 se conectaron con los Web Services y se ampliaron con los cambios de la tabla anterior.

**Elementos del Sprint 2 pendientes de integración en `develop` al 11/11/2026**

| Elemento | Responsable | Estado en `develop` |
|---|---|---|
| US-29, US-30, US-32 · Identificar un animal con código QR, registrar su venta y editar una granja (aplicación móvil) | Salazar Miranda, Mateo Paolo | Pendiente. Los Web Services ya están integrados (#40); las pantallas están en la rama `feature/US29-US30-US32-US36-app-animales`, aún sin integrar. |
| US-36 · Consultar los animales sin conexión | Salazar Miranda, Mateo Paolo | Pendiente. En la rama `feature/US29-US30-US32-US36-app-animales`, aún sin integrar. |
| TS08 · Proteger los endpoints con JWT | Castillo Yataco, Mauricio Sebastian | Pendiente. En `develop` los endpoints `/api/v1/**` siguen accesibles sin token. |
| US-38 · Cerrar sesión | Castillo Yataco, Mauricio Sebastian | Pendiente de confirmar. La aplicación tiene el botón "Cerrar sesión" en Perfil, que borra la sesión local, pero no hay un endpoint de cierre de sesión en los Web Services. |
| Ajuste de pruebas de US19 (rama `feature/US19-register-vet-care`) | Pillaca Vidal, Luis Angel | Pendiente. Un commit del 09/11/2026 sin integrar. |

En `develop`, las pantallas de clientes asignados y pacientes del veterinario, y la de planes de suscripción, son todavía provisionales.

Con esta consolidación, las evidencias del Sprint 2 mantienen la trazabilidad entre las User Stories del Product Backlog, las ramas de funcionalidad, los commits realizados y los cambios efectivamente integrados en los repositorios de Gethics.

<div align="center">
  <p><b>Figura 4.X.</b> Pull Requests del repositorio gethics-backend (página 1).</p>
  <img src="images/sprint2-backend-pull-requests.png" alt="Pull Requests del backend, página 1" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Pull Requests del repositorio gethics-backend (página 2, Pull Requests del Sprint 1).</p>
  <img src="images/sprint2-backend-pull-requests-pagina2.png" alt="Pull Requests del backend, página 2" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Pull Requests del repositorio gethics-mobile-app.</p>
  <img src="images/sprint2-app-pull-requests.png" alt="Pull Requests de la app móvil" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-mobile-app.</i></p>
</div>

En el tablero, algunas tarjetas figuran como terminadas aunque su código aún no está integrado en `develop`; el estado indicado en esta sección corresponde a `develop`.

<div align="center">
  <p><b>Figura 4.X.</b> Tablero del Sprint 2.</p>
  <img src="images/sprint2-trello-board.png" alt="Tablero Trello del Sprint 2" width="500">
  <p><i><b>Fuente:</b> Trello, tablero JamSell - Backlog & Sprints.</i></p>
</div>

---

### 4.2.2.5. Testing Suite Evidence for Sprint Review

Durante el Sprint 2, el equipo JamSell continuó utilizando pruebas automatizadas como mecanismo principal para validar la estabilidad de los **Web Services** y de la **aplicación móvil** antes de integrar nuevas funcionalidades a las ramas principales de los repositorios.

La estrategia de pruebas mantuvo el enfoque utilizado durante el Sprint anterior, incorporando nuevos casos conforme se desarrollaron y ampliaron las funcionalidades correspondientes a esta iteración. Además de las pruebas automatizadas, se realizaron validaciones de compilación y verificaciones contra el backend desplegado públicamente.

#### Estrategia de pruebas

| Producto | Herramientas | Tipos de prueba | Ejecución |
|---|---|---|---|
| Web Services / Backend | JUnit, Mockito y Spring Boot Test | Pruebas unitarias, servicios de aplicación, controllers, repositories, persistencia y flujos completos | `./mvnw test`, `./mvnw verify` y GitHub Actions |
| Aplicación móvil | JUnit | Pruebas unitarias de ViewModels, repositories y funciones auxiliares | `./gradlew testDebugUnitTest` |
| Compilación móvil | Gradle | Validación de compilación e integración de recursos | `./gradlew assembleDebug` |
| Web Services desplegados | Swagger UI, Spring Boot Actuator y solicitudes HTTP | Validación manual de disponibilidad, códigos HTTP y estructura de respuestas | Entorno público de staging en Render |

#### Pipeline de integración continua

El backend mantiene un workflow de integración continua mediante **GitHub Actions**, ejecutado sobre los Pull Requests y cambios integrados en las ramas principales del repositorio.

El pipeline permite comprobar automáticamente la calidad del código y la estabilidad del proyecto antes de integrar nuevas funcionalidades.

Entre las principales validaciones realizadas se encuentran:

- Configuración del entorno con Java 21.
- Verificación de estilo mediante Checkstyle.
- Compilación del proyecto.
- Ejecución de las pruebas automatizadas.
- Validación del resultado completo del build.

Una falla en cualquiera de estos pasos indica que los cambios deben ser corregidos antes de considerarse listos para integración.

#### Suite de pruebas del backend

Al momento de registrar las evidencias correspondientes al Sprint 2, el backend alcanzó un total de **441 casos de prueba automatizados**.

La ejecución completa finalizó sin fallos ni errores:

```text
Tests run: 441
Failures: 0
Errors: 0
Skipped: 0
```

Asimismo, el proceso de compilación y empaquetado del backend concluyó correctamente con el resultado:

```text
BUILD SUCCESS
```

Las pruebas cubren los diferentes bounded contexts implementados dentro de Gethics y permiten verificar reglas de dominio, servicios de aplicación, endpoints REST, persistencia y flujos completos.

<div align="center">
  <p><b>Figura 4.X.</b> Resultado de la ejecución completa de la suite de pruebas del backend durante el Sprint 2.</p>
  <img src="images/sprint2-backend-tests.png" alt="Pruebas Backend Sprint 2" width="800">
  <p><i><b>Fuente:</b> Elaboración propia, ejecución local del repositorio gethics-backend.</i></p>
</div>

#### Pruebas correspondientes a US21 en el backend

Como parte de la ampliación de **US21 - Alertas automáticas por tendencias**, se incorporaron y actualizaron pruebas destinadas a validar el flujo de consulta de alertas.

Las principales clases utilizadas fueron:

| Clase de prueba | Casos relevantes | Cobertura |
|---|---:|---|
| `AlertQueryServiceImplTest` | 2 | Consulta de alertas asociadas a un propietario y comportamiento cuando no existen resultados. |
| `AlertControllerTest` | 4 | Respuestas del endpoint REST y validación de parámetros enviados por el cliente. |
| `AlertFlowTest` | 12 | Flujo de alertas dentro del bounded context Analytics. |

Estas pruebas permiten comprobar distintos comportamientos de la funcionalidad, entre ellos:

- Recuperación de alertas asociadas a un `ownerId`.
- Consulta correcta cuando existen resultados.
- Respuesta válida cuando el propietario no cuenta con alertas.
- Ordenamiento de las alertas de acuerdo con su fecha de creación.
- Respuesta HTTP `200 OK` para solicitudes válidas.
- Respuesta HTTP `400 Bad Request` cuando falta el parámetro obligatorio `ownerId`.
- Respuesta HTTP `400 Bad Request` cuando el identificador enviado no contiene un UUID válido.
- Transformación correcta de las entidades del dominio hacia los recursos expuestos mediante REST.

De esta manera, el flujo incorporado durante el Sprint 2 quedó cubierto tanto a nivel de servicio de consulta como en la capa web y dentro del flujo general de Analytics.

#### Suite de pruebas de la aplicación móvil

Durante el Sprint 2, la aplicación móvil alcanzó un total de **159 pruebas unitarias**, ejecutadas correctamente sin fallos.

```text
Tests: 159
Failures: 0
Errors: 0
```

Dentro de este conjunto se encuentran las nuevas pruebas correspondientes a la implementación móvil de US21.

| Clase de prueba | Casos | Cobertura |
|---|---:|---|
| `AlertRepositoryTest` | 6 | Manejo de respuestas exitosas, errores HTTP y problemas durante la comunicación con el backend. |
| `AlertsViewModelTest` | 5 | Estados de carga, éxito, ausencia de alertas, error y reintento. |
| `AlertFormatTest` | 2 | Formato y transformación de la información utilizada por la interfaz. |
| **Total US21 Mobile** | **13** | |

Las pruebas del repository verifican la comunicación entre la aplicación y el servicio REST antes de que la información sea procesada por la capa de presentación.

Las pruebas del ViewModel permiten comprobar que la interfaz pueda representar correctamente los diferentes estados contemplados por la funcionalidad:

- Loading.
- Success.
- Empty.
- Error.
- Retry.

Por su parte, las pruebas de formato verifican el tratamiento de la información recibida desde el backend antes de ser presentada al usuario.


#### Validación de compilación de la aplicación móvil

Además de las pruebas unitarias, se realizó una compilación completa de la variante de depuración de la aplicación mediante Gradle:

```bash
./gradlew assembleDebug
```

La ejecución concluyó correctamente:

```text
BUILD SUCCESSFUL
```

Esta validación permitió comprobar que los componentes incorporados para US21, incluyendo los recursos gráficos, clases de datos, repository, ViewModel y pantalla, podían compilarse junto con el resto del proyecto sin introducir errores.

#### Validación del backend desplegado

Además de las pruebas automatizadas ejecutadas durante el desarrollo, se realizaron verificaciones sobre la instancia pública del backend desplegada mediante **Render**.

El servicio se encuentra disponible en:

```text
https://gethics-backend-staging-7qth.onrender.com
```

Para comprobar su disponibilidad se utilizó el endpoint de Spring Boot Actuator:

```http
GET /actuator/health
```

El servicio respondió correctamente:

```json
{
  "groups": [
    "liveness",
    "readiness"
  ],
  "status": "UP"
}
```

El resultado `UP` permite comprobar que la aplicación desplegada se encuentra ejecutándose y disponible para recibir solicitudes.


#### Validación del endpoint de alertas en staging

También se realizaron pruebas manuales sobre el endpoint implementado para US21:

```http
GET /api/v1/alerts?ownerId={uuid}
```

Los principales escenarios validados fueron:

| Escenario | Resultado esperado | Resultado obtenido |
|---|---|---|
| `ownerId` válido sin alertas registradas | `200 OK` con colección vacía | Correcto |
| `ownerId` válido | Respuesta con estructura definida por la API | Correcto |
| Parámetro `ownerId` ausente | `400 Bad Request` | Correcto |
| `ownerId` con formato UUID inválido | `400 Bad Request` | Correcto |

Debido a que la base de datos de staging todavía no cuenta con alertas registradas para el propietario utilizado durante las pruebas, la respuesta obtenida actualmente corresponde al estado vacío:

```json
{
  "alerts": [],
  "message": "No hay alertas registradas."
}
```

Este resultado permite comprobar que el contrato del endpoint desplegado coincide con el comportamiento implementado y validado mediante las pruebas automatizadas.

#### Validación mediante Swagger UI

Los Web Services desplegados también cuentan con documentación interactiva mediante **OpenAPI / Swagger UI**.

La documentación pública se encuentra disponible en:

```text
https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html
```

Durante las pruebas se verificó que:

- El endpoint `GET /api/v1/alerts` se encuentra publicado.
- El parámetro `ownerId` aparece definido como obligatorio.
- Swagger permite ejecutar solicitudes contra la instancia desplegada.
- Las respuestas mantienen el formato definido por la API.
- Los códigos HTTP obtenidos coinciden con los escenarios contemplados durante el desarrollo.


#### Resumen de pruebas del Sprint 2

A continuación, se consolidan los principales resultados registrados hasta el momento durante el Sprint 2:

| Evidencia | Resultado |
|---|---|
| Suite completa Backend | 441 tests |
| Backend Failures | 0 |
| Backend Errors | 0 |
| Backend Build | `BUILD SUCCESS` |
| `AlertQueryServiceImplTest` | 2 casos |
| `AlertControllerTest` | 4 casos |
| `AlertFlowTest` | 12 casos |
| Suite completa Mobile | 159 tests |
| Mobile Failures | 0 |
| `AlertRepositoryTest` | 6 casos |
| `AlertsViewModelTest` | 5 casos |
| `AlertFormatTest` | 2 casos |
| Total específico US21 Mobile | 13 casos |
| Mobile `assembleDebug` | `BUILD SUCCESSFUL` |
| Backend staging | `UP` |
| Consulta válida US21 | `200 OK` |
| `ownerId` ausente | `400 Bad Request` |
| UUID inválido | `400 Bad Request` |

Los resultados presentados corresponden al estado de los repositorios al momento de registrar estas evidencias.

Debido a que durante el Sprint 2 todavía existen feature branches de otros integrantes pendientes de integración, la cantidad total de pruebas puede incrementarse antes del cierre definitivo de la iteración.

Por este motivo, antes de la entrega final se realizará una nueva ejecución de las suites completas del backend y de la aplicación móvil para confirmar y, de ser necesario, actualizar los totales registrados en esta sección..

### 4.2.2.6. Execution Evidence for Sprint Review

Durante el Sprint 2 el equipo logró que la aplicación móvil consuma los Web Services en los módulos de autenticación, ganado, sanidad, alertas, finanzas, reportes, dispositivos IoT y exportación, además de la navegación con barra inferior y el cambio de idioma entre español e inglés. Las pantallas se ejecutaron en el emulador de Android Studio (Medium Phone, API 36) conectadas al backend, y los casos sin datos se comprobaron con periodos sin registros y con dispositivos sin lecturas. Las pantallas de clientes y pacientes del veterinario y de planes de suscripción siguen siendo provisionales y no se incluyen como evidencia.

| Módulo | Historias | Pantallas implementadas | Pull Requests (aplicación móvil) |
|---|---|---|---|
| Identity & Access | US01, US02, US03, US04 | Registro, inicio de sesión, recuperación y restablecimiento de contraseña, perfil | #4, #5, #18 |
| Gestión del ganado | US05, US06, US07, US08 | Registro, listado con búsqueda, detalle, edición y baja de animales | #10, #12, #13, #24 |
| Sanidad | US11, US12, US13, US14, US33, US35 | Registro de evento sanitario, calendario sanitario, programación de vacunación, historial clínico, cancelación de eventos y registro sin conexión con sincronización | #1, #2, #3, #6, #7, #8, #9, #19, #20 |
| Alertas | US21 | Listado de alertas por tendencias con estados de carga, vacío y error | #17 |
| Finanzas | US15, US16, US31 | Resumen de ingresos, gastos y resultado neto, registro y anulación de movimientos | #11, #15, #23 |
| Reportes | US20, US39 | Reporte del ganado por rango de fechas y exportación en CSV | #16, #21 |
| Dispositivos IoT | US23, US37 | Vinculación de dispositivos y lecturas paginadas del sensor | #21 |
| Navegación e idiomas | US22 | Barra de navegación inferior, idioma ES / EN y ajustes de notificaciones | #14 |

#### Identity & Access

El usuario se registra, inicia sesión, recupera su contraseña y edita su perfil. Cada pantalla se conecta con los endpoints de autenticación del backend.

<div align="center">
  <img src="images/sprint2-app-login.png" alt="Inicio de sesión" width="240">
  <img src="images/sprint2-app-registro.png" alt="Registro de usuario" width="240">
  <img src="images/sprint2-app-perfil-cerrar-sesion.png" alt="Perfil con la opción Cerrar sesión" width="240">
  <p><i><b>Figura 4.X.</b> Inicio de sesión, registro de usuario y perfil con la opción de cerrar sesión. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

#### Gestión del ganado

El ganadero registra animales, los busca en el listado (también por su código QR), consulta su ficha con el código QR del animal y edita sus datos. Desde la ficha puede registrar la venta del animal, editar la granja y darlo de baja.

<div align="center">
  <img src="images/sprint2-app-hato-listado.png" alt="Listado de animales" width="240">
  <img src="images/sprint2-app-hato-detalle.png" alt="Detalle de un animal" width="240">
  <img src="images/sprint2-app-hato-registro.png" alt="Registro de un animal" width="240">
  <p><i><b>Figura 4.X.</b> Listado, detalle y registro de animales. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

<div align="center">
  <img src="images/sprint2-app-detalle-animal-acciones.png" alt="Acciones sobre un animal" width="240">
  <img src="images/sprint2-app-editar-granja.png" alt="Editar granja" width="240">
  <p><i><b>Figura 4.X.</b> Acciones sobre un animal (venta, edición de granja y baja) y edición de una granja (US-08, US-29, US-30, US-32). <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

#### Sanidad y alertas

El usuario registra eventos sanitarios, consulta el calendario y el historial clínico de cada animal, programa vacunaciones y puede cancelar un evento. Cuando no hay conexión, el evento se guarda en el dispositivo y se sincroniza al recuperar la señal. La aplicación también lista las alertas por tendencias generadas por el backend.

<div align="center">
  <img src="images/sprint2-app-calendario.png" alt="Calendario sanitario" width="240">
  <img src="images/sprint2-app-historial.png" alt="Historial clínico" width="240">
  <img src="images/sprint2-app-alertas.png" alt="Alertas por tendencias" width="240">
  <p><i><b>Figura 4.X.</b> Calendario sanitario, historial clínico y alertas, en su estado sin registros. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

#### Finanzas y reportes

La pantalla de Finanzas muestra los ingresos, gastos y el resultado neto, y permite registrar un movimiento. La pantalla de Reportes genera el resumen del ganado para el rango de fechas elegido (finanzas, salud del hato y productividad). Cuando el periodo no tiene información suficiente, cada tarjeta lo indica con un mensaje.

<div align="center">
  <img src="images/sprint2-app-finanzas.png" alt="Resumen de finanzas" width="240">
  <img src="images/sprint2-app-reportes.png" alt="Reportes del ganado" width="240">
  <p><i><b>Figura 4.X.</b> Resumen de finanzas y reportes del ganado. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

#### Dispositivos IoT y exportación del reporte

Desde el ícono de sensor en Reportes se accede a los dispositivos IoT. El ganadero vincula un dispositivo con su código (por ejemplo, `COLLAR-001`) y al abrirlo ve sus lecturas recientes, con carga de más registros al desplazarse; si el dispositivo aún no reportó datos, la pantalla lo indica. El botón **Exportar reporte** descarga el reporte del rango seleccionado como archivo CSV y abre el menú de compartir; si no hay información en el periodo, la aplicación muestra el aviso del servidor y no genera archivo.

<div align="center">
  <img src="images/sprint2-app-dispositivos.png" alt="Dispositivos IoT" width="240">
  <img src="images/sprint2-app-lecturas.png" alt="Lecturas del dispositivo" width="240">
  <img src="images/sprint2-app-lecturas-vacio.png" alt="Dispositivo sin lecturas" width="240">
  <p><i><b>Figura 4.X.</b> Dispositivos vinculados, lecturas del sensor y estado sin lecturas. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

<div align="center">
  <img src="images/sprint2-app-exportar-compartir.png" alt="Exportación con menú de compartir" width="240">
  <img src="images/sprint2-app-exportar-sin-datos.png" alt="Exportación sin datos" width="240">
  <p><i><b>Figura 4.X.</b> Exportación exitosa y aviso cuando el periodo no tiene información. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

#### Navegación e idiomas

La aplicación cuenta con barra de navegación inferior (Hato, Calendario, Finanzas, Reportes y Perfil) y permite cambiar el idioma entre español e inglés. Las opciones de notificaciones se gestionan desde los ajustes.

<div align="center">
  <img src="images/sprint2-app-idioma-en.png" alt="Aplicación en inglés" width="240">
  <img src="images/sprint2-app-ajustes-notificaciones.png" alt="Ajustes de notificaciones" width="240">
  <p><i><b>Figura 4.X.</b> Aplicación en inglés y ajustes de notificaciones. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

#### Landing Page

Durante el Sprint 2 se rediseñó el Landing Page (Pull Request #1 de `gethics-landing-page`, integrado en `main` el 11/11/2026). Vercel publica la rama `main`, por lo que la nueva versión está disponible en https://gethics-landing-page.vercel.app. La captura corresponde a la página completa en un navegador de escritorio; el detalle de los cambios de diseño se describe en la sección 3.1.3.2.

<div align="center">
  <img src="images/sprint2-landing-pagina-completa.png" alt="Landing Page rediseñado, página completa" width="500">
  <p><i><b>Figura 4.X.</b> Landing Page rediseñado, página completa. <b>Fuente:</b> Elaboración propia, rama main de gethics-landing-page.</i></p>
</div>

#### Web Services en ejecución

Los endpoints se verificaron en Swagger UI antes de probarlos desde la aplicación. Las capturas corresponden al backend ejecutado en el entorno local.

<div align="center">
  <img src="images/sprint2-swagger-lista-endpoints.png" alt="Swagger, lista de endpoints" width="800">
  <p><i><b>Figura 4.X.</b> Endpoints de los módulos Analytics, Finance, IoT y Livestock. <b>Fuente:</b> Swagger UI del backend de Gethics.</i></p>
</div>

<div align="center">
  <img src="images/sprint2-swagger-devices-readings.png" alt="Swagger, lecturas de dispositivo" width="800">
  <p><i><b>Figura 4.X.</b> Consulta de lecturas de un dispositivo (US37). <b>Fuente:</b> Swagger UI del backend de Gethics.</i></p>
</div>

<div align="center">
  <img src="images/sprint2-swagger-export.png" alt="Swagger, exportación CSV" width="800">
  <p><i><b>Figura 4.X.</b> Exportación del reporte en CSV (US39). <b>Fuente:</b> Swagger UI del backend de Gethics.</i></p>
</div>

<div align="center">
  <img src="images/sprint2-swagger-registrar-granja.png" alt="Swagger, registrar granja" width="800">
  <p><i><b>Figura 4.X.</b> Registro de una granja. <b>Fuente:</b> Swagger UI del backend de Gethics.</i></p>
</div>

<div align="center">
  <img src="images/sprint2-swagger-asignar-granja.png" alt="Swagger, asignar granja" width="800">
  <p><i><b>Figura 4.X.</b> Asignación de un animal a una granja. <b>Fuente:</b> Swagger UI del backend de Gethics.</i></p>
</div>

### 4.2.2.7. Services Documentation Evidence for Sprint Review

**Responsable:** Mateo Paolo Salazar Miranda

En esta sección se documentarán los servicios implementados durante el Sprint 2 y las evidencias de su documentación.

Se deberá incluir la documentación de los endpoints disponibles mediante OpenAPI/Swagger, mostrando los principales grupos de servicios, operaciones HTTP, parámetros, cuerpos de solicitud y respuestas relevantes.

También se deberá indicar la URL pública utilizada para acceder a la documentación de los servicios desplegados.

### 4.2.2.8. Software Deployment Evidence for Sprint Review

**Responsable:** Nadhim Abigail Raymundo Villarroel

En el Sprint 2 se mantuvieron los ambientes de despliegue configurados en el Sprint 1 (ver 4.2.1.8). El Landing Page se volvió a desplegar en producción con su rediseño, y los Web Services incorporaron la conexión a la base de datos en la nube y el versionado del esquema con Flyway. La siguiente tabla resume el estado de cada producto al 11/11/2026.

| Producto | Ambiente | Plataforma | Origen del despliegue | URL pública | Estado al 11/11/2026 |
|---|---|---|---|---|---|
| Landing Page | Producción | Vercel | Rama `main` de `gethics-landing-page` | https://gethics-landing-page.vercel.app | Desplegado con el commit `efd30a7` (Pull Request #2) |
| Web Services | Staging | Render (contenedor Docker) | Repositorio `gethics-backend` | https://gethics-backend-staging-7qth.onrender.com (Swagger UI: https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html) | Desplegado; disponible según la validación de `/actuator/health` registrada en 4.2.2.5 |
| Base de datos | Producción | Supabase (PostgreSQL gestionado) | Esquema versionado con Flyway desde `gethics-backend` | Panel de administración, con acceso restringido al equipo: https://supabase.com/dashboard/project/xlcjmzvfdpggluhwkpfp | Desplegado y usado por los Web Services |
| Aplicación móvil | Distribución | GitHub Releases (APK) | Rama `develop` de `gethics-mobile-app` (commit `4db53eb`) | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/tag/v1.0.0 | Publicada la versión v1.0.0 con el APK `gethics-v1.0.apk`; consume los Web Services de staging |

#### 1. Despliegue del Landing Page

Vercel está vinculado al repositorio `gethics-landing-page`. Cada push a una rama genera un despliegue de vista previa (Preview) sobre el último commit enviado, y cada integración en `main` genera el despliegue de producción (Production) en el dominio público. Durante el Sprint 2 se registraron los siguientes despliegues, según los estados que Vercel reporta en GitHub:

| Commit | Cambio | Tipo de despliegue | Fecha y hora (Lima, UTC-5) | Estado |
|---|---|---|---|---|
| `e0d0f95` | Logo en alta resolución, legibilidad de las secciones y menú móvil a todo el ancho (incluye `0f48602` y `01a9a18`) | Preview | 11/11/2026 06:05 | Exitoso |
| `cb7c425` | Rediseño con portada a todo el ancho | Preview | 11/11/2026 06:15 | Exitoso |
| `5d6f7ca` | Ajuste del degradado de la portada | Preview | 11/11/2026 06:19 | Exitoso |
| `06de857` | Restauración del degradado oscuro de la portada | Preview | 11/11/2026 06:25 | Exitoso |
| `998d28f` | Integración del Pull Request #1 en `main` | Production | 11/11/2026 06:28 | Exitoso |
| `f943300` | Botones "Descargar app" conectados con el APK de la aplicación | Preview | 11/11/2026 13:28 | Exitoso |
| `efd30a7` | Integración del Pull Request #2 en `main` | Production | 11/11/2026 13:29 | Exitoso |

Los despliegues de vista previa permitieron revisar cada ajuste del diseño antes de integrarlo en `main`. La versión publicada se muestra en las capturas de las secciones 3.1.3.2 y 4.2.2.6.

<div align="center">
  <img src="images/sprint2-vercel-deploy.png" alt="Despliegue de producción del Landing Page en Vercel" width="800">
  <p><i><b>Figura 4.X.</b> Despliegue de producción del Landing Page en Vercel: estado Ready, rama <code>main</code>, commit <code>998d28f</code> (Pull Request #1) y dominio público gethics-landing-page.vercel.app. <b>Fuente:</b> Panel de Vercel, proyecto gethics-landing-page.</i></p>
</div>

#### 2. Despliegue de los Web Services

El backend se despliega en Render como contenedor a partir del `Dockerfile` del repositorio, que tiene dos etapas:

- **Compilación:** imagen `eclipse-temurin:21-jdk`, que descarga las dependencias y genera el `.jar` con `./mvnw -B package -DskipTests -Dcheckstyle.skip=true`. Las pruebas y Checkstyle no se repiten en esta etapa porque ya los ejecuta el pipeline de integración continua.
- **Ejecución:** imagen `eclipse-temurin:21-jre`, que expone el puerto 8080 y arranca la aplicación con `java -jar app.jar`.

El perfil `prod` (`application-prod.yaml`) toma la configuración de variables de entorno definidas en el panel de Render, de modo que las credenciales no se guardan en el repositorio:

| Variable | Uso |
|---|---|
| `SPRING_PROFILES_ACTIVE` | Activa el perfil `prod` |
| `DB_URL`, `DB_USER`, `DB_PASSWORD` | Conexión a la base de datos PostgreSQL |
| `JWT_SECRET` | Firma de los tokens de autenticación |
| `PORT` | Puerto del servicio (8080 por defecto) |

Cambios del Sprint 2 que afectan al despliegue:

- **Base de datos en la nube:** se configuró la conexión JDBC a una base PostgreSQL alojada en Supabase (https://supabase.com/dashboard/project/xlcjmzvfdpggluhwkpfp) y se añadió el archivo `.env.example` con las variables necesarias (commit `c7f843f`, Pull Request #33, 09/11/2026).
- **Versionado del esquema con Flyway:** el esquema se crea con el script `V1__init_schema.sql` (Pull Request #39, 10/11/2026), y Flyway aplica las migraciones al arrancar la aplicación, lo que se verifica con una prueba automatizada (commit `97b798e`, Pull Request #40).
- **Integración continua:** el workflow `CI` de GitHub Actions se ejecuta en cada push y Pull Request a `develop` y `main`, con Checkstyle, compilación y pruebas, antes de integrar los cambios.

La disponibilidad del servicio de staging se comprobó con `GET /actuator/health`, que respondió `"status": "UP"`, y con el endpoint de alertas (ver 4.2.2.5).

La documentación interactiva de los Web Services desplegados está publicada en Swagger UI: https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html

#### 3. Aplicación móvil

La aplicación apunta a los Web Services de staging mediante la constante `BASE_URL` (`https://gethics-backend-staging-7qth.onrender.com/`), por lo que las pantallas mostradas en 4.2.2.6 consumen el backend desplegado.

Al cierre del Sprint 2 se generó el APK de la aplicación desde Android Studio y se publicó como la versión **v1.0.0** en GitHub Releases el 11/11/2026, a partir de la rama `develop` (commit `4db53eb`). La release incluye el archivo `gethics-v1.0.apk` (43.7 MB), una descripción de los módulos incluidos, los pasos de instalación y las funcionalidades pendientes para el siguiente Sprint.

| Elemento | Valor |
|---|---|
| Versión | v1.0.0 (`versionName` 1.0, `versionCode` 1) |
| Página de la release | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/tag/v1.0.0 |
| Descarga directa del APK | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/download/v1.0.0/gethics-v1.0.apk |

Para instalarla, se descarga el APK en un celular Android y se permite la instalación de aplicaciones de orígenes desconocidos cuando el sistema lo solicita. Los cuatro botones "Descargar app" del Landing Page (menú, portada, modelo de negocio y bloque final) descargan este APK desde el Pull Request #2 de `gethics-landing-page`, integrado en `main` y publicado en Vercel el 11/11/2026.

### 4.2.2.9. Team Collaboration Insights during Sprint

Durante el Sprint 2 el equipo JamSell trabajó con ramas de funcionalidad creadas desde `develop` e integró los cambios mediante Pull Requests en los repositorios de Web Services, de la aplicación móvil y del Landing Page. Se registraron 16 Pull Requests integrados en el backend y 11 en la aplicación móvil entre el 05/11/2026 y el 10/11/2026, con participación de los cinco integrantes. En el Landing Page se integraron 2 Pull Requests en `main` el 11/11/2026, con el rediseño de la versión publicada y la conexión de los botones de descarga con el APK de la aplicación. A continuación se presentan los analíticos de colaboración de GitHub y su interpretación.

#### 1. Analíticos de colaboración y commits en GitHub

La gráfica Contributors de GitHub solo contabiliza los commits de la rama principal (`main`), que aún no recibe los cambios del Sprint 2. Por eso se presentan los grafos Network de cada repositorio, que muestran las ramas y su integración a `develop`, y el conteo de commits se obtuvo con git sobre `develop`.

<div align="center">
  <p><b>Figura 4.X.</b> Grafo Network del Sprint 2 — gethics-backend (07/11 al 10/11).</p>
  <img src="images/sprint2-insights-backend.png" alt="Network del backend, Sprint 2, parte 1" width="800">
  <p><i><b>Fuente:</b> GitHub Insights, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Grafo Network del Sprint 2 — gethics-backend (09/11 al 10/11, continuación).</p>
  <img src="images/sprint2-insights-backend-2.png" alt="Network del backend, Sprint 2, parte 2" width="800">
  <p><i><b>Fuente:</b> GitHub Insights, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Grafo Network del Sprint 2 — gethics-mobile-app.</p>
  <img src="images/sprint2-insights-app.png" alt="Network de la app móvil, Sprint 2" width="800">
  <p><i><b>Fuente:</b> GitHub Insights, repositorio gethics-mobile-app.</i></p>
</div>

#### 2. Interpretación de los analíticos por integrante

Commits (sin contar merges) registrados en `develop` (en el Landing Page, en `main`) desde el inicio del Sprint 2 (05/11/2026) hasta el 11/11/2026, agrupando los distintos nombres de autor que usa cada integrante:

| Integrante | Web Services | Aplicación móvil | Landing Page | Aportes principales |
|---|---:|---:|---:|---|
| Castillo Yataco, Mauricio Sebastian | 1 | 1 | 0 | Módulo IAM: registro, inicio de sesión con JWT y control de acceso por rol en el backend, y recuperación de contraseña y edición de perfil en la aplicación. |
| Salazar Miranda, Mateo Paolo | 7 | 3 | 0 | Baja lógica de animales; venta, búsqueda por código QR y edición de granja en el backend; documentación OpenAPI de toda la API e integración del veterinario con animales y sanidad; y baja de animal en la aplicación. |
| Meza Huanacune, Juan José | 6 | 4 | 0 | Alertas por tendencias, cancelación de eventos sanitarios y registro sin conexión con sincronización, tanto en el backend como en la aplicación, y ajustes del módulo IAM. |
| Pillaca Vidal, Luis Angel | 7 | 2 | 0 | Anulación de movimientos financieros y desasignación de clientes del veterinario, en el backend y en la aplicación, versionado de la base de datos con Flyway y conexión a la base de datos en la nube. |
| Raymundo Villarroel, Nadhim Abigail | 4 | 5 | 7 | Reportes, exportación en CSV, dispositivos IoT con lecturas paginadas, notificaciones, balance económico, navegación e idiomas y finanzas en la aplicación, y rediseño del Landing Page con la descarga del APK. |
| **Total** | **25** | **15** | **7** | |

Los analíticos muestran que el trabajo del Sprint 2 se concentró en dos frentes: los Web Services, donde se integraron los módulos de IAM, finanzas, reportes, notificaciones, IoT, ganado y sanidad, y la aplicación móvil, donde se implementaron las pantallas que consumen esos servicios. Al cierre del Sprint también se rediseñó el Landing Page publicado. La cantidad de commits no refleja por sí sola el tamaño del aporte, porque algunos integrantes agruparon su trabajo en commits más grandes y parte del código integrado en este Sprint se había escrito antes del 05/11/2026. Además, parte del trabajo de la aplicación permanece en ramas propias pendientes de integración.

#### 3. Dificultades de coordinación y acciones realizadas

La principal dificultad fue que varias ramas de la aplicación modificaban los mismos archivos compartidos (`AppContainer`, `Routes`, `GethicsNavHost` y los archivos de textos `strings.xml`), lo que producía conflictos al integrar. Otra dificultad fue que algunas funcionalidades dependían de otras ramas, por ejemplo las alertas, que necesitaban la navegación base. El equipo aplicó las siguientes acciones:

- Se acordó actualizar `develop` antes de iniciar cada rama y mantener una rama por historia de usuario, con nombre `feature/US<número>-<descripción>`.
- Los textos compartidos se integraron en la primera rama en entrar a `develop`, para que las siguientes ramas no los volvieran a modificar.
- Cuando `develop` cambió antes de integrar una rama, se actualizó la rama con `develop` resolviendo los conflictos sin perder los cambios de los demás integrantes, o se rehízo el cambio sobre la versión actualizada.
- Las dependencias entre ramas se resolvieron integrando primero la rama base (por ejemplo, navegación e idiomas antes de alertas).
- En el backend, cada Pull Request pasó el pipeline de integración continua (Checkstyle, compilación y pruebas) antes de integrarse. La aplicación móvil todavía no tiene un pipeline de integración continua; los errores de compilación detectados en `develop` se corrigieron en el Pull Request #24.

---

## 4.2.3. Sprint 3

### 4.2.3.1. Sprint Planning 3

El Sprint Planning correspondiente al Sprint 3 se realizó con la participación de todos los integrantes de JamSell. Durante la reunión se revisó el Product Backlog, se asignaron dos User Stories a cada integrante para el TB2 y se definió en qué aplicación se implementaría cada una: el flujo del ganadero en la aplicación Android (Kotlin y Jetpack Compose) y el flujo del veterinario en la nueva aplicación Flutter. Las historias de dispositivos IoT y reportes se implementaron principalmente en los Web Services.

La planificación permitió establecer el objetivo del Sprint y la capacidad de trabajo del equipo en Story Points, tomando como referencia el trabajo realizado durante el Sprint 2. Las historias fueron cargadas en el tablero de Trello en la lista **Sprint 3**.

A continuación, se presenta el resumen del Sprint Planning Meeting.

| Sprint Planning Background | Detalle |
|---|---|
| **Sprint #** | Sprint 3 |
| **Date** | 24/11/2026 |
| **Time** | 6:00 p. m. |
| **Meeting Duration** | Aproximadamente 12 minutos |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Castillo Yataco, Mauricio Sebastian |
| **Attendees (to planning meeting)** | Mauricio Sebastian Castillo Yataco / Mateo Paolo Salazar Miranda / Juan Jose Meza Huanacune / Luis Angel Pillaca Vidal / Nadhim Abigail Raymundo Villarroel |
| **Sprint 2 Review Summary** | Durante el Sprint 2 la aplicación móvil quedó conectada con los Web Services en los módulos de autenticación, ganado, sanidad, alertas, finanzas, reportes, dispositivos IoT y exportación en CSV, y se publicó la versión v1.0.0 del APK en GitHub Releases. Quedaron pendientes de integración las pantallas de identificación con código QR, venta, edición de granja y consulta de animales sin conexión (US-29, US-30, US-32 y US-36), la protección de los endpoints con JWT (TS08), el cierre de sesión (US-38) y el ajuste de pruebas de US-19. |
| **Sprint 2 Retrospective Summary** | El equipo identificó que varias ramas de la aplicación modificaban los mismos archivos compartidos (`AppContainer`, `Routes`, `GethicsNavHost` y `strings.xml`), lo que generaba conflictos al integrar. Se acordó mantener una rama por historia de usuario, actualizar `develop` antes de iniciar cada rama, realizar commits pequeños con un solo cambio cada uno y continuar integrando mediante Pull Requests. También se acordó iniciar la aplicación Flutter para el flujo del veterinario, manteniendo la aplicación Android para el flujo del ganadero. |
| **Sprint Goal & User Stories** | Durante el Sprint 3 se planificó el desarrollo de diez User Stories (US-40 a US-49), dos por integrante, orientadas a la sincronización de eventos sanitarios sin conexión, los filtros de movimientos financieros, animales, lecturas IoT y reportes, el detalle de animales y de clientes asignados, el historial de atenciones, las alertas de eventos sanitarios próximos y su reprogramación. |
| **Sprint 3 Goal** | Ampliar las funcionalidades de consulta y seguimiento de Gethics con filtros, vistas de detalle, alertas y reprogramación de eventos sanitarios, y reforzar la sincronización sin conexión, tanto en la aplicación Android como en la aplicación Flutter, integrándolas con los Web Services desplegados. |
| **Sprint 3 Velocity** | El Sprint 3 toma como referencia el trabajo realizado durante el Sprint 2. Como capacidad planificada se consideran 29 Story Points, distribuidos de forma equilibrada entre los cinco integrantes. |
| **Sum of Story Points** | 29 Story Points |

La carga del Sprint se distribuyó considerando entre 5 y 6 Story Points por integrante, con las estimaciones registradas en Trello:

| Integrante | User Stories | Story Points |
|---|---|---:|
| Luis Angel Pillaca Vidal | US-40 (3 SP), US-41 (3 SP) | 6 |
| Mauricio Sebastian Castillo Yataco | US-42 (3 SP), US-43 (2 SP) | 5 |
| Mateo Paolo Salazar Miranda | US-44 (3 SP), US-45 (3 SP) | 6 |
| Nadhim Abigail Raymundo Villarroel | US-46 (3 SP), US-47 (3 SP) | 6 |
| Juan Jose Meza Huanacune | US-48 (3 SP), US-49 (3 SP) | 6 |
| **Total** | **10 User Stories** | **29** |

El detalle de cada historia, sus tareas y su asignación se presenta en la sección **4.2.3.3. Sprint Backlog 3**.

### 4.2.3.2. Aspect Leaders and Collaborators

**Responsable:** Luis Angel Pillaca Vidal

Durante el Sprint 3, se definió una distribución de liderazgo técnico y funcional por aspectos para garantizar el cumplimiento de los criterios de aceptación, la consistencia de los contratos entre los Web Services y las aplicaciones móviles (Android y Flutter), y la correcta ejecución de las pruebas de integración y sincronización offline. La asignación de líderes y colaboradores se organiza mediante la matriz LACX presentada a continuación.

| Aspecto / Módulo | Líder (L) | Colaboradores (C) | Responsabilidades Clave en el Sprint 3 |
| :--- | :--- | :--- | :--- |
| **Arquitectura y Sincronización Offline** | Luis Angel Pillaca Vidal | Mauricio Sebastian Castillo Yataco, Mateo Paolo Salazar Miranda | Coordinar la estrategia de reintentos y cola de sincronización offline (`US-40`), asegurar la coherencia de estados locales (Room / SQLite) con el backend y validar la resolución de conflictos tras reconexión. |
| **Finanzas y Reportes Exportables** | Luis Angel Pillaca Vidal | Juan Jose Meza Huanacune | Liderar la lógica de filtrado financiero por tipo y rango de fechas (`US-41`), supervisar la integridad de los cálculos financieros y validar el filtrado previo a la exportación de reportes de ganado (`US-49`). |
| **Gestión de Ganado y Trazabilidad** | Mauricio Sebastian Castillo Yataco | Mateo Paolo Salazar Miranda, Luis Angel Pillaca Vidal | Estandarizar los criterios de búsqueda, filtrado por código/estado (`US-42`) y vista de detalle completo de animales (`US-43`), manteniendo paridad entre el flujo del ganadero (Android) y veterinario (Flutter). |
| **Gestión Veterinaria y Clientes (Flutter)** | Mateo Paolo Salazar Miranda | Mauricio Sebastian Castillo Yataco | Dirigir la implementación de las vistas de detalle de clientes asignados (`US-44`) y el historial cronológico de atenciones veterinarias (`US-45`), asegurando el manejo de estados vacíos y errores de red. |
| **Sanidad Animal y Alertas Preventivas** | Nadhim Abigail Raymundo Villarroel | Luis Angel Pillaca Vidal, Mateo Paolo Salazar Miranda | Coordinar la visualización de alertas de eventos sanitarios próximos (`US-46`) y el flujo de reprogramación (`US-47`), integrando su persistencia con la cola de sincronización offline. |
| **Monitoreo IoT y Telemetría** | Juan Jose Meza Huanacune | Luis Angel Pillaca Vidal | Supervisar los endpoints de consulta y filtrado de lecturas de dispositivos IoT por rango de fechas (`US-48`), asegurando tiempos de respuesta óptimos en los Web Services. |
| **Control de Calidad, CI y GitFlow** | Luis Angel Pillaca Vidal | Todo el equipo | Verificar el cumplimiento de estándares de código (Checkstyle en backend), gestionar la integración de ramas `feature/US<número>-<descripción>` hacia `develop` y coordinar las evidencias de pruebas para el Sprint Review. |

#### Matriz LACX - Sprint 3

La siguiente matriz detalla el nivel de participación de cada integrante del equipo en los distintos frentes del proyecto durante el Sprint 3, bajo la nomenclatura **L** (Líder), **A** (Aprobador / Revisor técnico), **C** (Colaborador) y **X** (Sin participación directa en el módulo):

| Aspecto / Frente de Trabajo | Luis Angel Pillaca Vidal | Mauricio Sebastian Castillo Yataco | Mateo Paolo Salazar Miranda | Nadhim Abigail Raymundo Villarroel | Juan Jose Meza Huanacune |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Finanzas y Movimientos (`US-41`)** | **L** | X | X | X | **C** |
| **Sincronización Offline (`US-40`)** | **L** | **C** | **C** | **C** | X |
| **Gestión de Ganado (`US-42`, `US-43`)** | **C** | **L** | **C** | X | X |
| **Flujo Veterinario - Flutter (`US-44`, `US-45`)** | **A** | **C** | **L** | X | X |
| **Sanidad y Alertas (`US-46`, `US-47`)** | **C** | X | **C** | **L** | X |
| **IoT y Reportes (`US-48`, `US-49`)** | **C** | X | X | X | **L** |
| **Integración `develop` y QA** | **L** | **C** | **C** | **C** | **C** |

> **Leyenda:** **L** = Líder del aspecto | **A** = Aprobador / Revisión de integración | **C** = Colaborador en desarrollo o pruebas | **X** = No participa directamente.

### 4.2.3.3. Sprint Backlog 3

**Responsable:** Mateo Paolo Salazar Miranda

El Sprint Backlog del Sprint 3 incorpora dos User Stories por integrante, agregadas al tablero de Trello para el TB2. Cada historia se asigna a una plataforma según el perfil del usuario: el flujo del **ganadero** se implementa en la aplicación Android (Android Studio) y el flujo del **veterinario** en la aplicación Flutter. Las historias de dispositivos IoT y reportes se implementan en los Web Services.

| Integrante | User Stories del Sprint 3 |
|---|---|
| Luis Angel Pillaca Vidal | US-40, US-41 |
| Mauricio Sebastian Castillo Yataco | US-42, US-43 |
| Mateo Paolo Salazar Miranda | US-44, US-45 |
| Nadhim Abigail Raymundo Villarroel | US-46, US-47 |
| Juan Jose Meza Huanacune | US-48, US-49 |

| Sprint # | Story Id | Story Title | Assigned To | Plataforma / flujo |
|---|---|---|---|---|
| Sprint 3 | US-40 | Reintentar sincronización de eventos sanitarios offline | Luis Angel Pillaca Vidal | Ganadero y Veterinario |
| Sprint 3 | US-41 | Filtrar movimientos financieros por tipo y rango de fechas | Luis Angel Pillaca Vidal | Ganadero |
| Sprint 3 | US-42 | Filtrar y buscar animales por código o estado | Mauricio Sebastian Castillo Yataco | Ganadero y Veterinario |
| Sprint 3 | US-43 | Consultar detalle completo de un animal | Mauricio Sebastian Castillo Yataco | Ganadero y Veterinario |
| Sprint 3 | US-44 | Ver detalle de un cliente asignado | Mateo Paolo Salazar Miranda | Veterinario (Flutter) |
| Sprint 3 | US-45 | Consultar historial de atenciones por cliente | Mateo Paolo Salazar Miranda | Veterinario (Flutter) |
| Sprint 3 | US-46 | Visualizar alertas de eventos sanitarios próximos | Nadhim Abigail Raymundo Villarroel | Ganadero y Veterinario |
| Sprint 3 | US-47 | Reprogramar un evento sanitario pendiente | Nadhim Abigail Raymundo Villarroel | Ganadero y Veterinario |
| Sprint 3 | US-48 | Filtrar lecturas de dispositivo por rango de fechas | Juan Jose Meza Huanacune | IoT / Monitoreo |
| Sprint 3 | US-49 | Filtrar reporte de ganado antes de exportar | Juan Jose Meza Huanacune | Ganadero |

> Los Story Points y el estado de las historias de los demás integrantes se registran en el tablero de Trello del equipo; en esta tabla solo se consignan los datos confirmados para el Sprint 3.

#### Historias de Mateo Paolo Salazar Miranda

Ambas historias pertenecen a la épica **EPIC-07 — Gestión Veterinaria y Clientes**, tienen **3 Story Points** cada una y se implementan en la aplicación Flutter del veterinario.

| Story Id | Story Title | Task Id | Task Title |
|---|---|---|---|
| US-44 | Ver detalle de un cliente asignado | US-44-T01 | Crear la pantalla de detalle del cliente asignado. |
| US-44 | Ver detalle de un cliente asignado | US-44-T02 | Mapear modelos y obtener datos desde el servicio/repositorio veterinario. |
| US-44 | Ver detalle de un cliente asignado | US-44-T03 | Validar estados de carga, error y ausencia de granjas. |
| US-45 | Consultar historial de atenciones por cliente | US-45-T01 | Definir el DTO/modelo de atención veterinaria para el historial. |
| US-45 | Consultar historial de atenciones por cliente | US-45-T02 | Implementar la consulta y ordenamiento de registros en el ViewModel. |
| US-45 | Consultar historial de atenciones por cliente | US-45-T03 | Mostrar estado vacío y manejo de errores de red. |

**US-44 · Ver detalle de un cliente asignado.** Permite que el veterinario consulte el detalle de un cliente asignado, con su información de contacto, granjas vinculadas y resumen de pacientes. Criterios de aceptación: (1) al seleccionar un cliente de su lista de asignados se visualizan los datos del cliente y sus granjas asociadas; (2) si el cliente no tiene granjas registradas, la pantalla lo informa sin interrumpir la vista.

**US-45 · Consultar historial de atenciones por cliente.** Permite que el veterinario revise el historial cronológico de atenciones realizadas a los animales de un cliente asignado. Criterios de aceptación: (1) las atenciones se muestran ordenadas por fecha con su diagnóstico o detalle principal; (2) si el cliente no tiene atenciones registradas, se muestra un mensaje indicando que no hay atenciones previas.

Además de US-44 y US-45, Mateo mantiene en la aplicación Flutter las historias del flujo veterinario que le corresponden de los Sprints anteriores: **US06** (listar y buscar animales, cubierta por el listado de la pestaña Animales), **US-29** (identificar un animal con código QR) y **US-36** (consultar los animales sin conexión).

### 4.2.3.4. Development Evidence for Sprint Review

Durante el Sprint 3 el equipo JamSell mantuvo la estrategia GitFlow definida en la sección 4.1.2: cada historia se desarrolló en una rama `feature/...` creada a partir de `develop` y se integró mediante Pull Request. El trabajo se distribuyó en tres repositorios: `gethics-backend` (Web Services), `gethics-mobile-app` (aplicación Android en Kotlin y Jetpack Compose) y `gethics-flutter-app` (aplicación Flutter del flujo veterinario). Las evidencias corresponden al periodo comprendido entre el 25/11/2026 y el 30/11/2026, y se obtuvieron del historial de commits y de los Pull Requests de cada repositorio. Los commits se identifican con su hash abreviado de GitHub.

#### Web Services / Backend

En el backend se agregaron los endpoints que consumen las nuevas pantallas, manteniendo la arquitectura Domain-Driven Design y los bounded contexts del proyecto. Las historias US-42 y US-44 reutilizan endpoints que ya existían (listado de animales y consulta de clientes asignados), por lo que no requirieron cambios en el backend.

| Historia | Descripción | Autor | Rama | Commits | Pull Request | Integración |
|---|---|---|---|---|---|---|
| US-43 | Consulta de una granja por identificador (`GET /api/v1/farms/{id}`), usada para mostrar la granja asignada en el detalle del animal | Mauricio Castillo | `feature/US-43-get-farm-by-id` | `5679b96`, `42bc6dc` | #41 | 25/11/2026 |
| US-46 | Consulta de eventos sanitarios próximos (`GET /api/v1/sanitary-events/upcoming`) | Nadhim Abigail Raymundo Villarroel | `feature/US-46-alertas-eventos-proximos` | `8d260cf`, `6c84c23`, `56c7701` | #43 | 26/11/2026 |
| US-47 | Reprogramación de un evento sanitario pendiente (`POST /api/v1/animals/{animalId}/sanitary-events/{eventId}/reschedule`) | Nadhim Abigail Raymundo Villarroel | `feature/US-47-reprogramar-evento-sanitario` | `bc3cabd`, `7478fea`, `fc8f3a0` | #44 | 26/11/2026 |
| US-48 | Filtro de lecturas de dispositivo por rango de fechas | Juan José Meza Huanacune | `feature/US48-filter-iot-readings` | `32cf524` | #45 | 27/11/2026 |
| US-49 | Filtros para exportar el reporte del ganado, exclusión de movimientos anulados de los reportes y ajuste de las conexiones de la base de datos de pruebas en el pipeline de CI | Juan José Meza Huanacune | `feature/US49-filter-livestock-reports` | `ba8a705`, `0d33394`, `4e24604` | #46 | 28/11/2026 |
| US-45 | Historial de atenciones por cliente (`GET /api/v1/vet/clients/{clientId}/care`) | Mateo Paolo Salazar Miranda | `feature/US-45-client-care-history` | `fc122a6`, `6b101ff`, `7750abc`, `82db2ab` | #47 | 28/11/2026 |
| US-40 | Endpoint de sincronización por lotes de eventos sanitarios registrados sin conexión y ajuste de las pruebas de venta con el `Clock` compartido. El Pull Request #48 se revirtió en el #49 (commit `550e3b8`) y la funcionalidad se reintegró en el #51 | Luis Angel Pillaca Vidal | `feature/US40-sanitary-offline-retry` | `0ff05db`, `0917c09` | #48, #49, #51 | 29/11/2026 |
| US-41 | Filtro de movimientos financieros por tipo, estado y rango de fechas | Luis Angel Pillaca Vidal | `feature/US41-finance-movements-filter` | `96670e6` | #52 | 29/11/2026 |

<div align="center">
  <p><b>Figura 4.X.</b> Historial de commits de la rama develop — gethics-backend (Sprint 3).</p>
  <img src="images/sprint3-backend-commits.png" alt="Commits del backend, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Pull Requests del Sprint 3 — gethics-backend.</p>
  <img src="images/sprint3-backend-pull-requests.png" alt="Pull Requests del backend, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-backend.</i></p>
</div>

#### Aplicación móvil Android (Kotlin y Jetpack Compose)

En la aplicación Android se implementó el flujo del ganadero, manteniendo la arquitectura MVVM con Repository y los textos en español e inglés. Cada historia incluye pruebas unitarias de sus ViewModels y repositorios.

| Historia | Descripción | Autor | Rama | Commits | Pull Request | Integración |
|---|---|---|---|---|---|---|
| US-42 | Estado del animal en el listado del hato: mapeo seguro del estado recibido del backend (`AnimalStatus.fromName`), función `animalStatusText`, etiqueta de estado en cada tarjeta y textos ES / EN, con pruebas unitarias | Mauricio Castillo | `feature/US-42-filtrar-animales` | `29365df`, `7debec3`, `e3de069`, `58e37c4`, `d102ca4`, `e31f5e9` | #25 | 25/11/2026 |
| US-43 | Estado del animal en la pantalla de detalle | Mauricio Castillo | `feature/US-43-detalle-animal` | `49558f2` | #26 | 25/11/2026 |
| US-43 | Granja asignada en el detalle del animal: `FarmService`, `FarmRepository`, provisión en `AppContainer`, carga en `AnimalDetailViewModel`, textos ES / EN y pruebas unitarias | Mauricio Castillo | `feature/us43-View-full-details-for-an-animal` | `4593936`, `04367fa`, `104b716`, `b62324a`, `dbe9f7d`, `154a0ca`, `bec51ea`, `d15dc35`, `9801d8e` | #27 | 25/11/2026 |
| US-46 | Pantalla de eventos sanitarios próximos con indicadores de urgencia, acceso desde el calendario sanitario, textos ES / EN y pruebas de `UpcomingEventsViewModel` | Nadhim Abigail Raymundo Villarroel | `feature/US-46-alertas-eventos-proximos` | `f09da0b`, `ada3e8a`, `0a78329`, `bf35c2c`, `e2e4626`, `568f8c0` | #28 | 26/11/2026 |
| US-47 | Reprogramación de eventos pendientes desde el calendario sanitario, textos ES / EN y pruebas de `SanitaryCalendarViewModel` | Nadhim Abigail Raymundo Villarroel | `feature/US-47-reprogramar-evento-sanitario` | `cb962d2`, `aaeb3d9`, `9905f2e`, `171c955`, `258b0f7` | #29 | 26/11/2026 |
| US-48 | Filtro de lecturas del dispositivo por rango de fechas | Juan José Meza Huanacune | `feature/US48-filter-iot-readings` | `68442f2` | #30 | 27/11/2026 |
| US-49 | Filtros del reporte del ganado antes de exportar | Juan José Meza Huanacune | `feature/US49-filter-livestock-reports` | `87548a4` | #31 | 28/11/2026 |
| US-29, US-30, US-32, US-36 (historias del Sprint 2) | Pantallas de venta, escaneo de código QR y edición de granja, y consulta de animales sin conexión | Salazar Miranda, Mateo Paolo | `feature/US29-US30-US32-US36-app-animales` | `431f91a`, `2a90ba7`, `902a6e5`, `d33d333`, `9e69ee4` | #32 | 29/11/2026 |
| US-40 | Sincronización de la cola sin conexión por lotes, con reintento de las operaciones fallidas, botón de reintento y estado de la cola en el calendario sanitario | Luis Angel Pillaca Vidal | `feature/US40-retry-offline-sync-app` | `6496e5c`, `b064638`, `44e9dc9` | #33 | 30/11/2026 |
| US-41 | Filtro de movimientos financieros por tipo, estado y rango de fechas | Luis Angel Pillaca Vidal | `feature/US41-finance-filters` | `3b976db` | #34 | 30/11/2026 |

<div align="center">
  <p><b>Figura 4.X.</b> Pull Requests del Sprint 3 — gethics-mobile-app.</p>
  <img src="images/sprint3-app-pull-requests.png" alt="Pull Requests de la app Android, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-mobile-app.</i></p>
</div>

#### Aplicación Flutter (flujo veterinario)

En el Sprint 3 se creó el repositorio `gethics-flutter-app` para el flujo del veterinario. El proyecto base incluye el cliente de la API, el almacenamiento de la sesión, el tema, los textos en español e inglés, el inicio de sesión, la pantalla de inicio del veterinario con navegación inferior, las pruebas iniciales y un pipeline de integración continua que ejecuta `flutter analyze` y `flutter test` en GitHub Actions. Sobre esa base, cada integrante portó o implementó las historias del flujo veterinario que le correspondían.

| Historia | Descripción | Autor | Rama | Commits | Pull Request | Integración |
|---|---|---|---|---|---|---|
| Base | Proyecto Flutter para Android e iOS: cliente de la API, sesión, tema, textos ES / EN, inicio de sesión, inicio del veterinario con navegación inferior, pruebas, CI y documentación | Nadhim Abigail Raymundo Villarroel | `feature/flutter-base-project` | `2e738ff`, `c488a40`, `c7e43ae`, `7df3c2d`, `de94337`, `f0095da`, `5a0b4c5`, `152b994` | #1 | 26/11/2026 |
| US-46 | Eventos sanitarios próximos con indicadores de urgencia en la pestaña de calendario, textos ES / EN y pruebas | Nadhim Abigail Raymundo Villarroel | `feature/US-46-alertas-eventos-proximos-veterinario` | `d250c2f`, `6556b27`, `1a72393`, `7f223a2`, `e7033f2`, `eb74f86` | #3 | 26/11/2026 |
| US-47 | Reprogramación de un evento sanitario pendiente mediante un diálogo, textos ES / EN y pruebas | Nadhim Abigail Raymundo Villarroel | `feature/US-47-reprogramar-evento-sanitario-veterinario` | `733c68d`, `c5037b5`, `db8a75c`, `5e71a48` | #4 | 26/11/2026 |
| US11 | Registro de evento sanitario del veterinario | Juan José Meza Huanacune | `feature/US11-flutter-sanitary-event` | `c838a01` | #5 | 27/11/2026 |
| US14 | Historial clínico del veterinario | Juan José Meza Huanacune | `feature/US14-flutter-clinical-history` | `706fe1b` | #6 | 27/11/2026 |
| US12 | Calendario sanitario mensual | Juan José Meza Huanacune | `feature/US12-flutter-sanitary-calendar` | `0b45921` | #7 | 27/11/2026 |
| US-42, US-43 | Pestaña Animales del veterinario con listado, búsqueda, filtro por estado y detalle del animal (ver detalle en la siguiente subsección) | Mauricio Castillo | `feature/US-42-US-43-animales` | `ac4fccc`, `5a23a4e`, `6c740c4`, `49ce65c`, `18da29c`, `60ed846`, `9aed5c4`, `b03294d`, `fce7066`, `f58e1d3`, `1c20045`, `4826313`, `d58118e`, `7a248c4`, `d24d902`, `f8c3cf7`, `f66d121`, `bf4d9ee` | #8 | 27/11/2026 |
| US33 | Cancelación de eventos sanitarios | Juan José Meza Huanacune | `feature/US33-flutter-cancel-sanitary-event` | `b4401d3` | #9 | 27/11/2026 |
| US13 | Programación y cumplimiento de vacunaciones | Juan José Meza Huanacune | `feature/US13-flutter-vaccination-reminders` | `f3d3055` | #10 | 27/11/2026 |
| US21 | Base de alertas por tendencias del veterinario | Juan José Meza Huanacune | `feature/US21-flutter-trend-alerts` | `5735113` | #11 | 27/11/2026 |
| US35 | Sincronización de eventos sanitarios sin conexión | Juan José Meza Huanacune | `feature/US35-flutter-sanitary-offline-sync` | `3083e7b` | #12 | 27/11/2026 |
| US-44 | Lista de clientes asignados y detalle del cliente, con repositorio veterinario, textos ES / EN y pruebas | Mateo Paolo Salazar Miranda | `feature/US-44-detalle-cliente-asignado` | `20c77f2`, `fe3867f`, `9ad4231`, `a8b0d82`, `a74fc77` | #13 | 28/11/2026 |
| US-45 | Historial de atenciones por cliente, accesible desde el detalle del cliente, con textos ES / EN y pruebas | Mateo Paolo Salazar Miranda | `feature/US-45-historial-atenciones-cliente` | `2cda6cc`, `6b52eb1`, `096065b`, `5be98e1` | #14 | 28/11/2026 |
| US-36 | Consulta de animales sin conexión: último listado guardado en el dispositivo y aviso del modo sin conexión | Mateo Paolo Salazar Miranda | `feature/US-36-animales-sin-conexion` | `7addef9`, `2d610e8`, `73b4408`, `fe2aeda`, `7a46090` | #15 | 28/11/2026 |
| US-29 | Identificación de un animal con código QR: dependencia del escáner, permisos de cámara, página de escaneo y pruebas | Mateo Paolo Salazar Miranda | `feature/US-29-identificar-animal-qr` | `0f14ab1`, `1b954ec`, `e21debd`, `6860abd`, `26ffced`, `73e131c` | #16 | 28/11/2026 |
| US-40 | Tarjeta de reintento de sincronización en el calendario sanitario del veterinario | Luis Angel Pillaca Vidal | `feature/US40-retry-offline-sync-vet` | `84bd410` | #17 | 30/11/2026 |

<div align="center">
  <p><b>Figura 4.X.</b> Historial de commits de la rama develop — gethics-flutter-app (Sprint 3).</p>
  <img src="images/sprint3-flutter-commits.png" alt="Commits de la app Flutter, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-flutter-app.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Pull Requests del Sprint 3 — gethics-flutter-app.</p>
  <img src="images/sprint3-flutter-pull-requests.png" alt="Pull Requests de la app Flutter, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub, repositorio gethics-flutter-app.</i></p>
</div>

#### Detalle de US-43: consultar el detalle completo de un animal

La historia US-43 permite visualizar la ficha detallada de un animal con sus datos generales, su estado actual, la granja asignada y el acceso a su historial clínico. Se implementó en los tres repositorios, de modo que el ganadero (Android) y el veterinario (Flutter) consultan la misma información.

| Producto | Aporte | Commits | Pull Request |
|---|---|---|---|
| Web Services | Endpoint `GET /api/v1/farms/{id}` para obtener la granja del animal, con sus pruebas | `5679b96`, `42bc6dc` | #41 |
| Aplicación Android | Estado del animal en el detalle y en las tarjetas del listado (`AnimalStatus.fromName` y `animalStatusText`) | `29365df`, `7debec3`, `e3de069`, `58e37c4`, `d102ca4`, `e31f5e9`, `49558f2` | #25, #26 |
| Aplicación Android | Granja asignada en el detalle: `FarmService`, `FarmRepository`, `AppContainer` y `AnimalDetailViewModel` | `4593936`, `04367fa`, `104b716`, `b62324a`, `dbe9f7d`, `154a0ca`, `bec51ea`, `d15dc35`, `9801d8e` | #27 |
| Aplicación Flutter | Modelos `Animal` y `Farm`, `LivestockRepository`, `AnimalDetailViewModel` y página de detalle con granja, estado y enlace al historial clínico | `ac4fccc`, `5a23a4e`, `4826313`, `d58118e`, `7a248c4` | #8 |

El detalle del animal maneja los casos de animal inexistente o falla de red mostrando un mensaje de error con la opción de reintentar, y los textos de las pantallas están disponibles en español e inglés.

#### Aporte móvil por integrante

Todos los integrantes aportaron código a la aplicación móvil durante el Sprint 3, en la aplicación Android, en la aplicación Flutter o en ambas:

| Integrante | Aplicación Android | Aplicación Flutter |
|---|---|---|
| Pillaca Vidal, Luis Angel | US-40 (#33) y US-41 (#34) | US-40 (#17) |
| Castillo Yataco, Mauricio Sebastian | US-42 (#25) y US-43 (#26, #27) | US-42 y US-43 (#8) |
| Salazar Miranda, Mateo Paolo | US-29, US-30, US-32 y US-36 (#32) | US-44 (#13), US-45 (#14), US-36 (#15) y US-29 (#16) |
| Raymundo Villarroel, Nadhim Abigail | US-46 (#28) y US-47 (#29) | Proyecto base (#1), US-46 (#3) y US-47 (#4) |
| Meza Huanacune, Juan José | US-48 (#30) y US-49 (#31) | US11, US12 y US14 (#5, #6, #7), US33, US13, US21 y US35 (#9 a #12) |

## 4.2.3.5. Testing Suite Evidence for Sprint Review

Durante el Sprint 3 se ejecutaron pruebas automatizadas y de integración sobre los principales componentes desarrollados en Gethics. El objetivo fue verificar que las nuevas funcionalidades implementadas no generaran regresiones sobre las historias previamente integradas y que los contratos entre backend y aplicaciones móviles se mantuvieran consistentes.

Las validaciones se realizaron principalmente sobre tres componentes del producto: backend, aplicación Android nativa y aplicación Flutter.

### Backend

La suite del backend fue ejecutada utilizando Java 21, Maven y PostgreSQL 16 como motor de base de datos real para las pruebas de persistencia.

Al finalizar la implementación de US49, la línea base alcanzó los siguientes resultados:

| Verificación | Resultado |
| --- | --- |
| Pruebas ejecutadas | 755 |
| Pruebas aprobadas | 755 |
| Pruebas fallidas | 0 |
| Pruebas omitidas | 0 |
| Motor de base de datos | PostgreSQL 16 |
| `mvn verify` | BUILD SUCCESS |
| Checkstyle | 0 violaciones |
| Empaquetado JAR | Exitoso |

Las pruebas incluyeron validaciones unitarias, de servicios, controladores REST y persistencia.

Durante el Sprint 3 se incorporaron pruebas específicas para las siguientes funcionalidades:

- US48: filtrado de lecturas IoT por rango de fechas.
- US49: filtrado de reportes de ganado antes de exportar.
- Validación de consistencia entre el reporte JSON y la exportación CSV.
- Exclusión de movimientos financieros anulados.
- Validación de parámetros REST y códigos HTTP.
- Validación de documentación OpenAPI.

En US48 se verificó que los parámetros `from` y `to` filtren las lecturas directamente en PostgreSQL y que se mantengan correctamente la paginación, el ordenamiento y el aislamiento entre dispositivos.

En US49 se verificó que los parámetros `type` y `category` se apliquen tanto al reporte consultado como al archivo CSV generado.

Asimismo, se incluyeron pruebas que confirman que los movimientos financieros anulados no afectan los totales de ingresos, egresos ni balance neto.

> **Ejecución satisfactoria de la suite de pruebas del backend.**

```md
![Backend test suite](./images/backend-test-suite.png)
```

> **Maven Verify ejecutado correctamente con PostgreSQL.**

```md
![Backend Maven Verify](./images/backend-maven-verify.png)
```

### Validación de PostgreSQL

Las pruebas de persistencia fueron ejecutadas utilizando una instancia real de PostgreSQL 16.

Para evitar afectar la base utilizada durante el desarrollo, se empleó una base independiente denominada:

```text
gethics_test
```

La configuración utilizada permitió validar consultas JPA, Specifications, filtros y comportamiento de persistencia utilizando el mismo motor de base de datos previsto para el backend.

Durante la validación también se identificó un problema en el pipeline de integración continua debido al agotamiento de conexiones disponibles en PostgreSQL:

```text
FATAL: sorry, too many clients already
SQL State: 53300
```

El problema no correspondía a un fallo funcional de las historias desarrolladas. La suite de pruebas generaba múltiples contextos de Spring y cada pool HikariCP mantenía varias conexiones abiertas.

El pico observado inicialmente se encontraba aproximadamente en:

```text
98 / 100 conexiones
```

Se ajustó la configuración utilizada durante las pruebas:

```properties
spring.datasource.hikari.minimum-idle=1
spring.datasource.hikari.idle-timeout=10000
```

Después del ajuste, el pico de conexiones se redujo aproximadamente a:

```text
22 - 24 / 100 conexiones
```

La suite completa continuó ejecutándose correctamente con 755 pruebas aprobadas.

### Aplicación Android

La aplicación Android nativa fue validada mediante pruebas unitarias, pruebas instrumentadas, compilación del APK y análisis estático.

La línea base final obtenida después de US49 fue:

| Verificación | Resultado |
| --- | --- |
| Pruebas unitarias | 323 aprobadas |
| Pruebas fallidas | 0 |
| Pruebas omitidas | 0 |
| Pruebas instrumentadas | 28 aprobadas |
| `assembleDebug` | Exitoso |
| `lintDebug` | 0 errores |
| Emulador utilizado | Pixel_7_Pro AVD |

Las pruebas instrumentadas fueron ejecutadas en el emulador Android `Pixel_7_Pro`.

Las pruebas incorporadas durante el Sprint 3 cubrieron principalmente US48 y US49.

#### Pruebas de US48

Para US48 se verificó:

- Consulta de lecturas sin filtros.
- Consulta únicamente con fecha inicial.
- Consulta únicamente con fecha final.
- Consulta con ambas fechas.
- Validación de rango invertido.
- Aplicación y limpieza de filtros.
- Conservación de filtros durante la paginación.
- Scroll infinito.
- Prevención de solicitudes duplicadas.
- Manejo de respuestas obsoletas.
- Estados de carga, vacío y error.

También se verificó que el formato utilizado para enviar las fechas al backend sea:

```text
yyyy-MM-dd
```

y que las conversiones realizadas desde el `DatePicker` no generen desplazamientos de un día.

#### Pruebas de US49

Para US49 se verificó:

- Selección del tipo de movimiento.
- Selección de categoría.
- Aplicación de filtros individuales.
- Aplicación de filtros combinados.
- Limpieza de filtros.
- Diferencia entre filtros en edición y filtros aplicados.
- Exportación utilizando exclusivamente los filtros aplicados.
- Prevención de solicitudes duplicadas.
- Manejo de respuestas obsoletas.
- Estados de error y sin resultados.
- Recursos de internacionalización en español e inglés.

Una prueba específica verifica que la exportación CSV utilice exactamente los mismos parámetros que el reporte visible en pantalla.

De esta manera se evita que un usuario modifique un filtro en la interfaz y exporte accidentalmente información diferente a la visualizada.

> **Ejecución de pruebas unitarias Android.**

```md
![Android unit tests](./images/android-unit-tests.png)
```

> **Ejecución de pruebas instrumentadas en Pixel_7_Pro.**

```md
![Android instrumented tests](./images/android-instrumented-tests.png)
```

> **Compilación y validación estática de la aplicación Android.**

```md
![Android build and lint](./images/android-build-lint.png)
```

### Aplicación Flutter

La aplicación Flutter correspondiente al flujo veterinario también fue validada mediante pruebas automatizadas y pruebas de integración.

La última línea base registrada durante el desarrollo de las historias asignadas fue:

| Verificación | Resultado |
| --- | --- |
| Pruebas unitarias y de widgets | 218 aprobadas |
| Pruebas de integración | 2 aprobadas |
| Pruebas fallidas | 0 |
| Pruebas omitidas | 0 |
| `flutter analyze` | Sin problemas |
| APK debug | Compilación exitosa |

Las pruebas cubrieron las historias sanitarias implementadas durante los diferentes sprints.

Entre las principales validaciones realizadas se encuentran:

- Registro de eventos sanitarios.
- Consulta del calendario sanitario.
- Historial clínico.
- Cancelación de eventos programados.
- Programación y aplicación de vacunas.
- Componentes reutilizables de alertas por tendencias.
- Registro de eventos sanitarios sin conexión.
- Persistencia de operaciones pendientes.
- Sincronización automática al recuperar conexión.
- Reutilización de `clientRequestId`.
- Prevención de registros duplicados.
- Aislamiento de operaciones pendientes por usuario.

Para US35 se utilizó SQLite mediante `sqflite` como almacenamiento persistente de las operaciones sanitarias pendientes.

Las pruebas de integración verificaron el funcionamiento de SQLite y el monitoreo de conectividad dentro del emulador Android utilizado para Flutter.

> **Ejecución de pruebas Flutter.**

```md
![Flutter test suite](./images/flutter-test-suite.png)
```

> **Evidencia de prueba offline de US35.**

```md
![Flutter US35 offline validation](./images/flutter-us35-offline.png)
```

#### Pruebas de las historias de Mateo Paolo Salazar Miranda

Para las historias del flujo veterinario a cargo de Mateo se escribieron pruebas automatizadas sobre los repositorios, los ViewModels y las pantallas, usando un cliente HTTP simulado (`MockClient`) para no depender del backend. Cada historia se desarrolló en su propia rama a partir de `develop` y se verificó con `flutter analyze` y `flutter test` antes de abrir el Pull Request.

| Historia | Rama / Pull Request | Pruebas nuevas | Total de pruebas de la suite | `flutter analyze` |
| --- | --- | ---: | ---: | --- |
| US-44 · Ver detalle de un cliente asignado | `feature/US-44-detalle-cliente-asignado` (#13) | 12 | 230 aprobadas | Sin problemas |
| US-45 · Consultar historial de atenciones por cliente | `feature/US-45-historial-atenciones-cliente` (#14) | 9 | 239 aprobadas | Sin problemas |
| US-36 · Consultar los animales sin conexión | `feature/US-36-animales-sin-conexion` (#15) | 12 | 230 aprobadas | Sin problemas |
| US-29 · Identificar un animal con código QR | `feature/US-29-identificar-animal-qr` (#16) | 14 | 232 aprobadas | Sin problemas |

Los totales corresponden a cada rama por separado, ya que las cuatro parten de `develop` (US-45 se apoya sobre la rama de US-44). En todas las ejecuciones hubo 0 pruebas fallidas y 0 omitidas.

Validación de los criterios de aceptación:

- **US-44, escenario 1 (consulta exitosa):** el ViewModel del detalle carga las granjas y los pacientes del cliente a la vez y la pantalla muestra la ubicación, la fecha de asignación, las granjas y el resumen de pacientes.
- **US-44, escenario 2 (cliente sin granjas):** una respuesta sin granjas deja la lista vacía sin error, y la pantalla muestra el aviso «El cliente no cuenta con granjas registradas.» sin interrumpir el resto del detalle. Si fallan solo los pacientes, el detalle se muestra igual.
- **US-45, escenario 1 (listado de atenciones):** el ViewModel ordena las atenciones de la más reciente a la más antigua, dejando al final las que no tienen fecha, y la pantalla muestra el arete, el diagnóstico y el tratamiento.
- **US-45, escenario 2 (historial vacío):** una respuesta sin atenciones muestra el mensaje «Este cliente aún no tiene atenciones registradas.». Un fallo de red muestra el aviso de conexión con la opción de reintentar.
- **US-36 (animales sin conexión):** sin red, el listado y la ficha se responden con la última copia guardada de cada estado, la búsqueda se aplica sobre esa copia, un aviso indica que se trata de datos guardados, y la copia se borra al cerrar la sesión.
- **US-29 (código QR):** el código leído se consulta en `GET /api/v1/animals/qr/{code}`; un código válido abre la ficha del animal, uno desconocido muestra el aviso y las lecturas repetidas de la cámara no repiten la consulta.

En el backend se agregó el endpoint `GET /api/v1/vet/clients/{clientId}/care` para US-45 (Pull Request #47). Su servicio de consulta se cubrió con `VeterinaryCareQueryServiceImplTest` (4 pruebas: cliente no asignado, cliente sin animales, animales sin atenciones y atenciones con el arete de cada animal), compilación en Java 21 y Checkstyle con 0 violaciones. La ejecución completa de `mvn verify` con PostgreSQL queda a cargo del pipeline de integración continua del Pull Request.

Limitaciones: la lectura con la cámara de US-29 no se probó en un dispositivo físico (las pruebas reemplazan la cámara por un lector simulado), y los endpoints de clientes requieren que el UUID del veterinario se derive del identificador numérico del login hasta que el backend lo resuelva desde el token.

### Resumen de resultados

Los principales resultados obtenidos durante la validación de las funcionalidades desarrolladas son los siguientes:

| Plataforma | Tipo de prueba | Resultado |
| --- | --- | --- |
| Backend | Suite automatizada | 755 aprobadas |
| Backend | Maven Verify | BUILD SUCCESS |
| Backend | Checkstyle | 0 violaciones |
| Android | Unitarias | 323 aprobadas |
| Android | Instrumentadas | 28 aprobadas |
| Android | `assembleDebug` | Exitoso |
| Android | `lintDebug` | 0 errores |
| Flutter | Unitarias y widgets | 218 aprobadas |
| Flutter | Integración | 2 aprobadas |
| Flutter | Analyze | Sin problemas |
| Flutter | APK debug | Exitoso |

Tomando únicamente las líneas base finales registradas en cada repositorio, se dispone de evidencia de:

```text
755 pruebas backend
+ 323 pruebas unitarias Android
+ 28 pruebas instrumentadas Android
+ 218 pruebas Flutter
+ 2 pruebas de integración Flutter
= 1326 ejecuciones de prueba aprobadas
```

Este valor representa la suma de las últimas líneas base registradas en cada componente y no corresponde a una única ejecución conjunta de todos los repositorios.

### Limitaciones identificadas durante las pruebas

Las pruebas también permitieron detectar algunas limitaciones que permanecen como deuda técnica del producto.

#### Identidad y autorización

El proyecto presenta actualmente una diferencia entre los identificadores utilizados en IAM y los UUID utilizados por otros bounded contexts.

Como consecuencia, algunas funcionalidades Android continúan utilizando un `DEFAULT_OWNER_ID` de prueba.

Esto afecta la validación de extremo a extremo de historias como US48 y US49, aunque no afecta la validación técnica de los filtros mediante pruebas automatizadas.

#### Datos disponibles en staging

El entorno de staging no dispone actualmente de suficientes lecturas IoT ni movimientos financieros asociados al propietario utilizado durante las pruebas.

Por ello, algunos escenarios fueron comprobados utilizando:

- PostgreSQL local real.
- Servidores HTTP simulados.
- Pruebas unitarias.
- Pruebas instrumentadas.

No se insertaron datos artificiales en staging únicamente para producir evidencias.

#### Notificaciones push

La infraestructura actual del backend no dispone de Firebase Cloud Messaging ni de almacenamiento de tokens de dispositivos.

Por esta razón, la entrega push correspondiente a US13 no pudo ser validada como una notificación remota real.

#### Alertas por tendencias

US21 dispone de componentes reutilizables en Flutter, pero la generación automática de tendencias y la asociación legítima entre veterinarios y propietarios todavía presentan limitaciones en el backend.

### Conclusión de las pruebas del Sprint 3

Los resultados obtenidos permiten confirmar que las funcionalidades desarrolladas durante el Sprint 3 fueron verificadas mediante diferentes niveles de prueba, incluyendo pruebas unitarias, pruebas de integración, pruebas instrumentadas, validación de persistencia contra PostgreSQL real, compilación de aplicaciones móviles y análisis estático.

La combinación de estas pruebas permitió detectar y corregir problemas funcionales y técnicos, entre ellos:

- Inclusión incorrecta de movimientos financieros anulados.
- Agotamiento de conexiones PostgreSQL durante el CI.
- Solicitudes duplicadas durante la paginación.
- Riesgos de respuestas obsoletas al cambiar filtros.
- Posibles inconsistencias entre el reporte visible y el archivo exportado.
- Riesgos de duplicación durante la sincronización offline.

De esta manera, la suite de pruebas se utilizó no solo como mecanismo de validación final, sino también como parte activa del proceso de mejora de la calidad y estabilidad de Gethics durante el Sprint 3.

---

### 4.2.3.6. Execution Evidence for Sprint Review

Durante el Sprint 3 el equipo trabajó la aplicación móvil en Android Studio (Kotlin y Jetpack Compose) y en Flutter. Las historias de usuario de Nadhim fueron US-46 (visualizar alertas de eventos sanitarios próximos) y US-47 (reprogramar un evento sanitario pendiente), ambas para los segmentos Ganadero y Veterinario. Juan José implementó US-48 (filtrar lecturas de dispositivo por rango de fechas) y US-49 (filtrar el reporte de ganado antes de exportar). En el flujo veterinario de la aplicación Flutter, Nadhim no tuvo historias en los Sprints 1 y 2, y su aporte comenzó en el Sprint 3. Las pantallas se ejecutaron en el emulador de Android Studio y en un dispositivo físico Android, conectadas al backend desplegado.

| Historia | Descripción | Segmento | Responsable | Aplicación Android | Aplicación Flutter | Pull Request |
|---|---|---|---|---|---|---|
| US-46 | Visualizar alertas de eventos sanitarios próximos | Ganadero y Veterinario | Raymundo Villarroel, Nadhim Abigail | Implementada (flujo Ganadero) | Implementada (flujo Veterinario) | Backend #43, Android #28, Flutter #3 |
| US-47 | Reprogramar un evento sanitario pendiente | Ganadero y Veterinario | Raymundo Villarroel, Nadhim Abigail | Implementada (flujo Ganadero) | Implementada (flujo Veterinario) | Backend #44, Android #29, Flutter #4 |
| US-48 | Filtrar lecturas de dispositivo por rango de fechas | IoT / Monitoreo | Meza Huanacune, Juan José |
| US-49 | Filtrar reporte de ganado antes de exportar | Ganadero | Meza Huanacune, Juan José |

#### Ejecución en el emulador

##### US-46 · Alertas de eventos sanitarios próximos

La aplicación muestra al usuario la lista de eventos sanitarios que se aproximan, para que pueda anticiparse a vacunaciones y tratamientos pendientes. En Android se accede desde el ícono de campana del Calendario sanitario y en Flutter desde la pestaña Calendario del veterinario. Cada alerta muestra el tipo de evento, el animal, la fecha y los días que faltan (o si vence hoy o ya venció), con la etiqueta Urgente cuando faltan dos días o menos y Próximo en los demás casos; un aviso superior indica cuántos eventos requieren atención. La lista incluye los eventos programados de los próximos 7 días y los vencidos.

<div align="center">
  <img src="images/sprint3-android-us46-alertas.png" alt="Android, alertas de eventos próximos" width="240">
  <img src="images/sprint3-flutter-us46-alertas.png" alt="Flutter, alertas de eventos próximos" width="240">
  <p><i><b>Figura 4.X.</b> Alertas de eventos sanitarios próximos (US-46), en Android Studio y en Flutter. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

##### US-47 · Reprogramar un evento sanitario pendiente

El usuario puede cambiar la fecha de un evento sanitario que aún no se realizó, sin tener que cancelarlo y volver a registrarlo. El formulario permite elegir la nueva fecha y editar las notas del evento. El selector no permite fechas pasadas, el backend valida que la fecha sea hoy o posterior y solo se pueden reprogramar los eventos en estado programado. En la prueba en Flutter, un evento del 26/11/2026 (Vence hoy, Urgente) se reprogramó al 30/11/2026 y pasó a Próximo, con lo que el aviso bajó de 2 a 1 evento que requiere atención.

<div align="center">
  <img src="images/sprint3-android-us47-antes.png" alt="Android, evento antes de reprogramar" width="240">
  <img src="images/sprint3-android-us47-reprogramar.png" alt="Android, formulario de reprogramación" width="240">
  <img src="images/sprint3-android-us47-despues.png" alt="Android, evento reprogramado" width="240">
  <p><i><b>Figura 4.X.</b> Reprogramación de un evento sanitario (US-47): estado inicial, formulario y resultado. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

<div align="center">
  <img src="images/sprint3-flutter-us47-antes.png" alt="Flutter, evento antes de reprogramar" width="240">
  <img src="images/sprint3-flutter-us47-reprogramar.png" alt="Flutter, formulario de reprogramación" width="240">
  <img src="images/sprint3-flutter-us47-despues.png" alt="Flutter, evento reprogramado" width="240">
  <p><i><b>Figura 4.X.</b> Reprogramación de un evento sanitario (US-47) en Flutter. <b>Fuente:</b> Elaboración propia, emulador de Android Studio.</i></p>
</div>

#### Ejecución en dispositivo físico Android

Las mismas pantallas se probaron en un dispositivo físico Android con la aplicación instalada desde el APK publicado, conectada al backend desplegado. <<COMPLETAR: modelo del dispositivo y versión de Android.>>

<div align="center">
  <img src="images/sprint3-fisico-us46.png" alt="Dispositivo físico, alertas" width="240">
  <img src="images/sprint3-fisico-us47.png" alt="Dispositivo físico, reprogramación" width="240">
  <p><i><b>Figura 4.X.</b> US-46 y US-47 en dispositivo físico Android. <b>Fuente:</b> Elaboración propia, dispositivo físico Android.</i></p>
</div>

#### Productos desplegados

| Producto | Enlace | Estado en el Sprint 3 |
|---|---|---|
| Web Services (Swagger UI) | https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html | Desplegado en Render. |
| Landing Page | https://gethics-landing-page.vercel.app | Desplegada en Vercel. |
| Aplicación móvil (APK) | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases | <<COMPLETAR: versión publicada del Sprint 3>> |

<div align="center">
  <img src="images/sprint3-landing-videos.png" alt="Landing Page con los videos" width="800">
  <p><i><b>Figura 4.X.</b> Landing Page con los videos About the Product y About the Team. <b>Fuente:</b> Elaboración propia, Landing Page publicada en Vercel.</i></p>
</div>

---

## 4.2.3.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 3 se continuó con la evolución de los servicios REST de Gethics, principalmente en los bounded contexts relacionados con IoT y Analytics. El objetivo de esta etapa fue extender las capacidades ya disponibles en el backend sin alterar los contratos utilizados por las aplicaciones móviles, incorporando mecanismos de filtrado que permitan al usuario consultar información más específica antes de visualizarla o exportarla.

La documentación de los servicios se mantiene disponible mediante Swagger UI y OpenAPI, lo que permite revisar los contratos REST, parámetros, formatos de entrada, códigos de respuesta y estructuras retornadas por cada endpoint. Asimismo, los cambios realizados durante este sprint fueron validados utilizando PostgreSQL real antes de ser integrados y desplegados en el entorno de staging.

La documentación pública del backend se encuentra disponible en:

- **Swagger UI:** https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html
- **OpenAPI:** https://gethics-backend-staging-7qth.onrender.com/v3/api-docs
- **Backend staging:** https://gethics-backend-staging-7qth.onrender.com

### US48 — Filtrado de lecturas IoT por rango de fechas

Para la US48 se extendió el servicio existente de consulta de lecturas de dispositivos IoT. En lugar de crear un endpoint adicional, se conservaron la ruta, estructura de respuesta, paginación y ordenamiento desarrollados previamente, agregando los parámetros opcionales `from` y `to`.

El endpoint utilizado es:

```http
GET /api/v1/devices/{id}/readings
```

Los parámetros disponibles son los siguientes:

| Parámetro | Ubicación | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- | --- |
| `id` | Path | UUID | Sí | Identificador único del dispositivo IoT. |
| `page` | Query | Integer | No | Número de página solicitado. El valor por defecto es `0`. |
| `size` | Query | Integer | No | Cantidad de lecturas por página. El valor por defecto es `20`. |
| `from` | Query | Date (`yyyy-MM-dd`) | No | Fecha inicial inclusiva del rango de consulta. |
| `to` | Query | Date (`yyyy-MM-dd`) | No | Fecha final inclusiva del rango de consulta. |

Los parámetros `from` y `to` son independientes. Por lo tanto, el servicio permite realizar consultas abiertas utilizando únicamente uno de los dos límites.

Ejemplo de una consulta con rango completo:

```http
GET /api/v1/devices/{deviceId}/readings?page=0&size=20&from=2026-11-01&to=2026-11-30
```

Ejemplo utilizando solamente una fecha inicial:

```http
GET /api/v1/devices/{deviceId}/readings?from=2026-11-01
```

Ejemplo utilizando solamente una fecha final:

```http
GET /api/v1/devices/{deviceId}/readings?to=2026-11-30
```

Cuando no se proporcionan los parámetros `from` y `to`, el servicio conserva el comportamiento desarrollado previamente para la consulta paginada de lecturas.

El filtrado se realiza directamente en PostgreSQL mediante una `Specification` de JPA. De esta manera, las lecturas que no cumplen los criterios no son recuperadas para posteriormente ser filtradas en memoria.

Internamente, el rango se interpreta de la siguiente manera:

```text
recordedAt >= from 00:00:00

recordedAt < día siguiente a to, 00:00:00
```

Esta estrategia permite considerar ambos límites como inclusivos y evita depender de la precisión de segundos, milisegundos o microsegundos de la base de datos.

El campo `recordedAt` es almacenado como `LocalDateTime` y actualmente no incorpora información de zona horaria, por lo que el backend realiza la comparación utilizando directamente el día de calendario registrado.

La respuesta mantiene la estructura paginada existente:

```json
{
  "content": [
    {
      "id": "reading-uuid",
      "metric": "temperature",
      "value": 38.2,
      "recordedAt": "2026-11-28T08:00:00"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1
}
```

El ejemplo anterior es únicamente representativo de la estructura del contrato.

Los principales códigos HTTP documentados para este servicio son:

| Código | Resultado |
| --- | --- |
| `200 OK` | Consulta procesada correctamente, incluyendo aquellos casos en los que no existen lecturas dentro del rango seleccionado. |
| `400 Bad Request` | Rango inválido, formato de fecha incorrecto, identificador inválido u otros parámetros no válidos. |
| `404 Not Found` | El dispositivo solicitado no existe. |

Cuando `from` es posterior a `to`, el backend devuelve una respuesta `400 Bad Request`.

Ejemplo:

```json
{
  "message": "El parametro from no puede ser posterior a to."
}
```

Asimismo, una fecha con un formato diferente a `yyyy-MM-dd` es rechazada antes de ejecutar la consulta.

La Figura correspondiente evidencia la documentación desplegada en Swagger para la US48, donde se observan los parámetros `page`, `size`, `from` y `to`.

> **Swagger UI del endpoint de lecturas IoT con filtros por rango de fechas.**

![Swagger US48 - IoT readings date filters](./images/us48-swagger-iot-readings-filter.png)

La implementación fue validada utilizando PostgreSQL 16.15 real. Al finalizar la US48, la suite del backend ejecutó correctamente 724 pruebas sin fallos ni pruebas omitidas.

---

### US49 — Filtrado de reportes de ganado antes de exportar

Para la US49 se extendieron los servicios previamente implementados para la visualización y exportación de reportes de ganado.

Los endpoints existentes se conservaron:

```http
GET /api/v1/reports
```

```http
GET /api/v1/reports/export
```

Antes de US49, estos servicios ya permitían delimitar el reporte mediante `ownerId`, `from` y `to`.

Durante el Sprint 3 se incorporaron dos parámetros opcionales adicionales:

- `type`
- `category`

Los parámetros disponibles para la consulta del reporte son:

| Parámetro | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `ownerId` | UUID | Sí | Identificador del propietario cuyos datos serán incluidos en el reporte. |
| `from` | Date | Según contrato existente | Fecha inicial del período del reporte. |
| `to` | Date | Según contrato existente | Fecha final del período del reporte. |
| `type` | Enum | No | Permite filtrar movimientos financieros por `INCOME` o `EXPENSE`. |
| `category` | String | No | Permite filtrar movimientos financieros por categoría. La comparación no distingue mayúsculas y minúsculas. |

El parámetro `type` solamente admite los siguientes valores:

```text
INCOME
EXPENSE
```

No se utiliza el valor `ALL` en el contrato REST. Cuando el usuario no desea filtrar por tipo, Android omite el parámetro.

Ejemplo de una consulta filtrada:

```http
GET /api/v1/reports?ownerId={ownerId}&from=2026-11-01&to=2026-11-30&type=EXPENSE&category=Alimento
```

La misma combinación de parámetros puede utilizarse al solicitar la exportación:

```http
GET /api/v1/reports/export?ownerId={ownerId}&from=2026-11-01&to=2026-11-30&type=EXPENSE&category=Alimento
```

Uno de los criterios técnicos principales de la implementación consiste en que la consulta visible y la exportación compartan los mismos filtros.

La lógica se centraliza mediante el mismo objeto de consulta:

```text
GetLivestockReportQuery
```

De esta manera, la aplicación de los criterios no se duplica entre la visualización y la exportación del archivo.

El flujo implementado puede resumirse de la siguiente manera:

```text
Filtros seleccionados
        |
        v
GetLivestockReportQuery
        |
        v
FinancialTransactionRepository
        |
        v
PostgreSQL
        |
        +----------------------+
        |                      |
        v                      v
Reporte JSON              Exportación CSV
```

Los filtros se combinan utilizando una condición lógica `AND`.

Por ejemplo:

```text
ownerId
AND rango de fechas
AND type = EXPENSE
AND category = Alimento
```

El filtrado financiero se ejecuta mediante consultas a PostgreSQL y no mediante filtrado posterior en memoria.

Cuando no se proporcionan `type` ni `category`, los servicios conservan el comportamiento de las historias anteriores y la estructura de la exportación permanece compatible.

---

### Consistencia entre la visualización y la exportación

La US49 requiere que los criterios utilizados para visualizar el reporte sean los mismos utilizados posteriormente al generar el archivo CSV.

Por esta razón, tanto el endpoint:

```http
GET /api/v1/reports
```

como:

```http
GET /api/v1/reports/export
```

aceptan los mismos criterios de filtrado.

Las pruebas automatizadas verifican que los siguientes valores coincidan entre la respuesta JSON y el CSV:

- Total de ingresos.
- Total de egresos.
- Resultado neto.
- Tipo de movimiento aplicado.
- Categoría aplicada.
- Período consultado.

La exportación conserva el formato CSV existente.

La respuesta HTTP utiliza:

```http
Content-Type: text/csv;charset=UTF-8
```

y una cabecera similar a:

```http
Content-Disposition: attachment; filename="reporte-ganado-2026-11-01-2026-11-30.csv"
```

Cuando no se aplican los filtros nuevos, la estructura del archivo permanece compatible con la exportación desarrollada previamente.

Cuando se aplican filtros, el archivo incorpora información que permite identificar los criterios utilizados.

---

### Corrección de consistencia de movimientos anulados

Durante la validación de US49 se identificó un comportamiento inconsistente proveniente de la US31.

El contrato existente de movimientos financieros establece que un movimiento anulado deja de contribuir al balance. Sin embargo, las consultas utilizadas posteriormente por Analytics todavía incluían dichos movimientos dentro de los totales de los reportes.

El problema fue reproducido mediante pruebas de integración contra PostgreSQL.

Por ejemplo, al considerar movimientos activos y anulados, se obtuvieron inicialmente resultados superiores a los valores esperados:

```text
Ingresos obtenidos inicialmente: 800
Ingresos esperados: 500

Egresos obtenidos inicialmente: 230
Egresos esperados: 120
```

Se corrigieron las consultas financieras para incluir únicamente movimientos cuyo estado no corresponda a un movimiento anulado.

La condición se aplica directamente en PostgreSQL:

```text
isVoided = false
```

Esto permite que:

- Los movimientos anulados no participen en los totales.
- Los filtros de US49 solamente consideren transacciones vigentes.
- La respuesta JSON y el CSV mantengan los mismos resultados.
- El resumen financiero existente quede alineado con el contrato previamente documentado.

La corrección no modificó el proceso mediante el cual se anula un movimiento financiero.

---

### Códigos HTTP de los servicios de reportes

Los principales comportamientos documentados son:

| Código | Escenario |
| --- | --- |
| `200 OK` | El reporte fue generado correctamente. |
| `400 Bad Request` | Algún parámetro de entrada es inválido, por ejemplo un valor de `type` no soportado o una fecha incorrecta. |
| `404 Not Found` | En la exportación no existe información disponible para generar el archivo solicitado. |

Por ejemplo, la siguiente solicitud es inválida:

```http
GET /api/v1/reports?ownerId={ownerId}&type=ALL
```

El backend responde:

```json
{
  "message": "Parametro invalido: type"
}
```

En cambio, para representar la opción "Todos" de Android, el parámetro `type` simplemente se omite.

---

### Documentación OpenAPI de US49

Swagger/OpenAPI fue actualizado para documentar los nuevos parámetros en ambos endpoints.

En particular, `type` se documenta como un parámetro opcional cuyo conjunto de valores está limitado a:

```text
INCOME
EXPENSE
```

Mientras que `category` se documenta como un filtro opcional de categoría.

La documentación también especifica que los filtros se utilizan en la generación y exportación del reporte.

> **Figura X. Swagger UI del endpoint de reportes con los filtros de US49.**

```md
![Swagger US49 - Livestock report filters](./images/us49-swagger-report-filters.png)
```

---

### Validación técnica de los servicios

Los cambios realizados en los servicios correspondientes a US48 y US49 fueron verificados mediante pruebas unitarias, pruebas de integración y pruebas de persistencia utilizando PostgreSQL real.

La línea base final alcanzada en el backend después de US49 fue:

| Verificación | Resultado |
| --- | --- |
| Pruebas ejecutadas | 755 |
| Pruebas aprobadas | 755 |
| Pruebas fallidas | 0 |
| Pruebas omitidas | 0 |
| Motor de base de datos | PostgreSQL 16 |
| Maven Verify | BUILD SUCCESS |
| Checkstyle | 0 violaciones |
| Empaquetado JAR | Exitoso |

Durante la ejecución inicial del pipeline de integración continua se detectó un agotamiento de conexiones disponibles en PostgreSQL:

```text
FATAL: sorry, too many clients already
SQL State: 53300
```

La causa fue identificada en la combinación de múltiples contextos de pruebas de Spring y los valores predeterminados de los pools de conexiones HikariCP.

Antes de la corrección se llegó a observar un pico aproximado de:

```text
98 / 100 conexiones
```

Se ajustó exclusivamente la configuración utilizada durante las pruebas:

```properties
spring.datasource.hikari.minimum-idle=1
spring.datasource.hikari.idle-timeout=10000
```

Después de la corrección, el pico observado se redujo aproximadamente a:

```text
22 - 24 / 100 conexiones
```

La suite completa continuó ejecutándose correctamente con 755 pruebas aprobadas.

---

### Consideraciones de seguridad y limitaciones actuales

A pesar de que los servicios desarrollados durante el Sprint 3 se encuentran funcionalmente implementados, durante las validaciones se identificó una limitación transversal relacionada con la identidad del propietario.

Los servicios reciben un `ownerId` de tipo UUID para delimitar la información correspondiente a un ganadero. Sin embargo, el bounded context IAM utiliza identificadores de otro tipo y la aplicación Android todavía conserva un `DEFAULT_OWNER_ID` utilizado durante el desarrollo.

Por lo tanto, actualmente debe distinguirse entre:

```text
Filtrado de información por ownerId
```

y:

```text
Autorización del usuario autenticado sobre dicho ownerId
```

Los servicios realizan correctamente el primer comportamiento, pero el vínculo definitivo entre la sesión IAM y el UUID de propietario continúa siendo una deuda técnica transversal del producto.

Esta limitación no fue modificada dentro de US48 ni US49 debido a que requiere cambios de arquitectura y coordinación entre diferentes bounded contexts.

Asimismo, en el entorno de staging no existían suficientes lecturas IoT ni movimientos financieros asociados al propietario de prueba para realizar una demostración completa con información real. Por ello, la lógica de filtrado fue validada principalmente mediante pruebas automatizadas, pruebas de persistencia con PostgreSQL real y pruebas instrumentadas de las aplicaciones móviles.

---

### Resultado del Sprint 3

Como resultado del Sprint 3, los servicios REST de Gethics permiten:

- Consultar lecturas IoT utilizando rangos de fechas opcionales.
- Mantener la paginación y el ordenamiento de las lecturas.
- Aplicar rangos abiertos utilizando solamente una fecha inicial o final.
- Consultar reportes de ganado utilizando criterios adicionales de tipo de movimiento y categoría.
- Aplicar combinaciones de filtros.
- Generar una exportación CSV utilizando exactamente los mismos criterios de la consulta.
- Excluir correctamente movimientos financieros anulados de los cálculos.
- Documentar los contratos mediante Swagger/OpenAPI.
- Validar las consultas y exportaciones contra PostgreSQL real.

Estas mejoras amplían las capacidades de consulta y análisis del producto sin romper los contratos utilizados previamente por las aplicaciones móviles y proporcionan evidencia reproducible para la revisión técnica del Sprint 3.

### 4.2.3.8. Software Deployment Evidence for Sprint Review

**Responsable:** Luis Angel Pillaca Vidal

Durante el Sprint 3, se verificó la coherencia de los entornos desplegados y la distribución de los entregables con respecto a la configuración definida en la sección **4.1.4. Software Deployment Configuration** y a los cambios incorporados en las historias de usuario (`US-40` a `US-49`). Dado que el foco del Sprint 3 estuvo en la sincronización offline, los filtros financieros/de reportes/IoT y las vistas del flujo veterinario en Flutter, el despliegue mantuvo la arquitectura de ambientes en la nube y verificó la disponibilidad de los servicios actualizados antes del Sprint Review.

| Componente / Entregable | Plataforma / Servicio | Estado en Sprint 3 | Verificación y Coherencia con Sec. 4.1.4 |
| :--- | :--- | :--- | :--- |
| **Web Services (Backend)** | Render (Docker + perfil `prod`) | Operativo / Actualizado | Endpoints de sincronización por lotes (`US-40`), filtrado financiero (`US-41`), telemetría IoT (`US-48`) y reportes (`US-49`) desplegados y accesibles con Swagger UI / OpenAPI. |
| **Base de Datos Relacional** | Supabase (PostgreSQL en la nube) | Operativo / Migrado | Esquema y migraciones aplicadas con Flyway manteniendo consistencia con los modelos de dominio y consultas de filtrado/reportes del Sprint 3. |
| **Landing Page** | Vercel | Operativo / Sin cambios disruptivos | Mantiene la publicación en producción y el enlace de descarga actualizado hacia el APK de la aplicación móvil sin regresiones visuales ni funcionales. |
| **Aplicación Móvil (Android / Flutter)** | GitHub Releases (APK) | Distribución verificada | Compilación y empaquetado de la versión vigente con integración de cola offline (`US-40`), filtros (`US-41`, `US-42`, `US-43`, `US-48`, `US-49`), alertas (`US-46`, `US-47`) y flujo veterinario (`US-44`, `US-45`). |

#### Evidencia de Despliegue y Distribución

1. **Web Services en Render y Base de Datos en Supabase:** Se comprobó que el servicio contenedorizado en Render levanta correctamente con el perfil `prod`, se conecta a PostgreSQL en Supabase mediante Flyway y expone los endpoints verificados en la documentación de servicios del Sprint 3.

![Despliegue de Web Services en Render y conexión con Supabase](images/SupabaseFinal.png)

2. **Landing Page en Vercel:** Se verificó que el sitio desplegado en Vercel permanece activo y coherente con los enlaces de distribución definidos en la sección `4.1.4`.

![Estado de despliegue del Landing Page en Vercel en Sprint 3](images/LandingFinal.png)

3. **Documentación interactiva en Swagger UI (Backend desplegado):** Se verificó que Swagger UI / OpenAPI expone de forma actualizada los contratos y parámetros de los servicios desplegados del Sprint 3 (incluyendo sincronización por lotes, filtros financieros, telemetría IoT y reportes).

![Documentación interactiva de endpoints en Swagger UI del Sprint 3](images/SwagguerFinal.png)

### 4.2.3.9. Team Collaboration Insights during Sprint

Durante el Sprint 3 el equipo JamSell mantuvo el flujo de ramas de funcionalidad desde `develop` e integró los cambios mediante Pull Requests en los repositorios de Web Services, de la aplicación móvil en Android Studio, de la aplicación Flutter y del Landing Page. Se registraron 3 Pull Requests integrados en el backend, 5 en la aplicación móvil, 3 en la aplicación Flutter y 0 en el Landing Page entre el 12/11/2026 y el 26/11/2026, con participación de los cinco integrantes.
#### 1. Analíticos de colaboración y commits en GitHub

La gráfica Contributors de GitHub solo contabiliza los commits de la rama principal. Por eso se presentan los grafos Network de cada repositorio, que muestran las ramas y su integración a `develop`, y el conteo de commits se obtuvo con git.

<div align="center">
  <p><b>Figura 4.X.</b> Grafo Network del Sprint 3: gethics-backend.</p>
  <img src="images/sprint3-insights-backend.png" alt="Network del backend, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub Insights, repositorio gethics-backend.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Grafo Network del Sprint 3: gethics-mobile-app.</p>
  <img src="images/sprint3-insights-app.png" alt="Network de la app móvil, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub Insights, repositorio gethics-mobile-app.</i></p>
</div>

<div align="center">
  <p><b>Figura 4.X.</b> Grafo Network del Sprint 3: aplicación Flutter.</p>
  <img src="images/sprint3-insights-flutter.png" alt="Network de la app Flutter, Sprint 3" width="800">
  <p><i><b>Fuente:</b> GitHub Insights, repositorio de la aplicación Flutter.</i></p>
</div>

#### 2. Interpretación de los analíticos por integrante

Commits (sin contar merges) registrados en `develop` desde el inicio del Sprint 3 (12/11/2026) hasta el 26/11/2026, agrupando los distintos nombres de autor que usa cada integrante:

| Integrante | Web Services | Aplicación Android | Aplicación Flutter | Landing Page | Aportes principales |
|---|---:|---:|---:|---:|---|
| Castillo Yataco, Mauricio Sebastian | 2 | 16 | 0 | 0 | US-42 (estado del animal en la lista del hato) y US-43 (detalle del animal con su granja asignada), con el endpoint `GET /api/v1/farms/{id}` en el backend y las pantallas en la aplicación Android. |
| Salazar Miranda, Mateo Paolo | 0 | 0 | 0 | 0 | Sin commits integrados en `develop` en el periodo. <<COMPLETAR: otros aportes>> |
| Meza Huanacune, Juan José | 0 | 0 | 0 | 0 | US-48 (filtro de lecturas por rango de fechas) y US-49 (filtro del reporte de ganado antes de exportar). |
| Pillaca Vidal, Luis Angel | 0 | 0 | 0 | 0 | Sin commits integrados en `develop` en el periodo; la rama `feature/sanitary-us40-retry-offline-sync` del backend queda pendiente de integración.|
| Raymundo Villarroel, Nadhim Abigail | 6 | 11 | 19 | 0 | US-46 (alertas de eventos sanitarios próximos) y US-47 (reprogramación de eventos pendientes) en el backend, Android y Flutter, proyecto base de la aplicación Flutter (flujo Veterinario) con su pipeline de integración continua, videos About the Product y About the Team en el Landing Page <<PENDIENTE: confirmar, el Landing Page no tiene commits en el Sprint 3>>. |
| **Total** | **8** | **27** | **19** | **0** | |

Los analíticos muestran que el trabajo del Sprint 3 se concentró en la aplicación móvil: en Android se integraron el filtro y el detalle de animales (US-42 y US-43) y las alertas y la reprogramación de eventos sanitarios (US-46 y US-47), y en Flutter se creó el proyecto del flujo Veterinario con esas mismas dos historias. En el backend se agregaron los endpoints que consumen esas pantallas, y el Landing Page no tuvo commits en el periodo. La cantidad de commits no refleja por sí sola el tamaño del aporte, porque cada integrante agrupa su trabajo de forma distinta y parte del trabajo del Sprint permanece en ramas pendientes de integración.

#### 3. Validación UX/UI

<<COMPLETAR: resumen de la validación de la interfaz del Sprint 3 (qué pantallas se revisaron, con qué criterios, en qué dispositivo) y los ajustes realizados a partir de ella. Referenciar la sección 4.3.3.>>

#### 4. Dificultades de coordinación y cierre del Sprint 3

<<COMPLETAR: dificultades de coordinación del Sprint 3 y acciones tomadas>>

El Sprint 3 se cerró con las historias US-46, US-47, US-48 y US-49 <<COMPLETAR: estado final de cada una>>, y con los productos desplegados indicados en la sección 4.2.3.6.

---

## 4.3. Validation Interviews

### 4.3.1. Diseño de Entrevistas

Las entrevistas de validación se plantean con el objetivo de evaluar la percepción de los usuarios después de interactuar con el Landing Page y la aplicación móvil de Gethics. A diferencia de las entrevistas exploratorias realizadas en capítulos anteriores, esta etapa se enfoca en validar la claridad de la propuesta de valor, la facilidad de navegación, la comprensión de las funcionalidades principales y la utilidad percibida por los segmentos objetivo.

Para esta validación se consideran los dos segmentos principales definidos para Gethics:

- Pequeños y medianos ganaderos.
- Veterinarios y técnicos agropecuarios.

La dinámica de la entrevista consiste en presentar primero el Landing Page de Gethics, para observar si el usuario comprende el problema que busca resolver la solución, la confianza que transmite y la claridad de sus secciones. Posteriormente, se muestra la aplicación móvil, revisando el menú de navegación inferior (Hato, Calendario, Finanzas, Reportes y Perfil) y los módulos principales según corresponda al rol del entrevistado.

En el caso del segmento ganadero, la evaluación se orienta al registro de animales, el calendario sanitario (vacunas y tratamientos), las alertas automáticas y el control económico del hato. En el caso del segmento veterinario/técnico, se evalúa la revisión de clientes asignados, la consulta de pacientes (animales), el historial clínico, el registro de eventos sanitarios en campo y el comportamiento de la aplicación sin conexión. Al finalizar la demostración, el entrevistado responde un conjunto de preguntas diseñadas para recoger sus opiniones, dificultades y recomendaciones de mejora.

### Guía de preguntas para el segmento Ganadero

1. ¿A qué se dedica actualmente dentro de la actividad ganadera y qué tipo de animales maneja?
2. ¿Cómo registra hoy la información de sus animales, vacunas, tratamientos o gastos?
3. Al ver el Landing Page de Gethics, ¿entiende rápidamente qué problema busca resolver la aplicación?
4. ¿La información del Landing Page le genera confianza para probar la aplicación? ¿Por qué?
5. ¿Qué sección del Landing Page le pareció más útil o clara?
6. ¿Hubo alguna parte del Landing Page que le pareció confusa, innecesaria o poco creíble?
7. Al abrir la aplicación, ¿le resultó claro hacia dónde debía ir primero?
8. ¿La pantalla principal del Hato le muestra información útil para tomar decisiones rápidas sobre su ganado?
9. ¿Los nombres de las opciones del menú (Hato, Calendario, Finanzas, Reportes, Perfil) le resultan comprensibles?
10. ¿Le resultó fácil encontrar y buscar un animal dentro del Inventario?
11. ¿El formulario para registrar o editar un animal le parece claro y completo (raza, edad, sexo, estado de salud)?
12. ¿Qué dato importante sobre un animal cree que falta registrar?
13. ¿Le resulta útil registrar una vacuna o un tratamiento desde la ficha del animal?
14. ¿El Calendario sanitario le ayudaría a no olvidar vacunas, desparasitaciones u otros eventos sanitarios?
15. ¿Las alertas que muestra la aplicación le parecen oportunas y fáciles de entender?
16. ¿La sección de reportes le parece útil para controlar ingresos, egresos o la rentabilidad de su hato?
17. ¿Qué tan importante es para usted que la aplicación funcione sin conexión a internet, dado el lugar donde trabaja?
18. ¿El lenguaje usado en la aplicación le parece cercano y fácil de entender?
19. ¿Qué parte de la aplicación le resultó más difícil de usar o encontrar?
20. Después de probar Gethics, ¿la usaría en su trabajo diario? ¿Qué tendría que mejorar para que sí la use?

### Guía de preguntas para el segmento Veterinario / Técnico agropecuario

1. ¿Cuál es su experiencia trabajando con ganaderos o productores pecuarios?
2. ¿Cómo organiza actualmente la información de sus clientes, pacientes y visitas en campo?
3. Al ver el Landing Page de Gethics, ¿queda claro que también está pensada para veterinarios y técnicos?
4. ¿Qué información del Landing Page le ayudó más a entender el valor de la aplicación para su trabajo?
5. ¿Qué información agregaría al Landing Page para que un veterinario confíe más en Gethics?
6. Al abrir la aplicación, ¿la pantalla principal le permite entender rápidamente qué requiere su atención?
7. ¿Le resultó fácil encontrar y revisar a sus clientes (ganaderos) asignados?
8. ¿La vista de pacientes (animales) por cliente le ayuda a encontrar rápidamente a quién debe revisar?
9. ¿Le parece adecuado el flujo de buscar primero un animal o cliente antes de ver su información clínica?
10. ¿El historial clínico de cada animal es suficiente para hacer una revisión veterinaria básica?
11. ¿El formulario para registrar un evento sanitario (chequeo, vacuna, tratamiento) le permite registrar lo que necesita?
12. ¿Qué campos clínicos considera que faltan en el registro sanitario?
13. ¿El Calendario sanitario le serviría para organizar sus visitas, controles o seguimientos pendientes?
14. ¿Qué tan clara le resultó la forma de priorizar entre varios animales o productores pendientes de atención?
15. Al probar el registro sin conexión, ¿la aplicación le dio la confianza de que no perdería la información ingresada?
16. ¿Qué tan importante es para usted no depender de señal para registrar un chequeo en campo?
17. ¿El lenguaje y los términos usados en la aplicación coinciden con cómo usted trabaja en el día a día?
18. ¿Hubo alguna pantalla, botón o texto que no entendió durante la prueba?
19. ¿Qué le pareció más valioso de la aplicación frente a sus fichas físicas o anotaciones en el celular?
20. Después de probar Gethics, ¿la recomendaría como herramienta de apoyo veterinario/técnico? ¿Qué cambios serían prioritarios?



### 4.3.2. Registro de Entrevistas
A continuación se presentan los registros detallados de las entrevistas semiestructuradas realizadas a los representantes de los segmentos objetivo identificados para el proyecto **Gethics**: el **Segmento 1 (Ganaderos / Productores Pecuarios)** y el **Segmento 2 (Veterinarios / Técnicos Agropecuarios)**.

---

**Entrevistados del segmento 1 (Pequeños y Medianos Ganaderos)**

| N° de Entrevista | Datos del Entrevistado | Evidencia de Video |
|---|---|---|
| E1<br>![Karla Torres](./images/karlatorres.png) | Karla Torres es una joven ganadera de 28 años que lidera la administración del negocio ganadero de su familia. Actualmente, tiene a su cargo el manejo de aproximadamente 30 animales, distribuidos entre ganado vacuno y ovino. Karla participa activamente en la gestión operativa y comercial de la unidad productiva. Sus funciones principales incluyen la coordinación de la alimentación, el control del estado de salud, la organización de los calendarios de vacunación y la supervisión de las ventas. <br><br> Actualmente, lleva el registro individual de cada animal de forma manual en un cuaderno y utiliza una hoja de Excel para controlar ciertos gastos y compras. Esta dispersión de datos entre formatos físicos y digitales dificulta la consulta rápida del historial de los animales, obligándola a revisar múltiples apuntes cada vez que necesita verificar información. Debido a la necesidad de optimizar sus tiempos operativos y evitar olvidos en el seguimiento sanitario o financiero, considera fundamental contar con una herramienta que centralice toda la información del hato en un solo lugar. <br><br> De esta manera, busca agilizar la consulta de historiales, mantener un control ordenado de vacunas, tratamientos y gastos, y facilitar la toma de decisiones diarias en su negocio familiar. | Duración de video: 19:19 <br>[Enlace de entrevista](https://drive.google.com/file/d/1O-agP877rni2rFYq5gdZlM8lfk921Vuj/view?usp=sharing) |
| E2<br>![Jesús Manrique Meza](./images/jesus-manrique.png) | Jesús Manrique Meza es un joven ganadero de 24 años que participa en la administración de un pequeño negocio familiar dedicado a la actividad ganadera. Actualmente, junto con su familia, maneja un establo de aproximadamente 70 cabezas de ganado bovino de doble propósito, orientado tanto a la producción de leche como a la producción de carne.<br><br>Jesús participa activamente en las actividades diarias del establo, como el control de los animales, alimentación, registro de nacimientos, vacunaciones, tratamientos y seguimiento de la producción. Parte de esta información se registra todavía de forma manual, mediante anotaciones y herramientas digitales sencillas, lo que puede dificultar la consulta rápida del historial de cada animal.<br><br>Debido a la cantidad de animales y actividades que deben supervisarse diariamente, considera importante contar con una herramienta móvil que permita centralizar la información del ganado, registrar eventos sanitarios, recibir recordatorios y consultar datos directamente desde el celular. Asimismo, considera importante que la aplicación sea sencilla de utilizar y que pueda funcionar incluso cuando la conexión a Internet sea limitada. | Duración: 15:07<br>[Entrevista Jesus Manrique Segmento 1.mp4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202320574_upc_edu_pe/IQBMcVC8DfCdR462lwULqgYVAQkiyl6YCPIh-ZBYd393RxU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=mwOjan) |
| E3<br>![Entrevistado E3 Segmento 1](./images/mariana-barrera.png) | Mariana Barrera Naranjo es una ganadera de 33 años dedicada principalmente a la crianza de vacas lecheras y a la comercialización de leche mediante una empresa acopiadora. Actualmente, cuenta con aproximadamente 25 vacas y algunos terneros, por lo que necesita llevar un control constante de sus animales y de las actividades relacionadas con su producción.<br><br>Para administrar su ganado, Mariana registra la información principalmente en cuadernos y, ocasionalmente, utiliza su celular. El seguimiento de las vacunas suele realizarlo mediante sus propios recuerdos o las indicaciones del veterinario, mientras que el registro de gastos no se encuentra completamente organizado. Considera que una herramienta digital facilitaría el registro de vacunas, la consulta de información y el seguimiento de los gastos e ingresos.<br><br>Durante la evaluación de la aplicación, destacó la utilidad del inventario, las alertas y los recordatorios de vacunación y desparasitación. También señaló la importancia de incorporar información adicional, como la producción diaria de leche, el estado de gestación y la fecha del último parto. Asimismo, considera fundamental que la aplicación funcione sin conexión a Internet, debido a la limitada señal que suele tener en el establo. | Duración de video: 05:17<br>[Entrevista Mariana Barrera](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315171_upc_edu_pe/IQAjlvlM-2UaSajBhl6m-eMzAaARnEjgOz8BOQSNb9tJaqQ)) |

**Entrevistados del segmento 2 (Veterinarios y Técnicos Agropecuarios)**

| N° de Entrevista | Datos del Entrevistado | Evidencia de Video |
|---|---|---|
| E1<br>![Entrevistado E1 Segmento 2](./images/2-2-2-seg2-e1.png) | Manuel Fajardo es un Médico Veterinario Zootecnista de 24 años, egresado de la Universidad Nacional Agraria La Molina, que cuenta con seis años de experiencia trabajando en la sanidad de ganado vacuno y ovino en los distritos de Jauja y Concepción, Junín. Durante su trayectoria profesional, ha trabajado con pequeños y medianos ganaderos, realizando chequeos, vacunaciones, tratamientos y seguimiento sanitario de los animales.Actualmente, organiza sus actividades utilizando cuadernos por cliente, notas de WhatsApp y el calendario de su celular para programar las visitas veterinarias.<br><br>Sin embargo, este método puede ocasionar la pérdida de información o dificultades para mantener los registros actualizados.Por ello, considera importante contar con una aplicación móvil que permita centralizar los historiales clínicos, organizar a sus clientes y llevar un mejor control de las actividades sanitarias de cada animal.Durante la evaluación de la aplicación, destacó especialmente la utilidad del historial clínico y el registro de vacunas por animal, así como la posibilidad de consultar esta información de manera rápida y ordenada. También señaló la necesidad de mejorar la visualización de clientes y pacientes, incorporando datos como la ubicación, la última visita y las alertas de vacunas o controles pendientes.<br><br>Asimismo, recomendó añadir campos clínicos como peso, temperatura, diagnósticos anteriores, dosis, vía de aplicación, lote del medicamento y días de retiro. Finalmente, consideró indispensable que la aplicación funcione sin conexión a Internet, debido a que frecuentemente trabaja en establos y zonas rurales con poca cobertura, y destacó la importancia de contar con alertas más claras para priorizar las visitas según su urgencia.| Duración de video: 05:24<br>[Enlace de entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318001_upc_edu_pe/IQA7epsCDCOoSoFW5LqfHWfSAVloPLJyauwd5B4eSIGcakE?e=3jPPkX&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| E2<br>![Entrevistado E2 Segmento 2](./images/2-2-2-seg2-e2.png) | Fabrizio de Souza Ferreyra se dedica a la crianza de ganado vacuno y al cuidado de sus animales. Actualmente, registra la información de su actividad ganadera principalmente en cuadernos y, ocasionalmente, mediante su celular. Durante la entrevista, mostró interés en contar con una herramienta digital que facilite la gestión y el seguimiento de su ganado, especialmente en aspectos como el control de salud, peso, historial de enfermedades, recordatorios y administración de gastos e ingresos. Asimismo, considera importante que el sistema sea sencillo, intuitivo y que permita trabajar sin conexión a internet, debido a las limitaciones de conectividad que existen en algunas zonas. | Duración de video: *(4:42)*<br>[Enlace de entrevista](https://drive.google.com/file/d/13lqOcrNefl_lwIoRxo3NL1Po6AynU2rn/view?usp=sharing)) |
| E3<br>![Ángel Vega Ochoa](./images/angel-vega.png) | Ángel Vega Ochoa es un veterinario de 25 años que cuenta con cinco años de experiencia trabajando con pequeños ganaderos de la sierra, principalmente en la atención de ganado vacuno y ovino. Actualmente, visita aproximadamente 15 fincas al mes, realizando actividades de seguimiento, revisión sanitaria y atención de los animales.<br><br>Para organizar sus actividades profesionales, utiliza principalmente cuadernos y WhatsApp para registrar información sobre sus clientes y los animales atendidos. Sin embargo, este método puede ocasionar la pérdida de datos o confusiones al identificar a qué animal corresponde cada registro. Por ello, considera importante contar con una aplicación móvil que permita centralizar los historiales clínicos, organizar a sus clientes y gestionar los controles veterinarios.<br><br>Durante la evaluación de la aplicación, destacó la utilidad del historial clínico, el calendario de vacunas y las alertas para identificar animales que necesitan atención. También señaló la necesidad de incorporar campos clínicos adicionales, como temperatura, peso, diagnóstico, dosis de medicamentos y fecha del próximo control. Asimismo, considera indispensable que la aplicación funcione sin conexión a Internet, ya que frecuentemente trabaja en zonas rurales con poca señal. | Duración de video: 04:35<br>[Entrevista Ángel Vega Ochoa](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202315171_upc_edu_pe/IQBajAMfn5ZqQLH5fdvxsG5JAS2nDmWLjsQdLKOifK9KlnI) |


### 4.3.3. Evaluaciones según heurísticas

**UX Heuristics & Principles Evaluation**  
*Usability - Inclusive Design - Information Architecture*

* **CARRERA:** Ingeniería de Software  
* **CURSO:** 1acc0238 Aplicaciones para dispositivos móviles  
* **NRC:** 1ACC0238  
* **PROFESORES:** David Gerardo Quevedo Velasco  
* **AUDITOR:** JamSell  
* **CLIENTE(S):** Ganaderos, Veterinarios y Técnicos Agropecuarios  

---

### SITE o APP A EVALUAR:
**Gethics Mobile** (Aplicación Móvil para la Gestión Pecuaria y Seguimiento Sanitario)

---

### TAREAS A EVALUAR:

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:
1. Registro de usuario e inicio de sesión en la plataforma móvil.
2. Registro e ingreso de datos de un nuevo bovino en el hato.
3. Consulta y filtrado del historial de eventos sanitarios de un animal.
4. Registro de un nuevo tratamiento sanitario/vacunación.
5. Visualización del resumen financiero y alertas preventivas del hato.

No están incluidas en esta versión de la evaluación las siguientes tareas:
1. Exportación masiva de reportes en formato PDF/Excel.
2. Sincronización offline en zonas sin cobertura de red.
3. Configuración avanzada de permisos por roles de operario secundario.

---

### ESCALA DE SEVERIDAD:

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
| :---: | :--- |
| **1** | **Problema superficial:** Puede ser fácilmente superado por el usuario y ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| **2** | **Problema menor:** Puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja para resolverlo de cara al siguiente release. |
| **3** | **Problema mayor:** Ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| **4** | **Problema muy grave:** Un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

---

### TABLA RESUMEN:

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
| :---: | :--- | :---: | :--- |
| **1** | Ausencia de mensaje de confirmación previo a la eliminación de un registro vacuno | **3** | Usability: Prevención de errores |
| **2** | Iconografía inconsistente entre la navegación inferior de la App y el Landing Page | **1** | Usability: Consistencia y estándares |
| **3** | Indicadores de gráficos financieros distinguibles únicamente por contraste de color | **2** | Inclusive Design: Proporciona experiencias comparables |
| **4** | Sección de eventos sanitarios vacía sin mensaje explícito de estado ("Empty State") | **2** | Information Architecture: Is it usable? |
| **5** | Imposibilidad de regresar al menú principal desde la pantalla de registro de tratamiento | **3** | Usability: Libertad y control del usuario |

---

### DESCRIPCIÓN DE PROBLEMAS:

#### PROBLEMA #1: Ausencia de mensaje de confirmación previo a la eliminación de un registro vacuno
* **Severidad:** 3
* **Heurística violada:** Usabilidad - Prevención de errores
* **Problema:**  
  Al presionar el botón de eliminación en la ficha de un vacuno, el sistema borra inmediatamente el registro sin solicitar una confirmación previa al usuario. Esto puede ocasionar la pérdida accidental de información crítica del hato si el usuario presiona el botón por error mientras trabaja en campo.

* **Recomendación:**  
  Implementar un modal/diálogo de confirmación explícito ("*¿Está seguro de eliminar este registro? Esta acción no se puede deshacer*") con botones de acción clara (*Cancelar* y *Eliminar*).

---

#### PROBLEMA #2: Iconografía inconsistente entre la navegación inferior de la App y el Landing Page
* **Severidad:** 1
* **Heurística violada:** Usabilidad - Consistencia y estándares
* **Problema:**  
  El ícono utilizado para representar el módulo de "Alertas y Notificaciones" en la navegación inferior de la aplicación móvil difiere del ícono e ilustración empleados en la Landing Page informativa para el mismo concepto, generando una leve confusión conceptual en la curva de aprendizaje inicial.


* **Recomendación:**  
  Estandarizar la librería de íconos del Design System en Figma y asegurar que tanto el frontend de la Landing Page como la aplicación móvil consuman el mismo paquete de assets vectoriales.

---

#### PROBLEMA #3: Indicadores de gráficos financieros distinguibles únicamente por contraste de color
* **Severidad:** 2
* **Heurística violada:** Inclusive Design - Proporciona experiencias comparables
* **Problema:**  
  En el resumen del módulo financiero, los estados de rentabilidad (ingresos vs. egresos) se diferencian únicamente mediante códigos de color (verde y rojo) sin el apoyo de etiquetas de texto alternativas o patrones visuales. Esto dificulta la interpretación adecuada para usuarios con deficiencias visuales como daltonismo.

* **Recomendación:**  
  Añadir íconos descriptivos adicionales (p. ej., flecha ascendente/descendente) o etiquetas de texto visibles junto a los montos para garantizar el cumplimiento de los principios de diseño inclusivo.

---

#### PROBLEMA #4: Sección de eventos sanitarios vacía sin mensaje explícito de estado ("Empty State")
* **Severidad:** 2
* **Heurística violada:** Information Architecture - Is it usable?
* **Problema:**  
  Cuando un animal no cuenta con registros sanitarios previos, la pantalla de historial muestra una lista en blanco sin indicar explícitamente si la información se está cargando, si hubo un fallo de red o si efectivamente no existen datos registrados.

  
* **Recomendación:**  
  Diseñar e incorporar un componente visual de "Empty State" con un texto ilustrativo (*"No hay eventos sanitarios registrados para este bovino"*) y un botón de llamada a la acción rápida (*"Registrar tratamiento"*).

---

#### PROBLEMA #5: Imposibilidad de regresar al menú principal desde la pantalla de registro de tratamiento
* **Severidad:** 3
* **Heurística violada:** Usabilidad - Libertad y control del usuario
* **Problema:**  
  Al ingresar al formulario de registro de un tratamiento sanitario, la barra superior de la pantalla no incluye el botón estándar de retorno ("<-"), ni existe un botón para cancelar el proceso. La única forma que tiene el usuario para salir del formulario sin guardar es forzar el cierre de la aplicación o presionar el botón físico de retroceso del sistema operativo.


* **Recomendación:**  
  Incluir un botón de retorno evidente en el `TopAppBar` de la pantalla y un botón secundario de "*Cancelar*" en la parte inferior del formulario que devuelva al usuario al módulo anterior manteniendo la integridad del estado.
---

# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

1. Las entrevistas a ganaderos, veterinarios y técnicos agropecuarios confirmaron que el registro del hato todavía se lleva en cuadernos y notas sueltas, y que el historial sanitario no está disponible en el campo. Gethics responde a ese problema con una aplicación móvil que concentra el registro de animales, el calendario sanitario y las alertas, y que permite registrar eventos sin conexión.
2. El diseño con Domain-Driven Design permitió dividir la solución en los bounded contexts `iam`, `livestock`, `sanitary`, `veterinary`, `finance`, `analytics`, `subscription` y `shared`. Esta división facilitó que cada integrante trabajara en un módulo distinto con pocos conflictos en el backend.
3. Al cierre del Sprint 2 la aplicación móvil consume los Web Services en los módulos de autenticación, ganado, sanidad, alertas, finanzas, reportes, dispositivos IoT y exportación en CSV, con navegación inferior y cambio de idioma entre español e inglés. Se integraron 16 Pull Requests en el backend y 11 en la aplicación móvil, con participación de los cinco integrantes.
4. Los tres productos de la solución están publicados: el Landing Page en Vercel, los Web Services en Render con la base de datos PostgreSQL en Supabase y el esquema versionado con Flyway, y la aplicación móvil como APK en la versión v1.0.0 de GitHub Releases.
5. El pipeline de integración continua del backend, con Checkstyle, compilación y pruebas en cada Pull Request, evitó integrar cambios con errores en `develop`. La aplicación móvil todavía no cuenta con un pipeline equivalente, y los errores de compilación detectados en `develop` se corrigieron de forma manual.
6. La mayor dificultad de coordinación se presentó en la aplicación móvil, donde varias ramas modificaban los mismos archivos compartidos. Trabajar con una rama por historia de usuario y actualizar `develop` antes de cada integración redujo esos conflictos.
7. La evaluación heurística identificó cinco problemas de usabilidad, dos de ellos de severidad 3. Durante el Sprint 2 se atendieron dos de ellos: la baja de animales ahora pide confirmación y las pantallas sin registros muestran un mensaje de estado vacío.

### Recomendaciones

1. Completar las historias pendientes de integración en la aplicación móvil: identificación de animales con código QR, registro de ventas, edición de granja y consulta de animales sin conexión.
2. Proteger los endpoints `/api/v1/**` con JWT (TS08) e implementar el cierre de sesión en los Web Services (US38), ya que hoy los endpoints son accesibles sin token.
3. Configurar un pipeline de integración continua para la aplicación móvil que compile y ejecute las pruebas en cada Pull Request, como ya ocurre en el backend.
4. Cambiar `ddl-auto` a `validate` en el perfil `prod`, para que el esquema de la base de datos lo administre únicamente Flyway.
5. Integrar `develop` en `main` al cierre de cada Sprint, para que la rama estable y los analíticos de GitHub reflejen el avance real del equipo.
6. Actualizar el enlace de los botones "Descargar app" del Landing Page con cada nueva versión publicada en GitHub Releases y conservar fuera del repositorio la llave de firma del APK, que se necesitará para publicar las siguientes versiones.
7. Ejecutar las entrevistas de validación con el Landing Page y la aplicación móvil, completar la entrevista pendiente del segmento de veterinarios y corregir los problemas de usabilidad que siguen abiertos: la iconografía inconsistente, los gráficos que solo se distinguen por color y la falta de retorno desde el registro de tratamiento.

---

# Glosario

| Término | Definición |
|---|---|
| ACL (Anti-Corruption Layer) | Capa que traduce los modelos de un bounded context para que otro pueda usarlos sin depender de su estructura interna. En Gethics se implementa mediante fachadas. |
| API REST | Interfaz que expone los recursos de los Web Services mediante URLs y métodos HTTP (GET, POST, PUT, PATCH, DELETE). |
| APK | Paquete de instalación de una aplicación Android. |
| Bounded Context | Límite dentro del cual un modelo de dominio y su lenguaje tienen un significado único y consistente. |
| C4 Model | Notación para documentar la arquitectura de software en cuatro niveles: contexto, contenedores, componentes y código. |
| Checkstyle | Herramienta que verifica que el código Java cumpla las convenciones de estilo definidas por el equipo. |
| Context Mapping | Técnica de DDD que representa las relaciones entre los bounded contexts de una solución. |
| CSV | Formato de archivo de texto con valores separados por comas, usado para exportar los reportes. |
| Despliegue continuo | Práctica de publicar automáticamente una nueva versión de un producto cada vez que se integran cambios en la rama configurada. |
| Docker | Plataforma que empaqueta una aplicación y sus dependencias en contenedores que se ejecutan igual en cualquier entorno. |
| Domain-Driven Design (DDD) | Enfoque de diseño de software que organiza el código alrededor del dominio del negocio y de su lenguaje. |
| Domain Storytelling | Técnica colaborativa que representa, mediante historias visuales, cómo los actores del dominio realizan su trabajo. |
| EventStorming | Taller colaborativo para descubrir los eventos, comandos y actores de un dominio. |
| Flyway | Herramienta que versiona el esquema de la base de datos mediante scripts de migración aplicados en orden. |
| GitFlow | Estrategia de ramas que separa el trabajo en `main`, `develop` y ramas de funcionalidad. |
| GitHub Actions | Servicio de GitHub que ejecuta flujos automatizados, como el pipeline de integración continua del backend. |
| GitHub Releases | Funcionalidad de GitHub para publicar versiones de un proyecto con archivos adjuntos, como el APK de la aplicación. |
| Hato | Conjunto de animales de ganado que pertenecen a un mismo productor. |
| Impact Mapping | Técnica que relaciona los objetivos del negocio con los actores, los impactos esperados y los entregables del producto. |
| Integración continua | Práctica de integrar los cambios con frecuencia y validarlos automáticamente con compilación y pruebas. |
| IoT (Internet of Things) | Dispositivos físicos, como los collares con sensores, que envían lecturas a los Web Services. |
| Jetpack Compose | Kit de herramientas de Android para construir interfaces de forma declarativa con Kotlin. |
| JWT (JSON Web Token) | Token firmado que identifica al usuario autenticado en las solicitudes a la API. |
| Landing Page | Sitio web de presentación del producto, orientado a captar usuarios. |
| Lean UX | Marco de trabajo que valida hipótesis sobre el usuario mediante ciclos cortos de diseño y aprendizaje. |
| MVVM | Patrón de arquitectura (Model-View-ViewModel) que separa la interfaz de la lógica de presentación. |
| OpenAPI / Swagger UI | Especificación para describir una API REST y la interfaz web que permite consultarla y probar sus endpoints. |
| Product Backlog | Lista priorizada de historias de usuario y tareas técnicas pendientes del producto. |
| Pull Request | Solicitud para revisar e integrar los cambios de una rama en otra. |
| Render | Plataforma en la nube donde se despliegan los Web Services de Gethics. |
| Retrofit | Cliente HTTP para Android que la aplicación usa para consumir la API REST. |
| Spring Boot | Framework de Java con el que se construyen los Web Services de Gethics. |
| Sprint | Iteración de duración fija en la que el equipo desarrolla un conjunto de historias de usuario. |
| Staging | Ambiente desplegado que replica la configuración de producción y se usa para probar la solución. |
| Supabase | Plataforma que aloja la base de datos PostgreSQL de los Web Services. |
| Ubiquitous Language | Lenguaje común entre el equipo y los expertos del dominio, usado en el código y la documentación. |
| User Story | Descripción breve de una funcionalidad desde la perspectiva del usuario que la necesita. |
| Vercel | Plataforma en la que se publica el Landing Page. |

---

# Bibliografía

Adzic, G. (2012). *Impact mapping: Making a big impact with software products and projects*. Provoking Thoughts.

Android Developers. (s.f.). *Guide to app architecture*. Recuperado el 11 de noviembre de 2026, de https://developer.android.com/topic/architecture

Android Developers. (s.f.). *Jetpack Compose*. Recuperado el 11 de noviembre de 2026, de https://developer.android.com/compose

Brandolini, A. (s.f.). *Introducing EventStorming*. Leanpub. https://leanpub.com/introducing_eventstorming

Brown, S. (s.f.). *The C4 model for visualising software architecture*. Recuperado el 11 de noviembre de 2026, de https://c4model.com

Cohn, M. (2004). *User stories applied: For agile software development*. Addison-Wesley.

Conventional Commits. (s.f.). *Conventional Commits 1.0.0*. Recuperado el 11 de noviembre de 2026, de https://www.conventionalcommits.org/en/v1.0.0/

Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.

GitHub. (s.f.). *About releases*. GitHub Docs. Recuperado el 11 de noviembre de 2026, de https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases

Gothelf, J., & Seiden, J. (2021). *Lean UX: Creating great products with agile teams* (3.ª ed.). O'Reilly Media.

Hofer, S., & Schwentner, H. (2021). *Domain storytelling: A collaborative, visual, and agile way to build domain-driven software*. Addison-Wesley.

Microsoft. (s.f.). *Inclusive design*. Recuperado el 11 de noviembre de 2026, de https://inclusive.microsoft.design/

Nielsen, J. (2024). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

OpenAPI Initiative. (s.f.). *OpenAPI Specification*. Recuperado el 11 de noviembre de 2026, de https://spec.openapis.org/oas/latest.html

Red Gate Software. (s.f.). *Flyway documentation*. Recuperado el 11 de noviembre de 2026, de https://documentation.red-gate.com/flyway

Render. (s.f.). *Render documentation*. Recuperado el 11 de noviembre de 2026, de https://render.com/docs

Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org/scrum-guide.html

Spring. (s.f.). *Spring Boot reference documentation*. Recuperado el 11 de noviembre de 2026, de https://docs.spring.io/spring-boot/

Square. (s.f.). *Retrofit*. Recuperado el 11 de noviembre de 2026, de https://square.github.io/retrofit/

Supabase. (s.f.). *Supabase documentation*. Recuperado el 11 de noviembre de 2026, de https://supabase.com/docs

Vercel. (s.f.). *Vercel documentation*. Recuperado el 11 de noviembre de 2026, de https://vercel.com/docs

Vernon, V. (2013). *Implementing domain-driven design*. Addison-Wesley.

---

# Anexos

### Anexo A. Productos publicados

| Producto | Enlace |
|---|---|
| Landing Page | https://gethics-landing-page.vercel.app |
| Web Services (Swagger UI) | https://gethics-backend-staging-7qth.onrender.com/swagger-ui/index.html |
| Aplicación móvil (release v1.0.0) | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/tag/v1.0.0 |
| Descarga directa del APK | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app/releases/download/v1.0.0/gethics-v1.0.apk |
| Base de datos (panel de Supabase, acceso restringido al equipo) | https://supabase.com/dashboard/project/xlcjmzvfdpggluhwkpfp |

### Anexo B. Repositorios del proyecto

| Repositorio | Enlace |
|---|---|
| Informe del proyecto | https://github.com/UPc-1ACC0238-2620-4939-JamSell/upc-pre-202620-1acc0238-4939-jamsell-report |
| Landing Page | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-landing-page |
| Web Services | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-backend |
| Aplicación móvil | https://github.com/UPc-1ACC0238-2620-4939-JamSell/gethics-mobile-app |

### Anexo C. Gestión del proyecto y diseño

| Recurso | Enlace |
|---|---|
| Tablero de Trello (Backlog y Sprints) | https://trello.com/invite/b/6abbfed00c437e902d9811f6/ATTI228a577e76ea799efc4fc42ab8619a372B80494F/jamsell-backlog-sprints-4939 |
| Wireframes de la aplicación móvil (Figma) | https://www.figma.com/design/ge1sEWNd24ywwpYcSb3bRX/GETHICS-%E2%80%94-Mobile-UX-UI?node-id=1-3&t=ef2OCrXj7Nzp0ImN-1 |
| Prototipo de la aplicación móvil (Figma) | https://www.figma.com/proto/6s1sDsX9Z6apr5q1APEUk8/Untitled?node-id=59-3&p=f&t=69FUs3pA82ELGxLM-1&scaling=min-zoom&content-scaling=fixed&page-id=59%3A2&starting-point-node-id=59%3A3&show-proto-sidebar=1 |

### Anexo D. Videos del proyecto

Los enlaces de los videos se registran en las secciones Video App Validation, Video About the Product y Video About the Team de este capítulo, y los de las entrevistas en las secciones 2.2.2 y 4.3.2.
