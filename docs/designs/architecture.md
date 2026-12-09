# Architecture

โครงสร้างของระบบ แบ่งออกเป็นส่วนใดบ้าง แต่ละส่วนรับผิดชอบอะไร และส่วนต่าง ๆ คุยกันอย่างไร
ใช้เป็นกติกาตอน implement: ถ้าไม่แน่ใจว่าโค้ดควรอยู่ตรงไหน ให้กลับมาดูเอกสารนี้

- Requirements: [SRS v1.1](../openDX_SRS_v1.1.pdf)
- Schema ของ database: [data-model.md](data-model.md)
- เหตุผลของการตัดสินใจรายเรื่อง: [design-notes.md](design-notes.md)

## 1. ภาพรวมของระบบ

```mermaid
flowchart LR
    U[ผู้ใช้<br/>mobile / desktop browser]
    subgraph Site["site เดียวกัน (Constraint 1.8)"]
        SPA[Angular SPA<br/>static files]
        API[ASP.NET Core Web API<br/>/api/v1]
    end
    DB[(PostgreSQL)]
    BLOB[(Blob Storage<br/>private container)]

    U -->|HTTPS| SPA
    SPA -->|JSON + Bearer token<br/>refresh token cookie| API
    API -->|EF Core / Npgsql| DB
    API -->|SDK| BLOB
    U -.->|signed URL อายุ 10 นาที| BLOB
```

| ส่วน | หน้าที่ |
|---|---|
| **Angular SPA** | UI ทั้งหมด, routing, validation เบื้องต้นเพื่อ UX, ย่อรูปก่อน upload, เก็บภาษาและ theme ใน `localStorage` |
| **Web API** | แหล่งความจริงของกฎทางธุรกิจทุกข้อ, authentication, ตรวจสิทธิ์ความเป็นเจ้าของข้อมูล, lazy processing |
| **PostgreSQL** | เก็บข้อมูลทั้งหมด และเป็น safety net ชั้นสุดท้ายด้วย constraint และ index |
| **Blob Storage** | เก็บไฟล์รูปใบเสร็จ ไม่เปิดเป็น public ผู้ใช้ดูรูปผ่าน signed URL ที่ API ออกให้ (NFR-07) |

หลักสำคัญ: **ห้ามเชื่อ client** ทุกกฎที่ Angular ตรวจ ต้องตรวจซ้ำที่ API เสมอ เพราะใครก็เรียก API ตรงได้

## 2. โครงสร้าง repository

```
openDX/
├── client/                 Angular SPA
├── server/
│   ├── OpenDX.slnx
│   ├── OpenDX.Api/         Web API (project เดียว แบ่ง layer ด้วยโฟลเดอร์)
│   └── OpenDX.Api.Tests/   Unit tests และ integration tests (เพิ่มเมื่อเริ่มเขียน test)
├── docs/
└── docker-compose.yml      PostgreSQL สำหรับพัฒนาบน local
```

## 3. Backend

### 3.1 Layer และทิศทางการพึ่งพา

ใช้ layered architecture แบบ project เดียว แต่ละ layer เรียกได้เฉพาะ layer ที่อยู่ถัดลงไป และพึ่งพาผ่าน interface

```mermaid
flowchart TD
    C[Controllers<br/>HTTP in / out]
    S[Services<br/>กฎทางธุรกิจ]
    R[Repositories<br/>query และบันทึกข้อมูล]
    D[Data<br/>AppDbContext, configurations, migrations]
    I[Infrastructure<br/>file storage, เวลา, ผู้ใช้ปัจจุบัน]
    U[IUnitOfWork<br/>SaveChangesAsync]

    C --> S
    S --> R
    S --> U
    S --> I
    R --> D
    D -. implement .-> U
```

| Layer | รับผิดชอบ | ห้ามทำ |
|---|---|---|
| **Controller** | รับ request, bind และตรวจรูปแบบ DTO, เรียก service หนึ่งตัว, แปลงผลเป็น HTTP status | มี business logic, เรียก repository หรือ `DbContext` ตรง, คืน entity ออกไปนอก API |
| **Service** | กฎทางธุรกิจ (BR, FR-VA), ตรวจความเป็นเจ้าของข้อมูล, map entity ↔ DTO, กำหนดขอบเขตของการบันทึก (เรียก `SaveChangesAsync` ครั้งเดียวต่องาน) | รู้จัก `HttpContext`, `IActionResult` หรือ status code |
| **Repository** | Query และเพิ่ม/ลบ entity ผ่าน EF Core, ใส่ `Include`, projection, pagination | มีกฎทางธุรกิจ, เรียก `SaveChangesAsync` เอง, คืน `IQueryable` ออกไปนอก repository |
| **Data** | `AppDbContext`, การ map entity กับตาราง (`IEntityTypeConfiguration<T>`), global query filter, migrations | — |
| **Infrastructure** | สิ่งที่ติดต่อโลกภายนอกหรือสภาพแวดล้อม ซ่อนไว้หลัง interface เพื่อสลับและ mock ได้ | — |

