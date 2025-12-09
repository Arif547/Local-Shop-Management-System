ব্যবহারিক কাজের সুবিধার্থে আমি আপনার দেওয়া API রেফারেন্সটিকে একটি সম্পূর্ণ `README.md` ফাইলে রূপান্তর করে দিচ্ছি। আপনি এই ফাইলটি আপনার প্রজেক্টের রুট ডিরেক্টরিতে ব্যবহার করতে পারবেন।

````markdown
# 🛍️ লোকাল শপ ম্যানেজমেন্ট সিস্টেম (Local Shop Management System) API

এই ডকুমেন্টটি লোকাল শপ ম্যানেজমেন্ট সিস্টেমের জন্য একটি সম্পূর্ণ API রেফারেন্স এবং সেটআপ গাইড হিসেবে কাজ করবে।

## বিষয়বস্তু

1. [ওভারভিউ ও কনভেনশন](#1-ওভারভিউ-ও-কনভেনশন)
2. [গেটিং স্টার্টেড / সেটআপ](#2-গেটিং-স্টার্টেড--সেটআপ)
3. [ডেটাবেস স্কিমা](#3-ডেটাবেস-স্কিমা)
4. [প্রমাণীকরণ (Authentication)](#4-প্রমাণীকরণ-authentication)
5. [ত্রুটি ও ভ্যালিডেশন](#5-ত্রুটি-ও-ভ্যালিডেশন)
6. [এন্ডপয়েন্ট রেফারেন্স](#6-এন্ডপয়েন্ট-রেফারেন্স)
    * [AUTH](#auth)
    * [CUSTOMERS](#customers)
    * [PRODUCTS ও STOCK](#products-ও-stock)
    * [SALES (INVOICES)](#sales-invoices)
    * [PAYMENTS & LOOKUP](#payments--lookup)
    * [REPORTS](#reports)
7. [উদাহরণ ফ্লো (cURL)](#7-উদাহরণ-ফ্লো-curl)
8. [গুরুত্বপূর্ণ ডেভেলপমেন্ট নোটস](#8-গুরুত্বপূর্ণ-ডেভেলপমেন্ট-নোটস)

---

## ১. ওভারভিউ ও কনভেনশন

এই APIটি স্থানীয় দোকান পরিচালনার জন্য তৈরি করা হয়েছে, যেখানে গ্রাহক, পণ্য, স্টক, এবং বিক্রয় ব্যবস্থাপনা করা যায়।

* **বেস URL:** `http://localhost:5000/api/v1`
* **অথেনটিকেশন:** JWT Bearer Token.
    * **হেডার:** `Authorization: Bearer <token>`
* **ব্যবহারকারীর রোল:** `admin`, `staff`, `customer`
* **ডেটা ফরম্যাট:** ISO 8601 (তারিখ), JSON (ডেটা)।
* **প্যাজিনেশন:** `page` (ডিফল্ট: 1), `limit` (ডিফল্ট: 20)

## ২. গেটিং স্টার্টেড / সেটআপ

### 🛠️ এনভায়রনমেন্ট ভ্যারিয়েবলস

প্রজেক্ট রুট ফোল্ডারে একটি `.env` ফাইল তৈরি করুন:

```env
PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/shopdb
JWT_SECRET=your_strong_jwt_secret_key
JWT_EXPIRES_IN=3600
NODE_ENV=development
````

### 🚀 রান করার ধাপসমূহ

1.  প্যাকেজ ইনস্টল: `npm install`
2.  PostgreSQL ডেটাবেস তৈরি করুন।
3.  [ডেটাবেস স্কিমা](https://www.google.com/search?q=%233-%E0%A6%A1%E0%A7%87%E0%A6%9F%E0%A6%BE%E0%A6%AC%E0%A7%87%E0%A6%B8-%E0%A6%B8%E0%A7%8D%E0%A6%95%E0%A6%BF%E0%A6%AE%E0%A6%BE) অনুযায়ী SQL রান করুন।
4.  সার্ভার শুরু করুন: `npm run dev` (অথবা আপনার নির্ধারিত স্টার্ট কমান্ড)

-----

## ৩. ডেটাবেস স্কিমা

PostgreSQL-এর জন্য প্রস্তাবিত সরলীকৃত স্কিমা:

```sql
-- users (staff & admin)
CREATE TABLE users ( id SERIAL PRIMARY KEY, name VARCHAR(255) NOT NULL, email VARCHAR(255) UNIQUE NOT NULL, password VARCHAR(255) NOT NULL, role VARCHAR(20) NOT NULL );

-- customers
CREATE TABLE customers ( id SERIAL PRIMARY KEY, name VARCHAR(255) NOT NULL, phone VARCHAR(50) UNIQUE, email VARCHAR(255) UNIQUE, address TEXT, total_due NUMERIC(12,2) DEFAULT 0 );

-- products
CREATE TABLE products ( id SERIAL PRIMARY KEY, name VARCHAR(255) NOT NULL, category VARCHAR(100), sku VARCHAR(100) UNIQUE, description TEXT, price NUMERIC(12,2) NOT NULL DEFAULT 0, stock INTEGER NOT NULL DEFAULT 0, is_archived BOOLEAN DEFAULT FALSE );

-- sales (invoices)
CREATE TABLE sales ( id SERIAL PRIMARY KEY, customer_id INTEGER REFERENCES customers(id) ON DELETE SET NULL, total_amount NUMERIC(12,2) NOT NULL, paid_amount NUMERIC(12,2) NOT NULL DEFAULT 0, due_amount NUMERIC(12,2) NOT NULL DEFAULT 0, served_by INTEGER REFERENCES users(id) );

-- sale_items
CREATE TABLE sale_items ( id SERIAL PRIMARY KEY, sale_id INTEGER REFERENCES sales(id) ON DELETE CASCADE, product_id INTEGER REFERENCES products(id), quantity INTEGER NOT NULL, price NUMERIC(12,2) NOT NULL );

-- stock_history
CREATE TABLE stock_history ( id SERIAL PRIMARY KEY, product_id INTEGER REFERENCES products(id), quantity INTEGER NOT NULL, type VARCHAR(10) NOT NULL, note TEXT );

-- payments (customer payments)
CREATE TABLE payments ( id SERIAL PRIMARY KEY, customer_id INTEGER REFERENCES customers(id), amount NUMERIC(12,2) NOT NULL, payment_method VARCHAR(50), note TEXT );
```

-----

## ৪. প্রমাণীকরণ (Authentication)

| মেথড | রুট | বিবরণ | অ্যাক্সেস | বডি/নোটস |
| :--- | :--- | :--- | :--- | :--- |
| **POST** | `/auth/signup` | স্টাফ/অ্যাডমিন তৈরি। | Admin-Only | `{ name, email, password, role }` |
| **POST** | `/auth/signin` | ইউজার লগইন। JWT টোকেন রিটার্ন করে। | Public | `{ email, password }` |

-----

## ৫. ত্রুটি ও ভ্যালিডেশন

### স্ট্যান্ডার্ড এরর রেসপন্স

```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Product stock is insufficient",
    "details": [ /* ... */ ]
  }
}
```

### HTTP কোড ম্যাপিং

| কোড | মানে |
| :--- | :--- |
| **200** | OK |
| **201** | Created |
| **400** | Bad Request (ভ্যালিডেশন ব্যর্থ) |
| **401** | Unauthorized (টোকেন নেই বা অবৈধ) |
| **403** | Forbidden (রোল অনুমোদিত নয়) |
| **409** | Conflict (ডুপ্লিকেট ডেটা, যেমন: ইউনিক ইমেইল) |

-----

## ৬. এন্ডপয়েন্ট রেফারেন্স

### AUTH

  * **POST** `/auth/signup`
  * **POST** `/auth/signin`

### CUSTOMERS

| মেথড | রুট | অ্যাক্সেস | নোটস |
| :--- | :--- | :--- | :--- |
| **POST** | `/customers` | Staff/Admin | নতুন গ্রাহক তৈরি। |
| **GET** | `/customers` | Staff/Admin | ক্যোয়ারি ফিল্টার (`q`, `phone`, `page`, `limit`) সহ তালিকা। |
| **GET** | `/customers/:id` | Staff/Admin | একক গ্রাহক বিবরণ, `total_due` সহ। |
| **GET** | `/customers/:id/history` | Staff/Admin/Customer | গ্রাহকের বিক্রয় ইতিহাস। |
| **PUT** | `/customers/:id` | Staff/Admin | গ্রাহকের তথ্য আপডেট। |
| **DELETE**| `/customers/:id` | Admin-Only | বকেয়া পাওনা থাকলে ডিলিট প্রিভেন্ট করতে হবে। |

### PRODUCTS ও STOCK

| মেথড | রুট | অ্যাক্সেস | নোটস |
| :--- | :--- | :--- | :--- |
| **POST** | `/products` | Admin-Only | নতুন পণ্য যোগ। `{ name, price, stock, sku }` |
| **GET** | `/products` | Public | ক্যোয়ারি ফিল্টার (`q`, `category`, `in_stock`) সহ তালিকা। |
| **PUT** | `/products/:id` | Admin-Only | পণ্য আপডেট। স্টক পরিবর্তন হলে `stock_history` রেকর্ড করুন। |
| **DELETE**| `/products/:id` | Admin-Only | `is_archived = true` ব্যবহার করুন। |
| **POST** | `/products/:id/stock-in` | Staff/Admin | স্টক ইনক্রিমেন্ট। `{ quantity, note }` |
| **POST** | `/products/:id/stock-out`| Staff/Admin | ম্যানুয়াল স্টক ডিক্রিমেন্ট। `{ quantity, note }` |

### SALES (INVOICES)

| মেথড | রুট | অ্যাক্সেস | নোটস |
| :--- | :--- | :--- | :--- |
| **POST** | `/sales` | Staff/Admin | **কোর রুট:** নতুন বিক্রয় তৈরি। এটি অবশ্যই একটি **এটমিক ট্রানজাকশন** হবে (স্টক হ্রাস, ইনভয়েস তৈরি, বকেয়া আপডেট)। |
| **GET** | `/sales` | Staff/Admin | বিক্রয় তালিকা। (`customer_id`, `from`, `to` ফিল্টার)। |
| **GET** | `/sales/:id` | Staff/Admin | একক বিক্রয়ের বিস্তারিত তথ্য। |

### PAYMENTS & LOOKUP

| মেথড | রুট | অ্যাক্সেস | নোটস |
| :--- | :--- | :--- | :--- |
| **POST** | `/customers/:id/payments` | Staff/Admin | গ্রাহকের বকেয়া পরিশোধ রেকর্ড। `{ amount, payment_method }`। `customers.total_due` হ্রাস করবে। |
| **GET** | `/lookup/customers` | Staff/Admin | ফোন, ইমেইল বা `q` (জেনেরিক) দিয়ে দ্রুত গ্রাহক অনুসন্ধান। |

### REPORTS

| মেথড | রুট | অ্যাক্সেস | আউটপুট |
| :--- | :--- | :--- | :--- |
| **GET** | `/reports/daily-sales` | Staff/Admin | মোট রাজস্ব, মোট বিক্রয়, শীর্ষ পণ্য। |
| **GET** | `/reports/stock` | Staff/Admin | লো-স্টক আইটেম তালিকা (`threshold` প্যারামিটার)। |
| **GET** | `/reports/customer-due` | Staff/Admin | বকেয়া পাওনাদার গ্রাহকদের তালিকা। |

-----

## ৭. উদাহরণ ফ্লো (cURL)

### ১) স্টাফ সাইনইন

```bash
curl -X POST http://localhost:5000/api/v1/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"staff@shop.com","password":"pass"}'
```

### ২) কাস্টমার লুকআপ (ফোন দিয়ে)

```bash
curl "http://localhost:5000/api/v1/lookup/customers?phone=01711223344" \
 -H "Authorization: Bearer <staff-token>"
```

### ৩) বিক্রয় তৈরি (Atomic Sale)

```bash
curl -X POST http://localhost:5000/api/v1/sales \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <staff-token>" \
  -d '{
    "customer_id": 5,
    "items":[
      {"product_id":3,"quantity":2},
      {"product_id":7,"quantity":1}
    ],
    "paid_amount": 1200.0,
    "payment_method":"cash"
  }'
```

-----

## ৮. গুরুত্বপূর্ণ ডেভেলপমেন্ট নোটস

  * **ট্রানজাকশন:** `POST /sales` রুটটি ডেটাবেস ট্রানজাকশনের (Transaction) মধ্যে রাখতে হবে।
  * **কনকারেন্সি:** স্টক ভ্যালিডেশন এবং আপডেট করার সময় রেস কন্ডিশন এড়াতে **`SELECT ... FOR UPDATE`** ব্যবহার করুন।
  * **নিরাপত্তা:** পাসওয়ার্ডের মতো সংবেদনশীল ডেটা এনক্রিপ্ট করুন এবং API রেসপন্সে কখনও রিটার্ন করবেন না।
  * **এক্সটেনশন:** Receipt PDF তৈরি, Barcode/QR সাপোর্ট, CSV এক্সপোর্ট বা ওয়েবহুক ভবিষ্যতে যোগ করা যেতে পারে।

<!-- end list -->

```
```