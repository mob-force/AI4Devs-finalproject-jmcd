## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**

Jesús Manuel Cantero

### **0.2. Nombre del proyecto:**

Know Your Package (KYP)

### **0.3. Descripción breve del proyecto:**

Know Your Package (KYP) es un MVP de una herramienta gratuita, utilizada dentro de Salesforce, que ofrece a los Package Owners de partners ISV una vista visual, sencilla y actualizada de sus paquetes gestionados de segunda generación (2GP): qué paquetes y versiones existen, cómo se relacionan y qué clientes usan cada versión.

### **0.4. URL del proyecto:**

Todavía no hay aplicación desplegada: esta entrega es solo documentación técnica (0% código). KYP es una aplicación nativa de Salesforce que se distribuirá como paquete 2GP y se instalará en la org del partner ([ADR 0015](docs/adr/0015-kyp-distributed-as-2gp-package.md)), por lo que no tendrá una URL pública propia. El seguimiento del trabajo está en el proyecto Jira **KYP** (Know Your Package): https://sfdc-mob-release-manager.atlassian.net/jira/software/projects/KYP

### 0.5. URL o archivo comprimido del repositorio

https://github.com/mob-force/AI4Devs-finalproject-jmcd

El repositorio contiene la documentación de producto (`docs/product`), la documentación técnica (`docs/architecture`), las decisiones de arquitectura (`docs/adr`), los agentes y habilidades de Claude Code que se han usado para producirla (`.claude`) y el registro de prompts (`prompts.md` y `prompts/`).

---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

> Propósito del producto. Qué valor aporta, qué soluciona, y para quién.

La idea completa, con sus fuentes y supuestos, está en [docs/product/idea.md](docs/product/idea.md).

**Para quién:** partners ISV de Salesforce que desarrollan y distribuyen paquetes gestionados 2GP. El usuario principal es el Package Owner, la persona responsable de los paquetes.

**Qué soluciona:** responder de forma rápida y legible a la pregunta «¿qué hemos construido y quién está usando qué?». La información sobre paquetes, versiones, dependencias, instalaciones y licencias está en distintos lugares de Salesforce. Los problemas siguientes son hipótesis todavía sin validar con usuarios:

- La información está dispersa y reunirla requiere trabajo manual.
- La salida de comandos, el código de grafos y las listas de registros cuestan de interpretar, sobre todo a quien no usa la línea de comandos.
- Las instalaciones se registran por org, mientras que suponemos que el partner razona en términos de clientes.

**Qué valor aporta:** un único lugar para la visión global, resúmenes y diagramas visuales, y respuestas expresadas en clientes además de orgs.

**Alternativa existente:** Package Visualizer, una aplicación gratuita de Salesforce Labs, ya cubre buena parte de esta idea. KYP quiere ser una alternativa, también gratuita, con una mejor experiencia de usuario. Esperamos lograrlo con una vista más sencilla, que empieza por el resumen y se expresa en clientes, una mejora validada según el criterio del Product Owner humano, pero todavía no probada.

**Objetivo principal:** que el Package Owner de un partner ISV pueda ver fácilmente, en un único lugar visual dentro de Salesforce, el estado actual de sus paquetes 2GP: qué paquetes y versiones existen, cómo se relacionan y qué clientes usan cada versión.

**Cómo sabremos que se ha logrado:** en la prueba de aceptación del MVP, al menos una persona que conoce el empaquetado 2GP y no ha recibido una explicación previa de KYP responde correctamente a las 4 preguntas siguientes, cada una en menos de 1 minuto y usando solo KYP. Una respuesta es correcta si coincide con los datos cargados en KYP en el momento de la prueba. Un cliente activo es el que tiene el paquete instalado actualmente en al menos una de sus orgs de producción, y cuenta una vez en cada versión instalada en esas orgs (supuesto validado por el Product Owner humano). Las condiciones completas de la prueba y sus supuestos están en [docs/product/idea.md](docs/product/idea.md).

1. ¿Cuántos paquetes tenemos y cuáles son la última versión promocionada y la última versión beta de cada uno?
2. En un paquete concreto, ¿cuántos clientes activos hay en cada versión?
3. En una versión concreta, ¿qué clientes y cuáles de sus orgs la están usando?
4. En una versión concreta, ¿de qué versión desciende y de qué paquetes depende?

**Alcance del MVP:** solo consulta información de paquetes gestionados 2GP, incluidas las dependencias y el árbol de versiones. Quedan fuera las actualizaciones push, la gestión de licencias, las analíticas de uso y otros tipos de paquete. En el MVP los datos se cargan a mano y la sincronización con la org del partner u otras fuentes de datos queda para una fase posterior, en la que se asume que la License Management App está en la misma org que el Dev Hub.

### **1.2. Características y funcionalidades principales:**

> Enumera y describe las características y funcionalidades específicas que tiene el producto para satisfacer las necesidades identificadas.

Los requisitos completos, con su identificador, prioridad y supuestos, están en [docs/product/prd.md](docs/product/prd.md). Es una propuesta: las prioridades y el límite detallado del MVP están pendientes de confirmar. Los supuestos están validados según el criterio del Product Owner humano. En el MVP el modelo de datos de la aplicación contiene toda la información necesaria y los datos se cargan a mano.

El MVP tiene cinco funcionalidades:

1. **Visión general:** número de paquetes gestionados 2GP y, para cada uno, la última versión promocionada, la última versión beta, un gráfico de clientes activos por versión y el total de clientes activos distintos. El gráfico incluye las versiones promocionadas y cualquier otra con una instalación actual, e indica cuántas versiones beta no se muestran. «Última» significa la creada más recientemente (supuesto validado por el Product Owner humano).
2. **Detalle de paquete:** datos del paquete, la lista de sus versiones con los clientes activos de cada una y la lista de los clientes que lo tienen instalado.
3. **Detalle de versión:** datos de la versión y una única lista de las orgs (producción y sandbox) que la usan, cada una con su cliente. Además, con prioridad recomendable, una lista de las versiones de todos los paquetes que se puede acotar a un paquete.
4. **Dependencias:** diagrama de las versiones de paquete de las que depende una versión, incluidas las de paquetes ajenos al Dev Hub, en una página propia con su pestaña, a la que también se llega desde la página de la versión (D15). Al elegir un paquete se carga la última versión promocionada o, si no hay ninguna, la última beta.
5. **Árbol de versiones:** relación de cada versión con su ancestro, distinguiendo las promocionadas de las beta.

**Reglas comunes a todas las funcionalidades:**

- Las orgs sin cliente conocido se muestran como «cliente desconocido» y activas por defecto (D18): no se suman a ningún recuento de clientes ni se ocultan.
- Solo se cuentan las instalaciones actuales.
- Eliminar es lógico, nunca físico (D13): un paquete o versión eliminado se trata como cualquier otro, en listas, recuentos, árbol, diagramas y «última versión», y se resalta como eliminado. Una versión con una instalación actual no puede eliminarse.
- Cuando una información no está disponible, KYP lo indica en lugar de mostrar un cero o una lista vacía.

**Requisitos no funcionales:** cada pregunta de referencia se responde en menos de 1 minuto; todo se consulta dentro de Salesforce; cada vista muestra los datos que KYP tiene en el momento de abrirla; los resultados son completos o avisan de que no lo son; KYP solo consulta; solo accede quien el partner autorice; y los datos de clientes, orgs y licencias no salen de las orgs de Salesforce del partner. Con prioridad recomendable: cada vista se muestra en menos de 10 segundos con los datos de prueba, y los gráficos y diagramas se entienden sin depender solo del color.

