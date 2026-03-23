# API Contract - Coffee Shop POS

## 1. Base URL dan Versioning

Base path semua endpoint:

```text
/api/v1
```

Contoh:

```text
https://pos.example.com/api/v1
```

Catatan:
- Semua response format JSON.
- Semua nominal uang menggunakan integer (`BIGINT`) dalam satuan terkecil.
- Semua timestamp menggunakan ISO 8601 UTC, contoh: `2026-03-23T10:30:00Z`.

## 2. Authentication

Untuk endpoint protected, kirim header:

```http
Authorization: Bearer <access_token>
Content-Type: application/json
Accept: application/json
```

Role:
- `Public`: tidak perlu token.
- `Owner`: endpoint domain owner.
- `Cashier`: endpoint domain cashier.

## 3. Standard Response Format

Gunakan format ini secara konsisten.

### Sukses

```json
{
  "success": true,
  "message": "Request berhasil",
  "data": {}
}
```

### Sukses Dengan List

```json
{
  "success": true,
  "message": "Data berhasil diambil",
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

### Error Validasi

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": {
    "field_name": [
      "field_name is required"
    ]
  }
}
```

### Error Umum

```json
{
  "success": false,
  "message": "Data not found"
}
```

### HTTP Status Code

- `200`: sukses `GET` dan `PUT`
- `201`: sukses `POST` (create)
- `400`: request tidak valid
- `401`: tidak ada token atau token expired
- `403`: token valid tapi tidak punya akses
- `404`: data tidak ditemukan
- `422`: validasi gagal
- `429`: rate limit
- `500`: server error

## 4. Daftar Endpoint

## Auth (Public)

### POST `/api/v1/auth/login`

Akses: Public

Request body:

```json
{
  "username": "owner",
  "password": "secret123"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "access_token": "jwt-access-token",
    "refresh_token": "jwt-refresh-token",
    "expires_in": 3600,
    "user": {
      "id": "7d257e1d-95fc-402d-bf7f-a50f89d1d8ba",
      "name": "Owner Utama",
      "username": "owner",
      "role": "OWNER",
      "is_active": true
    }
  }
}
```

Kemungkinan response error:
- `400`, `401`, `422`, `429`, `500`

### POST `/api/v1/auth/refresh`

Akses: Public

Request body:

```json
{
  "refresh_token": "jwt-refresh-token"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Token berhasil diperbarui",
  "data": {
    "access_token": "new-jwt-access-token",
    "refresh_token": "new-jwt-refresh-token",
    "expires_in": 3600
  }
}
```

Kemungkinan response error:
- `400`, `401`, `422`, `429`, `500`

### POST `/api/v1/auth/logout`

Akses: Public

Request body:

```json
{
  "refresh_token": "jwt-refresh-token"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Logout berhasil",
  "data": {}
}
```

Kemungkinan response error:
- `400`, `401`, `422`, `429`, `500`

## Categories (Owner)

### GET `/api/v1/owner/categories`

Akses: Owner

Query params:

