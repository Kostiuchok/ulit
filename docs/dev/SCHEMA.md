# Схема бази даних

> Перенесено з `CLAUDE.md` 2026-12-07 без змін тексту. Початковий знімок схеми; відтоді моделей і полів стало більше. Джерело правди — `apps/api/prisma/schema.prisma`; якщо розходиться, вірити коду.

## 🗄️ Схема бази даних (Prisma)

```prisma
model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String
  slug          String    @unique
  bio           String?
  avatarUrl     String?
  role          Role      @default(AUTHOR)
  books         Book[]
  orders        Order[]
  royalties     Royalty[]
  contractAcceptedAt DateTime?   // Дата акцепту публічної оферти
  createdAt     DateTime  @default(now())
}

model Book {
  id              String      @id @default(cuid())
  slug            String      @unique
  title           String
  description     String?
  authorId        String
  author          User        @relation(fields: [authorId], references: [id])
  status          BookStatus  @default(DRAFT)
  moderationStatus ModerationStatus @default(PENDING)
  isbn            String?     @unique
  coverUrl        String?
  originalDocxUrl String?
  // Формати
  pdfUrl          String?     // для онлайн перегляду
  epubUrl         String?
  fb2Url          String?
  mobiUrl         String?
  printPdfUrl     String?     // PDF/X-3 для типографії
  priceEbook      Decimal?
  pricePrint      Decimal?
  genre           String?
  language        String      @default("uk")
  pageCount       Int?
  // Стратегія дистрибуції
  distributionStrategy DistributionStrategy @default(WIDE)
  kdpSelectEnrolled    Boolean  @default(false)
  kdpSelectExpiry      DateTime?
  // Статуси на зовнішніх сервісах
  d2dStatus       ExternalStatus @default(NOT_SENT)
  d2dSentAt       DateTime?
  kdpStatus       ExternalStatus @default(NOT_SENT)
  kdpSentAt       DateTime?
  googleStatus    ExternalStatus @default(NOT_SENT)
  googleSentAt    DateTime?
  createdAt       DateTime    @default(now())
  publishedAt     DateTime?
}

model Order {
  id            String      @id @default(cuid())
  userId        String
  user          User        @relation(fields: [userId], references: [id])
  items         OrderItem[]
  total         Decimal
  status        OrderStatus @default(PENDING)
  paymentId     String?
  createdAt     DateTime    @default(now())
}

model OrderItem {
  id       String @id @default(cuid())
  orderId  String
  order    Order  @relation(fields: [orderId], references: [id])
  bookId   String
  format   String  // EPUB | FB2 | MOBI | PRINT
  price    Decimal
}

model Royalty {
  id        String   @id @default(cuid())
  authorId  String
  author    User     @relation(fields: [authorId], references: [id])
  bookId    String
  amount    Decimal
  source    String   // SITE | D2D | KDP | GOOGLE
  status    RoyaltyStatus @default(PENDING)
  paidAt    DateTime?
  createdAt DateTime @default(now())
}

enum BookStatus { DRAFT PROCESSING REVIEW PUBLISHED ARCHIVED }
enum ModerationStatus { PENDING APPROVED REJECTED }
enum DistributionStrategy { WIDE KDP_SELECT }
enum ExternalStatus { NOT_SENT SENT PUBLISHED ERROR }
enum Role { AUTHOR ADMIN }
enum OrderStatus { PENDING PAID FULFILLED CANCELLED }
enum RoyaltyStatus { PENDING PAID }
```
