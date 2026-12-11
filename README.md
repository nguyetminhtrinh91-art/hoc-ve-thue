# Thuế Lab — PWA tự học Kinh tế học thuế

Ứng dụng web tĩnh tiếng Việt, không cần máy chủ, npm, API key, tài khoản hay cơ sở dữ liệu. Nội dung diễn giải từ ba bài **Thuế – Allen S. Bellas**, bản dịch Trần Thị Quỳnh Hương; câu hỏi và lộ trình là phần thiết kế học tập bổ sung.

## Đăng lên GitHub Pages

1. Giải nén ZIP. Tạo repository mới trên GitHub (public nếu dùng GitHub Pages miễn phí cho repository công khai).
2. Upload **toàn bộ nội dung ở thư mục gốc sau giải nén**, gồm `index.html`, `app.js`, `data.js`, `style.css`, `manifest.webmanifest`, `sw.js`, thư mục `icons/`, `.nojekyll` và README. Không upload riêng tệp HTML, và không đưa tất cả vào thư mục con nếu chọn root.
3. Commit lên nhánh `main`. Vào **Settings → Pages → Build and deployment → Source → Deploy from a branch → main → / (root) → Save**.
4. GitHub Pages sẽ hiển thị URL công khai của site, thông thường `https://TEN-TAI-KHOAN.github.io/TEN-REPO/`. Mở URL bằng HTTPS. Dùng menu trình duyệt để cài PWA (Chrome/Edge: Install app; iOS Safari: Share → Add to Home Screen). Nút Cài ứng dụng chỉ xuất hiện nếu trình duyệt hỗ trợ sự kiện cài đặt.

## Chạy thử máy tính

Tại thư mục chứa index.html:

```sh
python3 -m http.server 8000
```

Mở `http://localhost:8000`. Không dùng `file://` nếu muốn kiểm tra service worker. Khi tải lần đầu thành công và service worker đã cài, có thể học offline; không yêu cầu Internet để chấm điểm.

## Học và đánh giá

- 12 chuyên đề, 6 cấp độ; 72 câu trắc nghiệm và số có đáp án, giải thích, gợi ý.
- Đầu vào 12 câu (mỗi bài 1), luyện 6 câu/bài, luyện xen kẽ 12 câu, cuối khóa 24 câu (2 mỗi bài).
- Điểm độc lập = 10 × số câu đúng không gợi ý / số câu. Câu đã dùng gợi ý dù đúng không cộng điểm độc lập; mỗi câu được chấm một lần trong phiên. Có thể thử lại trong phiên mới.
- Đạt chuẩn chuyên đề khi ít nhất 5/6 câu có kết quả gần nhất đúng độc lập và hai lượt gần nhất của chuyên đề (không tính đầu vào) đúng độc lập. Câu sai hoặc có gợi ý sẽ làm mất ghi nhận độc lập của chính câu đó.
- Ưu tiên ôn đến hạn, sau đó chuyên đề chưa đạt đầu tiên. Lịch ôn 1, 3, 7, 14 ngày khi đạt chuẩn và ôn đến hạn thành công; câu sai đưa lịch về 1 ngày. Một lần ôn có tối đa 3 câu/chuyên đề, tối đa 4 chuyên đề; những bài còn lại vẫn đến hạn.
- Đánh giá đầu vào không công nhận thành thạo; câu sai đặt lịch ôn. Các chế độ dùng chung ngân hàng câu hỏi nên có thể trùng, và kết quả chỉ là chỉ báo tự học.
- 4 mô phỏng tương tác: Laffer, cung cầu và DWL, độ co giãn, ATR/MTR.
- Nhập/xuất tiến độ JSON tại Tiến độ & dữ liệu. Lưu bằng localStorage, không gửi lên server, không đồng bộ qua thiết bị. Không chấm tự luận bằng AI; phần tự giải thích chỉ để người học đối chiếu.

## Cấu trúc

- `index.html`: bố cục và điều hướng
- `style.css`: responsive, hỗ trợ bàn phím
- `data.js`: bài học và ngân hàng câu hỏi
- `app.js`: giao diện, chấm, phiên học, lộ trình, mô phỏng, lưu tiến độ
- `manifest.webmanifest`, `sw.js`, `icons/`: cài đặt và cache offline

Khi sửa nội dung hoặc mã, tăng tên cache trong `sw.js` (ví dụ `thue-lab-v2`) để PWA tải phiên bản mới. Nếu phát triển dữ liệu theo schema mới, cần cập nhật tương thích tiến độ. Không nên xóa storage nếu muốn giữ tiến độ.

## Nguồn và giới hạn

- Bài 1: định nghĩa, phân loại, thuế suất và nguồn thu, lựa chọn người tiêu dùng, hiệu suất.
- Bài 2: gánh nặng, độ co giãn, cấu trúc thị trường, điều kiện tốt nhất thứ hai.
- Bài 3: gánh nặng quá mức, EV, lũy tiến/lũy thoái, công bằng, Washington.
- Một số công thức/hình bị mất khi chuyển EPUB. Mô hình được dựng lại từ ví dụ và lý thuyết chuẩn, chú thích trong bài. Một câu trong Bài 2 dịch mâu thuẫn về bên ít co giãn, được ghi chú và giải thích theo công thức của chính bài.
- Dữ liệu lịch sử Hoa Kỳ không phải quy định thuế hiện hành. Nội dung không sao chép toàn bộ EPUB. Nếu công bố tài liệu nguồn, hãy kiểm tra quyền sử dụng bản dịch.
- Lộ trình thích ứng dựa trên quy tắc, không phải AI và chưa được kiểm chứng thực nghiệm về hiệu quả học của từng người. Mốc thành thạo không phải chứng chỉ.
