<img src="https://raw.githubusercontent.com/tekoapp/.github/main/assets/banner.png" alt="TekoApp. Conectamos tu vida con los mejores profesionales.">

**TekoApp** conecta a personas con profesionales de oficio (electricidad, plomería, pintura, carpintería y más), cerca y en tiempo real. Una misma cuenta sirve para pedir servicios y para ofrecerlos.

> 🇬🇧 *TekoApp connects people with nearby skilled trade professionals in real time. One account works for both clients and professionals.*

### 🌐 [Abrir la web](https://teko-app-frontend-web.vercel.app) · 🚧 En desarrollo

## ✨ Qué ofrece

- 📍 **Cerca tuyo:** solicitudes geolocalizadas y seguimiento en vivo.
- 📝 **Claro desde el inicio:** presupuestos y contratos dentro de la plataforma.
- 💳 **Pagos integrados** y promociones.
- ⭐ **Confianza mutua:** se califican la persona y el profesional.

## 🧩 Qué cubre cada repositorio

| Repositorio | Qué hace | Tecnologías |
| --- | --- | --- |
| ⚙️ [TekoApp-Backend](https://github.com/tekoapp/TekoApp-Backend) | API central: cuentas, servicios, ubicación, pagos y calificaciones | NestJS, Prisma, PostgreSQL, MongoDB, Redis |
| 🖥️ [TekoApp-Frontend-Web](https://github.com/tekoapp/TekoApp-Frontend-Web) | Portal web para clientes y profesionales | Next.js, React, Tailwind, shadcn/ui |
| 📱 [TekoApp-Frontend-Mobile](https://github.com/tekoapp/TekoApp-Frontend-Mobile) | App para clientes y profesionales, en Android y iOS | Flutter, Riverpod |
| 🗂️ [TekoApp Backoffice](https://github.com/tekoapp/teko-backoffice-shell) (en construcción) | Sistema interno para los colaboradores de TekoApp: operación, finanzas y catálogos | React, NestJS, [Konnectere](https://github.com/konnectere) |

### 🗂️ El backoffice por dentro

Está en construcción: la base ya está y las pantallas de cada área se suman de a poco.

| Repositorio | Qué hace |
| --- | --- |
| [teko-backoffice-shell](https://github.com/tekoapp/teko-backoffice-shell) | Aplicación que reúne las áreas, la sesión y el menú |
| [teko-backoffice-operations-web](https://github.com/tekoapp/teko-backoffice-operations-web) | Área de operación |
| [teko-backoffice-finance-web](https://github.com/tekoapp/teko-backoffice-finance-web) | Área de finanzas |
| [teko-backoffice-catalogs-web](https://github.com/tekoapp/teko-backoffice-catalogs-web) | Área de catálogos |
| [teko-backoffice-auth-bff](https://github.com/tekoapp/teko-backoffice-auth-bff) | Inicio de sesión de los colaboradores |
| [teko-backoffice-core-bff](https://github.com/tekoapp/teko-backoffice-core-bff) | Conexión entre el backoffice y la API central |

## 🗺️ Cómo encajan

```mermaid
flowchart LR
    C["🙋 Clientes y<br/>🔧 profesionales"] --> M["📱 App móvil"]
    C --> W["🖥️ Portal web"]
    E["👥 Colaboradores<br/>de TekoApp"] --> B["🗂️ Backoffice"]
    M --> A["⚙️ API"]
    W --> A
    B --> A
    A --> P[("PostgreSQL<br/>negocio")]
    A --> G[("MongoDB<br/>ubicaciones")]
    A --> R[("Redis<br/>caché")]

    classDef marino fill:#dbe5ee,stroke:#04203a,color:#04203a
    classDef verde fill:#d3ecd6,stroke:#1f7a3a,color:#04203a
    classDef turquesa fill:#cdeeed,stroke:#0f7f7c,color:#04203a
    class C,E marino
    class M,W,B,A verde
    class P,G,R turquesa
```

## 🔄 El recorrido de un servicio

```mermaid
flowchart LR
    S1["Solicitud"] --> S2["Presupuesto"] --> S3["Contrato"] --> S4["Seguimiento<br/>en vivo"] --> S5["Pago"] --> S6["Calificación<br/>mutua"]
    S6 ~~~ Z["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    %% Z deja libre el lugar de los botones de zoom de GitHub

    classDef verde fill:#d3ecd6,stroke:#1f7a3a,color:#04203a
    class S1,S2,S3,S4,S5,S6 verde
    style Z fill:transparent,stroke:transparent
```

## 🔒 Licencia

TekoApp es software propietario: que el código sea visible no autoriza a usarlo, copiarlo ni distribuirlo. Ver el archivo `LICENSE` de cada repositorio.

## 💡 El nombre

**Teko** es "vida" o "modo de ser" en guaraní, y テコ es "palanca" en japonés: una herramienta que multiplica las oportunidades de la gente.

---

Creado por [Jose Panza](https://github.com/josepanz) · 🌐 [Portfolio](https://josepanz.github.io/portfolio/)
