---
name: task-hoan-thanh
description: Chuyển task Asana sang section Done (không mark complete), comment "Anh kiểm tra giúp em ạ" kèm link pull request vào task, nhắn Slack cho Anh_CEO kèm link pull request và link task Asana, rồi xoá file review.md, giao-viec.md, review-giao-viec.md. Luôn trình bày bản xem trước và chờ người dùng nói OK rồi mới làm. Chỉ dùng khi chính người dùng gõ lệnh "task hoàn thành" (hoặc /task-hoan-thanh).
---

# Task hoàn thành

Khi người dùng gõ lệnh "task hoàn thành", làm lần lượt các việc sau:
1. Chuyển task Asana sang section **Done** của project. **Không** mark task là complete.
2. Thêm comment vào task, kèm link pull request.
3. Nhắn Slack cho anh CEO, kèm link pull request và link task Asana.
4. Xoá file `review.md`, `giao-viec.md`, `review-giao-viec.md` ở thư mục gốc của repo hiện tại (nếu có).

**Luôn xin xác nhận trước khi làm.** Lệnh "task hoàn thành" chỉ là yêu cầu chuẩn bị. Phải trình bày bản xem trước và đợi người dùng trả lời "OK", rồi mới cập nhật Asana và gửi Slack. Nếu thiếu thông tin hoặc có gì không khớp thì dừng lại và hỏi, không được đoán.

## Thông tin cố định

- **Anh CEO trên Slack:** `Anh_CEO`, user ID `U02CTCDL6` (workspace eLightUp). Gửi tin nhắn trực tiếp (DM) tới user ID này.
- **Comment Asana:**
  ```
  Anh kiểm tra giúp em ạ.
  Pull request: <link pull request>

  <phần viết thêm của người dùng, nếu có>
  ```
- **Tin nhắn Slack:**
  ```
  Anh kiểm tra task giúp em ạ.
  • Asana: <link task Asana>
  • Pull request: <link pull request>

  <phần viết thêm của người dùng, nếu có>
  ```

## Bước 1: Xác định task Asana và pull request

1. **Task Asana**, lấy theo thứ tự ưu tiên:
   - link hoặc ID task người dùng đưa kèm lệnh;
   - task Asana đang được nói đến trong cuộc trò chuyện hiện tại;
   - nếu vẫn không chắc là task nào thì hỏi người dùng.

   Lấy task ID từ URL, đoạn số sau `/task/`, ví dụ `https://app.asana.com/.../task/1220891854918061`.
2. Đọc task bằng tool `get_task` của Asana connector, với `opt_fields` gồm `name,permalink_url,memberships.project.gid,memberships.project.name,memberships.section.gid,memberships.section.name`, để lấy tên, link, project và section hiện tại.
3. Với project của task, dùng `get_project` với `include_sections: true` để tìm section tên **Done** (không phân biệt hoa thường) và lấy GID của nó. Ví dụ, project "Slim SEO" có section Done với GID `1158055376665866`, nhưng luôn đọc lại vì section có thể thay đổi.
   - Nếu task thuộc nhiều project, chuyển trong từng project có section Done, và liệt kê rõ trong bản xem trước.
   - Nếu project không có section Done thì dừng lại và hỏi người dùng.
4. **Pull request**, lấy theo thứ tự ưu tiên:
   - link PR người dùng đưa kèm lệnh;
   - PR của branch hiện tại: `gh pr view --json url,number,title,state`;
   - nếu không tìm thấy PR thì hỏi người dùng.

   Nếu PR đã đóng hoặc đã merge thì vẫn dùng được, nhưng phải nói rõ trạng thái đó trong báo cáo.
5. **File review:** tìm `review.md`, `giao-viec.md`, `review-giao-viec.md` ở thư mục gốc của repo (`git rev-parse --show-toplevel`). Với mỗi file, kiểm tra xem git có đang theo dõi không: `git ls-files --error-unmatch <tên file>`.

Tool của connector có thể đang ở dạng deferred. Khi đó tải chúng trong một lần `ToolSearch` trước khi gọi: `get_task`, `get_project`, `update_tasks`, `add_comment` của Asana và `slack_send_message` của Slack. Nếu connector Asana hoặc Slack chưa được kết nối thì dừng lại và báo cho người dùng.

## Bước 2: Xin xác nhận

