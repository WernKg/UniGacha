# 🎮 Cẩm Nang Tầm Bảo Đài & Bảo Hiểm Pity — UniTuTien-Gacha

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Bụi Vũ Trụ, Bảo Hiểm Pity & Rate-Up

- **Bụi Vũ Trụ nhận mỗi lượt quay:** `COMMON: 1` · `UNCOMMON: 2` · `RARE: 5` · `EPIC: 10` · `LEGENDARY: 25` Bụi.
- **Bảo Hiểm Pity (`pity`):**
  - **Mốc 50 lượt:** Chắc chắn nhận **`50,000 Linh Khí Tinh Thuần`** (`can_khon_linh_khi`) + Broadcast.
  - **Mốc 100 lượt:** Chắc chắn nhận **1 phần thưởng `LEGENDARY` ngẫu nhiên** (sau đó reset chu kỳ) + Broadcast.
- **Hệ Thống Rate-Up Tự Động:**
  - Tự động kích hoạt vào **Thứ 7 & Chủ Nhật**, **5 ngày lễ Việt Nam** (`01-01, 30-04, 01-05, 02-09, 10-03`) hoặc khi server đạt **`≥ 20` người chơi online**.
  - Chọn tối đa **3 món LEGENDARY** để tăng tỉ lệ trong ngày: **Gold (`+100%` / x2.0)** · **Silver (`+50%` / x1.5)** · **Bronze (`+25%` / x1.25)**.
- **8 Mốc Quay Miễn Phí Banner Chính (theo Permission):** Mặc định `1/ngày`; `explorer` (2), `vanguard` (3), `elite` (4), `hero` (5), `champion` (6), `mythic` (7), `ascendant` (8), `infinite` (9 lượt/ngày).

---

## 2. Chi Tiết 2 Banner Đang Mở

### Banner `default` — ✦ THÁI CỔ TẦM BẢO ĐÀI ✦
- **Chi phí quay:** 5× `EMERALD` | **Hoạt ảnh:** `MYSTIC_ORB` | **Điều kiện:** Không giới hạn | **Quay miễn phí:** Có (`1` lượt / 24h; Rank tối đa `9` lượt)

| ID | Phần Thưởng | Bậc | Tỉ Lệ | Broadcast | Phần Quà / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `tu_khi_dan` | ✦ Tụ Khí Đan ✦ x2 | COMMON | **40.0%** | Không | `ttadmin givepill %player% tu_khi_dan 2` |
| `xu_linh_thach` | 25,000 Linh Thạch (Xu) | UNCOMMON | **30.0%** | Không | `eco give %player% 25000` |
| `truc_co_dan` | ✦ Trúc Cơ Đan ✦ x1 | RARE | **18.0%** | Không | `ttadmin givepill %player% truc_co_dan 1` |
| `thanh_doc_dan` | ✦ Thanh Độc Tẩy Tủy Đan ✦ x2 | EPIC | **9.0%** | ✔ Có | `ttadmin givepill %player% thanh_doc_dan 2` |
| `can_khon_linh_khi` | ✦ 50,000 Linh Khí Tinh Thuần ✦ | LEGENDARY | **3.0%** | ✔ Có | `ttadmin addlinhkhi %player% 50000` |
### Banner `dungeon_master_banner` — Banner Thần Thoại Dungeon Tầng 50
- **Chi phí quay:** 1× `NETHERITE_INGOT` | **Hoạt ảnh:** `ENCHANTED_MATRIX` | **Điều kiện:** Tối thiểu Dungeon Tầng `50` | **Quay miễn phí:** Không có

| ID | Phần Thưởng | Bậc | Tỉ Lệ | Broadcast | Phần Quà / Lệnh Trao |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `mythic_sword` | Kiếm Thần Thoại Tầng 50 | LEGENDARY | **100.0%** | ✔ Có | Vanilla `NETHERITE_SWORD` ×1 |

---

## 3. 4 Cột Mốc Thành Tựu Gacha (`milestone.yml`)

| ID | Tên Mốc | Loại | Yêu Cầu | Phần Thưởng |
| :--- | :--- | :---: | ---: | :--- |
| `personal_50` | Mốc 50 Lượt Quay Cá Nhân | Cá Nhân | 50 lượt | +100 Bụi Vũ Trụ · +5 lượt quay miễn phí · 2× Táo Vàng Thượng Hạng · `eco give %player% 50000` |
| `personal_100` | Mốc 100 Lượt Quay Cá Nhân | Cá Nhân | 100 lượt | +250 Bụi Vũ Trụ · +10 lượt quay miễn phí · 3× Phỏi Netherite Mốc 100 · `eco give %player% 150000` |
| `personal_250` | Mốc 250 Lượt Quay Thần Thoại | Cá Nhân | 250 lượt | +600 Bụi Vũ Trụ · +25 lượt quay miễn phí · 1× 更Thánh Kiếm Mốc Gacha · `eco give %player% 500000` |
| `server_5000` | Mốc 5,000 Lượt Quay Toàn Server | Toàn Server | 5,000 lượt | +1,000 Bụi Vũ Trụ · +20 lượt quay miễn phí |

---

## 4. Cửa Hàng Đổi Bụi Vũ Trụ (`/gacha shop`)

| Vị Trí | Vật Phẩm | Giá Bụi | Giới Hạn Mua | Phần Thưởng |
| :---: | :--- | ---: | :---: | :--- |
| Ô 20 | 更Thánh Kiếm Gacha (Shop) | **500 Bụi** | 1 lần / 24h | MMOItem `SWORD:LEGENDARY_BLADE` ×1 |
| Ô 22 | Phỏi Netherite Thần Thoại | **150 Bụi** | 3 lần / 24h | `NETHERITE_INGOT` ×2 |
| Ô 24 | Thẻ 500,000 Xu | **100 Bụi** | 5 lần / 12h | `eco give %player% 500000` |