**ทำไม service จึงเรียก `SaveChangesAsync`:** งานหนึ่งอาจแก้หลาย repository (เช่น ลบ category แล้วต้องตรวจรายการ) และทั้งหมดต้องสำเร็จหรือล้มเหลวพร้อมกัน จึงให้ service เป็นผู้ตัดสินว่าเมื่อไรจะบันทึก ผ่าน interface `IUnitOfWork` ที่ `AppDbContext` implement โดยมีเมธอดเดียวคือ `SaveChangesAsync`

### 3.2 โครงสร้างโฟลเดอร์ของ `OpenDX.Api`

```
OpenDX.Api/
├── Controllers/            TransactionsController, CategoriesController, ...
├── Services/               ITransactionService + TransactionService, ...
├── Repositories/           ITransactionRepository + TransactionRepository, ...
├── Data/
│   ├── AppDbContext.cs
│   ├── Configurations/     TransactionConfiguration.cs, ... (Fluent API ต่อ entity)
│   └── Migrations/
├── Models/
│   ├── Entities/           Transaction, Category, User, ... (ตรงกับตาราง)
│   └── Dtos/               CreateTransactionRequest, TransactionResponse, ...
├── Infrastructure/         ICurrentUser, IFileStorage และ implementation
├── Errors/                 Exception ของระบบ และ GlobalExceptionHandler
├── Options/                Class สำหรับ Options pattern (RecurringOptions, JwtOptions, ...)
└── Program.cs              ลงทะเบียน DI, middleware และ configuration
```

Interface วางไว้ไฟล์เดียวกับหรือข้างไฟล์ implementation ในโฟลเดอร์เดียวกัน ไม่แยกโฟลเดอร์ `Interfaces/`

### 3.3 ลำดับการทำงานของ request

ตัวอย่าง `PUT /api/v1/transactions/{id}`

```mermaid
sequenceDiagram
    participant A as Angular
    participant C as TransactionsController
    participant S as TransactionService
    participant R as TransactionRepository
    participant DB as PostgreSQL

    A->>C: PUT + UpdateTransactionRequest (มี version)
    Note over C: [ApiController] ตรวจ DTO<br/>ผิดรูปแบบ → 400 อัตโนมัติ
    C->>S: UpdateAsync(id, request)
    S->>R: GetByIdAsync(id, currentUser.UserId)
    R->>DB: SELECT ... WHERE id AND user_id AND deleted_at IS NULL
    R-->>S: Transaction หรือ null
    Note over S: null → NotFoundException (404)<br/>ตรวจกฎ FR-VA<br/>แก้ค่าใน entity
    Note over S: ตั้ง original value ของ xmin<br/>เป็น version ที่ client ส่งมา
    S->>DB: unitOfWork.SaveChangesAsync<br/>(UPDATE ... WHERE xmin = version)
    Note over S: แถวไม่ถูกแก้ → DbUpdateConcurrencyException (409)
    S-->>C: TransactionResponse
    C-->>A: 200 OK
```

### 3.4 ผู้ใช้ปัจจุบันและการแยกข้อมูล

- Service อ่าน UserId จาก `ICurrentUser` เท่านั้น ห้ามรับ UserId จาก request body หรือ query string
- เฟส 1 ลงทะเบียน `FakeCurrentUser` (คืน UserId คงที่ของผู้ใช้ที่ seed ไว้) เฟส 2 เปลี่ยนเป็น `HttpContextCurrentUser` ที่อ่าน claim จาก JWT โดยไม่ต้องแก้ service
- ทุก query ของข้อมูลผู้ใช้ต้องมีเงื่อนไข `user_id` ข้อมูลที่มีอยู่จริงแต่เป็นของผู้อื่นตอบ **404** ไม่ใช่ 403 เพื่อไม่เปิดเผยว่า id นั้นมีอยู่ (FR-AU-05)

### 3.5 Error handling

ใช้ exception สำหรับกรณีที่ request ทำต่อไม่ได้ แล้วให้ handler กลางแปลงเป็น Problem Details (RFC 9457) จุดเดียว