Trình bày cho người dùng (bằng tiếng Việt), chưa gọi bất kỳ tool nào để thay đổi dữ liệu:
- **Task Asana:** tên task, link, section hiện tại, và section sẽ chuyển tới (Done).
- **Pull request:** số PR, tiêu đề, link, và trạng thái (open/merged/closed).
- **Comment sẽ thêm vào task:** nội dung đầy đủ, đã điền link pull request thật.
- **Tin nhắn Slack** gửi tới `Anh_CEO`: nội dung đầy đủ, đã điền link thật.
- **File review:** đường dẫn đầy đủ của `review.md`, `giao-viec.md`, `review-giao-viec.md` sẽ bị xoá, hoặc ghi rõ file nào không có. Nếu file đang được git theo dõi (đã commit) thì ghi rõ điều đó, và không xoá trừ khi người dùng xác nhận riêng.

Kết thúc bằng câu hỏi: **có muốn viết thêm gì vào comment Asana hoặc tin nhắn Slack không?** Trả lời "OK" để gửi luôn, gửi nội dung muốn thêm, hoặc cho biết cần sửa gì.

**Phần viết thêm của người dùng:**
- Nếu người dùng gửi nội dung muốn thêm, gắn nội dung đó vào **cuối** comment Asana và/hoặc tin nhắn Slack: sau toàn bộ nội dung cố định và các link, cách một dòng trống.
- Nếu người dùng nói rõ chỉ thêm vào một nơi (chỉ Asana hoặc chỉ Slack) thì chỉ thêm vào nơi đó. Nếu không nói rõ thì thêm vào cả hai.
- Giữ nguyên từng chữ người dùng viết, không sửa câu chữ, không dịch.
- Sau khi thêm, trình bày lại bản xem trước đầy đủ và tiếp tục chờ "OK". Không gửi ngay chỉ vì người dùng vừa gửi phần viết thêm.

**Dừng lại và chờ.** Chỉ làm tiếp khi người dùng đồng ý rõ ràng với đúng bản xem trước này, ví dụ "OK", "được", "gửi đi".
- Nếu người dùng muốn sửa (nội dung, task, PR) thì sửa rồi trình bày lại và tiếp tục chờ.
- Nếu người dùng từ chối hoặc nói chuyện khác thì không làm gì cả.

## Bước 3: Cập nhật Asana (sau khi người dùng nói OK)

1. Dùng `update_tasks` với `add_projects: [{ project_id: <project GID>, section_id: <GID của section Done> }]` để chuyển task sang section Done. **Không** đặt `completed`. Nếu task đã nằm ở section Done thì bỏ qua bước này và ghi lại.
2. Dùng `add_comment` để thêm vào task đúng comment đã được duyệt ở bước 2 (có link pull request).

## Bước 4: Nhắn Slack cho anh CEO

Dùng `slack_send_message` gửi tới `U02CTCDL6` đúng tin nhắn đã được duyệt ở bước 2.

## Bước 5: Xoá file review

Chỉ làm bước này khi bước 3 và bước 4 đều đã thành công. Xoá đúng các file `review.md`, `giao-viec.md`, `review-giao-viec.md` đã nêu trong bản xem trước: `rm <đường dẫn đầy đủ>/<tên file>`. Không xoá file nào khác. File nào không có thì bỏ qua.

## Bước 6: Báo cáo

Báo cho người dùng bằng tiếng Việt:
- tên task, và task đã được chuyển sang section Done (hoặc đã ở Done từ trước);
- đã thêm comment;
- đã gửi Slack cho anh CEO, kèm hai link đã dùng;
- đã xoá `review.md`, `giao-viec.md`, `review-giao-viec.md` (hoặc file nào không có để xoá).

## Quy tắc

- Không cập nhật Asana, gửi Slack hay xoá `review.md`, `giao-viec.md`, `review-giao-viec.md` trước khi người dùng nói "OK" với bản xem trước. Một lần "OK" chỉ áp dụng cho đúng bản xem trước vừa trình bày.
- Mỗi lệnh chỉ thực hiện một lần cho đúng một task. Không gửi lại tin nhắn hay comment trùng nếu không được yêu cầu.
- Nếu một bước bị lỗi: dừng ở đó, báo cho người dùng bước nào đã xong và bước nào chưa. Không tự thử lại theo cách khác.
- Không tự gọi skill này khi người dùng chưa gõ lệnh, kể cả khi PR đã merge hay task trông như đã xong.
