# Design notes

การตัดสินใจเชิง design และ implementation ที่แยกออกมาจาก requirements (SRS v1.1)
เพื่อให้เอกสาร requirements บอกเฉพาะว่าระบบ **ต้องทำอะไร** ส่วนไฟล์นี้เก็บว่า **จะทำอย่างไร** และ **ทำไม**
ส่วน schema ของ database อยู่ใน [data-model.md](data-model.md)
Database ตัวนี้ใช้ร่วมกับฉบับ Laravel Rust กฎที่ทั้งสองฉบับต้องทำเหมือนกันอยู่ใน [shared-database.md](shared-database.md)

## Open-source และ configuration

- Repository เป็น public จึงห้ามมีข้อมูลลับใน source code และประวัติของ git (NFR-15) ถ้าเผลอ commit ไปแล้ว ต้องเปลี่ยน key นั้นทันที การลบ commit อย่างเดียวไม่พอ
- ตอนพัฒนาบน local ใช้ `dotnet user-secrets` เก็บค่าลับ ส่วน production ใช้ environment variables ของ hosting
- License: MIT ใส่ไฟล์ `LICENSE` ไว้ที่ root ของ repository ก่อนเปิดเป็น public
- เก็บไฟล์ตัวอย่างที่ไม่มีค่าจริง เช่น `appsettings.Development.example.json` หรือ `.env.example` ไว้ใน repository ให้คนอื่น clone ไปรันได้

## Identifier

- ใช้ **UUID version 7** เป็น primary key (`Guid.CreateVersion7()` ใน .NET 9 ขึ้นไป)
- เหตุผล: เดาไม่ได้และไม่เปิดเผยจำนวนข้อมูล (NFR-06) แต่เรียงตามเวลาที่สร้าง จึงไม่ทำให้ B-tree index กระจายเหมือน UUID v4
- อ้างอิง: RFC 9562

## การเก็บ token ฝั่ง browser

- **Refresh token:** server ส่งเป็น cookie `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth` JavaScript อ่านไม่ได้ จึงไม่หลุดแม้มีช่องโหว่ XSS Angular ไม่ต้องจัดการเอง แค่เรียก API ด้วย `withCredentials: true` แล้ว browser แนบ cookie ให้
- **Access token:** เก็บใน memory ของ `AuthService` (ตัวแปรใน service) หายเมื่อปิดหรือ reload แท็บ แล้วขอใหม่ด้วย cookie ตอนเปิดแอป
- **ห้ามเก็บ token ใน `localStorage` หรือ `sessionStorage`** (NFR-05) ส่วน `localStorage` ใช้เก็บได้เฉพาะการตั้งค่าที่ไม่เป็นความลับ เช่นภาษาและ theme
- Cookie แบบ `SameSite=Strict` ต้องให้ frontend และ API อยู่ site เดียวกัน เช่น `app.example.com` กับ `api.example.com` หรือ path เดียวกันภายใต้ domain เดียว ต้องคำนึงถึงตอนเลือก hosting (Constraint 1.8)
- ตอนพัฒนาบน local ให้ใช้ proxy ของ Angular CLI (`proxy.conf.json`) ส่ง `/api` ไปที่ backend เพื่อให้ cookie ทำงานบน origin เดียวกัน

## Authentication

