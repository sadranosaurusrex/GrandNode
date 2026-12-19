# GrandNode (Development Workspace)

Personal development and learning workspace based on the open-source **GrandNode** e-commerce platform.
محیط توسعه و یادگیری شخصی مبتنی بر پلتفرم فروشگاه‌ساز متن‌باز **GrandNode**.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET Core](https://img.shields.io/badge/.NET%20Core-3.1-512BD4?logo=dotnet&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4.0%2B-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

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

<a id="persian"></a>

<div dir="rtl">

## فارسی

### معرفی پروژه

> **توضیح درباره مالکیت و منبع اصلی:** این مخزن توسط `@sadranosaurusrex` از صفر نوشته **نشده است**. این پروژه یک محیط شخصی برای بررسی، یادگیری و شخصی‌سازی بر پایه پلتفرم فروشگاه‌ساز متن‌باز [GrandNode](https://github.com/grandnode/grandnode) است (حق نشر © UNIT-SOFT Sp. z o.o.، [grandnode.com](https://grandnode.com/)).

GrandNode یک پلتفرم تجارت الکترونیک چندسکویی، متن‌باز و مناسب محیط‌های ابری است که بر پایه ASP.NET Core و MongoDB ساخته شده است. در این مخزن، کدبیس چندلایه اصلی حفظ شده و آزمایش‌هایی روی مدل‌سازی دامنه، ذخیره در پایگاه داده و نمایش در فرانت‌اند انجام گرفته است.

**آزمایش‌ها و تغییرات انجام‌شده در این محیط (بر اساس تاریخچه کامیت‌ها):**
- افزودن فیلد سفارشی `Test` به موجودیت محصول (Product)، ذخیره‌سازی آن در پایگاه داده و نمایش آن در بخش کاربری فروشگاه.
- ایجاد یک موجودیت دامنه جدید به نام `gallery`.

### ویژگی‌های کلیدی (پلتفرم اصلی)

- هسته و فروشگاه‌ساز چندسکویی مبتنی بر ASP.NET Core (`.NET Core 3.1`).
- ذخیره‌سازی سندمحور با MongoDB (پکیج `MongoDB.Driver` نسخه `2.30.0` در `Grand.Domain`).
- معماری ماژولار افزونه‌ها (Plugins) برای پرداخت، ارسال، مالیات، نرخ ارز، احراز هویت خارجی، تخفیف‌ها و ویجت‌ها.
- لایه API مبتنی بر CQRS در `Grand.Api` با استفاده از MediatR، OData و مستندسازی Swagger/OpenAPI.
- پشتیبانی از کش و حفاظت داده با Redis، لاگینگ با Serilog، ابزارهای AutoMapper و FluentValidation، ذخیره‌سازی ابری AWS S3 و Azure Blob و تولید PDF.

### ساختار پروژه

<div dir="ltr">

```text
GrandNode/
├── Grand.Domain/        # موجودیت‌های دامنه، درایور MongoDB و قالب‌بندی DotLiquid
├── Grand.Core/          # زیرساخت هسته (MediatR، AutoMapper، FluentValidation، Redis، Serilog، JWT)
├── Grand.Services/      # سرویس‌های کسب‌وکار (ایمیل، ذخیره‌سازی، پردازش تصویر، اکسل، GeoIP، PDF)
├── Grand.Framework/     # لایه فریمورک ASP.NET Core MVC/Razor، بررسی سلامت، هدرهای امنیتی و PWA
├── Grand.Api/           # لایه API بر پایه OData/REST با هندلرهای CQRS و Swagger
├── Grand.Web/           # اپلیکیشن وب اصلی (فروشگاه، پنل مدیریت، Dockerfile و فایل‌های استاتیک)
├── Plugins/             # افزونه‌های ماژولار (پرداخت، ارسال، مالیات، احراز هویت، نرخ ارز، ویجت‌ها)
├── Dockerfile           # فایل Docker ساخت پروژه در ریشه
└── GrandNode.sln        # فایل Solution
```

</div>

### پشته فناوری

| لایه | فناوری‌ها |
| --- | --- |
| زمان اجرا و زبان | C#، `.NET Core 3.1` (`netcoreapp3.1`)، ASP.NET Core |
| پایگاه داده و کش | MongoDB (`MongoDB.Driver` 2.30.0)، Redis (`StackExchange.Redis`) |
| API و پیام‌رسانی | OData 7.5، Swashbuckle/Swagger 5.6، MediatR 9.0، احراز هویت JWT |
| نگاشت و اعتبارسنجی | AutoMapper 10.1، FluentValidation 9.3، DotLiquid 2.3 |
| سرویس‌ها و رسانه | MailKit، SkiaSharp، NPOI، Wkhtmltopdf.NetCore، MaxMind.GeoIP2، AWS S3، Azure Blob Storage |
| فرانت‌اند | Razor Views (HTML)، CSS / Less، JavaScript |
| مشاهده‌پذیری و وب | Serilog، MiniProfiler، WebMarkupMin، HealthChecks.MongoDb، SecurityHeaders، PWA |
| کانتینرسازی | Docker |

> **نکته:** تمام فایل‌های `.csproj` بررسی‌شده نسخه `netcoreapp3.1` را هدف می‌گیرند که یک نسخه منقضی‌شده (EOL) از `.NET Core` است و از نسخه اصلی GrandNode حفظ شده است.

### پیش‌نیازها و شروع به کار

#### پیش‌نیازها

- [SDK نسخه .NET Core 3.1](https://dotnet.microsoft.com/download/dotnet/3.1)
- [MongoDB نسخه 4.0 یا بالاتر](https://www.mongodb.com/)
- اختیاری: [Docker](https://www.docker.com/)

#### روش اول: اجرا به صورت محلی با .NET CLI

<div dir="ltr">

```bash
git clone https://github.com/sadranosaurusrex/GrandNode.git
cd GrandNode

# بازیابی پکیج‌های Solution
dotnet restore GrandNode.sln

# بیلد افزونه‌های مورد نیاز و اجرای پروژه وب
dotnet run --project Grand.Web
```

</div>

در ویندوز می‌توانید فایل `GrandNode.sln` را در Visual Studio 2019+ باز کرده، پروژه‌های `Plugins` را بیلد و سپس `Grand.Web` را اجرا کنید.

#### روش دوم: اجرا با Docker

برای ساخت و اجرای محلی `Grand.Web` با استفاده از `Grand.Web/Dockerfile` در کنار کانتینر MongoDB:

<div dir="ltr">

```bash
# راه‌اندازی MongoDB
docker run -d -p 127.0.0.1:27017:27017 --name mongodb mongo

# ساخت ایمیج Grand.Web
docker build -f Grand.Web/Dockerfile -t grandnode-local .

# اجرای Grand.Web متصل به MongoDB
docker run -d -p 8080:80 --name grandnode --link mongodb:mongo grandnode-local
```

</div>

برای استفاده از ایمیج‌های آماده پروژه اصلی، می‌توانید به مستندات رسمی GrandNode (`grandnode/grandnode:<version>` یا `grandnode/develop`) مراجعه کنید.

### اعتبار و مجوز

- **پروژه اصلی:** [GrandNode](https://github.com/grandnode/grandnode) — حق نشر © UNIT-SOFT Sp. z o.o. ([grandnode.com](https://grandnode.com/)).
- **مجوز:** تحت مجوز **GNU General Public License v3.0 (GPL-3.0)** منطبق با مخزن اصلی GrandNode (تشخیص‌دهنده خودکار گیت‌هاب مقدار `NOASSERTION` را نمایش می‌دهد). متن مجوز در [مخزن اصلی GrandNode](https://github.com/grandnode/grandnode/blob/develop/LICENSE) قابل مشاهده است.

</div>

---

<p align="center">
  Maintained as a learning workspace by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>
