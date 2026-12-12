# Data model

Physical design ของ database (PostgreSQL) สำหรับ openDX
อ้างอิง requirement จาก SRS v1.1 หัวข้อ 5 (Data Requirements) ส่วนเหตุผลของการตัดสินใจเชิง design อื่น ๆ อยู่ใน [design-notes.md](design-notes.md)

## Conventions

| เรื่อง | ข้อกำหนด |
|---|---|
| ชื่อตารางและ column | `snake_case` ชื่อตารางเป็นพหูพจน์ (`users`, `transactions`) แปลงจาก PascalCase ของ C# อัตโนมัติด้วย `EFCore.NamingConventions` (`UseSnakeCaseNamingConvention()`) |
| Primary key | `id uuid` สร้างด้วย UUID v7 (`Guid.CreateVersion7()`) ฝั่ง application |
| วันเวลา | `timestamptz` เก็บเป็น UTC เสมอ ฝั่ง C# ใช้ `DateTime` (Kind = Utc) |
| วันตามปฏิทิน | `date` ฝั่ง C# ใช้ `DateOnly` (งวด recurring, วันเริ่มต้น / สิ้นสุด) |
| เงิน | `numeric(9,2)` ฝั่ง C# ใช้ `decimal` ห้ามใช้ `double` |
| ข้อความ | `text` ความยาวสูงสุดตรวจใน API ตาม FR-VA |
| Enum | เก็บเป็น `text` ตัวพิมพ์เล็ก (`.HasConversion<string>()`) พร้อม CHECK constraint |
| Concurrency | ใช้ column ระบบ `xmin` ของ PostgreSQL (`.IsRowVersion()` บน property ชนิด `uint`) ไม่ต้องเพิ่ม column เอง |
| ทุกตารางที่เป็นของผู้ใช้ | มี `user_id uuid` FK → `users` แบบ `ON DELETE CASCADE` ยกเว้น `attachments` ที่เป็นของผู้ใช้ผ่าน `transactions` |

## ERD

```mermaid
erDiagram
    users ||--o{ refresh_tokens : has
    users |o--o{ sessions : has
    users ||--o{ categories : owns
    users ||--o{ transactions : owns
    users ||--o{ recurring_rules : owns
    categories ||--o{ transactions : classifies
    categories ||--o{ recurring_rules : classifies
    recurring_rules |o--o{ transactions : generates
    transactions ||--o| attachments : has

    users {
        uuid id PK
        text username UK
        text email
        text normalized_email UK
        text password_hash
        text timezone
        int failed_login_count
        timestamptz lockout_end
        timestamptz notifications_seen_at
        timestamptz created_at
        timestamptz updated_at
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        uuid session_id
        text token_hash UK
        timestamptz expires_at
        timestamptz revoked_at
        timestamptz created_at
    }
    categories {
        uuid id PK
        uuid user_id FK
        text key
        text name
        text normalized_name
        text icon
        text color
        boolean is_hidden
        timestamptz created_at
        timestamptz updated_at
    }
    transactions {
        uuid id PK
        uuid user_id FK
        uuid category_id FK
        uuid recurring_rule_id FK
        date occurrence_date
        text title
        numeric amount
        text note
        text payment_method
        text_array tags
        timestamptz due_at
        timestamptz spent_at
        timestamptz effective_at
        timestamptz deleted_at
        timestamptz created_at
        timestamptz updated_at
    }
    attachments {
        uuid id PK
        uuid transaction_id FK
        text blob_key UK
        int width
        int height
        timestamptz created_at
    }
    recurring_rules {
        uuid id PK
        uuid user_id FK
        uuid category_id FK
        text title
        numeric amount
        text note
        text payment_method
        text_array tags
        text frequency_unit
        int frequency_interval
        date start_date
        date end_date
        date generated_until
        timestamptz created_at
        timestamptz updated_at
    }
```

---

## users

