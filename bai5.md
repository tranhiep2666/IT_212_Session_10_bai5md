# Bài 5: Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

## 1. Phân tích & Thiết kế luồng xử lý nghiệp vụ

### Luồng logic "Gợi ý sản phẩm thông minh"

```
INPUT:
  - userId (Long): ID người dùng hiện tại
  - currentProductId (Long): ID sản phẩm đang xem
  - categoryId (Long): ID danh mục sản phẩm đang xem

XỬ LÝ:
  ┌─────────────────────────────────────────────────────┐
  │  Bước 1: Thu thập lịch sử mua hàng của user         │
  │  └─ OrderRepository.findCompletedOrdersByUserId()    │
  │  └─ Lấy danh sách productId từ order_items           │
  │                                                       │
  │  Bước 2: Xác định danh mục ưa thích (top category)   │
  │  └─ Group sản phẩm đã mua theo category               │
  │  └─ Chọn category có tần suất cao nhất                │
  │                                                       │
  │  Bước 3: Tìm sản phẩm cùng category                   │
  │  └─ ProductRepository.findByCategory()                │
  │  └─ Loại trừ: sản phẩm hiện tại, sản phẩm đã mua      │
  │                                                       │
  │  Bước 4: Sắp xếp theo mức độ phù hợp                  │
  │  └─ Ưu tiên: cùng category > cùng brand > giá tương tự│
  │  └─ Giới hạn: top 10 sản phẩm                          │
  │                                                       │
  │  Bước 5: Cache kết quả (TTL: 30 phút)                 │
  │  └─ Cache key: "recommend:{userId}:{currentProductId}" │
  └─────────────────────────────────────────────────────┘

OUTPUT:
  - List<ProductRecommendation>:
      - productId, name, image, price
      - recommendationReason (string): "Phù hợp với sở thích của bạn"
      - relevanceScore (double): 0.0 -> 1.0
```

### Sơ đồ ASCII Use Case

```
+---------------------------+         +---------------------------+
|         User              |         |    AI Recommendation      |
|  (Đang xem sản phẩm)      |         |       System              |
+---------------------------+         +---------------------------+
          |                                      |
          | 1. GET /api/v1/products/{id}         |
          |────────────────────────────────────>|
          |                                      |
          | 2. Lấy userId từ JWT token          |
          |                                      |
          | 3. Gọi /api/v1/recommendations       |
          |     (?productId={id})                |
          |<────────────────────────────────────|
          |                                      |
          |     ┌─────────────────┐              |
          |     │ Recommendation   │              |
          |     │ Engine           │              |
          |     │  - Order History │              |
          |     │  - CategoryPref  │              |
          |     │  - ProductSim    │              |
          |     │  - Cache Layer   │              |
          |     └─────────────────┘              |
          |                                      |
          | 4. Trả về Top 10 sản phẩm gợi ý     |
          |<────────────────────────────────────|
          |                                      |
```

---

## 2. Workflow / Mega-Prompt

```text
Đây là chuỗi prompt liên tiếp (Multi-turn Prompt Workflow) dùng để sinh module SRS cho "AI Product Recommendation" từ yêu cầu thô.

=== TURN 1: KHỞI TẠO USE CASE ===

Vai trò: System Analyst
Yêu cầu thô: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Yêu cầu: Từ yêu cầu thô trên, hãy định nghĩa Use Case "Xem gợi ý sản phẩm thông minh" (View Product Recommendations) với cấu trúc:
- Use Case ID: UC-RECOMMEND-01
- Tóm tắt: ngắn gọn 2-3 câu
- Actor: Người dùng (User) — có thể là CUSTOMER đã đăng nhập
- Trigger: Người dùng truy cập trang chi tiết sản phẩm
- Pre-condition: User đã đăng nhập, có JWT token hợp lệ, có ít nhất 1 đơn hàng hoàn thành
- Main Flow: 5-8 bước chi tiết
- Alternative Flow: Xử lý khi user chưa có lịch sử mua hàng (fallback to cùng category)
- Post-condition: Danh sách 10 sản phẩm gợi ý hiển thị trên giao diện

=== TURN 2: SINH FUNCTIONAL REQUIREMENTS (Dựa trên kết quả Turn 1) ===

Từ Use Case đã định nghĩa ở Turn 1, hãy sinh các Functional Requirement chi tiết dạng bảng Markdown với các cột: FR ID | Tên chức năng | Mô tả | API Endpoint | Input | Output | Xử lý lỗi
Bao gồm tối thiểu 5 FR:
1. FR-RECOMMEND-01: Lấy danh sách gợi ý (GET /api/v1/recommendations)
2. FR-RECOMMEND-02: Tính toán độ tương đồng sản phẩm (Similarity Scoring)
3. FR-RECOMMEND-03: Cache layer cho gợi ý
4. FR-RECOMMEND-04: Fallback recommendation cho new user
5. FR-RECOMMEND-05: Ghi log tương tác với gợi ý (tracking)

=== TURN 3: SINH DATA DICTIONARY (Dựa trên Turn 1 & 2) ===

Từ các FR đã xác định, sinh Data Dictionary sơ bộ cho các bảng/thực thể liên quan đến module Recommendation trong hệ thống Shop AI:
- Bảng recommendation_cache (lưu cache gợi ý)
- Bảng product_similarity (lưu ma trận độ tương đồng)
- Bảng user_preference (lưu sở thích người dùng)
- Bảng recommendation_log (lưu log tương tác)
Mỗi bảng gồm: Tên cột, Kiểu dữ liệu, Ràng buộc (PK/FK/NOT NULL/UNIQUE), Mô tả, Ví dụ giá trị.

=== FORMAT ĐẦU RA CHUNG ===
- Output từ Turn 1: Use Case Description dạng Markdown
- Output từ Turn 2: Bảng Functional Requirements
- Output từ Turn 3: Bảng Data Dictionary
```

