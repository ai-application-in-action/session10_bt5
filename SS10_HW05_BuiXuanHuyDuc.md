PHẦN 1: PHÂN TÍCH & THIẾT KẾ LUỒNG (INPUT/OUTPUT/SƠ ĐỒ ASCII)Tên tính năng: Gợi ý sản phẩm thông minh (AI Product Recommendation)Input (Đầu vào):current_product_id (ID sản phẩm đang xem)user_id (ID người dùng hiện tại - nếu đã đăng nhập)purchase_history (Lịch sử các sản phẩm đã mua của người dùng)Output (Đầu ra): Danh sách tối đa 5 sản phẩm liên quan gợi ý kèm điểm số tương quan (score).Sơ đồ luồng xử lý ASCII:Plaintext[Người dùng xem Sản phẩm A] 
       │
       ▼
[Hệ thống nhận: Product_ID + User_ID]
       │
       ├──► (Nếu chưa đăng nhập) ──► [Lọc sản phẩm cùng Category/Tag] ──┐
       │                                                                │
       └──► (Nếu đã đăng nhập)   ──► [Truy vấn Lịch sử mua hàng]        │
                                                   │                    │
                                                   ▼                    ▼
                                     [Thuật toán so khớp AI/Collaborative]
                                                   │
                                                   ▼
                                      [Sắp xếp theo Điểm tương quan]
                                                   │
                                                   ▼
                                [Trả về TOP 5 Sản phẩm gợi ý (JSON)]
PHẦN 2: WORKFLOW / MEGA-PROMPT ĐÃ SỬ DỤNGMarkdown[Vai trò]
Bạn là một Business Analyst kiêm AI Engineer cấp cao.

[Bối cảnh & Yêu cầu thô]
Hệ thống "Shop AI" cần xây dựng tài liệu cho Module "Gợi ý sản phẩm thông minh". Khách hàng yêu cầu: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

[Nhiệm vụ]
Hãy chuyển đổi yêu cầu thô trên thành một tài liệu đặc tả SRS chi tiết định dạng Markdown gồm:
1. Use Case Description (Đặc tả ca sử dụng)
2. Functional Requirements (Yêu cầu chức năng)
3. Data Dictionary sơ bộ (Tự định nghĩa bảng dữ liệu cần thiết cho tính năng này)
PHẦN 3: KIỂM CHỨNG THỰC TẾ (NỘI DUNG CUỘC HỘI THOẠI VỚI AI)1. Use Case Description: Gợi ý sản phẩm liên quan dựa trên hành viActor: Người dùng (Khách hàng) / Hệ thống AI.Mô tả: Hệ thống tự động hiển thị khối "Sản phẩm gợi ý cho bạn" tại trang chi tiết sản phẩm dựa trên thuật toán so khớp giữa sản phẩm đang xem và lịch sử mua sắm cũ.Luồng chính:Người dùng click xem trang chi tiết sản phẩm $A$.Hệ thống nhận user_id và product_id.Hệ thống chạy thuật toán gợi ý và trả về danh sách 5 sản phẩm.Trang web render danh sách sản phẩm lên giao diện người dùng.2. Yêu cầu chức năng (Functional Requirements)FR-REC-01 (Xử lý ẩn danh): Nếu người dùng chưa đăng nhập, hệ thống gợi ý dựa trên các sản phẩm bán chạy nhất thuộc cùng danh mục (category_id) với sản phẩm đang xem.FR-REC-02 (Cá nhân hóa): Nếu người dùng đã đăng nhập, hệ thống ưu tiên gợi ý các sản phẩm thường được mua cùng nhau (Frequently Bought Together) bởi nhóm người dùng có chung hành vi mua sắm với tài khoản này.FR-REC-03 (Tự động lọc trùng): Không gợi ý lại các sản phẩm mà người dùng đã mua trong vòng 30 ngày qua trừ khi đó là sản phẩm tiêu hao nhanh.3. Từ điển dữ liệu sơ bộ (Data Dictionary)Bảng product_recommendations (Bảng lưu kết quả tính toán gợi ý trước bằng AI)Tên cộtKiểu dữ liệuRàng buộcMô tảidBigIntPrimary Key, Auto IncrementID bản ghiuser_idBigIntForeign Key (users.id), NullableID người dùng (Null nếu gợi ý chung)target_product_idBigIntForeign Key (products.id)ID sản phẩm đang xemrecommended_product_idBigIntForeign Key (products.id)ID sản phẩm được gợi ýscoreDecimal(3,2)$0.00 \le score \le 1.00$Điểm độ tương quan/tin cậy của gợi ýupdated_atTimestampNot NullThời gian cập nhật gợi ý