| Column | Type | Null | Default | หมายเหตุ |
|---|---|---|---|---|
| `id` | `uuid` | ไม่ | | PK |
| `username` | `text` | ไม่ | | เก็บเป็นตัวพิมพ์เล็กเสมอ (FR-VA-07) |
| `email` | `text` | ไม่ | | ค่าตามที่ผู้ใช้กรอก ใช้แสดงผล |
| `normalized_email` | `text` | ไม่ | | `email.ToLowerInvariant()` ใช้ตรวจซ้ำและค้นหา |
| `password_hash` | `text` | ไม่ | | PBKDF2 จาก `PasswordHasher<TUser>` ของ `Microsoft.Extensions.Identity.Core` (รวม salt และจำนวนรอบไว้ในค่าเดียว) ฉบับ Laravel Rust ใช้รูปแบบเดียวกัน (shared-database.md) |
| `timezone` | `text` | ไม่ | `'Asia/Bangkok'` | ชื่อ IANA |
| `failed_login_count` | `integer` | ไม่ | `0` | BR-10 |
| `lockout_end` | `timestamptz` | ได้ | | ถูกล็อกเมื่อ `lockout_end > now()` |
| `notifications_seen_at` | `timestamptz` | ได้ | | เวลาล่าสุดที่ผู้ใช้เปิดหน้าการแจ้งเตือน null = ยังไม่เคยเปิด |
| `created_at` | `timestamptz` | ไม่ | | |
| `updated_at` | `timestamptz` | ไม่ | | เปลี่ยนเฉพาะเมื่อผู้ใช้แก้รหัสผ่านหรือ timezone ไม่เปลี่ยนเมื่อ login ผิด |

**Constraints และ index**
- `UNIQUE (username)`
- `UNIQUE (normalized_email)`

**หมายเหตุ**
- ตาราง `users` ออกแบบเอง ไม่ใช้ schema ของ ASP.NET Core Identity (เหตุผลใน design-notes.md)
- ไม่เก็บ `is_locked` เพราะสถานะการล็อกคำนวณจาก `lockout_end` (derived state) จึงปลดล็อกเองเมื่อครบเวลา แม้ server หยุดทำงาน
- unique index คือตัวรับประกันจริงเมื่อมีการสมัครพร้อมกัน ฝั่ง API ตรวจก่อนเพื่อตอบ error ที่อ่านเข้าใจง่าย และจับ `DbUpdateException` เป็น 409 Conflict

---

## refresh_tokens

| Column | Type | Null | Default | หมายเหตุ |
|---|---|---|---|---|
| `id` | `uuid` | ไม่ | | PK |
| `user_id` | `uuid` | ไม่ | | FK → `users`, `ON DELETE CASCADE` |
| `session_id` | `uuid` | ไม่ | | สร้างใหม่ตอน login และใช้ค่าเดิมทุกครั้งที่ rotate |
| `token_hash` | `text` | ไม่ | | SHA-256 ของ token (ไม่มี salt เพื่อค้นหาได้) |
| `expires_at` | `timestamptz` | ไม่ | | `created_at + 30 วัน` |
| `revoked_at` | `timestamptz` | ได้ | | ยังใช้ได้เมื่อ `revoked_at IS NULL AND expires_at > now()` |
| `created_at` | `timestamptz` | ไม่ | | |

**Constraints และ index**
- `UNIQUE (token_hash)`
- `INDEX (session_id)` ใช้เพิกถอนทั้ง session เมื่อพบการใช้ token ซ้ำ
- `INDEX (user_id)` ใช้ logout ทุกอุปกรณ์

**หมายเหตุ**
- Token จริงเป็นค่าสุ่ม 32 byte ส่งให้ client ครั้งเดียว ใช้ SHA-256 ได้เพราะ token มี entropy สูงจน brute force ไม่ได้ ต่างจาก password
- แถวที่หมดอายุ หรือถูกเพิกถอนเกิน 1 วัน ลบใน lazy processing

---

## sessions

Session ของฉบับ Laravel Rust ซึ่งใช้ database นี้ร่วมกัน (ดู [shared-database.md](shared-database.md)) ฉบับ .NET ไม่ใช้ตารางนี้ login Laravel Rust สร้างตารางผ่าน migration และฉบับ .NET ลบแถวตอน logout ทุกอุปกรณ์และเปลี่ยนรหัสผ่าน