---

## 3. Kiểm chứng thực tế (Text log từ AI)

```
=== TURN 1 — USE CASE DESCRIPTION ===

| Thành phần | Mô tả |
|-----------|-------|
| **Use Case ID** | UC-RECOMMEND-01 |
| **Tên Use Case** | Xem gợi ý sản phẩm thông minh (View Product Recommendations) |
| **Tóm tắt** | Khi người dùng truy cập vào trang chi tiết của một sản phẩm, hệ thống tự động phân tích lịch sử mua hàng của người dùng, xác định danh mục ưa thích và các sản phẩm có độ tương đồng cao để hiển thị danh sách 10 sản phẩm gợi ý. Gợi ý được cá nhân hóa theo từng người dùng. |
| **Actor** | Người dùng (CUSTOMER) — đã đăng nhập |
| **Trigger** | Người dùng truy cập endpoint GET /api/v1/products/{id} (trang chi tiết sản phẩm) |
| **Pre-condition** | 1. User đã đăng nhập (JWT token hợp lệ). 2. User có ít nhất 1 đơn hàng đã hoàn thành. 3. Sản phẩm đang xem tồn tại và ACTIVE. |
| **Main Flow** | 1. Hệ thống nhận request GET /api/v1/recommendations?productId={id} từ frontend. 2. RecommendationService trích xuất userId từ JWT token. 3. Kiểm tra cache với key "recommend:{userId}:{productId}". 4. Nếu cache hit → trả về kết quả cached ngay lập tức. 5. Nếu cache miss → gọi OrderRepository lấy danh sách đơn hàng đã hoàn thành của user. 6. Phân tích category ưa thích từ lịch sử mua hàng (top category). 7. Truy vấn sản phẩm cùng category, loại trừ sản phẩm hiện tại và sản phẩm đã mua. 8. Tính relevance score cho mỗi sản phẩm dựa trên: cùng category (+0.4), cùng brand (+0.3), giá trong khoảng ±20% (+0.2), rating > 4.0 (+0.1). 9. Sắp xếp giảm dần theo score, lấy Top 10. 10. Ghi kết quả vào cache với TTL 30 phút. |
| **Alternative Flow** | *User chưa có lịch sử mua hàng (New user):* Hệ thống fallback sang gợi ý dựa trên cùng category với sản phẩm đang xem, ưu tiên sản phẩm có rating cao và nhiều lượt mua nhất (popular-based). *Không tìm thấy sản phẩm cùng category:* Mở rộng sang category cha (parent category), nếu vẫn không có → trả về danh sách sản phẩm bán chạy nhất toàn hệ thống. |
| **Post-condition** | Frontend nhận được danh sách tối đa 10 sản phẩm gợi ý (mỗi sản phẩm kèm productId, name, price, imageUrl, recommendationReason, relevanceScore). |

---

=== TURN 2 — FUNCTIONAL REQUIREMENTS ===

| FR ID | Tên chức năng | Mô tả | API Endpoint | Input | Output | Xử lý lỗi |
|-------|--------------|-------|-------------|-------|--------|-----------|
| FR-RECOMMEND-01 | Lấy danh sách gợi ý sản phẩm | Trả về danh sách 10 sản phẩm gợi ý dựa trên lịch sử mua hàng và sản phẩm đang xem | GET /api/v1/recommendations?productId={id}&limit=10 | Header: Authorization Bearer {jwt}. Query: productId (Long), limit (int, default=10) | 200 OK: { recommendations: [{ productId, name, price, imageUrl, recommendationReason, relevanceScore }] } | 401: Token hết hạn/không hợp lệ. 404: productId không tồn tại. 500: Internal server error. |
| FR-RECOMMEND-02 | Tính toán độ tương đồng sản phẩm | Tính relevance score cho mỗi sản phẩm tiềm năng dựa trên các tiêu chí: category, brand, price range, rating | — (Nội bộ) | currentProductId, candidateProductId, userHistory | relevanceScore (Double 0.0-1.0) | Nếu candidateProductId không tồn tại → score = 0.0. Nếu thiếu dữ liệu (null brand) → bỏ qua tiêu chí đó. |
| FR-RECOMMEND-03 | Cache layer cho gợi ý | Cache kết quả gợi ý trong Redis để giảm tải DB và tăng tốc response | — (Nội bộ - Redis) | Cache key: "recommend:{userId}:{productId}" | Cached recommendation list hoặc null | Cache failure → fallback sang query DB trực tiếp (graceful degradation). TTL: 30 phút. |
| FR-RECOMMEND-04 | Fallback recommendation cho new user | Khi user chưa có lịch sử mua hàng, hệ thống gợi ý sản phẩm phổ biến cùng category | GET /api/v1/recommendations (với flag newUser=true) | Query: newUser=true, categoryId, currentProductId | Top 10 sản phẩm cùng category, sắp xếp theo total_sold DESC | categoryId không hợp lệ → mở rộng lên category cha. Không có sản phẩm → trả về danh sách sản phẩm bán chạy toàn hệ thống. |
| FR-RECOMMEND-05 | Ghi log tương tác với gợi ý | Ghi lại hành vi click vào sản phẩm gợi ý để cải thiện chất lượng gợi ý sau này | POST /api/v1/recommendations/click | Body: { userId, recommendedProductId, sourceProductId, position (int), timestamp } | 201 Created | 400: Thiếu trường bắt buộc. Không ảnh hưởng đến luồng chính (async logging). |

---

=== TURN 3 — DATA DICTIONARY ===

### Bảng: recommendation_cache

| Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả | Ví dụ |
|---------|-------------|-----------|-------|-------|
| cache_id | BIGINT | PK, AUTO_INCREMENT | ID bản ghi cache | 1 |
| cache_key | VARCHAR(255) | UNIQUE, NOT NULL | Key định danh cache | "recommend:1001:5001" |
| cache_value | JSON | NOT NULL | Nội dung JSON danh sách gợi ý | [{"productId":3001, "score":0.85}, ...] |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Thời điểm tạo cache | 2026-06-30 10:30:00 |
| expires_at | TIMESTAMP | NOT NULL | Thời điểm cache hết hạn | 2026-06-30 11:00:00 |

### Bảng: product_similarity

| Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả | Ví dụ |
|---------|-------------|-----------|-------|-------|
| id | BIGINT | PK, AUTO_INCREMENT | ID bản ghi | 1 |
| product_id_a | BIGINT | FK → products(id), NOT NULL | Sản phẩm thứ nhất | 5001 |
| product_id_b | BIGINT | FK → products(id), NOT NULL | Sản phẩm thứ hai | 5002 |
| similarity_score | DECIMAL(5,4) | NOT NULL, CHECK (0-1) | Điểm tương đồng | 0.8750 |
| based_on | ENUM('CATEGORY','BRAND','PRICE','COMBINED') | NOT NULL | Cơ sở tính độ tương đồng | 'COMBINED' |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE | Thời gian cập nhật | 2026-06-30 06:00:00 |
| UNIQUE KEY | (product_id_a, product_id_b) | — | Đảm bảo không trùng lặp | — |

### Bảng: user_preference

| Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả | Ví dụ |
|---------|-------------|-----------|-------|-------|
| id | BIGINT | PK, AUTO_INCREMENT | ID bản ghi | 1 |
| user_id | BIGINT | FK → users(id), UNIQUE, NOT NULL | ID người dùng | 1001 |
| preferred_categories | JSON | NOT NULL | Danh sách category ưa thích kèm weight | [{"categoryId":10,"weight":0.6},{"categoryId":5,"weight":0.3}] |
| preferred_brands | JSON | — | Danh sách brand ưa thích kèm weight | [{"brandId":20,"weight":0.8}] |
| avg_order_value | DECIMAL(12,2) | — | Giá trị trung bình đơn hàng | 450000.00 |
| last_updated | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE | Thời gian cập nhật | 2026-06-29 15:00:00 |

### Bảng: recommendation_log

| Tên cột | Kiểu dữ liệu | Ràng buộc | Mô tả | Ví dụ |
|---------|-------------|-----------|-------|-------|
| log_id | BIGINT | PK, AUTO_INCREMENT | ID log | 1 |
| user_id | BIGINT | FK → users(id), NOT NULL, INDEX | ID người dùng click | 1001 |
| source_product_id | BIGINT | FK → products(id), NOT NULL | Sản phẩm nguồn (đang xem) | 5001 |
| recommended_product_id | BIGINT | FK → products(id), NOT NULL | Sản phẩm được gợi ý bị click | 5003 |
| position | TINYINT | NOT NULL, CHECK (1-10) | Vị trí hiển thị của gợi ý | 2 |
| clicked_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Thời điểm click | 2026-06-30 10:32:15 |
| INDEX | (user_id, clicked_at) | — | Index cho phân tích hành vi | — |
```