| สาเหตุ | Exception | HTTP |
|---|---|---|
| DTO ผิดรูปแบบ (required, ความยาว, ช่วงค่า) | — (`[ApiController]` จัดการ) | 400 |
| ผิดกฎทางธุรกิจ เช่น category ถูกซ่อน | `BusinessRuleException` | 400 |
| ไม่พบ หรือไม่ใช่ของผู้ใช้ | `NotFoundException` | 404 |
| ข้อมูลซ้ำ เช่น ชื่อ category ซ้ำ | `ConflictException` | 409 |
| มีคนแก้ไขก่อน (NFR-09) | `DbUpdateConcurrencyException` | 409 |
| อื่น ๆ ที่ไม่คาดคิด | ทุก exception | 500 (ไม่ส่งรายละเอียดภายในออกไป) |

401 (ไม่มีหรือ token ไม่ถูกต้อง) มาจาก authentication middleware และ 429 มาจาก rate limiter (BR-10) ไม่ผ่าน handler นี้ แต่ตั้งค่าให้ตอบเป็น Problem Details รูปแบบเดียวกัน

ไม่ตั้งชื่อ exception ว่า `ValidationException` เพราะชนกับ `System.ComponentModel.DataAnnotations.ValidationException` ที่ใช้ในไฟล์ DTO

- Implement ด้วย `IExceptionHandler` + `builder.Services.AddProblemDetails()`
- Body ของ 400 มี `errors` แยกตามชื่อ field ให้ Angular แสดงข้อความใต้ input ได้
- Unique index ใน database เป็น safety net: ถ้า service ตรวจหลุดแล้วชน index ให้แปลง `DbUpdateException` ที่มาจาก unique violation (`23505`) เป็น 409

### 3.6 Validation อยู่ที่ไหน

| ชั้น | ตรวจอะไร | ตัวอย่าง |
|---|---|---|
| DTO (Data Annotations) | รูปแบบของค่าเดี่ยว ๆ | `[Required]`, `[MaxLength(200)]`, `[Range]` |
| Service | กฎที่ต้องรู้ข้อมูลอื่นหรือหลาย field | category เป็นของผู้ใช้และไม่ถูกซ่อน, `due_at` ไม่อยู่ในอดีต |
| Database | Safety net | `CHECK (amount > 0)`, unique index, foreign key |

### 3.7 Cross-cutting

- **เวลา:** inject `TimeProvider` แทนการเรียก `DateTime.UtcNow` ตรง เพื่อให้ test กำหนดเวลาได้ เช่น test เรื่อง Paid/Pending และงวด recurring เก็บเป็น UTC เสมอ แปลงตาม timezone ของผู้ใช้เฉพาะตอนคำนวณขอบเขตของวัน (NFR-04)
- **Configuration:** ค่าที่ปรับได้ใช้ Options pattern (`IOptions<T>`) เช่น `RecurringOptions.MonthsAhead = 3` ค่าลับมาจาก user-secrets หรือ environment variables เท่านั้น (NFR-15)
- **DI lifetime:** service, repository และ `AppDbContext` เป็น **scoped** (หนึ่ง instance ต่อ request) ส่วนที่ไม่มี state และไม่พึ่งพา scoped เช่น `TimeProvider.System` เป็น singleton
- **Async:** ทุกเมธอดที่ติดต่อ database หรือ storage เป็น `async` และรับ `CancellationToken` ส่งต่อลงไปถึง EF Core
- **Logging:** `ILogger<T>` แบบ structured (`"Created transaction {TransactionId}"`) ห้าม log password, token และ note (NFR-13)
- **OpenAPI:** ใช้ `Microsoft.AspNetCore.OpenApi` ที่มีอยู่แล้ว เปิดเฉพาะ Development

### 3.8 API conventions

- Route: `api/v1/[controller]` ใช้คำนามพหูพจน์ (`/transactions`, `/categories`)
- JSON เป็น camelCase, วันเวลาเป็น ISO 8601 แบบ UTC (`2026-12-08T09:30:00Z`), วันที่ล้วนเป็น `yyyy-MM-dd`
- Id เป็น UUID string
- `POST` สร้างสำเร็จตอบ 201 พร้อม header `Location`, `DELETE` ตอบ 204
- รายการแบบหลายหน้าใช้ cursor pagination: request ส่ง `cursor` และ `limit` response มี `items` และ `nextCursor` (`null` เมื่อหมด)
- Response ที่แก้ไขได้มี `version` (ค่าจาก `xmin`) และ client ต้องส่งกลับมาตอน update
- **ข้อควรระวัง:** EF Core สร้าง `WHERE xmin = ...` จากค่าที่เพิ่งโหลดจาก database ไม่ใช่ค่าที่ client ส่งมา จึงต้องตั้งค่าเดิมเป็น version จาก request ก่อนบันทึก (`Entry(entity).Property(x => x.Version).OriginalValue = request.Version`) เนื่องจาก service ไม่รู้จัก `DbContext` ให้ทำผ่านเมธอดของ repository เช่น `SetOriginalVersion(entity, version)` มิฉะนั้นการแก้ทับกันจะผ่านเงียบ ๆ และ NFR-09 จะไม่ทำงาน