| Column | Type | Null | Default | หมายเหตุ |
|---|---|---|---|---|
| `id` | `text` | ไม่ | | PK, session ID สุ่มจาก Laravel Rust |
| `user_id` | `uuid` | ได้ | | FK → `users`, `ON DELETE CASCADE` null = ยังไม่ login |
| `ip_address` | `text` | ได้ | | |
| `user_agent` | `text` | ได้ | | |
| `payload` | `text` | ไม่ | | ข้อมูลของ session ที่ framework เข้ารหัสไว้ |
| `last_activity` | `timestamptz` | ไม่ | | ใช้ตรวจการหมดอายุ 30 วัน |

**Constraints และ index**
- `INDEX (user_id)` ใช้ลบ session ทั้งหมดของผู้ใช้
- `INDEX (last_activity)` ใช้ล้าง session ที่หมดอายุ

**หมายเหตุ**
- ชื่อและชนิดของ column ตรงกับที่ session store ของ Laravel Rust คาดไว้ และสร้างโดย migration ของ Laravel Rust (`user_id` เป็น `uuid` แทน `bigint` ตามเอกสารของ framework ให้ตรงกับ `users.id`)
- ฉบับ .NET ไม่ map ตารางนี้เป็น entity ใช้คำสั่ง SQL ตรง ๆ เช่น `DELETE FROM sessions WHERE user_id = @userId`

---

## categories

| Column | Type | Null | Default | หมายเหตุ |
|---|---|---|---|---|
| `id` | `uuid` | ไม่ | | PK |
| `user_id` | `uuid` | ไม่ | | FK → `users`, `ON DELETE CASCADE` |
| `key` | `text` | ได้ | | `'food'`, `'transport'`, ... มีค่าเฉพาะ default category ที่ยังไม่ถูกเปลี่ยนชื่อ |
| `name` | `text` | ได้ | | ชื่อที่ผู้ใช้ตั้ง 1–50 ตัวอักษร |
| `normalized_name` | `text` | ได้ | | `name.ToLowerInvariant()` |
| `icon` | `text` | ไม่ | | key ของ icon จากชุดที่ระบบกำหนด (ตรวจใน API) |
| `color` | `text` | ไม่ | | ชื่อสีจากชุดที่ระบบกำหนด เช่น `'red'` (ตรวจใน API) |
| `is_hidden` | `boolean` | ไม่ | `false` | FR-CA-04 |
| `created_at` | `timestamptz` | ไม่ | | |
| `updated_at` | `timestamptz` | ไม่ | | |

**Constraints และ index**
- `CHECK ((key IS NULL) <> (name IS NULL))` ต้องมีอย่างใดอย่างหนึ่งเท่านั้น (DR-01)
- `CHECK ((name IS NULL) = (normalized_name IS NULL))`
- `UNIQUE (user_id, key) WHERE key IS NOT NULL` (DR-02)
- `UNIQUE (user_id, normalized_name) WHERE name IS NOT NULL` นับรวม category ที่ซ่อน (FR-VA-06, FR-CA-08)

**หมายเหตุ**
- ตอนแสดงผล: `key` มีค่า → แปลด้วยไฟล์ภาษาของ Angular, `key` เป็น null → แสดง `name`
- Rename default category: ตั้ง `name` และ `normalized_name` แล้วตั้ง `key = null`
- Default category ถูกคัดลอกให้ผู้ใช้ทุกคนตอนสมัคร (copy-on-signup) ค่า icon และสีของแต่ละ key กำหนดในโค้ดที่ seed
- ไม่ตรวจชื่อที่ซ้ำกับคำแปลของ default category (เช่นสร้าง "อาหารและเครื่องดื่ม" ทั้งที่ `food` ยังอยู่) ยอมรับได้เพราะเกิดน้อยและผู้ใช้แก้เองได้
- Icon และสีไม่ใช้ CHECK constraint เพราะชุดค่าจะเพิ่มขึ้นตามการออกแบบ UI และไม่ควรต้องเขียน migration ทุกครั้ง

---

## transactions

