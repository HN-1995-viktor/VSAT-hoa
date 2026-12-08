# Hướng dẫn đưa trang Tổng ôn V-SAT Hóa lên mạng (miễn phí)

## Thư mục gồm

- `index.html`: toàn bộ giao diện trang web.
- `data/bank.json`: ngân hàng câu hỏi: 1432 câu luyện tập theo 15 buổi, 3 đề tổng hợp và 21 đề thi thử (cập nhật 12/2026, đợt 3), kèm đáp án, mức độ, nguồn.
- `data/theory.json`: phần lý thuyết (mục A, B) của 15 buổi; phần lý thuyết bổ sung nằm trong `data/bank.json` (mục `theoryAdd`).
- `img/`: hình minh họa của các câu hỏi trong đề thi thử và bài luyện tập.
- `tai-lieu/`: file Word từng buổi và trọn bộ, để học sinh tải về.

Trang chạy hoàn toàn trên trình duyệt của học sinh: chấm bài tại chỗ, không gửi và không lưu điểm lên máy chủ. Tiến độ luyện tập và bài thi đang làm dở chỉ lưu trên chính điện thoại đó.

## Cách 1: GitHub Pages

1. Tạo tài khoản miễn phí tại github.com.
2. Bấm **New repository**, đặt tên (ví dụ `vsat-hoa`), chọn **Public**, bấm **Create repository**.
3. Trong kho vừa tạo, bấm **uploading an existing file**, kéo thả **toàn bộ nội dung** thư mục này (index.html, các thư mục data, img, tai-lieu), bấm **Commit changes**.
4. Vào **Settings → Pages**. Ở mục *Branch* chọn `main` và `/ (root)`, bấm **Save**.
5. Sau 1–2 phút, trang có địa chỉ dạng `https://<tên-tài-khoản>.github.io/vsat-hoa/`. Gửi link này cho học sinh.

Lưu ý: với tài khoản GitHub miễn phí, Pages chỉ chạy được với kho **công khai**. Ai biết địa chỉ kho đều xem được mã nguồn, ngân hàng câu hỏi và file Word. Trang đã đặt thẻ `noindex` để Google không đưa vào kết quả tìm kiếm, nhưng thẻ này không chặn được người có link.

## Cách 2: Kiểm tra trên máy trước khi đưa lên

Trang phải được mở qua một máy chủ web vì cần tải các file trong `data/`. Mở trực tiếp file index.html bằng cách nhấp đúp sẽ báo lỗi không tải được dữ liệu. Trên máy có Python, mở cửa sổ lệnh tại thư mục này và chạy:

```
python -m http.server 8000
```

Sau đó mở `http://localhost:8000` trên trình duyệt.

## Sửa hoặc thêm câu hỏi

Mỗi buổi trong `data/bank.json` có các nhóm: `tf` (Đúng/Sai), `mc` (trắc nghiệm), `groups` (trắc nghiệm theo đoạn văn), `match` (ghép hợp), `sa` (trả lời ngắn). Mỗi câu có `stem` (đề), `ans` (đáp án), `lv` (B = Biết, H = Hiểu, V = Vận dụng, C = Vận dụng cao), `src` (nguồn).

Cách viết công thức: đặt trong ngoặc nhọn để tự hạ chỉ số, ví dụ `{H2SO4}`; ion dùng `^...^` cho chỉ số trên, ví dụ `{SO4^2–^}`; chữ đậm dùng `**...**`.

Đáp án ghi theo mẫu:
- Đúng/Sai: `Đ – S – Đ – Đ`
- Trắc nghiệm: `B`
- Ghép hợp: `1-C; 2-D; 3-A; 4-B`
- Trả lời ngắn: số, dùng dấu phẩy thập phân, ví dụ `11,9`. Học sinh nhập dấu chấm hay dấu phẩy đều được chấm đúng.

Sau khi sửa file, tải lại lên GitHub (bước 3), trang tự cập nhật sau 1–2 phút.

## Câu hỏi có hình

Trong `bank.json`, một phần tử của đề bài hoặc phương án có dạng `{"img": "img/ten-hinh.png"}` sẽ hiện thành hình. Đặt tệp hình vào thư mục `img/` với đúng tên đó.