### 3.9 Lazy processing และงานเบื้องหลัง

- ไม่มี background job หรือ hosted service เพราะ server อาจถูกหยุดเมื่อไม่มีผู้ใช้ (NFR-08)
- รวมงานไว้ใน `IMaintenanceService.RunForUserAsync(userId)` ซึ่ง `AuthService` เรียกตอน login และ refresh (เฟส 2 เป็นต้นไป)
- เฟส 1 ยังไม่มี login ให้เรียกงาน purge Trash ตอนเปิดหน้า Trash แทน แล้วย้ายไปเรียกใน `IMaintenanceService` ตอนเฟส 2

### 3.10 File storage

- `IFileStorage` มีเมธอด upload, delete, delete ตาม prefix และสร้าง signed URL
- Development ใช้ implementation ที่เก็บไฟล์ในโฟลเดอร์ local, production ใช้ implementation ของ Object Storage แบบ S3-compatible (เช่นผ่าน `AWSSDK.S3`) เพราะใช้ bucket เดียวกับฉบับ Laravel Rust (shared-database.md) เลือกผ่าน configuration ตอนลงทะเบียน DI
- เริ่มใช้ในเฟส 4

## 4. Frontend

### 4.1 โครงสร้างโฟลเดอร์

```
client/src/app/
├── core/                   สิ่งที่มีชุดเดียวทั้งแอป
│   ├── auth/               AuthService, auth interceptor, guard
│   ├── http/               error interceptor, loading (cold start)
│   ├── data/               API และ state ที่หลาย feature ใช้ร่วมกัน เช่น CategoriesApi
│   └── settings/           ภาษา, theme, timezone
├── shared/                 UI component, pipe และ directive ที่ใช้ซ้ำ (ไม่รู้จัก feature ใด)
├── features/
│   ├── transactions/       หน้ารายการ, ฟอร์ม, TransactionsApi
│   ├── categories/
│   ├── trash/
│   ├── summary/
│   ├── settings/
│   └── auth/               หน้า login และสมัครสมาชิก
├── app.routes.ts
└── app.config.ts
```

กติกา: `features/*` ใช้ `core` และ `shared` ได้ แต่ห้าม import ข้าม feature

- **ข้อมูล** ที่หลาย feature ใช้ (เช่น ฟอร์มรายการต้องใช้รายการ category) ย้าย API และ state ไปไว้ที่ `core/data/` ส่วน `features/categories` เหลือเฉพาะหน้าจัดการ category
- **UI** ที่หลาย feature ใช้ (เช่น ไอคอน category) ย้ายไป `shared`

### 4.2 หลักการเขียน component

- **Standalone component** ทั้งหมด และ route ของแต่ละ feature เป็น lazy-loaded (`loadChildren` / `loadComponent`)
- **State ใช้ signals** state ของ feature อยู่ใน service ของ feature นั้น ส่วน component อ่าน signal ไปแสดง ไม่ใช้ NgRx
- **การเรียก API:** แต่ละ feature มี class `*Api` ที่เรียก `HttpClient` และคืน DTO ที่ตรงกับ API component ไม่เรียก `HttpClient` ตรง
- **Page กับ presentational component:** page component (ผูกกับ route) ดึงข้อมูลและจัดการ state ส่วน component ย่อยรับค่าผ่าน `input()` และส่งเหตุการณ์ผ่าน `output()` เท่านั้น ทำให้ test และใช้ซ้ำได้ง่าย
- **ฟอร์ม:** Reactive Forms และแสดง error จาก Problem Details ของ API ใต้ field ที่ตรงกัน

### 4.3 HTTP และ authentication (เฟส 2)