| Column | Type | Null | Default | หมายเหตุ |
|---|---|---|---|---|
| `id` | `uuid` | ไม่ | | PK |
| `user_id` | `uuid` | ไม่ | | FK → `users`, `ON DELETE CASCADE` |
| `category_id` | `uuid` | ไม่ | | FK `(user_id, category_id)` → `categories(user_id, id)`, `ON DELETE NO ACTION` |
| `recurring_rule_id` | `uuid` | ได้ | | FK → `recurring_rules`, `ON DELETE SET NULL` (ใช้ลบ rule ตรง ๆ ไม่ได้ ดูหมายเหตุของ `recurring_rules`) |
| `occurrence_date` | `date` | ได้ | | วันของงวดตามปฏิทินของผู้ใช้ |
| `title` | `text` | ไม่ | | 1–100 ตัวอักษร |
| `amount` | `numeric(9,2)` | ไม่ | | 0.01 – 9,999,999.99 |
| `note` | `text` | ได้ | | 0–1,000 ตัวอักษร |
| `payment_method` | `text` | ได้ | | 1–50 ตัวอักษร |
| `tags` | `text[]` | ไม่ | `'{}'` | ไม่เกิน 10 ค่า ค่าละ 1–50 ตัวอักษร ไม่ซ้ำกันแบบไม่คำนึงถึงตัวพิมพ์ (ตรวจใน service) |
| `due_at` | `timestamptz` | ได้ | | มีค่า = รายการนี้เคยเป็น pending (23:59:59 ของวันครบกำหนดตาม timezone ของผู้ใช้ ณ เวลาที่สร้าง) วันครบกำหนดต้องไม่อยู่ในอดีต (FR-VA-11 ตรวจใน API) |
| `spent_at` | `timestamptz` | ได้ | | null = ยังไม่ได้ยืนยันการจ่าย |
| `effective_at` | `timestamptz` | ไม่ | | `GENERATED ALWAYS AS (COALESCE(spent_at, due_at)) STORED` (DR-04) |
| `deleted_at` | `timestamptz` | ได้ | | มีค่า = อยู่ใน Trash |
| `created_at` | `timestamptz` | ไม่ | | |
| `updated_at` | `timestamptz` | ไม่ | | |

**Constraints และ index**
- `CHECK (amount > 0)` (FR-VA-01)
- `CHECK (cardinality(tags) <= 10)` (FR-VA-05)
- `CHECK (due_at IS NOT NULL OR spent_at IS NOT NULL)` (DR-03)
- `CHECK ((recurring_rule_id IS NULL) = (occurrence_date IS NULL))` (DR-05)
- `UNIQUE (recurring_rule_id, occurrence_date)` กันการสร้างงวดซ้ำเมื่อ lazy processing ทำงานซ้อนกัน (DR-05)
- `INDEX (user_id, effective_at) WHERE deleted_at IS NULL` ใช้กับหน้ารายการ การกรองช่วงเวลา และการสรุปยอด
- `INDEX (recurring_rule_id)` ใช้หางวดของ rule ตอนแก้หรือลบ rule

**สถานะ (คำนวณตอน query ไม่ได้เก็บ)**

| สถานะ | เงื่อนไข |
|---|---|
| Paid | `spent_at IS NOT NULL OR due_at <= now()` |
| Pending | `spent_at IS NULL AND due_at > now()` |
| อยู่ใน Trash | `deleted_at IS NOT NULL` |
| วันที่เหลือก่อนลบถาวร | `deleted_at + 7 วัน - now()` |

| `due_at` | `spent_at` | ความหมาย |
|---|---|---|
| null | มีค่า | รายการที่บันทึกว่าจ่ายแล้ว |
| มีค่า | null | Pending ที่ยังไม่ยืนยัน (เป็น Paid อัตโนมัติเมื่อถึง `due_at`) |
| มีค่า | มีค่า | Pending ที่ผู้ใช้ยืนยันการจ่ายแล้ว |