**Fuera del MVP:** sincronización de datos con la org del partner u otras fuentes, actualizaciones push, gestión de licencias, analíticas de uso, paquetes de primera generación, desbloqueados y no gestionados, Dev Hub y License Management App en orgs distintas, vista por cliente, consulta de qué paquetes dependen de uno dado, y búsqueda y filtros por cliente, org o número de versión.

### **1.3. Diseño y experiencia de usuario:**

Todavía no hay interfaz construida, así que no hay capturas ni vídeo. El diseño visual (disposición, tipo de gráfico) queda para el diseño UX; lo que está decidido es el recorrido del usuario y qué muestra cada vista. KYP es una aplicación de Lightning Experience («Know Your Package») con cuatro pestañas y dos páginas de registro personalizadas ([TDD 0001](docs/architecture/tdd/0001-mvp-architecture.md)).

```mermaid
flowchart LR
    app(["Aplicación Know Your Package"])
    app --> ov["Pestaña Visión general<br/>paquetes, últimas versiones,<br/>gráfico de clientes activos"]
    app --> pk["Pestaña Paquetes<br/>lista de paquetes"]
    app --> vl["Pestaña Versiones<br/>lista de versiones,<br/>acotable por paquete"]
    app --> dp["Pestaña Dependencias<br/>elegir paquete y versión"]
    ov --> pp["Página del paquete<br/>datos, versiones, clientes,<br/>árbol de versiones"]
    pk --> pp
    ov --> vp["Página de la versión<br/>datos, ancestro, orgs y clientes"]
    vl --> vp
    pp --> vp
    vp -- "enlace a dependencias" --> dp
    vp -- "ver árbol" --> pp
    pp -- "seleccionar versión del árbol" --> vp
```

Recorrido principal del Package Owner:

1. **Aterriza en la visión general** y ve cuántos paquetes hay, la última versión promocionada y beta de cada uno y un gráfico con los clientes activos por versión, con los números escritos (pregunta 1 y 2).
2. **Abre un paquete** y ve sus datos, sus versiones con clientes activos y los clientes con su actividad y las versiones que usan en producción y en sandbox (pregunta 2).
3. **Abre una versión** y ve sus datos y una única lista de orgs, cada una con su cliente (pregunta 3), y su ancestro.
4. **Abre las dependencias o el árbol** de la versión para ver de qué versiones depende y de cuál desciende (pregunta 4).

Principios de experiencia: se empieza por el resumen y se desciende al detalle; se habla de clientes además de orgs; nada se indica solo con color (promocionada o beta, producción o sandbox, eliminada); y lo que no se puede mostrar se dice («no disponible», «incompleto»), nunca se presenta como cero o vacío.

### **1.4. Instrucciones de instalación:**

No hay código de aplicación todavía, por lo que no hay nada que ejecutar más allá de las herramientas del repositorio. KYP no tiene servidor ni base de datos propios: es un paquete 2GP que se instala en una org de Salesforce y guarda sus datos en objetos personalizados.

**Hoy, en el repositorio de documentación:**

```bash
git clone https://github.com/mob-force/AI4Devs-finalproject-jmcd.git
cd AI4Devs-finalproject-jmcd
npm install   # instala Husky y commitlint: activa la validación de los mensajes de commit
npm test      # ejecuta los tests de los scripts de los agentes (.claude/scripts)
```

