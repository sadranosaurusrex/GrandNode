# GrandNode (Development Workspace)

Personal development and learning workspace based on the open-source **GrandNode** e-commerce platform.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET Core](https://img.shields.io/badge/.NET%20Core-3.1-512BD4?logo=dotnet&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4.0%2B-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)

---

## English

### Overview

> **Attribution Notice:** This repository is **not** authored from scratch by `@sadranosaurusrex`. It is a personal exploration, customization, and learning workspace based on the open-source [GrandNode](https://github.com/grandnode/grandnode) e-commerce platform (Copyright © UNIT-SOFT Sp. z o.o., [grandnode.com](https://grandnode.com/)).

GrandNode is a cross-platform, cloud-friendly, open-source e-commerce platform built on ASP.NET Core and MongoDB. This repository keeps the multi-layer GrandNode codebase intact while experimenting with domain modeling, database persistence, and storefront changes.

**Custom Experiments in This Workspace** (from repository commit history):
- Added a custom `Test` field to the Product entity, persisted it to the database, and rendered it on the storefront.
- Created a new `gallery` domain entity.

### Key Features (Upstream Platform)

- Cross-platform e-commerce backend and storefront built with ASP.NET Core (`.NET Core 3.1`).
- Document-oriented storage powered by MongoDB (`MongoDB.Driver` 2.30.0 in `Grand.Domain`).
- Modular plugin architecture for payments, shipping, tax, exchange rates, external auth, discount requirements, and widgets.
- CQRS-style API layer (`Grand.Api`) using MediatR, OData, and Swagger/OpenAPI documentation.
- Support for Redis caching/data protection, Serilog logging, AutoMapper, FluentValidation, AWS S3, Azure Blob Storage, and PDF generation.

### Project Structure

```text
GrandNode/
├── Grand.Domain/        # Domain entities, MongoDB driver & DotLiquid templating
├── Grand.Core/          # Core infrastructure (MediatR, AutoMapper, FluentValidation, Redis, Serilog, JWT)
├── Grand.Services/      # Business services (email, storage, image processing, Excel, GeoIP, PDF)
├── Grand.Framework/     # ASP.NET Core MVC/Razor framework layer, health checks, security headers, PWA
├── Grand.Api/           # OData / REST API with CQRS command handlers (Catalog, Common, Customers) & Swagger
├── Grand.Web/           # Main web application (storefront, admin panel, Dockerfile, static assets)
├── Plugins/             # Modular plugins (payments, shipping, tax, auth, exchange rates, widgets)
├── Dockerfile           # Root multi-project build Dockerfile
└── GrandNode.sln        # Solution file
```

### Tech Stack

| Layer | Technologies |
| --- | --- |
| Runtime & Language | C#, .NET Core 3.1 (`netcoreapp3.1`), ASP.NET Core |
| Database & Caching | MongoDB (`MongoDB.Driver` 2.30.0), Redis (`StackExchange.Redis`) |
| API & Messaging | OData 7.5, Swashbuckle/Swagger 5.6, MediatR 9.0, JWT Bearer Auth |
| Mapping & Validation | AutoMapper 10.1, FluentValidation 9.3, DotLiquid 2.3 |
| Services & Media | MailKit, SkiaSharp, NPOI, Wkhtmltopdf.NetCore, MaxMind.GeoIP2, AWS S3, Azure Blob Storage |
| Frontend | Razor Views (HTML), CSS / Less, JavaScript |
| Observability & Web | Serilog, MiniProfiler, WebMarkupMin, HealthChecks.MongoDb, SecurityHeaders, PWA |
| Containerization | Docker |

> **Note:** All inspected `.csproj` files target `netcoreapp3.1`, which is an end-of-life .NET Core version preserved from the upstream GrandNode release this workspace is based on.

### Prerequisites & Getting Started

#### Prerequisites

- [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet/3.1)
- [MongoDB 4.0+](https://www.mongodb.com/)
- Optional: [Docker](https://www.docker.com/)

#### Option 1: Run Locally with .NET CLI

```bash
git clone https://github.com/sadranosaurusrex/GrandNode.git
cd GrandNode

# Restore solution packages
dotnet restore GrandNode.sln

# Build plugins (as needed) and run the web host
dotnet run --project Grand.Web
```

On Windows, you can also open `GrandNode.sln` in Visual Studio 2019+, rebuild the `Plugins` projects, and run `Grand.Web`.

#### Option 2: Run with Docker

To build and run `Grand.Web` locally from `Grand.Web/Dockerfile` alongside a MongoDB container:

```bash
# Start MongoDB
docker run -d -p 127.0.0.1:27017:27017 --name mongodb mongo

# Build Grand.Web image
docker build -f Grand.Web/Dockerfile -t grandnode-local .

# Run Grand.Web linked to MongoDB
docker run -d -p 8080:80 --name grandnode --link mongodb:mongo grandnode-local
```

For the upstream pre-built images, refer to the official GrandNode docs (`grandnode/grandnode:<version>` or `grandnode/develop`).

### Credits & License

- **Upstream Project:** [GrandNode](https://github.com/grandnode/grandnode) — Copyright © UNIT-SOFT Sp. z o.o. ([grandnode.com](https://grandnode.com/)).
- **License:** Distributed under the **GNU General Public License v3.0 (GPL-3.0)**, matching the upstream GrandNode license (GitHub's automated license detector reports `NOASSERTION` for this repo). See the [upstream GPL-3.0 LICENSE](https://github.com/grandnode/grandnode/blob/develop/LICENSE).

---

<p align="center">
  Maintained as a learning workspace by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>