**หมายเหตุ**
- Global query filter: `HasQueryFilter(t => t.DeletedAt == null)` หน้า Trash ใช้ `.IgnoreQueryFilters()`
- เงื่อนไข Paid ใช้หลายที่ (ยอดรวม, pie chart, หน้ารายการ) ให้เขียนไว้ที่เดียว เช่น extension method ของ `IQueryable<Transaction>`
- `effective_at` เป็น generated column จึงใส่ index ได้ ส่วนสถานะ Paid ทำเป็น generated column ไม่ได้ เพราะขึ้นกับ `now()`
- ยกเลิกการยืนยันการจ่าย (FR-PE-05): ตั้ง `spent_at = null` เฉพาะเมื่อ `due_at > now()`
- `category_id` ใช้ `NO ACTION` (ตรวจตอนจบคำสั่ง) ไม่ใช่ `RESTRICT` (ตรวจทันที) เพื่อให้การลบบัญชีที่ cascade ทั้ง categories และ transactions ในคำสั่งเดียวไม่ error
- Composite foreign key รับประกันว่า category เป็นของเจ้าของรายการ ส่วน service ตรวจเจ้าของและการเลือก category ที่ซ่อนไว้ตาม BR-07 และ BR-08
- การค้นหา (FR-RP-05) ค้นใน `title`, `note` และ `tags` ด้วย `ILIKE '%คำค้น%'` ส่วนการกรองด้วย tag (FR-RP-07) เปรียบเทียบแบบไม่คำนึงถึงตัวพิมพ์ เช่น `EXISTS (SELECT 1 FROM unnest(tags) t WHERE lower(t) = lower(@tag))` ซึ่ง GIN index ช่วยไม่ได้ แต่ query ถูกจำกัดด้วย `user_id` อยู่แล้ว และข้อมูลต่อผู้ใช้มีไม่เกินหลักหมื่นรายการ (Assumption 1.7) จึงยังไม่ต้องมี index เฉพาะ

---

## attachments

| Column | Type | Null | Default | หมายเหตุ |
|---|---|---|---|---|
| `id` | `uuid` | ไม่ | | PK |
| `transaction_id` | `uuid` | ไม่ | | FK → `transactions`, `ON DELETE CASCADE` |
| `blob_key` | `text` | ไม่ | | `{user_id}/{random_id}.jpg` |
| `width` | `integer` | ไม่ | | pixel อ่านจากไฟล์จริงฝั่ง server |
| `height` | `integer` | ไม่ | | pixel อ่านจากไฟล์จริงฝั่ง server |
| `created_at` | `timestamptz` | ไม่ | | |

**Constraints และ index**
- `UNIQUE (transaction_id)` หนึ่งรายการมีได้ไม่เกินหนึ่งรูป (FR-AT-01)
- `UNIQUE (blob_key)`

**หมายเหตุ**
- ไม่เก็บ `content_type` เพราะทุกไฟล์เป็น JPEG (FR-AT-03) แต่ต้องตั้ง `Content-Type: image/jpeg` เป็น metadata ของไฟล์ใน Blob Storage
- `ON DELETE CASCADE` ลบได้แค่แถวใน database ไฟล์ใน Blob Storage โค้ดต้องลบเองเมื่อ hard delete (FR-AT-06)
- Prefix `{user_id}/` ทำให้ลบไฟล์ทั้งหมดของผู้ใช้ได้ในคำสั่งเดียวตอนลบบัญชี
- อย่าเชื่อขนาดหรือชนิดไฟล์จาก client ให้ server อ่าน header ของรูปจริง (เช่นด้วย ImageSharp) ถ้าอ่านไม่ได้ให้ปฏิเสธ

---

## recurring_rules

| Column | Type | Null | Default | หมายเหตุ |
|---|---|---|---|---|
| `id` | `uuid` | ไม่ | | PK |
| `user_id` | `uuid` | ไม่ | | FK → `users`, `ON DELETE CASCADE` |
| `category_id` | `uuid` | ไม่ | | FK `(user_id, category_id)` → `categories(user_id, id)`, `ON DELETE NO ACTION` |
| `title` | `text` | ไม่ | | 1–100 ตัวอักษร |
| `amount` | `numeric(9,2)` | ไม่ | | 0.01 – 9,999,999.99 |
| `note` | `text` | ได้ | | 0–1,000 ตัวอักษร |
| `payment_method` | `text` | ได้ | | 1–50 ตัวอักษร |
| `tags` | `text[]` | ไม่ | `'{}'` | กฎเดียวกับ `transactions.tags` |
| `frequency_unit` | `text` | ไม่ | | `'day'`, `'week'`, `'month'`, `'year'` |
| `frequency_interval` | `integer` | ไม่ | `1` | ทุกกี่หน่วย |
| `start_date` | `date` | ไม่ | | วันของงวดแรก |
| `end_date` | `date` | ได้ | | |
| `generated_until` | `date` | ได้ | | Watermark: ประมวลผลงวดถึงวันนี้แล้ว (รวมวันนี้) null = ยังไม่เคยประมวลผล |
| `created_at` | `timestamptz` | ไม่ | | |
| `updated_at` | `timestamptz` | ไม่ | | |