```json
{
  "page": 1,
  "limit": 20,
  "search": "coffee",
  "is_active": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Daftar kategori berhasil diambil",
  "data": [
    {
      "id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
      "name": "Coffee",
      "description": "Minuman kopi",
      "is_active": true,
      "created_at": "2026-03-23T10:00:00Z",
      "updated_at": "2026-03-23T10:00:00Z",
      "deleted_at": null
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

Kemungkinan response error:
- `401`, `403`, `429`, `500`

### POST `/api/v1/owner/categories`

Akses: Owner

Request body:

```json
{
  "name": "Coffee",
  "description": "Minuman kopi",
  "is_active": true
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Kategori berhasil dibuat",
  "data": {
    "id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
    "name": "Coffee",
    "description": "Minuman kopi",
    "is_active": true,
    "created_at": "2026-03-23T10:00:00Z",
    "updated_at": "2026-03-23T10:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### PUT `/api/v1/owner/categories/:id`

Akses: Owner

Request body:

```json
{
  "name": "Coffee Beans",
  "description": "Kategori biji kopi",
  "is_active": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Kategori berhasil diperbarui",
  "data": {
    "id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
    "name": "Coffee Beans",
    "description": "Kategori biji kopi",
    "is_active": true,
    "updated_at": "2026-03-23T11:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### DELETE `/api/v1/owner/categories/:id`

Akses: Owner

Request body:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Kategori berhasil dihapus",
  "data": {
    "id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
    "deleted_at": "2026-03-23T11:05:00Z"
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

## Products (Owner)

### GET `/api/v1/owner/products`

Akses: Owner

Query params:

```json
{
  "page": 1,
  "limit": 20,
  "search": "latte",
  "category_id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
  "is_available": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Daftar produk berhasil diambil",
  "data": [
    {
      "id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
      "category_id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
      "sku": "COF-001",
      "name": "Cafe Latte",
      "description": "Espresso dan susu",
      "image_url": "https://cdn.example.com/products/latte.jpg",
      "price": 35000,
      "track_stock": true,
      "is_available": true,
      "created_at": "2026-03-23T10:00:00Z",
      "updated_at": "2026-03-23T10:00:00Z",
      "deleted_at": null
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

Kemungkinan response error:
- `401`, `403`, `429`, `500`

### GET `/api/v1/owner/products/:id`

Akses: Owner

Query params:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Detail produk berhasil diambil",
  "data": {
    "id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "category_id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
    "sku": "COF-001",
    "name": "Cafe Latte",
    "description": "Espresso dan susu",
    "image_url": "https://cdn.example.com/products/latte.jpg",
    "price": 35000,
    "track_stock": true,
    "is_available": true,
    "created_at": "2026-03-23T10:00:00Z",
    "updated_at": "2026-03-23T10:00:00Z",
    "deleted_at": null
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

### POST `/api/v1/owner/products`

Akses: Owner

Request body:

```json
{
  "category_id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
  "sku": "COF-001",
  "name": "Cafe Latte",
  "description": "Espresso dan susu",
  "image_url": "https://cdn.example.com/products/latte.jpg",
  "price": 35000,
  "track_stock": true,
  "is_available": true
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Produk berhasil dibuat",
  "data": {
    "id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "category_id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
    "sku": "COF-001",
    "name": "Cafe Latte",
    "price": 35000,
    "track_stock": true,
    "is_available": true,
    "created_at": "2026-03-23T10:00:00Z",
    "updated_at": "2026-03-23T10:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### PUT `/api/v1/owner/products/:id`

Akses: Owner

Request body:

```json
{
  "category_id": "c00e34ab-5d7b-44a2-8be8-c23fba830562",
  "sku": "COF-001",
  "name": "Iced Cafe Latte",
  "description": "Espresso, susu, es",
  "image_url": "https://cdn.example.com/products/iced-latte.jpg",
  "price": 38000,
  "track_stock": true,
  "is_available": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Produk berhasil diperbarui",
  "data": {
    "id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "name": "Iced Cafe Latte",
    "price": 38000,
    "is_available": true,
    "updated_at": "2026-03-23T11:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### DELETE `/api/v1/owner/products/:id`

Akses: Owner

Request body:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Produk berhasil dihapus",
  "data": {
    "id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "deleted_at": "2026-03-23T11:05:00Z"
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

## Stock (Owner)

### GET `/api/v1/owner/products/:id/stock`

Akses: Owner

Query params:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Stok produk berhasil diambil",
  "data": {
    "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "current_quantity": 25,
    "minimum_quantity": 10,
    "last_movement_at": "2026-03-23T11:10:00Z"
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

### POST `/api/v1/owner/products/:id/stock/adjustment`

Akses: Owner

Request body:

```json
{
  "type": "adjustment",
  "quantity": -3,
  "note": "Koreksi stok fisik"
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Adjustment stok berhasil dicatat",
  "data": {
    "movement_id": "88474ab5-3545-49f6-b04c-f91578ef7e6f",
    "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "type": "adjustment",
    "quantity": -3,
    "note": "Koreksi stok fisik",
    "created_by": "7d257e1d-95fc-402d-bf7f-a50f89d1d8ba",
    "created_at": "2026-03-23T11:15:00Z",
    "current_quantity": 22
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### GET `/api/v1/owner/products/:id/stock/movements`

Akses: Owner

Query params:

```json
{
  "page": 1,
  "limit": 20,
  "type": "sale",
  "start_date": "2026-03-01",
  "end_date": "2026-03-31"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Riwayat pergerakan stok berhasil diambil",
  "data": [
    {
      "id": "88474ab5-3545-49f6-b04c-f91578ef7e6f",
      "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
      "type": "sale",
      "quantity": -2,
      "note": "Reduce from paid order",
      "created_by": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
      "created_at": "2026-03-23T11:20:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

## Tables (Owner)

### GET `/api/v1/owner/tables`

Akses: Owner

Query params:

```json
{
  "page": 1,
  "limit": 20,
  "search": "A1",
  "is_active": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Daftar meja berhasil diambil",
  "data": [
    {
      "id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
      "table_code": "A1",
      "display_name": "Meja A1",
      "capacity": 4,
      "is_active": true,
      "created_at": "2026-03-23T10:00:00Z",
      "updated_at": "2026-03-23T10:00:00Z",
      "deleted_at": null
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

Kemungkinan response error:
- `401`, `403`, `429`, `500`

### POST `/api/v1/owner/tables`

Akses: Owner

Request body:

```json
{
  "table_code": "A1",
  "display_name": "Meja A1",
  "capacity": 4,
  "is_active": true
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Meja berhasil dibuat",
  "data": {
    "id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
    "table_code": "A1",
    "display_name": "Meja A1",
    "capacity": 4,
    "is_active": true,
    "created_at": "2026-03-23T10:00:00Z",
    "updated_at": "2026-03-23T10:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### PUT `/api/v1/owner/tables/:id`

Akses: Owner

Request body:

```json
{
  "table_code": "A1",
  "display_name": "Meja Area Depan",
  "capacity": 4,
  "is_active": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Meja berhasil diperbarui",
  "data": {
    "id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
    "display_name": "Meja Area Depan",
    "capacity": 4,
    "is_active": true,
    "updated_at": "2026-03-23T11:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### DELETE `/api/v1/owner/tables/:id`

Akses: Owner

Request body:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Meja berhasil dihapus",
  "data": {
    "id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
    "deleted_at": "2026-03-23T11:05:00Z"
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

## Cashier Management (Owner)

### GET `/api/v1/owner/cashiers`

Akses: Owner

Query params:

```json
{
  "page": 1,
  "limit": 20,
  "search": "andi",
  "is_active": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Daftar cashier berhasil diambil",
  "data": [
    {
      "id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
      "name": "Andi",
      "username": "andi",
      "role": "CASHIER",
      "is_active": true,
      "created_at": "2026-03-23T09:00:00Z",
      "updated_at": "2026-03-23T09:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

Kemungkinan response error:
- `401`, `403`, `429`, `500`

### POST `/api/v1/owner/cashiers`

Akses: Owner

Request body:

```json
{
  "name": "Andi",
  "username": "andi",
  "password": "cashier123",
  "is_active": true
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Cashier berhasil dibuat",
  "data": {
    "id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "name": "Andi",
    "username": "andi",
    "role": "CASHIER",
    "is_active": true,
    "created_at": "2026-03-23T09:00:00Z",
    "updated_at": "2026-03-23T09:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### PUT `/api/v1/owner/cashiers/:id`

Akses: Owner

Request body:

```json
{
  "name": "Andi Pratama",
  "username": "andi",
  "password": "optional-new-password"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Cashier berhasil diperbarui",
  "data": {
    "id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "name": "Andi Pratama",
    "username": "andi",
    "updated_at": "2026-03-23T11:10:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### PATCH `/api/v1/owner/cashiers/:id/toggle-status`

Akses: Owner

Request body:

```json
{
  "is_active": false
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Status cashier berhasil diubah",
  "data": {
    "id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "is_active": false,
    "updated_at": "2026-03-23T11:15:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

## Promos (Owner)

### GET `/api/v1/owner/promos`

Akses: Owner

Query params:

```json
{
  "page": 1,
  "limit": 20,
  "search": "hemat",
  "is_active": true,
  "current_only": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Daftar promo berhasil diambil",
  "data": [
    {
      "id": "72866ad6-9298-4577-b578-a3d9864ec023",
      "code": "HEMAT10",
      "name": "Diskon 10 Persen",
      "description": "Promo weekday",
      "discount_type": "PERCENTAGE",
      "discount_percentage_bp": 1000,
      "discount_nominal_amount": null,
      "min_purchase_amount": 50000,
      "start_at": "2026-03-20T00:00:00Z",
      "end_at": "2026-03-31T23:59:59Z",
      "is_active": true,
      "created_at": "2026-03-20T00:00:00Z",
      "updated_at": "2026-03-20T00:00:00Z",
      "deleted_at": null
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

Kemungkinan response error:
- `401`, `403`, `429`, `500`

### POST `/api/v1/owner/promos`

Akses: Owner

Request body:

```json
{
  "code": "HEMAT10",
  "name": "Diskon 10 Persen",
  "description": "Promo weekday",
  "discount_type": "PERCENTAGE",
  "discount_percentage_bp": 1000,
  "discount_nominal_amount": null,
  "min_purchase_amount": 50000,
  "start_at": "2026-03-20T00:00:00Z",
  "end_at": "2026-03-31T23:59:59Z",
  "is_active": true
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Promo berhasil dibuat",
  "data": {
    "id": "72866ad6-9298-4577-b578-a3d9864ec023",
    "code": "HEMAT10",
    "name": "Diskon 10 Persen",
    "is_active": true,
    "created_at": "2026-03-20T00:00:00Z",
    "updated_at": "2026-03-20T00:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### PUT `/api/v1/owner/promos/:id`

Akses: Owner

Request body:

```json
{
  "code": "HEMAT10",
  "name": "Diskon Weekday 10 Persen",
  "description": "Promo weekday all menu",
  "discount_type": "PERCENTAGE",
  "discount_percentage_bp": 1000,
  "discount_nominal_amount": null,
  "min_purchase_amount": 50000,
  "start_at": "2026-03-20T00:00:00Z",
  "end_at": "2026-03-31T23:59:59Z",
  "is_active": true
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Promo berhasil diperbarui",
  "data": {
    "id": "72866ad6-9298-4577-b578-a3d9864ec023",
    "name": "Diskon Weekday 10 Persen",
    "is_active": true,
    "updated_at": "2026-03-23T11:20:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### DELETE `/api/v1/owner/promos/:id`

Akses: Owner

Request body:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Promo berhasil dihapus",
  "data": {
    "id": "72866ad6-9298-4577-b578-a3d9864ec023",
    "deleted_at": "2026-03-23T11:25:00Z"
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

## Reports (Owner)

### GET `/api/v1/owner/reports/revenue`

Akses: Owner

Query params:

```json
{
  "start_date": "2026-03-01",
  "end_date": "2026-03-31",
  "group_by": "daily"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Laporan revenue berhasil diambil",
  "data": {
    "daily_revenue": 2500000,
    "weekly_revenue": 14500000,
    "monthly_revenue": 62000000,
    "total_orders": 420
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### GET `/api/v1/owner/reports/top-products`

Akses: Owner

Query params:

```json
{
  "start_date": "2026-03-01",
  "end_date": "2026-03-31",
  "limit": 10
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Laporan produk terlaris berhasil diambil",
  "data": [
    {
      "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
      "product_name": "Cafe Latte",
      "quantity_sold": 120,
      "total_sales": 4560000
    }
  ]
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### GET `/api/v1/owner/reports/cashier-summary`

Akses: Owner

Query params:

```json
{
  "start_date": "2026-03-01",
  "end_date": "2026-03-31"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Laporan cashier summary berhasil diambil",
  "data": [
    {
      "cashier_id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
      "cashier_name": "Andi",
      "total_orders": 85,
      "total_sales": 12850000
    }
  ]
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### GET `/api/v1/owner/reports/export`

Akses: Owner

Query params:

```json
{
  "type": "revenue",
  "start_date": "2026-03-01",
  "end_date": "2026-03-31",
  "format": "csv"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Export laporan berhasil dibuat",
  "data": {
    "file_name": "report-revenue-2026-03.csv",
    "content_type": "text/csv",
    "download_url": "https://pos.example.com/downloads/report-revenue-2026-03.csv"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

## Shifts (Cashier)

### POST `/api/v1/cashier/shifts/open`

Akses: Cashier

Request body:

```json
{
  "opening_cash": 500000
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Shift berhasil dibuka",
  "data": {
    "id": "d582e1d8-72eb-4399-b123-af919f95eb43",
    "cashier_id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "opening_cash": 500000,
    "closing_cash": null,
    "total_sales": 0,
    "status": "open",
    "opened_at": "2026-03-23T08:00:00Z",
    "closed_at": null
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### POST `/api/v1/cashier/shifts/close`

Akses: Cashier

Request body:

```json
{
  "closing_cash": 3000000
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Shift berhasil ditutup",
  "data": {
    "id": "d582e1d8-72eb-4399-b123-af919f95eb43",
    "cashier_id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "opening_cash": 500000,
    "closing_cash": 3000000,
    "total_sales": 2500000,
    "status": "closed",
    "opened_at": "2026-03-23T08:00:00Z",
    "closed_at": "2026-03-23T17:00:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### GET `/api/v1/cashier/shifts/current`

Akses: Cashier

Query params:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Shift aktif berhasil diambil",
  "data": {
    "id": "d582e1d8-72eb-4399-b123-af919f95eb43",
    "cashier_id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "opening_cash": 500000,
    "closing_cash": null,
    "total_sales": 2500000,
    "status": "open",
    "opened_at": "2026-03-23T08:00:00Z",
    "closed_at": null
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

## Orders (Cashier)

### POST `/api/v1/cashier/orders`

Akses: Cashier

Request body:

```json
{
  "table_id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
  "items": [
    {
      "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
      "quantity": 2
    }
  ]
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Order berhasil dibuat",
  "data": {
    "id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "shift_id": "d582e1d8-72eb-4399-b123-af919f95eb43",
    "table_id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
    "cashier_id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "promo_id": null,
    "status": "draft",
    "subtotal": 70000,
    "discount_amount": 0,
    "total": 70000,
    "payment_method": null,
    "midtrans_order_id": null,
    "created_at": "2026-03-23T10:40:00Z",
    "updated_at": "2026-03-23T10:40:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

### GET `/api/v1/cashier/orders/:id`

Akses: Cashier

Query params:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Detail order berhasil diambil",
  "data": {
    "id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "shift_id": "d582e1d8-72eb-4399-b123-af919f95eb43",
    "table_id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
    "cashier_id": "70a4f3c7-9e98-4f7e-a7f7-a7c2a89bfa9d",
    "promo_id": null,
    "status": "draft",
    "subtotal": 70000,
    "discount_amount": 0,
    "total": 70000,
    "payment_method": null,
    "midtrans_order_id": null,
    "items": [
      {
        "id": "6575eea3-d4cf-4043-afd0-7490d4c3d499",
        "order_id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
        "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
        "quantity": 2,
        "price": 35000,
        "subtotal": 70000,
        "created_at": "2026-03-23T10:40:00Z"
      }
    ],
    "created_at": "2026-03-23T10:40:00Z",
    "updated_at": "2026-03-23T10:40:00Z"
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

### POST `/api/v1/cashier/orders/:id/items`

Akses: Cashier

Request body:

```json
{
  "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
  "quantity": 1
}
```

Success response (`201`):

```json
{
  "success": true,
  "message": "Item order berhasil ditambahkan",
  "data": {
    "id": "f3d54d2f-68ef-4d72-b360-fc8fb7bf877f",
    "order_id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "quantity": 1,
    "price": 35000,
    "subtotal": 35000,
    "created_at": "2026-03-23T10:45:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### PUT `/api/v1/cashier/orders/:id/items/:item_id`

Akses: Cashier

Request body:

```json
{
  "quantity": 3
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Item order berhasil diperbarui",
  "data": {
    "id": "f3d54d2f-68ef-4d72-b360-fc8fb7bf877f",
    "order_id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "product_id": "4bcd8708-8f45-43bf-a266-931e79f17cc4",
    "quantity": 3,
    "price": 35000,
    "subtotal": 105000
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### DELETE `/api/v1/cashier/orders/:id/items/:item_id`

Akses: Cashier

Request body:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Item order berhasil dihapus",
  "data": {
    "id": "f3d54d2f-68ef-4d72-b360-fc8fb7bf877f"
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

### POST `/api/v1/cashier/orders/:id/promo`

Akses: Cashier

Request body:

```json
{
  "promo_id": "72866ad6-9298-4577-b578-a3d9864ec023"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Promo berhasil diterapkan",
  "data": {
    "id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "promo_id": "72866ad6-9298-4577-b578-a3d9864ec023",
    "subtotal": 70000,
    "discount_amount": 7000,
    "total": 63000,
    "status": "draft"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### DELETE `/api/v1/cashier/orders/:id/promo`

Akses: Cashier

Request body:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Promo berhasil dilepas dari order",
  "data": {
    "id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "promo_id": null,
    "discount_amount": 0,
    "total": 70000
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`

### GET `/api/v1/cashier/orders/history`

Akses: Cashier

Query params:

```json
{
  "date": "2026-03-23",
  "status": "paid",
  "page": 1,
  "limit": 20
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Riwayat order berhasil diambil",
  "data": [
    {
      "id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
      "shift_id": "d582e1d8-72eb-4399-b123-af919f95eb43",
      "table_id": "4be6e40e-d11f-4374-b06e-7e27e0ad0d43",
      "status": "paid",
      "subtotal": 70000,
      "discount_amount": 7000,
      "total": 63000,
      "created_at": "2026-03-23T10:40:00Z",
      "updated_at": "2026-03-23T10:50:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "total_pages": 1
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `422`, `429`, `500`

## Payments

### POST `/api/v1/cashier/orders/:id/checkout`

Akses: Cashier

Request body:

```json
{
  "payment_method": "midtrans_snap"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Checkout berhasil dibuat",
  "data": {
    "order_id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "status": "pending_payment",
    "payment": {
      "id": "e2d7cb58-d35a-465b-9041-4098e4912cc2",
      "order_id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
      "midtrans_order_id": "ORDER-20260323-0001",
      "midtrans_transaction_id": null,
      "status": "pending",
      "amount": 63000,
      "payment_type": null,
      "raw_notification": null,
      "paid_at": null,
      "created_at": "2026-03-23T10:50:00Z",
      "updated_at": "2026-03-23T10:50:00Z"
    },
    "snap_token": "snap-token",
    "snap_redirect_url": "https://app.sandbox.midtrans.com/snap/v2/vtweb/abc"
  }
}
```

Kemungkinan response error:
- `400`, `401`, `403`, `404`, `422`, `429`, `500`

### POST `/api/v1/webhooks/midtrans`

Akses: Public

Request body:

```json
{
  "transaction_time": "2026-03-23 17:51:00",
  "transaction_status": "settlement",
  "transaction_id": "midtrans-123",
  "status_code": "200",
  "signature_key": "signature-key",
  "payment_type": "qris",
  "order_id": "ORDER-20260323-0001",
  "gross_amount": "63000.00"
}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Webhook Midtrans berhasil diproses",
  "data": {
    "order_id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "payment_status": "paid",
    "order_status": "paid",
    "stock_adjusted": true,
    "paid_at": "2026-03-23T10:51:00Z"
  }
}
```

Kemungkinan response error:
- `400`, `404`, `422`, `429`, `500`

### GET `/api/v1/cashier/orders/:id/payment-status`

Akses: Cashier

Query params:

```json
{}
```

Success response (`200`):

```json
{
  "success": true,
  "message": "Status pembayaran berhasil diambil",
  "data": {
    "order_id": "5abfbca8-53b6-4f2c-9562-a8de015e88fd",
    "order_status": "paid",
    "payment": {
      "id": "e2d7cb58-d35a-465b-9041-4098e4912cc2",
      "midtrans_order_id": "ORDER-20260323-0001",
      "midtrans_transaction_id": "midtrans-123",
      "status": "paid",
      "amount": 63000,
      "payment_type": "qris",
      "paid_at": "2026-03-23T10:51:00Z",
      "updated_at": "2026-03-23T10:51:00Z"
    }
  }
}
```

Kemungkinan response error:
- `401`, `403`, `404`, `429`, `500`