- `authInterceptor` แนบ `Authorization: Bearer` จาก access token ใน memory ของ `AuthService` และเรียก API ด้วย `withCredentials: true`
- เมื่อได้ 401 ให้ refresh **ทีละครั้งเดียว** request อื่นที่ได้ 401 พร้อมกันรอผลของ refresh ครั้งนั้น แล้วค่อยส่งซ้ำ (ดูเหตุผลใน design-notes หัวข้อ Authentication)
- ตอนเปิดแอปเรียก refresh หนึ่งครั้งเพื่อดูว่ายัง login อยู่หรือไม่ ระหว่างรอแสดงหน้า loading เพราะอาจเจอ cold start (NFR-11)
- Development ใช้ `proxy.conf.json` ส่ง `/api` ไปที่ backend เพื่อให้ cookie อยู่ origin เดียวกัน

### 4.4 การแสดงผล

- **Styling:** Tailwind CSS (ติดตั้งแล้ว) dark mode ใช้ class บน `<html>` ตามค่าใน settings
- **วันเวลา:** API ส่ง UTC มา แสดงผลตาม timezone ของ account ด้วย `Intl.DateTimeFormat` หรือ `DatePipe` ที่ระบุ timezone
- **เงิน:** แสดงผลด้วย `Intl.NumberFormat` ไม่คำนวณยอดรวมเองในฝั่ง client เมื่อ API ส่งยอดมาให้แล้ว
- **i18n (เฟส 7):** ต้องสลับภาษาได้ขณะใช้งานจากหน้าการตั้งค่า ระบบ i18n ที่มากับ Angular build แยกไฟล์ต่อภาษาซึ่งไม่ตอบโจทย์นี้ จึงต้องใช้ library แบบ runtime เลือกตัวเมื่อถึงเฟส 7 ระหว่างนี้เขียนข้อความใน template ตรง ๆ ได้
- **PWA (เฟส 7):** `ng add @angular/pwa` ไม่ทำ offline mode (NFR-02)

## 5. Environment

| | Development (local) | Production |
|---|---|---|
| Frontend | `ng serve` + proxy | Static files บน hosting |
| API | `dotnet run` / `dotnet watch` | Container หรือ app service แบบ scale-to-zero |
| Database | PostgreSQL ใน `docker-compose.yml` | Managed PostgreSQL ที่มี backup อัตโนมัติ (NFR-12) |
| File storage | โฟลเดอร์ local (หรือ MinIO เมื่อทดสอบร่วมกับฉบับ Laravel Rust) | Object Storage แบบ S3-compatible |
| ค่าลับ | `dotnet user-secrets` | Environment variables |
| Migration | `dotnet ef database update` | รันเป็นขั้นตอนตอน deploy ไม่รันอัตโนมัติตอน API start |

เลือก hosting จริงในเฟส 7 โดยต้องให้ frontend และ API อยู่ site เดียวกัน (Constraint 1.8)

## 6. Testing

- **Unit test (xUnit):** service และ logic ล้วน เช่น การคำนวณวันของงวด recurring, Paid/Pending, การตรวจกฎ ใช้ `FakeTimeProvider` กำหนดเวลา
- **Integration test:** เรียก API ผ่าน `WebApplicationFactory` กับ PostgreSQL จริง (Testcontainers) เพื่อทดสอบ query filter, constraint และ concurrency ที่ in-memory database จำลองไม่ได้ เริ่มเมื่อ slice แรกเสร็จ
- **Frontend (Vitest):** test service และ logic ของ component ที่มีเงื่อนไข ไม่ต้อง test ทุก template

## 7. สิ่งที่ตัดสินใจไม่ใช้

| ทางเลือก | เหตุผลที่ไม่ใช้ |
|---|---|
| Clean Architecture หลาย project (Domain / Application / Infrastructure) | ขนาดระบบยังเล็ก หลาย project เพิ่มพิธีรีตองมากกว่าประโยชน์ แบ่งด้วยโฟลเดอร์และ interface ได้แนวคิดเดียวกัน ถ้าโตขึ้นค่อยแยก |
| CQRS / MediatR | เพิ่ม indirection โดยไม่มีปัญหาที่ต้องแก้ เรียก service ตรงอ่านง่ายกว่า |
| Generic repository (`IRepository<T>`) | Query ของแต่ละ entity ต่างกันมาก repository เฉพาะ entity สื่อความหมายชัดกว่า |
| AutoMapper | Map ด้วยมือเห็นชัดว่า field ไหนออกไปนอก API และจับ error ได้ตอน compile |
| FluentValidation | Data Annotations + การตรวจใน service พอสำหรับกฎที่มี |
| NgRx | State ไม่ซับซ้อนพอ signals ใน service เพียงพอ |
| Background job / hosted service | ไม่ทำงานกับ hosting แบบ scale-to-zero ใช้ lazy processing แทน |