**Constraints และ index**
- `CHECK (amount > 0)` (FR-VA-01)
- `CHECK (cardinality(tags) <= 10)` (FR-VA-05)
- `CHECK (frequency_unit IN ('day', 'week', 'month', 'year'))`
- `CHECK (frequency_interval >= 1)` (DR-06)
- `CHECK (end_date IS NULL OR end_date >= start_date)` (DR-06)

**หมายเหตุ**
- ไม่มี `deleted_at` เพราะการลบ rule ไม่ผ่าน Trash (FR-TR-04)
- งวดที่ n คำนวณจาก `start_date` เสมอ เช่นรายเดือน `start_date.AddMonths(n × frequency_interval)` ห้ามบวกต่อจากงวดก่อนหน้า (BR-04)
- ตอนสร้าง rule ตั้ง `generated_until = วันที่สร้าง rule - 1 วัน` ถ้า `start_date` อยู่ในอดีต เพื่อไม่ให้สร้างงวดย้อนหลัง (FR-RE-09) ถ้า `start_date` อยู่ในอนาคต ปล่อยเป็น null
- ตัวสร้างงวดสร้างเฉพาะงวดที่ `occurrence_date > generated_until` และไม่เกิน `วันนี้ + 3 เดือน` หรือ `end_date` แล้วเลื่อน `generated_until` ไปที่ `min(วันนี้ + 3 เดือน, end_date)` แม้ช่วงนั้นจะไม่มีงวดเลย งวดที่ผู้ใช้ลบจึงไม่ถูกสร้างใหม่ (FR-RE-08)
  - `generated_until` จึงหมายถึง "ประมวลผลถึงวันนี้แล้ว" ไม่ใช่วันของงวดล่าสุด ทั้งสองแอปใช้เงื่อนไข `occurrence_date > generated_until` เหมือนกัน ผลจึงตรงกัน
  - Lock rule ด้วย `SELECT ... FOR UPDATE` ก่อนสร้าง และ insert ด้วย `ON CONFLICT (recurring_rule_id, occurrence_date) DO NOTHING`
  - Rule ที่ `generated_until >= min(วันนี้ + 3 เดือน, end_date)` ไม่ต้องประมวลผล ให้เทียบกับ `LEAST(...)` นี้ ไม่ใช่กับ `วันนี้ + 3 เดือน` อย่างเดียว ไม่อย่างนั้น rule ที่สิ้นสุดแล้วจะถูก lock ทุกครั้งที่โหลดหน้า
- แก้ rule (BR-09): ทำในทรานแซกชันเดียวที่ lock rule ไว้ ขั้นแรกสร้างงวดที่ยังขาดจนถึงวันที่แก้ไขด้วย**ค่าเดิม** (ถ้า `generated_until` ค้างอยู่ก่อนวันนี้ งวดช่วงนั้นจะหายถาวร) จากนั้นลบถาวรงวดที่ยังไม่ Paid และ `occurrence_date` หลังวันที่แก้ไข **รวมถึงงวดที่อยู่ใน Trash** แล้วตั้ง `generated_until` เป็นวันที่แก้ไขเพื่อสร้างใหม่ด้วยค่าใหม่
- ลบ rule (FR-RE-06): ในทรานแซกชันเดียว
  1. ลบงวดที่ยังไม่ Paid (รวมที่อยู่ใน Trash และลบไฟล์รูปหลัง commit)
  2. ตั้ง **ทั้ง** `recurring_rule_id` และ `occurrence_date` เป็น null ให้งวดที่ Paid ที่เหลือ
  3. ลบ rule
  - **ห้ามพึ่ง `ON DELETE SET NULL` อย่างเดียว:** SET NULL เปลี่ยนแค่ `recurring_rule_id` ทำให้ผิด `CHECK ((recurring_rule_id IS NULL) = (occurrence_date IS NULL))` (DR-05) การ `DELETE FROM recurring_rules` ตรง ๆ ขณะที่ยังมีงวด Paid จึง error (ตรวจแล้วบน PostgreSQL 17)