- **ไม่ใช้ ASP.NET Core Identity เต็มรูปแบบ** เพราะ Identity สร้างตารางของตัวเอง (`AspNetUsers` และอื่น ๆ) ซึ่งไม่ตรงกับตาราง `users` ที่ออกแบบไว้ และเราตั้งใจเขียน logic ของ authentication เองเพื่อการเรียนรู้
- Hash password ด้วย `PasswordHasher<TUser>` จาก package `Microsoft.Extensions.Identity.Core` ซึ่งเรียกใช้แยกจาก Identity ได้ (PBKDF2 + salt) (NFR-05) ฉบับ Laravel Rust verify รูปแบบเดียวกันนี้ จึงห้ามเปลี่ยนอัลกอริทึมโดยไม่แก้ทั้งสองฉบับ
- Logout ทุกอุปกรณ์และการเปลี่ยนรหัสผ่านต้องลบแถวในตาราง `sessions` ของฉบับ Laravel Rust ด้วย (shared-database.md หัวข้อ 2)
- Refresh token เก็บใน database เป็นค่า hash (เช่น SHA-256) ไม่เก็บค่าจริง (BR-11)
- แต่ละ session มี `session_id` (ในวงการเรียกว่า token family) เพื่อเพิกถอน refresh token ทั้งชุดเมื่อพบการใช้ token ซ้ำ (BR-11)
- Lockout เขียนเองด้วย `failed_login_count` และ `lockout_end` (BR-10) ส่วน rate limit ของ endpoint login ใช้ rate limiting middleware ที่มีในตัว ASP.NET Core (`Microsoft.AspNetCore.RateLimiting`)
- Refresh token ที่หมดอายุแล้ว หรือถูกเพิกถอนเกิน 1 วัน ลบใน lazy processing เพราะตารางโตเร็ว (rotate ทุก 15 นาที ประมาณ 96 แถวต่อผู้ใช้ต่อวันขณะใช้งาน)
- **ข้อจำกัดที่ยอมรับ:** token ที่ถูก rotate แล้วจะถูกลบหลัง 1 วัน ถ้ามีคนนำ token นั้นมาใช้หลังจากนั้น ระบบจะหาไม่พบและตอบ 401 เท่านั้น ไม่ได้เพิกถอนทั้ง session ยอมรับได้เพราะ token นั้นใช้ขอ access token ไม่ได้อยู่แล้ว
- **Refresh พร้อมกันหลายแท็บ:** ถ้าสองแท็บ refresh ด้วย token เดียวกันพร้อมกัน แท็บที่ช้ากว่าจะถูกมองว่าใช้ token ซ้ำ แล้ว session ถูกเพิกถอน ฝั่ง Angular ต้องให้มี refresh ได้ทีละ request (request อื่นรอผลเดียวกัน) กรณีหลายแท็บที่เหลือยอมรับไปก่อน ถ้าเจอบ่อยค่อยเพิ่ม grace period
- Access token อายุ 15 นาที (ตัดสินใจแล้ว): ผู้ใช้ไม่รู้สึกเพราะ refresh เบื้องหลัง และทำให้ logout ทุกอุปกรณ์มีผลภายใน 15 นาที
- เฟส 1 ใช้ `ICurrentUser` ที่ implement แบบ `FakeCurrentUser` (คืน UserId คงที่) เฟส 2 เปลี่ยนเป็น implementation ที่อ่าน UserId จาก JWT โดย service ไม่ต้องแก้

## สถานะ Pending / Paid (derived state)

- ไม่เก็บสถานะเป็น column แต่คำนวณจาก `spent_at` และ `due_at` ทุกครั้งที่อ่าน (BR-02)
- ข้อดี: ไม่ต้องมี background job มาเปลี่ยนค่าเมื่อถึง `due_at` จึงทำงานได้กับ hosting แบบ scale-to-zero

## Lazy processing

งานที่ต้องเกิดตามเวลา (BR-06) ทำแบบ lazy แทน background job:

- สร้างงวด recurring ให้ครบ 3 เดือนข้างหน้า (ใช้ watermark `generated_until` ของ `recurring_rules`)
- Hard delete รายการใน Trash ที่ครบ 7 วัน พร้อมลบไฟล์รูป
- ลบ refresh token ที่หมดอายุหรือถูกเพิกถอนเกิน 1 วัน

จุดที่เรียก: ตอน login และทุกครั้งที่ใช้ refresh token (ประมาณทุก 15 นาทีขณะใช้งาน)

ทุกงานต้องทำซ้ำได้โดยไม่เกิดผลซ้ำ (idempotent) เพราะ lazy processing อาจทำงานซ้อนกันเมื่อผู้ใช้เปิดหลายอุปกรณ์ ใช้ watermark ร่วมกับ unique index และ `INSERT ... ON CONFLICT DO NOTHING`

## การแจ้งเตือน

- ไม่มีตาราง `notifications` คำนวณจาก `transactions` ตอน query (รายละเอียดใน data-model.md)
- ตัดสินใจ simplify ใน SRS v0.8: ระบบมีการแจ้งเตือนเรื่องเดียว ตารางแยกต้องมี watermark, unique index กันสร้างซ้ำ และการลบเมื่อครบ 7 วัน โดยไม่ได้ประโยชน์เพิ่ม
- ข้อแลก: mark as read ทีละรายการไม่ได้ เปิดหน้าการแจ้งเตือนเท่ากับอ่านทั้งหมด และรายการที่ restore จาก Trash หลังเลยกำหนดจะปรากฏในการแจ้งเตือนถ้ายังอยู่ในช่วง 7 วัน
- ถ้าอนาคตมีการแจ้งเตือนชนิดที่ไม่ได้มาจาก transaction ค่อยสร้างตารางตอนนั้น

## ยอดรวมรายวันในหน้ารายการ

