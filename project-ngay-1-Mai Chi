# Project Ngày 1: <tên bạn>
Repo: https://github.com/<username>/ai-builder-camp-flaskr

1. App làm gì (1 câu, đọc từ README):
2. Hai dòng log
| Tôi làm gì | Dòng log | Mã | Nghĩa là |
|---|---|---|---|
Dòng 1: POST /create HTTP/1.1" 302 - "GET / HTTP/1.1" 200
Dòng 2: GET /999/update HTTP/1.1" 404 
3. Database
- Khoá chính của bảng post: id   Khoá ngoại: author_id  trỏ tới user
- Câu SQL tôi chạy + 3 dòng kết quả đầu: 
Câu SQL: select id, author_id, created, title, body from post order by author_id limit 3
3 dòng kết quả đầu: 
id	author_id	created	title	body
1	1	2026-12-04 16:02:51	Phòng HR: Tôi mong muốn tự động hóa flow hồ sơ	 
2	1	2026-12-04 16:20:57	Mai Chi - HR	Hi
3	1	2026-12-04 16:27:46	Chi	Chi
4. Đọc code bằng AI
- Tech stack: ngôn ngữ Python (file pyproject.toml ), thư viện web Flaskr (file flaskr), database flaskr (file instance/flaskr.sqlite )
- Đường /create nằm ở: file flaskr/blog.py dòng @bp.route("/create", methods=("GET", "POST"))
- Câu INSERT nằm ở: file flaskr/blog.py dòng "INSERT INTO post (title, body, author_id) VALUES (?, ?, ?)",
- AI nói sai / thiếu chỗ nào (không thấy thì ghi "đã mở file kiểm, AI đúng"): đã mở file kiểm, AI đúng
5. Sơ đồ: Trình duyệt → … (thư mục …) → … (file …). Giống phần nào của TeenCare:
6. Link commit đổi tên app: https://github.com/chiphamteencare-svg/ai-builder-camp-flaskr/commit/34286aa25b08c36f15a6b31fa08a8ac65f399eae