**Cuando exista el código** (previsto, pendiente de concretar con las tareas de la Épica US-01, [KYP-29](https://sfdc-mob-release-manager.atlassian.net/browse/KYP-29)):

1. Requisitos: Node.js, Salesforce CLI y una org de desarrollo (scratch org) creada desde un Dev Hub.
2. Desplegar el proyecto en la scratch org (objetos, clases Apex, componentes web, conjuntos de permisos y aplicación).
3. Asignar los conjuntos de permisos `KYP_Viewer` (consulta) y `KYP_Data_Loader` (carga de datos) a los usuarios.
4. Cargar los datos de prueba con las herramientas estándar de carga de Salesforce, en el orden de [TDD 0002](docs/architecture/tdd/0002-data-model.md#loading-rules): paquetes, clientes y orgs; versiones; ancestros; dependencias; instalaciones. Los ficheros de carga y los datos de prueba son la tarea [KYP-31](https://sfdc-mob-release-manager.atlassian.net/browse/KYP-31).
5. Abrir la aplicación «Know Your Package» desde el selector de aplicaciones.

Los comandos exactos se añadirán cuando existan el proyecto Salesforce DX y los ficheros de carga; no se inventan antes.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

Diseño completo en [TDD 0001](docs/architecture/tdd/0001-mvp-architecture.md), con las decisiones en los ADR [0012](docs/adr/0012-ui-lightning-web-components.md) a [0015](docs/adr/0015-kyp-distributed-as-2gp-package.md). Las flechas muestran por dónde van los datos; las discontinuas son pasos manuales fuera de KYP o la sincronización de una fase posterior.

```mermaid
flowchart LR
    subgraph org["Org del Dev Hub del partner, con la LMA"]
        tooling["Registros de paquete, versión<br/>y dependencias (Tooling API)"]
        subs["PackageSubscriber"]
        lma["Licencias de la LMA<br/>y Account"]
    end

    loader(["Persona que carga los datos"])
    tools["Herramientas estándar<br/>de carga de datos"]

    subgraph kyp["Know Your Package (paquete 2GP instalado en la org del partner)"]
        db[("Objetos personalizados de KYP")]
        sel["Selectors"]
        svc["Services y<br/>clases Domain"]
        ctl["Controllers"]
        ui["Aplicación Lightning y<br/>componentes web"]
        perm["Conjuntos de permisos"]
    end

    user(["Package Owner y<br/>otros usuarios autorizados"])

    tooling -. "obtenidos a mano" .-> loader
    subs -. "obtenidos a mano" .-> loader
    lma -. "obtenidos a mano" .-> loader
    loader --> tools
    tools -- "upsert por Source_Id__c" --> db
    db --> sel --> svc --> ctl --> ui --> user
    perm -- "concede acceso" --> user
    org -. "sincronización posterior, FR-29: no diseñada" .-> db
```

**Patrón:** aplicación nativa de Salesforce, solo de consulta, con una arquitectura en capas en Apex (Apex Enterprise Patterns, sin la biblioteca fflib, [ADR 0007](docs/adr/0007-apex-layering.md)): componente web → Controller → Service → Domain (reglas, sin consultas) y Selector (única capa con SOQL) → objetos personalizados.

```mermaid
flowchart TB
    subgraph ui["UI: componentes web Lightning"]
        ov["packageOverview<br/>activeCustomerChart"]
        pk["packageSummary"]
        vl["versionList"]
        vs["versionSummary"]
        dd["versionDependencyDiagram"]
        vt["versionTree"]
        msg["dataStatusMessage<br/>(lo usan todos)"]
    end
    ov --> c1["OverviewController"] --> s1["OverviewService"]
    pk --> c2["PackageController"] --> s2["PackageSummaryService"]
    vl --> c3["VersionListController"] --> s3["VersionListService"]
    vs --> c4["VersionController"] --> s4["VersionSummaryService"]
    dd --> c5["DependencyController"] --> s5["VersionDependencyService"]
    vt --> c6["VersionTreeController"] --> s6["VersionTreeService"]
    s1 & s2 & s3 & s4 & s5 & s6 --> dom["Clases Domain<br/>reglas, sin consultas"]
    s1 & s2 & s3 & s4 & s5 & s6 --> sel["Selectors<br/>el único SOQL"]
    sel --> db[("Objetos personalizados de KYP")]
```

**Por qué esta arquitectura:** KYP se usa dentro de Salesforce (D7), solo muestra información (NFR-07) y sus datos no salen de las orgs del partner (NFR-09). Las reglas de «última versión», clientes activos distintos, orgs desconocidas y completitud afectan a muchos registros a la vez y no deben vivir en el navegador, así que se concentran en Apex en capas.

**Beneficios:** funciona sin ninguna fuente de datos, credencial o servicio externo; cada regla tiene un único lugar (cambiar una regla de producto cambia una clase Domain, no todas las vistas); una sincronización futura rellenaría los mismos objetos sin cambiar las vistas.

**Sacrificios:** una vista solo es tan actual y completa como lo cargado a mano, y KYP no puede saberlo; muchas clases para una aplicación pequeña; más allá del volumen previsto las vistas se declaran incompletas hasta diseñar paginación; y el modelo se basa en fuentes que nadie ha leído en una org real.

### **2.2. Descripción de componentes principales:**

**Stack tecnológico**

| Capa | Tecnología | Decisión |
|---|---|---|
| Plataforma | Salesforce, aplicación nativa de Lightning Experience; sin servidor ni base de datos externos | D7, NFR-02, NFR-09 |
| Distribución | Paquete de segunda generación (2GP), instalado en la org del partner | [ADR 0015](docs/adr/0015-kyp-distributed-as-2gp-package.md) |
| Interfaz | Lightning Web Components y componentes base (por ejemplo `lightning-tree`), sin bibliotecas de terceros | [ADR 0012](docs/adr/0012-ui-lightning-web-components.md) |
| Backend | Apex con API 67.0 o superior, en capas Controller, Service, Domain y Selector; SOQL estático, `with sharing`, modo usuario | [ADR 0007](docs/adr/0007-apex-layering.md), [TDD 0003](docs/architecture/tdd/0003-api-specification.md) |
| Datos | Seis objetos personalizados con relaciones de tipo lookup | [TDD 0002](docs/architecture/tdd/0002-data-model.md), ADR [0016](docs/adr/0016-lookup-relationships.md) a [0020](docs/adr/0020-source-identifiers.md) |
| Carga de datos | Herramientas estándar de carga de Salesforce (upsert por ID externo), a mano en el MVP | [ADR 0013](docs/adr/0013-views-read-kyp-objects-loaded-by-hand.md) |
| Acceso | Conjuntos de permisos `KYP_Viewer` y `KYP_Data_Loader` | [ADR 0014](docs/adr/0014-access-through-permission-sets.md) |
| Herramientas del proyecto | Node.js, Husky y commitlint (Conventional Commits), GitHub, Jira, Claude Code con agentes propios (Product Owner, revisor adversarial, panel AAF) | [AGENTS.md](AGENTS.md), ADR [0003](docs/adr/0003-product-reviewer-model.md) a [0011](docs/adr/0011-forum-review-command-and-chair.md) |

**Componentes de interfaz**

| Componente | Dónde | Responsabilidad | Operación |
|---|---|---|---|
| `packageOverview`, `activeCustomerChart` | Pestaña Visión general | Número y lista de paquetes, últimas versiones y un gráfico de clientes activos por versión | O1 |
| `packageSummary` | Página del paquete | Datos del paquete, sus versiones y sus clientes | O2 |
| `versionList` | Pestaña Versiones | Versiones de todos los paquetes, acotables por paquete | O3 |
| `versionSummary` | Página de la versión | Datos de la versión, ancestro, orgs y clientes | O4 |
| `versionDependencyDiagram` | Página de dependencias | Una versión y sus dependencias declaradas, marcando las externas | O5, O6 |
| `versionTree` | Página del paquete | Árbol de ancestros, con una versión opcionalmente resaltada | O7 |
| `dataStatusMessage` | Todas las vistas | Dice que no hay datos, que algo no está disponible o que está incompleto | (ninguna) |

Hay un punto por resolver: la historia US-04 (D15) sitúa el diagrama de dependencias en una página propia con pestaña, mientras que TDD 0003 lo coloca en las páginas de la versión y del paquete. Las historias se revisan tras confirmar el diseño (D17).

**Apex.** Cada controller solo traduce entrada y salida y llama a un único Service. Las clases Domain (`Packages`, `PackageVersions`, `PackageInstallations`, `PackageVersionDependencies`) aplican las reglas sobre los registros que reciben y no ejecutan consultas. Los Selectors (`PackagesSelector`, `PackageVersionsSelector`, `PackageVersionDependenciesSelector`, `PackageInstallationsSelector`) son lo único que lee los objetos.

**Datos.** Seis objetos personalizados: `Package__c`, `Package_Version__c`, `Package_Version_Dependency__c`, `Subscriber_Org__c`, `Package_Installation__c` y `Customer__c` (ver [sección 3](#3-modelo-de-datos)).

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

El repositorio contiene hoy documentación, agentes de Claude Code y herramientas; no hay todavía código de aplicación.

```text
.
├── readme.md, prompts.md      # entregables del curso
├── AGENTS.md (CLAUDE.md)      # reglas del proyecto para los asistentes
├── docs/
│   ├── product/               # idea, PRD e historias de usuario
│   ├── architecture/
│   │   ├── tdd/               # diseños técnicos: arquitectura, modelo de datos, API
│   │   └── principles/        # principios de arquitectura (P-01, P-02, ...)
│   ├── adr/                   # decisiones de arquitectura y de proceso
│   ├── agents/                # guías de los agentes
│   ├── jira-ticket-guidelines.md, commit-conventions.md
├── prompts/                   # registro de prompts, un fichero por sesión
├── .claude/                   # agentes, habilidades y scripts de Claude Code
└── .husky/, commitlint.config.js, package.json   # validación de commits
```

Cuando exista el código seguirá la estructura estándar de un proyecto Salesforce DX (`force-app/main/default` con `classes`, `lwc`, `objects`, `permissionsets` y `labels`). Esa estructura es una previsión, no una decisión tomada. Las clases siguen la nomenclatura de los principios P-23 y P-25 (`<Nombre>Controller`, `<Nombre>Service`, `<Objeto>Selector`).

### **2.4. Infraestructura y despliegue**

KYP no necesita infraestructura propia: se ejecuta en la plataforma Salesforce de la org del partner y no hay servidor, base de datos ni servicio externo (NFR-09).

```mermaid
flowchart LR
    dev["Desarrollo<br/>proyecto Salesforce DX en Git"] --> scratch["Scratch org<br/>pruebas y datos de prueba"]
    dev --> pkg["Versión del paquete 2GP"]
    pkg --> partner["Org del partner<br/>instalación del paquete"]
    partner --> perms["Asignación de<br/>conjuntos de permisos"]
    perms --> load["Carga manual de datos"]
```

Proceso previsto ([ADR 0015](docs/adr/0015-kyp-distributed-as-2gp-package.md)): el código se versiona en Git; cada cambio se prueba en una scratch org; se crea una versión del paquete 2GP; el partner la instala en su org, se asignan los conjuntos de permisos y se cargan los datos a mano. Quedan por decidir el namespace, si el paquete es gestionado o desbloqueado, y la integración continua. Cuál de las orgs del partner aloja KYP lo decide el partner; una sincronización futura necesitará la org que tenga el Dev Hub y la LMA, o una integración entre orgs (FR-25).

### **2.5. Seguridad**

Detalle en [ADR 0014](docs/adr/0014-access-through-permission-sets.md) y en [TDD 0003](docs/architecture/tdd/0003-api-specification.md#security).

- **Acceso todo o nada mediante conjuntos de permisos** (NFR-08): `KYP_Viewer` da acceso a la aplicación, las pestañas, las clases Apex y la lectura de objetos y campos; `KYP_Data_Loader` permite crear, leer y editar, nunca borrar. No se usan perfiles ni reglas de compartición, y el acceso a los registros es total o nulo para que ningún recuento sea parcial sin avisar.
- **Solo lectura** (NFR-07): sin DML, callouts, triggers, trabajos asíncronos ni acciones que cambien datos en las vistas. Toda operación es segura de repetir.
- **Apex seguro:** `with sharing`, consultas en modo usuario, SOQL estático (sin inyección), sin `global`, sin credenciales ni secretos, y errores que no revelan detalles internos (solo `KYP_NOT_FOUND` y `KYP_UNEXPECTED`).
- **Privacidad** (NFR-09): los datos de clientes, orgs y licencias no salen de las orgs del partner; sin recursos externos, bibliotecas de terceros ni servicios en la nube.
- **Información no disponible:** lo que el usuario no puede leer se declara «no disponible» y nunca se presenta como cero o lista vacía.
- **Proceso:** Husky y commitlint validan los commits; los cambios de arquitectura pasan por un panel de revisión (AAF) con agentes de datos, API, plataforma, seguridad y simplicidad.

### **2.6. Tests**

Todavía no hay código que probar. Lo que existe y lo que está previsto:

- **Hoy:** `npm test` ejecuta los tests de los scripts de los agentes de `.claude/scripts`.
- **Apex (previsto):** una prueba por regla de los Domain y por criterio de aceptación de cada operación, con singletons y simulaciones (principios P-46, P-49 y P-50): paquetes que cuentan, última versión por fecha de creación, clientes activos distintos, org sin cliente, org sin tipo, instalaciones no actuales y estados `AVAILABLE`, `INCOMPLETE` y `NOT_AVAILABLE`.
- **Componentes web (previsto):** pruebas unitarias de cada componente (herramienta por elegir).
- **Datos de prueba:** los casos límite de [las historias de usuario](docs/product/user-stories.md#edge-case-test-data) (sin paquetes, paquete de otro tipo, parche posterior, cliente solo en sandbox, org sin cliente, eliminados, valores ausentes, dependencia externa, dos raíces, usuario sin acceso) se cargan en una scratch org (tarea KYP-31).
- **Aceptación del MVP:** una persona que conoce 2GP responde las 4 preguntas de referencia en menos de 1 minuto cada una usando solo KYP.

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

Diseño completo en [TDD 0002](docs/architecture/tdd/0002-data-model.md). Seis objetos personalizados; todas las relaciones son lookups con «no permitir borrado» ([ADR 0016](docs/adr/0016-lookup-relationships.md)). Nada derivado se guarda: clientes activos, «última versión» y estados se calculan al abrir cada vista ([ADR 0013](docs/adr/0013-views-read-kyp-objects-loaded-by-hand.md)).

```mermaid
erDiagram
    Package__c ||--o{ Package_Version__c : "has"
    Package_Version__c ||--o{ Package_Version_Dependency__c : "declares"
    Package_Version__c |o--o{ Package_Version_Dependency__c : "is needed by"
    Package_Version__c ||--o{ Package_Installation__c : "is installed as"
    Subscriber_Org__c ||--o{ Package_Installation__c : "has"
    Customer__c |o--o{ Package_Installation__c : "uses"
    Package_Version__c |o--o{ Package_Version__c : "is ancestor of"

    Package__c {
        string Name PK
        string Source_Id__c UK
        string Namespace_Prefix__c
        longtext Description__c
        picklist Package_Type__c
        boolean Is_Deleted__c
    }
    Package_Version__c {
        string Name PK
        string Source_Id__c UK
        string Subscriber_Version_Id__c UK
        lookup Package__c FK
        string Version_Name__c
        boolean Is_Promoted__c
        datetime Source_Created_Date__c
        string Branch__c
        string Commit__c
        boolean Is_Deleted__c
        lookup Ancestor_Version__c FK
        boolean Has_No_Ancestor__c
        boolean Is_Dependency_List_Complete__c
    }
    Package_Version_Dependency__c {
        autonumber Name PK
        string Source_Id__c UK
        lookup Package_Version__c FK
        lookup Required_Package_Version__c FK
        string Required_Subscriber_Version_Id__c
        boolean Is_External__c
        string Required_Package_Name__c
        string Required_Version_Number__c
    }
    Subscriber_Org__c {
        string Name PK
        string Source_Id__c UK
        string Org_Name__c
        picklist Org_Type__c
        string Org_Status__c
    }
    Package_Installation__c {
        autonumber Name PK
        string Source_Id__c UK
        lookup Subscriber_Org__c FK
        lookup Package_Version__c FK
        lookup Customer__c FK
        boolean Is_Current__c
    }
    Customer__c {
        string Name PK
        string Source_Id__c UK
        string Customer_Name__c
    }
```

### **3.2. Descripción de entidades principales:**

En Salesforce todo registro tiene un `Id` propio (clave primaria). `Source_Id__c` es un texto obligatorio, único, sensible a mayúsculas y de ID externo, con el que la carga manual hace upsert ([ADR 0020](docs/adr/0020-source-identifiers.md)). «Obligatorio: Siempre» significa que una casilla siempre tiene valor. No se usan tipos de registro, triggers ni campos de resumen.

**`Package__c`.** Un paquete 2GP registrado en el Dev Hub; se incluyen los eliminados.

| Campo | Tipo | Oblig. | Descripción |
|---|---|---|---|
| `Name` | Nombre de registro | Sí | Nombre del paquete |
| `Source_Id__c` | Texto (15), único | Sí | ID del registro de paquete |
| `Namespace_Prefix__c` | Texto (255) | No | Namespace |
| `Description__c` | Texto largo (32.768) | No | Descripción |
| `Package_Type__c` | Lista restringida: `Managed`, `Unlocked` | Sí | Tipo; solo cuentan los gestionados (FR-01) |
| `Is_Deleted__c` | Casilla | Siempre | Eliminado en origen (FR-19) |

**`Package_Version__c`.** Una versión de un paquete; se incluyen las eliminadas.

| Campo | Tipo | Oblig. | Descripción |
|---|---|---|---|
| `Name` | Nombre de registro | Sí | Número de versión completo, major.minor.patch.build |
| `Source_Id__c` | Texto (15), único | Sí | ID del registro de versión |
| `Subscriber_Version_Id__c` | Texto (15), único, ID externo | Sí | ID de la versión instalable, usado por ancestros, dependencias e instalaciones |
| `Package__c` | Lookup → `Package__c` | Sí | Paquete de la versión |
| `Version_Name__c` | Texto (255) | No | Nombre de la versión |
| `Is_Promoted__c` | Casilla | Siempre | Activada: promocionada. Desactivada: beta |
| `Source_Created_Date__c` | Fecha/hora | No | Cuándo se creó la versión en origen; ordena las versiones y es única por paquete (D16) |
| `Branch__c`, `Commit__c` | Texto (255) | No | Rama y commit (este sale de la etiqueta de la versión y queda vacío si no hay) |
| `Is_Deleted__c` | Casilla | Siempre | Eliminada en origen |
| `Ancestor_Version__c` | Lookup → `Package_Version__c` | No | Ancestro inmediato |
| `Has_No_Ancestor__c` | Casilla | Siempre | Confirmado que no tiene ancestro |
| `Is_Dependency_List_Complete__c` | Casilla | Siempre | Todas sus dependencias declaradas están guardadas |

**`Package_Version_Dependency__c`.** Una dependencia declarada por una versión, propia o externa ([ADR 0018](docs/adr/0018-version-dependencies.md)).

| Campo | Tipo | Oblig. | Descripción |
|---|---|---|---|
| `Name` | Autonumérico | Auto | Número de registro |
| `Source_Id__c` | Texto (31), único | Sí | Compuesto con los IDs de las dos versiones |
| `Package_Version__c` | Lookup → `Package_Version__c` | Sí | Versión que declara la dependencia |
| `Required_Package_Version__c` | Lookup → `Package_Version__c` | No | Versión necesaria, si es propia y está cargada |
| `Required_Subscriber_Version_Id__c` | Texto (15) | Sí | Identificador de la versión necesaria; siempre identifica la dependencia (FR-13) |
| `Is_External__c` | Casilla | Siempre | El paquete necesario no es del partner |
| `Required_Package_Name__c`, `Required_Version_Number__c` | Texto (255) | No | Nombre y número, solo para las externas |

**`Subscriber_Org__c`.** Una org en la que un paquete del partner está o estuvo instalado.

| Campo | Tipo | Oblig. | Descripción |
|---|---|---|---|
| `Name` | Nombre de registro | Sí | ID de la org, como etiqueta |
| `Source_Id__c` | Texto (15), único | Sí | ID de la org, tal como se muestra al usuario (FR-10) |
| `Org_Name__c` | Texto (255) | No | Nombre de la org |
| `Org_Type__c` | Lista restringida: `Production`, `Sandbox` | No | Tipo de org |
| `Org_Status__c` | Texto (255) | No | Estado de la org, como lo expresa el origen |

**`Package_Installation__c`.** Un paquete en una org: la versión que ejecuta y su cliente. Un registro por org y paquete ([ADR 0019](docs/adr/0019-customers-on-installations.md)).

| Campo | Tipo | Oblig. | Descripción |
|---|---|---|---|
| `Name` | Autonumérico | Auto | Número de registro |
| `Source_Id__c` | Texto (31), único | Sí | ID de la org más ID del paquete |
| `Subscriber_Org__c` | Lookup → `Subscriber_Org__c` | Sí | Org |
| `Package_Version__c` | Lookup → `Package_Version__c` | Sí | Versión instalada |
| `Customer__c` | Lookup → `Customer__c` | No | Cliente; vacío significa desconocido (A14) |
| `Is_Current__c` | Casilla | Siempre | El paquete está instalado ahora (FR-18) |

**`Customer__c`.** Una empresa que usa un paquete (no se usa `Account`, que no puede guardar datos de la aplicación).

| Campo | Tipo | Oblig. | Descripción |
|---|---|---|---|
| `Name` | Nombre de registro | Sí | Nombre del cliente, recortado |
| `Source_Id__c` | Texto (15), único | Sí | ID de la cuenta de la licencia |
| `Customer_Name__c` | Texto (255) | Sí | Nombre completo, el que muestra KYP |

**Reglas de validación:** VR-1, no se admite `Ancestor_Version__c` con `Has_No_Ancestor__c` activa; VR-2, el ancestro no puede ser la propia versión ni de otro paquete; VR-3, una dependencia no puede tener `Required_Package_Version__c` con `Is_External__c` activa. **Reglas de carga:** orden paquetes → clientes y orgs → versiones → ancestros → dependencias → instalaciones; las exportaciones incluyen los eliminados, que se marcan y nunca se borran; una recarga escribe todos los campos, también los vacíos; y una instalación que ya no figura como instalada se desactiva.

---


## 4. Especificación de la API

KYP no expone una API REST: los componentes web llaman a métodos Apex `public static` con `@AuraEnabled`, sin `cacheable=true`, de forma imperativa y cada vez que se muestra la vista ([ADR 0021](docs/adr/0021-one-read-operation-per-component.md)). Cada operación solo lee y es segura de repetir. La especificación completa, con las siete operaciones (O1 a O7), todas las clases de respuesta, los errores y ejemplos, está en [TDD 0003](docs/architecture/tdd/0003-api-specification.md). Aquí se describen tres, en formato OpenAPI, con rutas que representan la llamada Apex (`/apex/<Controller>/<método>`); la plataforma no publica estas rutas.

Convenciones: la entrada es un único ID de registro de KYP. Toda parte de la respuesta lleva un estado: `AVAILABLE` (completa), `INCOMPLETE` (puede faltar algo) o `NOT_AVAILABLE` (no se puede mostrar), y nunca se presenta como cero o vacío ([ADR 0022](docs/adr/0022-availability-status-and-error-codes.md)). Los errores son solo `KYP_NOT_FOUND` y `KYP_UNEXPECTED`, en `body.message`. Las respuestas son clases Apex de nivel superior ([ADR 0023](docs/adr/0023-response-classes.md)).

```yaml
openapi: 3.0.3
info:
  title: Know Your Package, operaciones Apex para la interfaz
  version: "0.1"
  description: >
    Llamadas imperativas de los componentes web a controllers Apex @AuraEnabled.
    Solo lectura. Las rutas representan la llamada, no un endpoint HTTP publicado.
paths:
  /apex/OverviewController/getOverview:
    post:
      operationId: getOverview            # O1, FR-01 a FR-04, FR-17 a FR-20
      summary: Paquetes gestionados, últimas versiones y clientes activos por versión
      requestBody:
        content: { application/json: { schema: { type: object } } }   # sin parámetros
      responses:
        "200": { description: Visión general, content: { application/json: { schema: { $ref: "#/components/schemas/OverviewResponse" } } } }
        "500": { $ref: "#/components/responses/KypError" }
  /apex/PackageController/getPackageSummary:
    post:
      operationId: getPackageSummary      # O2, FR-05 a FR-07, FR-17 a FR-20
      summary: Un paquete con sus versiones, clientes y orgs
      requestBody:
        required: true
        content:
          application/json:
            schema: { type: object, required: [packageId], properties: { packageId: { type: string, description: ID de Package__c } } }
      responses:
        "200": { description: Resumen del paquete, content: { application/json: { schema: { $ref: "#/components/schemas/PackageSummaryResponse" } } } }
        "500": { $ref: "#/components/responses/KypError" }
  /apex/VersionController/getVersionSummary:
    post:
      operationId: getVersionSummary      # O4, FR-09, FR-10, FR-15, FR-17 a FR-20
      summary: Una versión con su ancestro, orgs y clientes
      requestBody:
        required: true
        content:
          application/json:
            schema: { type: object, required: [versionId], properties: { versionId: { type: string, description: ID de Package_Version__c } } }
      responses:
        "200": { description: Resumen de la versión, content: { application/json: { schema: { $ref: "#/components/schemas/VersionSummaryResponse" } } } }
        "500": { $ref: "#/components/responses/KypError" }
components:
  responses:
    KypError:
      description: Error de KYP. body.message es KYP_NOT_FOUND (el ID no existe o KYP no lo muestra) o KYP_UNEXPECTED
      content: { application/json: { schema: { type: object, properties: { body: { type: object, properties: { message: { type: string, enum: [KYP_NOT_FOUND, KYP_UNEXPECTED] } } } } } } }
  schemas:
    Status: { type: string, enum: [AVAILABLE, INCOMPLETE, NOT_AVAILABLE] }
    CountData:
      type: object
      properties: { value: { type: integer }, status: { $ref: "#/components/schemas/Status" } }
    PackageData:
      type: object
      properties: { packageId: { type: string }, name: { type: string }, namespacePrefix: { type: string }, isDeleted: { type: boolean } }
    VersionData:
      type: object
      properties:
        versionId: { type: string }
        versionNumber: { type: string }
        packageId: { type: string }
        packageName: { type: string }
        isPromoted: { type: boolean, description: "false es beta" }
        isDeleted: { type: boolean }
        createdDate: { type: string, format: date-time }
    VersionActivityData:
      type: object
      properties:
        versionData: { $ref: "#/components/schemas/VersionData" }
        activeCustomers: { $ref: "#/components/schemas/CountData" }
        unknownCustomerProductionOrgs: { $ref: "#/components/schemas/CountData" }
    LatestVersionData:
      type: object
      properties: { status: { $ref: "#/components/schemas/Status" }, versionData: { $ref: "#/components/schemas/VersionData" } }
    OverviewPackageData:
      type: object
      properties:
        packageData: { $ref: "#/components/schemas/PackageData" }
        latestPromoted: { $ref: "#/components/schemas/LatestVersionData" }
        latestBeta: { $ref: "#/components/schemas/LatestVersionData" }
        activeCustomers: { $ref: "#/components/schemas/CountData" }
        chartStatus: { $ref: "#/components/schemas/Status" }
        chart: { type: array, items: { $ref: "#/components/schemas/VersionActivityData" } }
        betaVersionsNotShown: { $ref: "#/components/schemas/CountData" }
    OverviewResponse:
      type: object
      properties:
        packagesStatus: { $ref: "#/components/schemas/Status" }
        packageCount: { $ref: "#/components/schemas/CountData" }
        packages: { type: array, items: { $ref: "#/components/schemas/OverviewPackageData" } }
    OrgData:
      type: object
      properties:
        orgId: { type: string }
        orgName: { type: string }
        orgType: { type: string, enum: [Production, Sandbox] }
        orgStatus: { type: string }
        customerName: { type: string, nullable: true }
        customerActivity: { type: string, enum: [ACTIVE, NOT_ACTIVE, NOT_AVAILABLE] }
        isCustomerUnknown: { type: boolean, description: "Sin cliente conocido: se muestra activo y no se suma a ningún recuento" }
    PackageOrgData:
      type: object
      properties: { versionData: { $ref: "#/components/schemas/VersionData" }, orgData: { $ref: "#/components/schemas/OrgData" } }
    CustomerData:
      type: object
      properties:
        customerId: { type: string }
        customerName: { type: string }
        customerActivity: { type: string, enum: [ACTIVE, NOT_ACTIVE, NOT_AVAILABLE] }
        productionVersions: { type: array, items: { $ref: "#/components/schemas/VersionData" } }
        sandboxVersions: { type: array, items: { $ref: "#/components/schemas/VersionData" } }
        unknownOrgTypeVersions: { type: array, items: { $ref: "#/components/schemas/VersionData" } }
    PackageSummaryResponse:
      type: object
      properties:
        packageStatus: { $ref: "#/components/schemas/Status" }
        packageData: { $ref: "#/components/schemas/PackageData" }
        description: { type: string, nullable: true }
        promotedVersionCount: { $ref: "#/components/schemas/CountData" }
        betaVersionCount: { $ref: "#/components/schemas/CountData" }
        versionsStatus: { $ref: "#/components/schemas/Status" }
        versions: { type: array, items: { $ref: "#/components/schemas/VersionActivityData" } }
        customersStatus: { $ref: "#/components/schemas/Status" }
        customers: { type: array, items: { $ref: "#/components/schemas/CustomerData" } }
        unknownCustomerOrgs: { type: array, items: { $ref: "#/components/schemas/PackageOrgData" } }
    AncestryData:
      type: object
      properties:
        state: { type: string, enum: [HAS_ANCESTOR, NO_ANCESTOR, NOT_AVAILABLE] }
        ancestor: { $ref: "#/components/schemas/VersionData" }
    VersionSummaryResponse:
      type: object
      properties:
        versionStatus: { $ref: "#/components/schemas/Status" }
        versionData: { $ref: "#/components/schemas/VersionData" }
        versionName: { type: string, nullable: true }
        branchName: { type: string, nullable: true }
        commitReference: { type: string, nullable: true }
        ancestry: { $ref: "#/components/schemas/AncestryData" }
        activeCustomers: { $ref: "#/components/schemas/CountData" }
        unknownCustomerProductionOrgs: { $ref: "#/components/schemas/CountData" }
        orgsStatus: { $ref: "#/components/schemas/Status" }
        orgs: { type: array, items: { $ref: "#/components/schemas/OrgData" } }
```

Ejemplo de petición y respuesta (resumen) de la operación O4:

```text
{"versionId":"a01000000000002AAA"}
→ {"versionStatus":"AVAILABLE","versionData":{"versionNumber":"1.1.0.2","isPromoted":true,"isDeleted":false,...},
   "branchName":"main","commitReference":null,
   "ancestry":{"state":"HAS_ANCESTOR","ancestor":{"versionNumber":"1.0.0.1",...}},
   "activeCustomers":{"value":1,"status":"AVAILABLE"},"orgsStatus":"AVAILABLE",
   "orgs":[{"orgName":"Tailspin","orgType":"Production","customerName":null,
            "customerActivity":"ACTIVE","isCustomerUnknown":true}]}
→ error: {"body":{"message":"KYP_NOT_FOUND"}}
```

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

El MVP tiene cinco historias de usuario: visión general, detalle de paquete, versiones y quién las usa, dependencias y árbol de versiones. Aquí se resumen las tres de mayor prioridad. El documento completo (en inglés), con todos los criterios de aceptación, la trazabilidad con los requisitos, las dependencias, la revisión INVEST y las preguntas abiertas, está en [docs/product/user-stories.md](docs/product/user-stories.md). El orden de prioridad es una propuesta pendiente de confirmar.

**Criterios comunes a todas las historias:** todo se consulta dentro de Salesforce; cada vista muestra los datos que KYP tiene al abrirla; los resultados son completos o avisan de que no lo son; lo que no se puede mostrar se indica como no disponible, nunca como cero o lista vacía; solo se cuentan las instalaciones actuales; eliminar es lógico: los paquetes y versiones eliminados se tratan como cualquier otro, en listas, recuentos, árbol, diagramas y «última versión», y se resaltan como eliminados (D13); KYP solo consulta; solo accede quien el partner autorice; y los datos de clientes, orgs y licencias no salen de las orgs de Salesforce del partner. Con prioridad recomendable: nada depende solo del color y cada vista se muestra en menos de 10 segundos con los datos de prueba.

**Historia de Usuario 1**

**US-01: Visión general de todos los paquetes.** Prioridad 1. No depende de otras historias. Requisitos: FR-01 a FR-03, FR-17 a FR-20 y NFR-01 a NFR-09.

*Como* Package Owner, *quiero* una visión general de todos mis paquetes gestionados 2GP con sus últimas versiones y sus clientes activos por versión, *para* ver de un vistazo qué hemos construido y quién lo está usando.

Criterios de aceptación principales:

- **Dado** que hay varios paquetes gestionados 2GP, **cuando** abro la visión general, **entonces** muestra cuántos son y cada uno por nombre y namespace, sin contar paquetes de otros tipos.
- **Dado** un paquete con varias versiones promocionadas y beta, **cuando** abro la visión general, **entonces** muestra el número y la fecha de creación de la última de cada tipo, que es la creada más recientemente.
- **Dado** un paquete con algún cliente activo, **cuando** abro la visión general, **entonces** un gráfico compara los clientes activos de sus versiones promocionadas y de cualquier otra con una instalación actual, con el número escrito, y muestra el total de clientes activos distintos.
- **Dado** un paquete con versiones beta que no están en el gráfico, **cuando** abro la visión general, **entonces** indica cuántas no se muestran.
- **Dado** un cliente con dos orgs de producción en la misma versión, **cuando** abro la visión general, **entonces** cuenta una vez en esa versión y una vez en el total.

Casos límite:

- **Dado** que no hay ningún paquete, **cuando** abro la visión general, **entonces** muestra 0 y dice que no hay ninguno.
- **Dado** un paquete sin versión promocionada, sin beta o sin ninguna, o sin clientes activos, **cuando** abro la visión general, **entonces** lo indica.
- **Dada** una org de producción sin cliente conocido, **cuando** abro la visión general, **entonces** no se suma a ningún cliente y se muestra cuántas hay en cada versión.
- **Dado** que la información de clientes no se puede mostrar, **cuando** abro la visión general, **entonces** dice que no está disponible, en lugar de mostrar 0.

**Medida de éxito:** en la prueba de aceptación del MVP, las preguntas de referencia 1 y 2 se responden correctamente en menos de 1 minuto cada una.

**Fuera de alcance:** abrir un paquete o una versión desde la visión general (US-02 y US-03), cargar o sincronizar datos, analíticas de uso y otros tipos de paquete.

**Historia de Usuario 2**

**US-02: Detalle de paquete.** Prioridad 2. Depende de US-01. Requisitos: FR-04 a FR-07, FR-17 a FR-20 y NFR-01 a NFR-09.

*Como* Package Owner, *quiero* una página por cada paquete con sus datos, versiones y clientes, *para* decidir qué versiones seguir soportando y qué clientes deberían actualizar.

Criterios de aceptación principales:

- **Dado** un paquete de la visión general, **cuando** lo selecciono, **entonces** se abre su página.
- **Dado** un paquete, **cuando** abro su página, **entonces** muestra nombre, namespace, descripción y número de versiones promocionadas y beta.
- **Dado** un paquete con versiones, **cuando** abro su página, **entonces** las lista de la más reciente a la más antigua, cada una con su número, tipo (promocionada o beta), fecha de creación y clientes activos.
- **Dados** clientes con el paquete instalado en alguna org, **cuando** abro su página, **entonces** cada uno aparece una vez, con si está activo y qué versiones usa en producción y en sandbox.

Casos límite:

- **Dado** un cliente con el paquete solo en orgs sandbox, **cuando** abro la página, **entonces** aparece como no activo.
- **Dada** una org sin cliente conocido, **cuando** abro la página, **entonces** se lista con sus datos como «cliente desconocido», activa por defecto (D18), y no se suma a ningún recuento de clientes.
- **Dada** una versión eliminada, **cuando** abro la página del paquete, **entonces** sigue en la lista y cuenta como cualquier otra, resaltada como eliminada (D13).
- **Dado** un paquete sin versiones o sin instalaciones, **cuando** abro la página, **entonces** lo indica.

**Medida de éxito:** en la prueba de aceptación del MVP, la pregunta de referencia 2 se responde correctamente en menos de 1 minuto, desde esta página o desde la visión general.

**Fuera de alcance:** abrir una versión (US-03), diagrama de dependencias (US-04), árbol de versiones (US-05), vista por cliente, búsqueda y filtros por cliente u org, y cambios en paquetes, licencias u orgs.

**Historia de Usuario 3**

**US-03: Versiones y quién las usa.** Prioridad 3. Depende de US-01 y US-02. Requisitos: FR-04, FR-06, FR-08 a FR-10, FR-17 a FR-20 y NFR-01 a NFR-09.

*Como* Package Owner, *quiero* encontrar cualquier versión y ver sus datos y los clientes y orgs que la usan, *para* saber a quién afecta cuando atiendo un caso de soporte o planifico una actualización.

Criterios de aceptación principales:

- **Dada** una versión mostrada en la visión general o en la página de un paquete, **cuando** la selecciono, **entonces** se abre su página.
- **Dada** una versión, **cuando** abro su página, **entonces** muestra paquete, número completo, nombre, tipo, fecha de creación, rama y commit si existen, y clientes activos.
- **Dadas** orgs que usan la versión, **cuando** abro su página, **entonces** una única lista tiene una fila por org con cliente, nombre, ID, tipo y estado de la org, y si el cliente está activo en esa versión.
- (Recomendable) **Dado** que hay paquetes con versiones, **cuando** abro la lista de versiones, **entonces** muestra las versiones de todos los paquetes, las eliminadas resaltadas como tales, y puedo acotarla a un paquete.

Casos límite:

- **Dado** un cliente que usa la versión solo en sandbox, **cuando** abro su página, **entonces** aparece como no activo en ella y no se cuenta.
- **Dada** una versión que ninguna org usa, **cuando** abro su página, **entonces** lo indica.
- **Dada** una org sin cliente conocido, **cuando** abro la página, **entonces** su fila muestra «cliente desconocido», activo por defecto (D18), no se suma a ningún recuento de clientes y se muestra cuántas orgs de producción están en ese caso.
- **Dado** que las orgs no se pueden mostrar, **cuando** abro la página, **entonces** dice que no están disponibles, sin afirmar que ninguna la usa.

**Medida de éxito:** en la prueba de aceptación del MVP, la pregunta de referencia 3 se responde correctamente en menos de 1 minuto.

**Fuera de alcance:** diagrama de dependencias (US-04), ancestro y árbol de versiones (US-05), vista por cliente, búsqueda y filtros por cliente, org o número de versión, actualizaciones push y gestión de licencias.

---

## 6. Tickets de Trabajo

Los tickets están en el proyecto Jira **KYP**, en el formato de [docs/jira-ticket-guidelines.md](docs/jira-ticket-guidelines.md) (contexto, criterios de aceptación y alcance). Hay una épica por historia de usuario (KYP-24 a KYP-28), con tareas de modelo de datos, backend y frontend cuando procede. Se documentan aquí tres de la épica de la historia US-01, una de cada tipo.

**Ticket 1: Backend. [KYP-33](https://sfdc-mob-release-manager.atlassian.net/browse/KYP-33) `[Backend] O1 getOverview: OverviewController y OverviewService`**

*Contexto (por qué).* La visión general necesita los paquetes que cuentan, la última versión promocionada y beta de cada uno y los clientes activos distintos por versión y por paquete (FR-01 a FR-03, FR-17 a FR-20). La operación O1 de [TDD 0003](docs/architecture/tdd/0003-api-specification.md) los devuelve.

*Criterios de aceptación (qué).*

- [ ] `OverviewController.getOverview()` devuelve `OverviewResponse` como en TDD 0003 (paquetes con `latestPromoted`, `latestBeta`, `activeCustomers`, `chart` y `betaVersionsNotShown`).
- [ ] `OverviewService` llama a `PackagesSelector`, `PackageVersionsSelector`, `PackageInstallationsSelector` y a las clases Domain `Packages`, `PackageVersions` y `PackageInstallations`.
- [ ] Solo cuentan los paquetes gestionados (AC-1.1 a AC-1.3). La última versión de un tipo es la de fecha de creación más reciente, incluidas las eliminadas (D13, D16; AC-1.4 a AC-1.7).
- [ ] Clientes activos: clientes distintos de instalaciones actuales en orgs de producción, una vez por versión y una por paquete, sin sandbox ni instalaciones no actuales (AC-1.10 a AC-1.13, C-5).
- [ ] Una org con cliente desconocido no suma a ningún recuento y se cuentan las orgs de producción desconocidas de cada versión (AC-1.15, D18).
- [ ] Una parte que no se puede leer es `NOT_AVAILABLE`, nunca cero (AC-1.16, C-4); una org sin tipo hace `INCOMPLETE` los recuentos que podría cambiar.
- [ ] Tests Apex para cada regla y cada criterio anterior; PR fusionada.

*Alcance (cómo).* Los tres grupos de datos (paquetes y versiones; instalaciones con orgs y clientes) se leen por separado para que el fallo de uno no oculte los demás. Orden: paquetes por nombre, versiones de la más reciente a la más antigua. Las listas se devuelven completas dentro de los límites de volumen (una docena de paquetes, 20 versiones cada uno, 100 clientes y 300 orgs). Depende de la tarea de modelo de datos (KYP-30) y de la base Apex (KYP-32). Fuera de alcance: el componente, los enlaces y las pestañas.

**Ticket 2: Frontend. [KYP-34](https://sfdc-mob-release-manager.atlassian.net/browse/KYP-34) `[Frontend] Pestaña Visión general: packageOverview, activeCustomerChart y dataStatusMessage`**

*Contexto (por qué).* La visión general es la primera vista de KYP y responde a las preguntas 1 y 2 en menos de un minuto (NFR-01). La interfaz usa Lightning Web Components y componentes base, sin bibliotecas de terceros ([ADR 0012](docs/adr/0012-ui-lightning-web-components.md)).

*Criterios de aceptación (qué).*

- [ ] `packageOverview`, en la pestaña Visión general, llama a O1 de forma imperativa cada vez que se muestra, sin `@wire` ni caché (NFR-03, [ADR 0021](docs/adr/0021-one-read-operation-per-component.md)).
- [ ] Muestra el número y la lista de paquetes con nombre y namespace, y la última versión promocionada y beta de cada uno con número y fecha de creación (AC-1.1 a AC-1.7), con mensajes de «ninguno».
- [ ] `activeCustomerChart` muestra, por paquete, los clientes activos por versión con el número escrito, el total del paquete, las orgs de producción desconocidas y las versiones beta no mostradas (AC-1.8 a AC-1.15).
- [ ] `dataStatusMessage` dice «ninguno», «no disponible» o «incompleto» según el estado de cada parte, nunca cero o vacío (AC-1.16, C-3, C-4).
- [ ] Cada paquete y versión enlaza a su página de detalle estándar, y las eliminadas se resaltan con texto, no solo con color (AC-1.17 a AC-1.19, C-6, C-7).
- [ ] Las pestañas Paquetes y Versiones listan los registros y abren su detalle (AC-1.20).
- [ ] Tests Jest de cada componente; comprobado en una scratch org con los datos de prueba; PR fusionada.

*Alcance (cómo).* El gráfico y sus etiquetas se construyen con SVG o componentes base, etiquetados con texto (NFR-06), sin recursos externos (NFR-09). Los textos van en etiquetas personalizadas (P-26) y los nombres de componente siguen P-25. `dataStatusMessage` no carga nada: recibe los estados de su padre y lo reutilizan todas las vistas. Depende de O1 (Ticket 1) y de la aplicación y los conjuntos de permisos de KYP-29. Fuera de alcance: el contenido de las páginas de paquete y versión (US-02 y US-03).

**Ticket 3: Base de datos. [KYP-30](https://sfdc-mob-release-manager.atlassian.net/browse/KYP-30) `[Data model] Objetos de paquete, versión, org suscriptora, instalación y cliente`**

*Contexto (por qué).* US-01 lee paquetes, versiones, instalaciones actuales, orgs y clientes (FR-01 a FR-03, FR-17, FR-18). [TDD 0002](docs/architecture/tdd/0002-data-model.md) define el modelo y DEP-01 exige que contenga toda la información que muestran las historias.

*Criterios de aceptación (qué).*

- [ ] Objetos personalizados `Package__c`, `Package_Version__c`, `Subscriber_Org__c`, `Package_Installation__c` y `Customer__c` con los campos de TDD 0002 que necesita US-01: nombres, `Source_Id__c`, `Namespace_Prefix__c`, `Description__c`, `Package_Type__c`, `Is_Deleted__c`, `Subscriber_Version_Id__c`, `Is_Promoted__c`, `Source_Created_Date__c`, `Org_Type__c`, `Customer_Name__c`, `Is_Current__c` y los lookups.
- [ ] Cada `Source_Id__c` es obligatorio, único, sensible a mayúsculas y de ID externo ([ADR 0020](docs/adr/0020-source-identifiers.md)); la clave de la instalación es el ID de la org más el del paquete.
- [ ] Las relaciones son lookups con «no permitir borrado» ([ADR 0016](docs/adr/0016-lookup-relationships.md)); el cliente de la instalación es opcional ([ADR 0019](docs/adr/0019-customers-on-installations.md)).
- [ ] Descripciones de objetos y campos rellenas (P-22), valores por defecto de la organización según [ADR 0014](docs/adr/0014-access-through-permission-sets.md) y conjuntos de permisos `KYP_Viewer` y `KYP_Data_Loader` con los objetos y campos.
- [ ] La fecha de creación de una versión es única por paquete (D16): comprobada con el modelo o documentada como regla de carga.
- [ ] Desplegado en una scratch org; se puede hacer upsert de un registro de cada objeto por su ID externo; PR fusionada.

*Alcance (cómo).* Los campos de otras historias los añaden sus propias tareas: nombre de versión, rama, commit y datos de la org (US-03), dependencias (US-04) y ancestros (US-05). Sin tipos de registro, triggers, campos de resumen ni valores derivados guardados ([ADR 0013](docs/adr/0013-views-read-kyp-objects-loaded-by-hand.md)); ningún objeto estándar guarda datos de la aplicación (P-12); nombres según P-19 a P-21. Fuera de alcance: cargar datos reales y la sincronización (D12).

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**

