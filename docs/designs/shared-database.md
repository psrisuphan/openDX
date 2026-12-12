# Shared database

ข้อตกลงสำหรับการใช้ PostgreSQL ตัวเดียวร่วมกันระหว่างสองฉบับของ openDX เพื่อให้ทั้งสองแอปพลิเคชันเห็นข้อมูลชุดเดียวกัน
- ฉบับ Angular + ASP.NET Core (repository นี้, SRS v1.1)
- ฉบับ Laravel Rust (repository [`psrisuphan/openDX-rust`](https://github.com/psrisuphan/openDX-rust), SRS LR 1.1)

ผู้ใช้คนเดียวกัน login ได้ทั้งสองแอปด้วย username และรหัสผ่านเดียวกัน และเห็นรายการ category, recurring rule และรูปใบเสร็จชุดเดียวกัน

Schema ของแต่ละตารางอยู่ใน [data-model.md](data-model.md) ส่วนไฟล์นี้กำหนดเฉพาะกฎที่ทั้งสองแอปต้องทำเหมือนกัน

## 1. ใครเป็นเจ้าของ schema

- **Laravel Rust เป็นเจ้าของ migration ของตารางร่วมทั้งหมด** ได้แก่ `users`, `refresh_tokens`, `sessions`, `categories`, `transactions`, `attachments` และ `recurring_rules` โดยเพิ่มตามเฟส
- ฉบับ .NET ใช้ EF Core map ตารางร่วมตาม contract นี้ และ deploy หลังการรัน migration จาก Rust สำเร็จ
- การตัดสินใจ Rust-first นี้แทนข้อกำหนดเรื่องผู้สร้าง schema ใน SRS v1.1

**ขั้นตอนเมื่อต้องเปลี่ยน schema**
1. อัปเดต [data-model.md](data-model.md) และเพิ่ม migration ใน repo Laravel Rust
2. อัปเดต mapping และโค้ดของแต่ละแอปที่ใช้ตารางนั้น
3. รัน `cargo run -- migrate` จาก repo Rust กับ PostgreSQL สำหรับพัฒนา ใน production ให้รัน migration จาก binary รุ่นที่จะ deploy หนึ่งครั้งก่อนอัปเดตทั้งสองแอป

## 2. Authentication

### รูปแบบ password hash

- ใช้รูปแบบของ `PasswordHasher<TUser>` จาก `Microsoft.Extensions.Identity.Core` (ASP.NET Core Identity v3: PBKDF2 + salt) ตามที่ฉบับ .NET ออกแบบไว้
- ฉบับ Laravel Rust เขียนฟังก์ชัน hash และ verify รูปแบบนี้เอง และอ่าน PRF, จำนวนรอบ และความยาวของ salt จาก header ของค่า hash แทนการกำหนดตายตัว เพื่อให้ยังใช้ได้เมื่อ .NET เปลี่ยนค่าเริ่มต้น
- **ไม่ใช้ bcrypt** ของ Laravel Rust (`hash::make`, `auth.attempt`, `auth.update_password`) เพราะ:
  - ฉบับ .NET verify ไม่ได้
  - bcrypt รับรหัสผ่านได้ไม่เกิน 72 byte แต่ FR-VA-08 อนุญาตถึง 128 ตัวอักษร (ตัวอักษรไทยใช้ 3 byte)

### Session ของสองแอป

| ฉบับ | การ login ที่ยังใช้ได้ | ตาราง |
|---|---|---|
| .NET | refresh token (rotation) + access token อายุ 15 นาที | `refresh_tokens` |
| Laravel Rust | session ที่จัดเก็บที่ server | `sessions` |

ทั้งสองแอปต้องทำงานต่อไปนี้กับ **ทั้งสองตาราง**

| เหตุการณ์ | สิ่งที่ต้องทำ |
|---|---|
| Logout จากทุกอุปกรณ์ (FR-AC-02) | เพิกถอน `refresh_tokens` ทั้งหมดของผู้ใช้ และลบ `sessions` ทั้งหมดของผู้ใช้ |
| เปลี่ยนรหัสผ่าน (FR-AC-03) | เพิกถอนและลบ login อื่นทั้งหมดในทั้งสองตาราง ยกเว้นของอุปกรณ์ที่กำลังเปลี่ยนรหัสผ่าน |
| ลบบัญชี (FR-AC-04) | `ON DELETE CASCADE` ของทั้งสองตารางลบให้เอง (ลบ `transactions` ก่อน `users` ตามหมายเหตุของ `recurring_rules` ใน data-model.md) |
| Logout อุปกรณ์เดียว (FR-AC-01) | ทำเฉพาะตารางของแอปตัวเอง |

- **ข้อจำกัดที่ยอมรับ:** access token ของฉบับ .NET ยังใช้ได้ไม่เกิน 15 นาทีหลังจากถูก logout จากแอป Laravel Rust เหมือนกรณี logout ทุกอุปกรณ์ในฉบับ .NET เอง
- Lockout (BR-10) ใช้ `failed_login_count` และ `lockout_end` ร่วมกัน การ login ผิดในแอปหนึ่งจึงนับรวมกับอีกแอป ส่วน rate limit ต่อ IP นับแยกตามแอป

### ตาราง `sessions`

- โครงสร้างต้องตรงกับที่ session store ของ Laravel Rust คาดไว้ (ดูหัวข้อ `sessions` ใน data-model.md) ยกเว้น `user_id` ที่เป็น `uuid` แทน `bigint`
- Migration ของ Laravel Rust สร้างตารางนี้ตามนิยามของ session store (`last_activity` เป็น `timestamptz`)

## 3. กฎของข้อมูลที่ทั้งสองแอปต้องทำเหมือนกัน

| เรื่อง | กฎ |
|---|---|
| Primary key | UUID v7 สร้างฝั่ง application (.NET `Guid.CreateVersion7()`, Laravel Rust key ชนิด `Uuid`) |
| วันเวลา | `timestamptz` เขียนเป็น UTC เสมอ |
| เงิน | `numeric(9,2)` ห้ามแปลงผ่าน floating point |
| Enum | `text` ตัวพิมพ์เล็ก เช่น `day`, `week`, `month`, `year` |
| `normalized_email`, `normalized_name` | เขียนทุกครั้งที่เขียน `email` หรือ `name` แปลงเป็นตัวพิมพ์เล็กตามกฎ Unicode แบบเดียวกัน |
| `tags` | `text[]` ไม่เกิน 10 ค่า ไม่ซ้ำกันแบบไม่คำนึงถึงตัวพิมพ์ |
| `effective_at` | generated column ห้ามแอปใดเขียน |
| Concurrency (NFR-09) | ใช้ `xmin` ทั้งสองแอป ฉบับ .NET ผ่าน EF Core ส่วนฉบับ Laravel Rust ใช้ raw SQL เช่น `UPDATE ... WHERE id = $1 AND xmin = $2::xid` จึงตรวจพบการแก้ไขจากอีกแอปด้วย |
| Lazy processing (BR-06) | ทั้งสองแอปสร้างงวด recurring และล้าง Trash กับข้อมูลชุดเดียวกัน unique index `(recurring_rule_id, occurrence_date)` กันงวดซ้ำ แต่ไม่กันผลที่ต่างกัน **ทั้งสองแอปต้องใช้กฎเดียวกันทุกข้อ** (BR-04, BR-05 ล่วงหน้า 3 เดือนตายตัว, BR-14, FR-RE-09 และการใช้ timezone ของผู้ใช้) รวมถึงความหมายของ `generated_until` (ประมวลผลถึงวันนี้แล้ว) และลำดับการลบ rule ตามหมายเหตุของ `recurring_rules` ใน data-model.md |

## 4. ไฟล์รูปใบเสร็จ

- ทั้งสองแอปใช้ Object Storage แบบ S3-compatible **bucket เดียวกัน** (เช่น Cloudflare R2, AWS S3 หรือ MinIO ตอนพัฒนา) เพราะ Laravel Rust ไม่รองรับ Azure Blob Storage
  - ฉบับ .NET: implementation production ของ `IFileStorage` ใช้ S3 SDK (เช่น `AWSSDK.S3`)
  - ฉบับ Laravel Rust: filesystem แบบ `s3`
- Key รูปแบบ `{user_id}/{random_id}.jpg` เก็บใน `attachments.blob_key` และตั้ง `Content-Type: image/jpeg`
- แต่ละแอปออก signed URL เองด้วย credential ของ bucket เดียวกัน
- Bucket เป็น private เสมอ ไม่เปิด public URL แต่ละแอปออก signed URL อายุ 10 นาที (FR-AT-04)
- **ทั้งสองแอปต้องลบไฟล์ใน bucket ทุกครั้งที่ hard delete** เพราะ `ON DELETE CASCADE` ลบได้แค่แถวใน database (FR-AT-06)
  - ลบรายการจาก Trash ทีละรายการ, Empty Trash และการล้าง Trash อัตโนมัติหลัง 7 วัน (BR-06): ลบไฟล์ตาม `blob_key` ของรายการที่ถูกลบ
  - เปลี่ยนหรือลบรูปของรายการ: ลบไฟล์เดิมหลังบันทึกแถวใหม่สำเร็จ
  - ลบบัญชี (FR-AC-04): ลบทุกไฟล์ใต้ prefix `{user_id}/`
  - อ่าน `blob_key` ในทรานแซกชันเดียวกับที่ลบแถว แล้วลบไฟล์หลัง commit ถ้าลบไฟล์ไม่สำเร็จให้ทำต่อแบบ best-effort ไม่ rollback การลบข้อมูล ไฟล์ที่ค้างจะเก็บกวาดภายหลัง
- ตอนพัฒนา ถ้าต้องการทดสอบข้อมูลร่วมกัน ให้ทั้งสองแอปใช้ MinIO ตัวเดียว เพราะโฟลเดอร์ local ของแต่ละแอปมองไม่เห็นไฟล์ของกันและกัน

## 5. ค่าคงที่ที่ต้องใช้ชุดเดียวกัน

- Key ของ default category (SRS หัวข้อ 4.5)
- ชุด icon และชุดสีของ category (FR-CA-05)

กำหนดรายการจริงไว้ที่ไฟล์นี้เมื่อออกแบบ UI ของเฟส 1 แล้วทั้งสองแอปอ้างอิงจากที่นี่

## 6. Connection

- ทั้งสองแอปใช้ connection pool ของตัวเอง ผลรวมต้องไม่เกินจำนวน connection ที่ผู้ให้บริการ database อนุญาต เช่น ตั้งแอปละ 3–5 connection (Npgsql `Maximum Pool Size`, Laravel Rust `DB_MAX_CONNECTIONS`)
- ถ้าต่อผ่าน pooler แบบ transaction mode (เช่น PgBouncer) ฉบับ Laravel Rust ต้องตั้ง `statement_cache_capacity=0`

## 7. ผลกระทบที่ยอมรับ

- การเปลี่ยน schema ร่วมทำผ่าน migration ของ Laravel Rust และตรวจผลกับ mapping ของ .NET
- ใช้ feature ของ framework บางส่วนไม่ได้ (bcrypt, `update_password`) ต้องเขียนเองแทน
- กฎทางธุรกิจถูก implement สองครั้ง ถ้าสองแอปทำไม่ตรงกัน ข้อมูลจะไม่สอดคล้อง ควรมี test case ชุดเดียวกันสำหรับกฎใน BR-02 ถึง BR-14
