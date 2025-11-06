🧠 CRM Core System — NestJS + Prisma
📘 Giới thiệu

Dự án này là phần core của hệ thống CRM (Customer Relationship Management) trong lĩnh vực clinic/spa.
Mục tiêu là hiểu và xây dựng chuẩn kiến trúc backend hiện đại với NestJS, bao gồm:

Thiết kế module hóa và có thể tái sử dụng.

Kết nối và thao tác database bằng Prisma ORM.

Xác thực và phân quyền bằng JWT.

Quản lý User, Patient, Brand, Branch, Appointment.

Áp dụng các khái niệm nâng cao: Middleware, Guards, Pipes, Exception Filters, Logger, Events, Auditing.

🏗️ Kiến trúc thư mục
src/
├── main.ts
├── app.module.ts
│
├── core/                       # Core reusable modules
│   ├── audit/                  # Theo dõi hành động (ai tạo, ai cập nhật)
│   ├── auth/                   # JWT strategy, decorators, guards
│   ├── database/               # PrismaModule + PrismaService
│   ├── events/                 # Domain events (Pub/Sub hoặc EventEmitter)
│   ├── filters/                # Exception filters (GlobalErrorFilter, HttpExceptionFilter)
│   ├── logger/                 # Logger service (winston hoặc built-in)
│   ├── middleware/             # Request logging, token check, ...
│   └── pipes/                  # Validate & transform input
│
├── modules/                    # Domain-level modules
│   ├── user/
│   ├── patient/
│   ├── brand/
│   ├── branch/
│   └── appointment/
│
└── config/
    ├── env/                    # ENV loader
    └── app.config.ts


📘 Tư tưởng: core = tầng nền hạ tầng (infrastructure), modules = tầng domain logic (business).

🗄️ Cấu trúc Database (Prisma Schema)
model User {
  id          String   @id @default(cuid())
  email       String   @unique
  password    String
  fullName    String
  role        Role     @default(USER)
  branchId    String?
  branch      Branch?  @relation(fields: [branchId], references: [id])
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model Patient {
  id          String   @id @default(cuid())
  fullName    String
  phone       String   @unique
  gender      String?
  dob         DateTime?
  brandId     String?
  brand       Brand?   @relation(fields: [brandId], references: [id])
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model Brand {
  id          String   @id @default(cuid())
  name        String   @unique
  branches    Branch[]
  patients    Patient[]
}

model Branch {
  id          String   @id @default(cuid())
  name        String
  brandId     String
  brand       Brand    @relation(fields: [brandId], references: [id])
  users       User[]
}

model Appointment {
  id          String   @id @default(cuid())
  patientId   String
  patient     Patient  @relation(fields: [patientId], references: [id])
  branchId    String
  branch      Branch   @relation(fields: [branchId], references: [id])
  date        DateTime
  status      String   @default("PENDING")
  createdAt   DateTime @default(now())
}

enum Role {
  ADMIN
  USER
}

🔐 Authentication (JWT)

Xác thực bằng JWT (JSON Web Token).

Chỉ Admin có thể tạo user (app không có trang đăng ký công khai).

Mọi API được bảo vệ bằng Guards.

Thông tin bí mật (DB, JWT_SECRET, PORT) được lưu trong .env.

Ví dụ .env:

DATABASE_URL="postgresql://user:pass@localhost:5432/crm"
JWT_SECRET="supersecret"
PORT=3000

🔍 Search & Indexing

Khi tìm bệnh nhân, app sẽ search theo số điện thoại hoặc tên.

Nếu đã có thì hiển thị thông tin bệnh nhân.

Nếu chưa có thì cho phép tạo mới và đặt lịch hẹn.

Dùng index trên phone để tối ưu tốc độ tìm kiếm.

🏥 Luồng nghiệp vụ cơ bản

Admin đăng nhập → tạo User cho từng Branch.

User đăng nhập → tra cứu Patient.

Nếu chưa có → tạo Patient mới.

User tạo Appointment (đặt lịch).

Prisma ORM ghi dữ liệu xuống DB.

Sau có thể mở rộng thêm bốc số hẹn (Queue System) cho từng branch.

⚙️ Các thành phần Core trong NestJS
Thành phần	Mục đích	Ví dụ trong dự án
Middleware	Chặn và xử lý request trước controller	Ghi log request, kiểm tra token
Guards	Kiểm tra quyền truy cập	Chỉ cho ADMIN tạo user
Pipes	Validate dữ liệu đầu vào	Validate DTO bằng class-validator
Filters	Bắt và xử lý lỗi toàn cục	HttpExceptionFilter format lỗi
Logger	Ghi log hệ thống	Log lỗi, hành động người dùng
Events	Kích hoạt sự kiện nội bộ	Ví dụ: khi tạo appointment thì bắn event
Audit	Ghi lại hành động người dùng	Ai tạo, ai sửa, lúc nào
Database (Prisma)	ORM kết nối DB	CRUD cho các entity
🚀 Hướng dẫn khởi tạo
# 1. Cài dependencies
npm install

# 2. Cấu hình database và migrate
npx prisma migrate dev --name init

# 3. Sinh Prisma Client
npx prisma generate

# 4. Tạo dữ liệu mẫu (tùy chọn)
npx prisma db seed

# 5. Chạy server
npm run start:dev

🧩 Roadmap học tập & build
Giai đoạn	Mục tiêu	Mô tả
✅ Giai đoạn 1	Cấu hình Prisma + DB schema	Tạo bảng, migrate, test query
✅ Giai đoạn 2	JWT Auth cơ bản	Login, validate user, trả token
⚙️ Giai đoạn 3	Tạo modules: User, Patient, Appointment	CRUD và liên kết
⚙️ Giai đoạn 4	Học & implement Middleware, Guards, Pipes, Filters	Áp dụng vào API thực tế
⚙️ Giai đoạn 5	Tích hợp Logger + Audit + Event	Ghi log & tracking actions
🧩 Giai đoạn 6	Tối ưu: search index, queue, caching	Mở rộng CRM hoàn chỉnh
🧠 Ghi chú học tập

Tách core/ ra để có thể tái sử dụng trong các dự án NestJS khác.

Mọi thứ trong core/ không phụ thuộc vào domain (brand, patient, …).

modules/ chỉ import từ core/, không ngược lại.

Áp dụng Clean Architecture / Domain-driven pattern để dễ mở rộng.