- หน้ารายการโหลดทีละ 30 รายการ วันหนึ่งอาจถูกแบ่งอยู่สองหน้า ถ้า Angular รวมยอดจากรายการที่โหลดมาแล้ว หัวของวันนั้นจะแสดงยอดไม่ครบ
- ยอดรวมรายวันต้องมาจาก API: query `GROUP BY` วันตาม timezone ของผู้ใช้ เช่น `date(effective_at AT TIME ZONE @tz)` แล้วส่งยอดของทุกวันที่อยู่ในหน้านั้นมาพร้อมรายการ (FR-TX-09)

## Recurring

- ระยะสร้างล่วงหน้า 3 เดือน (BR-05) เก็บเป็นค่า configuration ไม่ hard-code
- Transaction ที่มาจาก rule มี `recurring_rule_id` และ `occurrence_date` ใช้ตรวจว่างวดไหนเคยสร้างแล้ว และงวดที่ผู้ใช้ลบจะไม่ถูกสร้างใหม่ (FR-RE-08)
- ไม่สร้างงวดย้อนหลัง (FR-RE-09): `start_date` ใช้เป็นจุดตั้งต้นของการนับรอบเท่านั้น ตอนสร้าง rule ที่เริ่มในอดีตให้ตั้ง watermark เป็นวันก่อนวันที่สร้าง แล้วตัวสร้างงวดจะข้ามงวดในอดีตไปเอง ไม่ต้องเขียนเงื่อนไขพิเศษ
- คำนวณวันของงวดจาก `start_date + n × interval` เสมอ ไม่บวกต่อจากงวดก่อนหน้า มิฉะนั้นงวดวันที่ 31 จะเลื่อนเป็น 28 ถาวรหลังผ่านเดือนกุมภาพันธ์ (BR-04) เหมาะเป็น unit test ตัวแรก

## Settings

- ภาษาและ theme เก็บใน `localStorage` ของ browser เพราะเป็นการตั้งค่าเฉพาะอุปกรณ์ (FR-ST-03) และ server ไม่ต้องใช้
- Timezone เก็บใน account เพราะ server ใช้คำนวณขอบเขตของวัน สัปดาห์ และเดือนในการสรุปยอด และวันของงวด recurring (FR-ST-04)
- **ข้อจำกัดที่ยอมรับ:** เมื่อผู้ใช้เปลี่ยน timezone รายการที่บันทึกไว้แล้วคงเวลาเดิม (`due_at` ของ pending ที่สร้างแล้วไม่ถูกคำนวณใหม่) timezone ใหม่มีผลกับการแสดงผล การสรุปยอด และรายการหรืองวดที่สร้างหลังจากนั้น

## Concurrency

- ใช้ optimistic concurrency (NFR-09) ผ่าน concurrency token ของ EF Core เช่น column `xmin` ของ PostgreSQL
- เมื่อ token ไม่ตรง EF Core โยน `DbUpdateConcurrencyException` แล้ว API ตอบ 409 Conflict

## Attachment

- Blob key รูปแบบ `{user_id}/{random_id}.jpg` ส่วนท้ายเป็นค่าสุ่ม ไม่ใช้ชื่อไฟล์เดิมของผู้ใช้
- Storage ต้องเป็นแบบ S3-compatible เพราะใช้ bucket เดียวกับฉบับ Laravel Rust ซึ่งไม่รองรับ Azure Blob Storage (shared-database.md หัวข้อ 4)
- ตั้ง `Content-Type: image/jpeg` เป็น metadata ของไฟล์ตอน upload
- Server อ่าน width, height และชนิดไฟล์จาก header ของรูปจริง ไม่เชื่อค่าจาก client

## ลบบัญชี

ลำดับที่เลือกเพื่อให้ผลเสียหายน้อยที่สุดเมื่อล้มเหลวกลางทาง (database กับ Blob Storage อยู่ใน transaction เดียวกันไม่ได้)

1. ลบ user ใน database ทุกตารางถูก cascade ใน transaction เดียว
2. ลบไฟล์ทั้งหมดที่ขึ้นต้นด้วย `{user_id}/` ใน Blob Storage

ถ้าขั้นที่ 2 ล้มเหลว จะเหลือแค่ไฟล์กำพร้าที่ไม่มีใครอ้างถึงและเปิดดูไม่ได้ ลบซ้ำทีหลังได้

## Tag และ payment method

- เก็บเป็นข้อความในรายการ (`text[]` และ `text`) ไม่ทำเป็น entity เพราะไม่มีกฎของตัวเอง ไม่มี autocomplete และไม่ถูกอ้างถึงจากที่อื่นนอกจากรายการและ recurring rule
- หลักคิด: ข้อมูลที่มีกฎของตัวเอง ถูกอ้างถึงจากหลายที่ หรือต้องค้นหาแยก ควรเป็นตาราง ถ้าเป็นแค่ค่าที่ติดมากับแถว เก็บเป็น column หรือ array