- ลบบัญชี (FR-AC-04): ลบ `transactions` ของผู้ใช้ก่อนลบ `users` ในทรานแซกชันเดียว เพื่อไม่ให้ cascade ของ `recurring_rules` ไปตั้ง `recurring_rule_id = null` ให้งวดที่ยังไม่ถูกลบ

---

## การแจ้งเตือน (ไม่มีตาราง)

การแจ้งเตือนมีเรื่องเดียวคือ "รายการ pending ถูกจ่ายอัตโนมัติ" ซึ่งคำนวณได้จาก `transactions` โดยตรง จึงไม่จัดเก็บแยก

| ข้อมูล | Query |
|---|---|
| รายการในหน้าการแจ้งเตือน (FR-NT-02) | `spent_at IS NULL AND due_at <= now() AND due_at > now() - 7 วัน AND deleted_at IS NULL` เรียง `due_at` จากใหม่ไปเก่า |
| จำนวนบน badge (FR-NT-01) | เงื่อนไขเดียวกัน และ `due_at > users.notifications_seen_at` (ถ้า `notifications_seen_at` เป็น null ไม่ต้องเพิ่มเงื่อนไขนี้) |
| เปิดหน้าการแจ้งเตือน (FR-NT-03) | `UPDATE users SET notifications_seen_at = now()` |

**หมายเหตุ**
- ไม่ต้องมี lazy processing, watermark, unique index กันซ้ำ หรือการลบเมื่อครบ 7 วัน เพราะไม่มีข้อมูลให้สร้างหรือลบ
- รายการที่ถูกลบหรืออยู่ใน Trash หายจากการแจ้งเตือนเอง
- Index `(user_id, effective_at) WHERE deleted_at IS NULL` ของ `transactions` ใช้กับ query นี้ได้ไม่ดีนัก เพราะกรองด้วย `due_at` ข้อมูลต่อผู้ใช้มีน้อยจึงยังไม่ต้องเพิ่ม index ถ้าวัดแล้วช้า ค่อยเพิ่ม `INDEX (user_id, due_at) WHERE spent_at IS NULL AND deleted_at IS NULL`

---

## สิ่งที่ตัดสินใจไม่ทำ

| สิ่งที่ไม่ทำ | เหตุผล |
|---|---|
| ตาราง `tags` และ `transaction_tags` | Tag เป็นข้อความของแต่ละรายการ ไม่มีกฎของตัวเอง และไม่มี autocomplete จึงใช้ `text[]` |
| ตาราง `payment_methods` | Payment method เป็นแค่ข้อความบันทึก ไม่มี autocomplete หรือการจัดการ |
| Column `confirmed_at` | ซ้ำกับ `spent_at` (single source of truth) |
| Column สถานะ (`status`, `is_paid`, `is_locked`) | เป็น derived state คำนวณจากเวลา |
| `content_type` ของ attachment | ทุกไฟล์เป็น JPEG (YAGNI) |
| Default category แบบใช้ร่วมกัน (`user_id = null`) | ต้องมีตาราง override และ query ซับซ้อน ใช้ copy-on-signup แทน |
| ตาราง `notifications` | การแจ้งเตือนมีเรื่องเดียวและคำนวณจาก `transactions` ได้ ตารางแยกต้องมี watermark, การกันสร้างซ้ำ และการลบเมื่อครบ 7 วัน โดยไม่ได้ประโยชน์เพิ่ม |
| Projection ของงวดที่ไกลกว่า 3 เดือน | ต้องมี logic คำนวณงวดอีกชุดเพื่อแสดงผลอย่างเดียว pending 3 เดือนข้างหน้าเพียงพอแล้ว |
