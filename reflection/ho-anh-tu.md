# Reflection — Hồ Anh Tú

1. **Vai trò và phần mình làm**

   Mình phụ trách xây dựng toàn bộ Frontend (`frontend/src/*`) theo kiến trúc Thin Client cho 5 màn hình A–E, hỗ trợ xem menu quán, quay lại quán trước, modal xác nhận sửa hồ sơ, khôi phục phiên F5 và xử lý đủ bảng lỗi (nhánh `feat/frontend`, commit `b44bea1`).

   Mình cũng phối hợp xử lý Backend cho luồng `SELECT_RESTAURANT`, sửa lỗi đổi quán/đổi quỹ qua chat, trừ quỹ khi chốt đơn và giải quyết merge conflict với `origin/main` (pass 85 bài kiểm thử và 9 kiểm thử con).

   Ngoài ra, mình xuất slide nộp bài và chuẩn bị video demo dự phòng. Xem [hướng dẫn FE](../docs/frontend-tu.md), [giao diện chính](../frontend/src/App.tsx), [core backend](../codebase/core.py) và [slide demo](../demo-slides.pdf).

2. **AI hỗ trợ mình thế nào**

   Mình dùng OpenAI Codex để sinh code React/TypeScript, sửa Python backend, chạy kiểm thử tự động (`typecheck`, `build`, `pytest`, Chrome headless) và dựng PDF 8 trang từ HTML, kết hợp AI chat để chia nhỏ task và thiết kế kịch bản demo.

   Tuy nhiên, mình phải trực tiếp kiểm thử trên trình duyệt với API thật để sửa nhiều lỗi từ output AI: bản FE đầu còn giữ ô nhập quỹ/chọn quán lệch với tài liệu, dùng `window.confirm` mặc định, hiện thừa `"Còn 0 câu hỏi cần trả lời"` và làm mất hiển thị quỹ ở màn C–D.

   Ở phần Backend do AI viết và gộp nhánh, mình phát hiện thêm lỗi bấm **Đổi quán** lần thứ 2 bị kẹt và đổi quỹ qua chat không tạo phản hồi mới, nên đã viết prompt yêu cầu sửa lại kèm bộ kiểm thử hồi quy trong [test API](../tests/test_api.py).

3. **Một câu thử trượt và điều mình học được**

   Khi chạy thử thực tế với mô hình AI thật ở ca mẫu có mâu thuẫn (An ăn chay nhưng nhắn lấy thêm cơm gà), lúc mình trả lời `"Cơm gà dành cho Dũng"`, hệ thống đã thêm cơm gà cho Dũng nhưng vẫn giữ `"cơm gà"` trong sở thích của An (tương ứng nhóm ràng buộc ăn uống chỉ đạt 5/6 ở `run-3@20261128-091232`).

   Dù lớp kiểm tra sau đó không cho phép đặt món mặn cho An, việc hồ sơ nháp còn chứa sở thích mâu thuẫn vẫn gây nhầm lẫn cho người đặt cơm và tiềm ẩn rủi ro khi lập giỏ.

   Mình học được rằng không thể chỉ tin vào mock hay một lượt chạy LLM, mà cần test End-to-End bằng dữ liệu thật và dùng logic code xác định để dọn sạch trạng thái mâu thuẫn ngay khi câu hỏi được giải quyết. Xem [báo cáo đánh giá](../eval/report.md).
