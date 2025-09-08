**گرد آورندگان:** محمدامین عباس فر، میترا قلی پور

# مقدمه

<div dir="rtl">
Prisma یکORM مدرن و متن باز (Open
Source) برای
Node.js و
TypeScript است که هدف
اصلی آن، افزایش بهره وری
توسعه دهندگان در هنگام کار با پایگاه داده است. Prisma از سه بخش اصلی تشکیل شده است:
</div>

<ul dir="rtl">
<li>
  Prisma Client: یک کلاینت ORM تولید شونده خودکار
  (auto-generated) و
  نوع-امن (type-safe) برای زبان های برنامه نویسی مانند
  JavaScript و
  TypeScript که می توان
  برای اجرای دستوراتCRUD  (ایجاد،
  خواندن، به روزرسانی، حذف) روی پایگاه داده استفاده کرد.
</li>
<li>
  Prisma Migrate: یک سیستم قدرتمند مهاجرت
  (migration) برای
  مدیریت تغییرات در اسکیما (schema) در پایگاه داده. این سیستم به شما
  کمک می کند تاریخچه تغییرات مدل داده های خود را حفظ کنید و آنها را به صورت
  version control  شده اعمال کنید.
</li>
<li>
  Prisma Studio: یک رابط کاربری گرافیکی
  (GUI) برای مشاهده
  و ویرایش داده های موجود در پایگاه داده. این ابزار به شما امکان میدهد به
  راحتی رکوردها را بدون نیاز به نوشتن کوئری، مشاهده، ایجاد، ویرایش یا حذف
  کنید.
</li>
</ul>

<h1 dir="rtl">
ORM چیست؟
</h1>

در
علم کامپیوتر Object Relational Mapper یا به اختصار ORM، نرم افزاری
است که نمایش داده ها در پایگاه داده را به نمایش داده ها در برنامه شی گرا ترجمه
می کند. عموما این دو شکل از نمایش داده با یکدیگر سازگار نیستند، در نتیجه ORM تلاش میکند تا
سازگاری بین این دو را فراهم کند. از دیدگاه توسعه دهنده، ORM به شما کمک می
کند تا با داده هایی که در پایگاه داده ذخیره شده، مانند داده های داخلی برنامه شی
گرای خود رفتار کنید. هدف ORM این است که برنامه نویس بدون نیاز به یادگیری زبان مورد نیاز برای
کار با پایگاه های داده (مانند SQL)، بتواند با داده های درون آنها کار کند. به صورت کلی، ORM یک لایه
انتزاعی بین برنامه و پایگاه داده ایجاد میکند و تلاش میکند تا بازدهی برنامه نویس
را با حذف نیاز به نوشتن کد های تکراری افزایش دهد. هر چند استفاده از ORM منجر به بهبود
بهره وری توسعه دهنده می شود، اما استفاده از آن محدودیت هایی را در استفاده از دیتابیس
پدید می آورد. در تصویر زیر یک نمودار شماتیک از مصالحه بین بهره وری و آزادی عمل
را مشاهده می کنید.

![image](./images/orm_trade_off.png)

# مزایای استفاده از Prisma

* نوع-امنی
  (Type Safety): کلاینت Prisma بر اساس مدلهای داده به صورت خودکار تولید
  می شود. این یعنی اگر سعی کنید به فیلدی دسترسی پیدا کنید که در مدل شما وجود
  ندارد، یا نوع داده ای را اشتباه وارد کنید، کامپایلر (مثلا TypeScript) بلافاصله خطا میدهد و از بروز بسیاری از باگ ها در
  زمان اجرا  جلوگیری میکند.
* طراحی
  مبتنی بر اسکیما (Schema-Centric): مدل های داده در یک فایل قابل خواندن برای
  انسان به نام schema.prisma  تعریف می شوند. این فایل حاوی ساختار
  نگهداری داده است که هم مدل های داده و هم پایگاه داده
  از این ساختار پیروی میکنند.
* API های شهودی: نحوه نوشتن کوئری ها در
  Prisma بسیار شبیه
  به نحوه فکر کردن توسعه دهندگان است و خوانایی بالایی دارد.
* مهاجرت
  خودکار (Auto-Generated Migrations): Prisma
  Migrate بر
  اساس تغییرات شما در فایل schema.prisma، فایلهای مهاجرت
  SQL مناسب را به
  صورت خودکار تولید میکند.
* پشتیبانی
  از چندین پایگاه داده: Prisma از بسیاری از پایگاه های داده رابطه ای
  مانند PostgreSQL, MySQL, SQLite, SQL Server و همچنین
  پایگاه داده MongoDB که یک پایگاه داده غیر رابطه است، پشتیبانی
  میکند. در نتیجه
  این امکان را می دهد تا بدون تغییر چندانی در کد برنامه، بتوان پایگاه داده مورد
  استفاده را تغییر داد.

# نحوه استفاده از prisma

### ساخت و راه اندازی پروژه

ابتدا
به کمک کد زیر پروژه را راه اندازی کرده و پکیج های مربوطه را نصب کنید:

```bash
npm init -y
npm install prisma typescript ts-node @types/node nodemon --save-dev
npx tsc –init
```

سپس
با زدن دستور زیر فایل schema.prisma را ساخته و prisma را در پروژه خود راه اندازی کنید:

```bash
npx prisma init
```

وارد
فایل ساخته شده شوید. قسمت زیر نشان دهنده اطلاعات مربوط به اتصال به پایگاه داده
شماست:

