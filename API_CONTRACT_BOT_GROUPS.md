# API Contract: Bot Groups (Toko/Workspace System)

Frontend sudah implement semua endpoint di bawah. Backend HARUS menyediakan response sesuai format ini.

---

## 1. GET /api/bot-groups

**Fungsi:** List semua toko/group

**Headers:**
- `Authorization: Bearer {token}`

**Response 200:**
```json
{
  "groups": [
    {
      "id": "grp_abc123",
      "name": "Bot Malaysia",
      "bot_count": 5,
      "default_settings": {
        "protect_content": true,
        "anti_external_telegram_links": false,
        "media_caption_template": "",
        "accent_color": "#0891b2",
        "content_admin_ids": [123456],
        "upload_admin_ids": [],
        "get_admin_ids": [],
        "broadcast_admin_ids": []
      },
      "default_channels": {
        "storage_channel": "@storage_my",
        "required_channels": ["@channel1", "@channel2"]
      }
    }
  ]
}
```

---

## 2. GET /api/bot-groups/{group_id}

**Fungsi:** Detail 1 toko + daftar bot di dalamnya

**Headers:**
- `Authorization: Bearer {token}`

**Response 200:**
```json
{
  "group": {
    "id": "grp_abc123",
    "name": "Bot Malaysia",
    "bot_count": 5,
    "default_settings": {
      "protect_content": true,
      "anti_external_telegram_links": false,
      "media_caption_template": "caption {title}",
      "accent_color": "#0891b2",
      "content_admin_ids": [123456],
      "upload_admin_ids": [],
      "get_admin_ids": [],
      "broadcast_admin_ids": []
    },
    "default_channels": {
      "storage_channel": "@storage_my",
      "required_channels": ["@channel1", "@channel2"]
    }
  },
  "bots": [
    {
      "id": "bot_xyz",
      "username": "MyBot",
      "first_name": "My Bot",
      "is_running": true,
      "owner_id": 123456,
      "owner_label": "Admin",
      "owner_masked": "••••1234",
      "maintenance_mode": false,
      "label": "Malaysia",
      "group_id": "grp_abc123",
      "storage_channel": {...},
      "required_channels": [...],
      "protect_content": true
    }
  ]
}
```

---

## 3. POST /api/bot-groups

**Fungsi:** Buat toko baru

**Headers:**
- `Authorization: Bearer {token}`
- `Content-Type: application/json`

**Body:**
```json
{
  "name": "Toko Malaysia",
  "default_settings": {
    "protect_content": true,
    "anti_external_telegram_links": false,
    "media_caption_template": "",
    "accent_color": "#0891b2",
    "content_admin_ids": [],
    "upload_admin_ids": [],
    "get_admin_ids": [],
    "broadcast_admin_ids": []
  },
  "default_channels": {
    "storage_channel": "@storage_ch",
    "required_channels": ["@ch1"]
  }
}
```

**Response 200/201:**
```json
{
  "id": "grp_newid",
  "message": "Group berhasil dibuat",
  "group": {
    "id": "grp_newid",
    "name": "Toko Malaysia",
    "bot_count": 0,
    "default_settings": {...},
    "default_channels": {...}
  }
}
```

> **PENTING:** Frontend baca `data.id` atau `data.group.id` untuk simpan theme ke localStorage.

---

## 4. PUT /api/bot-groups/{group_id}

**Fungsi:** Update nama, settings, channels, warna toko

**Headers:**
- `Authorization: Bearer {token}`
- `Content-Type: application/json`

**Body (semua field opsional, hanya yang dikirim yang diupdate):**
```json
{
  "name": "Nama Baru",
  "default_settings": {
    "protect_content": true,
    "anti_external_telegram_links": true,
    "media_caption_template": "...",
    "accent_color": "#ec4899",
    "content_admin_ids": [111, 222],
    "upload_admin_ids": [111],
    "get_admin_ids": [111],
    "broadcast_admin_ids": [111]
  },
  "default_channels": {
    "storage_channel": "@new_storage",
    "required_channels": ["@ch1", "@ch2"]
  }
}
```

**Response 200:**
```json
{
  "message": "Group berhasil diupdate"
}
```

---

## 5. DELETE /api/bot-groups/{group_id}

**Fungsi:** Hapus toko (bot tetap ada, hanya dikeluarkan dari group)

**Headers:**
- `Authorization: Bearer {token}`

**Response 200:**
```json
{
  "message": "Group berhasil dihapus"
}
```

---

## 6. POST /api/bot-groups/{group_id}/add-bot

**Fungsi:** Tambah bot ke toko. Bot otomatis inherit semua default_settings dan default_channels dari toko.

**Headers:**
- `Authorization: Bearer {token}`
- `Content-Type: application/json`

**Body:**
```json
{
  "token": "123456:ABC-DEF..."
}
```

**Response 200:**
```json
{
  "message": "Bot @username berhasil ditambahkan ke toko dan settings di-apply.",
  "bot_id": "bot_newid"
}
```

---

## 7. POST /api/bot-groups/{group_id}/apply-settings

**Fungsi:** Sync/apply default_settings + default_channels toko ke SEMUA bot di dalamnya

**Headers:**
- `Authorization: Bearer {token}`

**Response 200:**
```json
{
  "message": "Settings berhasil di-apply ke 5 bot.",
  "applied_count": 5
}
```

---

## 8. POST /api/bot-groups/{group_id}/move-bot/{bot_id}

**Fungsi:** Pindah bot dari group lain ke group ini

**Headers:**
- `Authorization: Bearer {token}`

**Response 200:**
```json
{
  "message": "Bot berhasil dipindahkan"
}
```

---

## 9. GET /api/dashboard (dengan header x-group-id)

**Fungsi:** Kalau header `x-group-id` dikirim, return HANYA bot + stats yang ada di group tersebut.

**Headers:**
- `Authorization: Bearer {token}`
- `x-group-id: grp_abc123` ← OPSIONAL

**Behavior:**
- Kalau `x-group-id` TIDAK ada atau kosong → return semua bot (behavior lama, backward compatible)
- Kalau `x-group-id` ada → filter, hanya return bot yang `group_id` = nilai header tersebut

**Response tetap format sama:**
```json
{
  "bots": [...],
  "stats": {
    "total_bots": 5,
    "running_bots": 3
  },
  "settings": {...}
}
```

---

## Catatan Penting

1. **Backward compatible:** Kalau `x-group-id` tidak dikirim, semua endpoint harus return data seperti biasa (tanpa filter).

2. **Field `accent_color`** disimpan di `default_settings`. Frontend pakai ini untuk tema warna per toko.

3. **Field `group_id`** harus ada di setiap object bot dari response `GET /api/dashboard`. Kalau bot belum masuk group manapun, isi `null` atau `""`.

4. **Error format** yang diharapkan frontend:
```json
{
  "detail": "Pesan error yang akan ditampilkan ke user"
}
```
Atau HTTP status non-2xx dengan body JSON `{"detail": "..."}` atau `{"message": "..."}`.
