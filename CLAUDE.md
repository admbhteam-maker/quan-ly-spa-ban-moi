# quan-ly-spa-ban-moi

## Luật tài nguyên cloud (áp cho MỌI phiên, anh Quang chốt 02/12/2026)
Gói miễn phí dùng chung cho mọi dự án; phiên nào cũng phải giữ:
- GitHub Free (repo riêng tư 2.000 phút Actions/tháng, 500 MB artifact): KHÔNG thêm workflow chạy mỗi lần push; kiểm thử chạy trong phiên. Workflow bắt buộc thì chỉ `workflow_dispatch`/`pull_request` vào main, có `paths:`, `concurrency`, `timeout-minutes`, chạy ubuntu (Windows/macOS chỉ khi gắn tag phát hành).
- NGUYÊN TẮC: tính năng của dự án giữ nguyên; chỉ cắt phần thừa (bản build, tệp tự sinh, tệp nháp, bản trùng, nhánh đã gộp, lượt chạy lặp). Tài nguyên app thật sự dùng (âm thanh, ảnh trong game…) được giữ.
- Không commit thư mục build, tệp tự sinh, tệp nháp/bản trùng.
- Gộp PR xong thì xoá nhánh `claude/*` của mình.
- Cloudflare Free (100.000 request/ngày, 10 ms CPU/lần, KV 1.000 ghi/ngày; Pages 500 lần build/tháng, 20.000 tệp/site): thử bằng `wrangler dev`, không deploy để thử; client không hỏi máy chủ dưới 60 giây; gộp ghi; cache tài nguyên tĩnh.
- Vercel Hobby chỉ cho phi thương mại: app kinh doanh/trung tâm đặt trên Cloudflare.
- Trước khi tạo app/repo/Worker mới: báo phiên GĐ để ghi sổ app (BanGiao\Kho_kien_thuc\SO_APP.md trên máy Dell).
- Vượt hạn mức: dừng, báo GĐ; không mở tài khoản mới để lách.