```ts
datasource db {
  provider="postgresql"
  url=env("DATABASE_URL")
}
```

در
قسمت provider، نوع پایگاه داده خود را مشخص کنید. برای مثال در اینجا از پایگاه
داده postgresql استفاده شده است. در بخش url هم آدرس اتصال به پایگاه داده را وارد کنید. در اینجا برای حفاظت
از اطلاعات مربوطه، از فایل env. استفاده شده است و می توانید لینک اتصال به پایگاه داده را در فایل
.env به صورت زیر وارد کنید:

```ts
DATABASE_URL="postgres://USER:PASSWORD@HOST:PORT/DATABASE"
```

### ساخت جداول به کمک prisma migrate

در
مرحله بعد می خواهیم به کمک prisma migrate جداول دلخواه خود را با پایگاه
داده اضافه کنیم. برای این کار وارد فایل schema.prisma شده و ساختار جداول خود را وارد
می کنیم. به عنوان نمونه از ساختار زیر استفاده خواهیم کرد:

```ts
model Post {
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  title     String   @db.VarChar(255)
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
}

model Profile {
  id     Int     @id @default(autoincrement())
  bio    String?
  user   User    @relation(fields: [userId], references: [id])
  userId Int     @unique
}

model User {
  id      Int      @id @default(autoincrement())
  email   String   @unique
  name    String?
  posts   Post[]
  profile Profile?
}
```

توضیحات
مربوط به بخش های مختلف نحوه تعریف این ساختار در تصویر زیر آمده است.

![image](./images/schema_fields.webp)

در
آخر با استفاده از دستور prisma migrate این ساختار وارد پایگاه داده می شود و جداول مورد
نیاز ساخته می شوند:

```bash
npx prisma migrate dev --name init
npx prisma db push
```

### ساخت واسط Prisma Client

<div dir="rtl">
Prisma Client یک واسط برای تعامل با پایگاه داده است که به صورت
خودکار بر اساس ساختار تعریف شده در فایل schema.prisma ساخته می شود.
به کمک این واسط می توان دستورات CRUD را به صورت بهینه روی پایگاه داده
انجام داد. برای استفاده از Prisma Client ابتدا باید آن را نصب کنیم:
</div>

```bash
npm install @prisma/client
```

سپس
به کمک دستور زیر این client را بر اساس ساختار پایگاه داده خود تولید می کنیم:

```bash
npx prisma generate
```

نحوه عملکرد
prisma client و تعامل آن با فایل schema.prisma در تصویر زیر آمده است:

![image](./images/prisma_flow.webp)

### تعامل با پایگاه داده به کمک Prisma Client

در این
بخش به کمک client ساخته شده در بخش پیشین، تعدادی دستور روی پایگاه داده اجرا می
کنیم. برای این کار یک فایل نمونه با نام index.ts می سازیم و محتویات زیر را در
آن وارد می کنیم:

```ts
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

async function main() {
  await prisma.user.create({
    data: {
      name: 'Alice',
      email: 'alice@prisma.io',
      posts: {
        create: { title: 'Hello World' },
      },
      profile: {
        create: { bio: 'I like turtles' },
      },
    },
  })

  const allUsers = await prisma.user.findMany({
    include: {
      posts: true,
      profile: true,
    },
  })
  console.dir(allUsers, { depth: null })
}

main()
.catch(console.error)
.finally(() => prisma.$disconnect())

```

در
این برنامه یک نمونه از PrismaClient تولید کرده ایم و به کمک آن با دستور create، داده جدید
وارد جدول کرده ایم. سپس با دستور findMany، محتویات جدول user را دریافت کرده
ایم و سپس آن را نمایش داده ایم.

حال
با اجرای دستور زیر می توان این برنامه را اجرا نمود:

```bash
npx ts-node index.ts
```

خروجی
این برنامه مشابه خطوط زیر خواهد بود:

```ts
[
  {
    email: 'alice@prisma.io',
    id: 1,
    name: 'Alice',
    posts: [
      {
        content: null,
        createdAt: 2025-09-07T12:26:46.755Z,
        updatedAt: 2025-09-07T12:26:46.755Z,
        id: 1,
        published: false,
        title: 'Hello World',
        authorId: 1,
      }
    ],
    profile: {
      bio: 'I like turtles',
      id: 1,
      userId: 1,
    }
  }
]

```

به
عنوان نمونه دیگر می توان به کمک کد زیر یکی از پست ها را آپدیت نمود و نتیجه آن را مشاهده کرد:

```ts
async function main() {
  const post = await prisma.post.update({
    where: { id: 1 },
    data: { published: true },
  })
  console.log(post)
}
```

به
کمک prisma client می توان دستورات متنوعی را روی پایگاه داده اجرا کرد. لیست کامل
این دستورات به همراه نمونه های متعدد در مستندات prisma در این [لینک](https://www.prisma.io/docs/orm/prisma-client/queries) قابل مشاهده است.

# مراجع

[https://www.prisma.io/docs/orm/overview/introduction/what-is-prisma](https://www.prisma.io/docs/orm/overview/introduction/what-is-prisma)

[https://www.prisma.io/docs/orm/overview/introduction/why-prisma](https://www.prisma.io/docs/orm/overview/introduction/why-prisma)

[https://www.prisma.io/dataguide/types/relational/what-is-an-orm](https://www.prisma.io/dataguide/types/relational/what-is-an-orm)

[https://medium.com/@kemaltf_/learn-prisma-81a019e90b4f](https://medium.com/@kemaltf_/learn-prisma-81a019e90b4f)
