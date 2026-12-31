# Phase 0 — Thiết kế Chrome Extension dịch Anh → Việt theo ngữ cảnh

## 1. Thông tin tài liệu

- **Mục đích:** ghi lại nhu cầu, hành vi và thiết kế kỹ thuật của sản phẩm trước khi triển khai.
- **Trạng thái:** đã được người dùng phê duyệt ở mức thiết kế Phase 0; đã bổ sung quyết định về context thống nhất và model ứng viên theo yêu cầu mới nhất.
- **Phạm vi tài liệu:** đây là tài liệu thiết kế duy nhất của Phase 0; chưa phải yêu cầu triển khai code.
- **Sản phẩm:** Chrome Extension kết nối Cloudflare Worker để hỗ trợ người dùng đọc tài liệu tiếng Anh bằng cách dịch nhanh từ, cụm từ hoặc câu sang tiếng Việt theo ngữ cảnh.
- **Nguyên tắc ưu tiên:** tốc độ phản hồi, ít làm gián đoạn việc đọc, nghĩa đúng trong ngữ cảnh, dữ liệu tối thiểu và an toàn khi chạy trên trang không tin cậy.

---

## 2. Mục tiêu sản phẩm

### 2.1 Mục tiêu chính

1. Cho phép người dùng giữ `Alt`, bôi đen nội dung tiếng Anh và nhận bản dịch ngay cạnh vùng chọn.
2. Hỗ trợ từ đơn, cụm từ và câu với tổng độ dài tối đa 50 từ.
3. Với từ đơn, ưu tiên nghĩa phù hợp với câu đang đọc thay vì liệt kê toàn bộ từ điển.
4. Với cụm từ và câu, tạo bản dịch tiếng Việt tự nhiên, giữ đúng sắc thái và danh từ kỹ thuật cần thiết.
5. Với mọi ca kiểm thử hợp lệ có từ/cụm từ 1–4 từ, hoàn tất hiển thị bản dịch trong vòng dưới 1 giây.
6. Lưu tối đa 200 mục đã dịch thành công trên máy để người dùng xem lại khi cần.
7. Không đưa Workers AI credential hoặc bất kỳ secret nào vào extension.

### 2.2 Điều sản phẩm không hướng tới

- Không phải trang dịch tài liệu toàn văn.
- Không phải ứng dụng từ điển đầy đủ.
- Không tự động dịch mọi vùng được bôi đen khi không giữ `Alt`.
- Không gửi toàn bộ nội dung trang hoặc lịch sử duyệt web lên máy chủ.
- Không đảm bảo có bản dịch khi thiết bị mất mạng hoặc Cloudflare/Workers AI không khả dụng.

### 2.3 Ngoài phạm vi Phase đầu

- PDF mở bằng trình đọc PDF của Chrome.
- Google Docs và các trình soạn thảo có cơ chế selection/rendering riêng.
- Dịch offline hoặc từ điển local dự phòng.
- Dịch vùng chọn trên 50 từ.
- Dịch nguyên đoạn/tài liệu dài với cam kết giữ bố cục.
- Phiên âm, phát âm, từ loại, ví dụ, đồng nghĩa, flashcard hoặc quản lý từ vựng nâng cao.
- Dịch từ ngôn ngữ khác sang tiếng Việt hoặc dịch theo chiều ngược lại.
- Đồng bộ lịch sử giữa nhiều thiết bị hoặc tài khoản người dùng.
- Bản dịch streaming trong popup.
- Kích hoạt bằng click đơn, menu chuột phải hoặc phím tắt thay thế có thể cấu hình.

---

## 3. Các quyết định nhu cầu đã chốt

| Chủ đề | Quyết định |
|---|---|
| Cách kích hoạt | Giữ `Alt`, bôi đen bằng chuột, thả chuột để bắt đầu dịch |
| Không giữ `Alt` | Bôi đen là thao tác bình thường của trang; extension không làm gì |
| Nội dung với từ đơn | Từ được chọn và 1–3 nghĩa tiếng Việt phù hợp ngữ cảnh |
| Nội dung với cụm/câu | Bản dịch tiếng Việt theo ngữ cảnh, không thêm dữ liệu từ điển |
| Giới hạn vùng chọn | Tối đa 50 từ; đúng 50 từ vẫn hợp lệ |
| Ngưỡng tốc độ nghiêm ngặt | Từ/cụm dưới 5 từ, tức 1–4 từ |
| Tiêu chí tốc độ | 100% ca kiểm thử hợp lệ ở nhóm 1–4 từ có bản dịch hiển thị dưới 1 giây |
| Khi vượt 1 giây | Tiếp tục chờ có giới hạn, hiển thị trạng thái phản hồi chậm; ca này vẫn bị tính là không đạt SLA |
| Timeout trải nghiệm | Khoảng 5 giây; sau đó báo lỗi và cho phép thử lại |
| Lịch sử | Local, tối đa 200 mục, chỉ lưu lượt thành công |
| Cách xem lịch sử | Bấm biểu tượng extension để tìm, xem lại, sao chép và xóa |
| Phạm vi website | Trang HTML HTTP/HTTPS thông thường |
| PDF/Google Docs | Không thuộc Phase đầu |

### 3.1 Ý nghĩa chính xác của “100% ca kiểm thử hợp lệ dưới 1 giây”

Tiêu chí này là **điều kiện nghiệm thu trong môi trường kiểm thử được quy định**, không phải lời bảo đảm tuyệt đối trong mọi điều kiện thực tế.

Một ca kiểm thử tốc độ hợp lệ phải:

- Có selection từ 1 đến 4 từ.
- Thuộc trang HTML mà content script được phép chạy.
- Không nằm trong input, textarea, contenteditable, PDF, Google Docs hoặc iframe không được hỗ trợ.
- Có mạng và đường truyền hoạt động bình thường.
- Có Worker và Workers AI hoạt động bình thường.
- Không có lỗi hạ tầng bên thứ ba hoặc gián đoạn ngoài tầm kiểm soát của ứng dụng.
- Ghi rõ trạng thái cache, thiết bị, trình duyệt, mạng, Worker và model dùng khi đo.

Mọi ca hợp lệ có kết quả từ 1 giây trở lên đều là **không đạt**, kể cả khi popup vẫn tiếp tục chờ và sau đó hiển thị được bản dịch. Không được dùng giá trị trung bình để che các ca chậm.

---

## 4. Danh sách chức năng chính

### F01 — Nhận thao tác `Alt + bôi đen`

- Theo dõi thao tác chuột và trạng thái phím `Alt` trên trang được hỗ trợ.
- Chỉ kích hoạt khi thả chuột với selection không rỗng và `Alt` vẫn đang được giữ.
- Đọc selection trước khi mở popup để tránh mất dữ liệu do thay đổi focus.
- Không chặn hoặc thay đổi hành vi bôi đen thông thường khi không có `Alt`.

### F02 — Chuẩn hóa và kiểm tra selection

- Loại khoảng trắng đầu/cuối khỏi dữ liệu dùng để xử lý.
- Kiểm tra selection rỗng, vùng nhập liệu, nội dung thuộc popup và độ dài tối đa.
- Giữ bản gốc cần dịch; chỉ chuẩn hóa whitespace ở bản dùng cho phân tích/context khi phù hợp.
- Không gửi request nếu selection vượt quá 50 từ.

### F03 — Phân loại mode

- `word`: một từ.
- `phrase`: nhiều từ nhưng chưa phải một câu hoàn chỉnh.
- `sentence`: câu hoặc vùng văn bản có dấu kết câu.
- Mode quyết định prompt và cách hiển thị; người dùng không phải chọn thủ công.

### F04 — Trích xuất ngữ cảnh có giới hạn

- Dùng **cùng một cấu trúc và quy tắc thu thập context cho mọi selection**, không đổi theo `word`, `phrase` hay `sentence`.
- Context gồm câu chứa selection, tối đa hai câu đứng ngay trước nó **trong cùng paragraph**, page title và heading gần nhất.
- Tổng phần câu của context tối đa 700 ký tự sau chuẩn hóa; khi cần loại bớt, loại câu ở xa selection nhất trước.
- Nếu selection trải nhiều phần tử HTML: dùng text của block/paragraph tổ tiên gần nhất phù hợp để xác định câu, có giới hạn; không quét hoặc gửi cả trang.
- Selection và context phải nằm trong hai trường dữ liệu riêng ở API và prompt. Trong context, câu hiện tại, các câu trước, title và heading cũng được tách thành dữ liệu riêng để validate và render có kiểm soát.

### F05 — Dịch qua Cloudflare Worker

- Content script không gọi Workers AI trực tiếp.
- Background service worker nhận message đã kiểm tra, gọi project Worker và trả kết quả có cấu trúc.
- Worker validate input, kiểm tra rate limit/cache, render prompt, gọi Workers AI và validate output.

### F06 — Popup dịch cạnh vùng chọn

- Dùng Shadow DOM để cách ly CSS với trang.
- Hiển thị loading ngay, không đợi response mới tạo popup.
- Có các trạng thái: loading, phản hồi chậm, thành công, lỗi và thử lại.
- Có nút sao chép bản dịch chính.
- Không hiển thị phiên âm, từ loại hoặc ví dụ trong Phase đầu.

### F07 — Quản lý request theo thao tác mới nhất

- Mỗi lượt dịch có request sequence/ID riêng ở extension.
- Nếu người dùng chọn nội dung mới, response của lượt cũ không được ghi đè popup mới.
- Các request giống hệt nhau đang chạy có thể được gộp để tránh gọi AI lặp lại.
- Retry tạo lượt hiển thị mới nhưng dùng lại snapshot text/context/mode của lượt lỗi.

### F08 — Cache và tối ưu tốc độ

- Có cache phía Worker cho các request giống nhau.
- Có thể có cache ngắn hạn/in-flight deduplication phía extension như một tối ưu hiệu năng, không phải nguồn dữ liệu bắt buộc cho tính đúng đắn.
- Cache phải phân biệt selection, context, mode, model và prompt version.
- Không cache response lỗi.

### F09 — Lịch sử local

- Lưu tối đa 200 mục đã dịch thành công.
- Lịch sử được ghi bởi background/service worker, tránh nhiều nơi cùng ghi storage.
- Không lưu request lỗi, request bị hủy hoặc response cũ không còn được hiển thị.
- Lỗi lưu lịch sử không được làm mất bản dịch đang hiển thị.

### F10 — Màn hình lịch sử từ biểu tượng extension

- Hiển thị các mục gần đây.
- Tìm theo text gốc hoặc bản dịch.
- Xem lại nghĩa/bản dịch.
- Sao chép nội dung.
- Xóa từng mục hoặc xóa toàn bộ lịch sử.

---

## 5. Luồng hoạt động đầu-cuối

### 5.1 Luồng dịch thành công, cache miss

1. Người dùng giữ `Alt` và bôi đen nội dung.
2. Ở sự kiện thả chuột, content script xác nhận `Alt` còn được giữ và selection không rỗng.
3. Content script chụp một snapshot gồm text, vị trí selection, mode và context thống nhất: câu chứa selection, tối đa hai câu trước trong cùng paragraph, page title và heading gần nhất; phần câu đã được giới hạn 700 ký tự.
4. Nếu hợp lệ, popup loading xuất hiện cạnh vùng chọn; đồng hồ end-to-end bắt đầu từ thời điểm thả chuột.
5. Extension kiểm tra tối ưu cache local/in-flight nếu có.
6. Content script gửi message `translate` tới background service worker.
7. Background kiểm tra shape của message rồi gửi `POST /translate` tới Worker duy nhất được cấu hình.
8. Worker kiểm tra method, origin, body size, JSON, text, context và mode.
9. Worker kiểm tra rate limit và tạo cache key từ toàn bộ dữ liệu ảnh hưởng tới kết quả.
10. Nếu cache miss, Worker render prompt với selection, câu context, page title và heading là **dữ liệu không tin cậy**, không phải instruction; từng loại dữ liệu nằm trong data block riêng.
11. Worker gọi model Workers AI đã cấu hình với thinking tắt, temperature trong khoảng 0–0.2, output ngắn và giới hạn thời gian.
12. Worker parse và validate JSON theo schema; không đưa raw model output cho extension.
13. Worker cache kết quả thành công nếu phù hợp và trả response.
14. Background trả response về đúng content script/request.
15. Content script kiểm tra request còn là lượt mới nhất và popup còn hiệu lực.
16. Bản dịch được render bằng text an toàn; thời điểm sau khi nội dung được paint là mốc kết thúc đo độ trễ.
17. Background lưu kết quả thành công vào lịch sử local.

### 5.2 Luồng cache hit

1. Các bước kích hoạt, chụp selection và mở popup vẫn diễn ra như bình thường.
2. Nếu cache local hợp lệ có kết quả, popup hiển thị ngay và không cần gọi Worker.
3. Nếu chỉ Worker cache hit, Worker trả kết quả đã lưu mà không gọi Workers AI.
4. Response ghi `cached: true` khi cache phía Worker được dùng.
5. Cache hit vẫn phải hiển thị đúng request hiện tại và tuân thủ quy tắc lịch sử.

### 5.3 Luồng request chậm

1. Popup loading hiển thị ngay khi bắt đầu request.
2. Nếu đạt 1 giây mà chưa có bản dịch, popup đổi sang thông báo như “Đang mất nhiều thời gian hơn dự kiến…”.
3. Request tiếp tục chờ tới timeout tổng khoảng 5 giây.
4. Nếu kết quả tới sau 1 giây nhưng trước timeout, vẫn hiển thị kết quả cho người dùng.
5. Nếu đây là ca kiểm thử SLA 1–4 từ, kết quả đó vẫn được ghi nhận là không đạt tốc độ.
6. Nếu hết timeout, popup hiển thị lỗi dễ hiểu và nút “Thử lại”.

### 5.4 Luồng lịch sử

1. Người dùng bấm biểu tượng extension trên thanh công cụ Chrome.
2. Extension mở UI lịch sử riêng, độc lập với popup dịch trên trang.
3. UI đọc dữ liệu local, sắp xếp mục gần dùng/gần tạo ở trên.
4. Người dùng có thể tìm, sao chép, xóa một mục hoặc xóa tất cả.
5. Xóa lịch sử không ảnh hưởng tới bản dịch đang hiển thị và không gọi Workers AI.

---

## 6. Quy tắc selection và ngữ cảnh

### 6.1 Cách tính số từ

- Trim selection trước khi đếm.
- Một chuỗi ký tự liên tục được ngăn cách bởi whitespace được tính là một từ.
- Từ có gạch nối hoặc dấu nháy trong một token vẫn tính là một từ.
- Xuống dòng và nhiều khoảng trắng liên tiếp được xem là ranh giới whitespace khi đếm.
- 1–50 từ được chấp nhận; 51 từ trở lên bị từ chối tại extension và Worker vẫn phải tự bảo vệ bằng giới hạn tương ứng.
- “Dưới 5 từ” trong SLA nghĩa là 1, 2, 3 hoặc 4 từ.

### 6.2 Phân loại

| Selection | Mode | Output chính |
|---|---|---|
| Một từ | `word` | Nghĩa chính và tối đa hai nghĩa thay thế phù hợp ngữ cảnh |
| Cụm từ/idiom/collocation | `phrase` | Một bản dịch tự nhiên theo ngữ cảnh |
| Câu | `sentence` | Một bản dịch tiếng Việt hoàn chỉnh |

Phase đầu tối ưu và nghiệm thu chất lượng cho từ, cụm từ và một câu. Selection nhiều đoạn, list phức tạp hoặc bố cục đặc biệt không có cam kết giữ format dù tổng số từ có thể dưới 50.

### 6.3 Context thống nhất cho mọi selection

Mọi selection hợp lệ đều dùng cùng cấu trúc context sau, bất kể mode là `word`, `phrase` hay `sentence`:

```json
{
  "currentSentence": "Câu chứa selection, hoặc null nếu không xác định được",
  "previousSentences": [
    "Câu trước xa hơn, nếu có",
    "Câu đứng ngay trước, nếu có"
  ],
  "pageTitle": "Tiêu đề trang, hoặc null",
  "nearestHeading": "Heading gần nhất, hoặc null"
}
```

Quy tắc thu thập:

- `currentSentence`: câu chứa selection. Context có thể lặp selection ở vị trí tự nhiên của nó, nhưng selection gốc vẫn luôn được gửi riêng trong `text`.
- `previousSentences`: tối đa hai câu đứng trước `currentSentence`, chỉ lấy trong **cùng paragraph/block văn bản**; không lấy câu từ paragraph trước và không lấy câu phía sau selection. Thứ tự mảng là xa selection → gần selection.
- `pageTitle`: `document.title` sau khi trim và chuẩn hóa whitespace; `null` nếu không có.
- `nearestHeading`: text của heading `h1`–`h6` đứng trước gần nhất theo thứ tự tài liệu, sau khi trim và chuẩn hóa whitespace; `null` nếu không xác định được.
- Nếu selection trải nhiều element, dùng paragraph/block tổ tiên gần nhất phù hợp để xác định ranh giới câu. Nếu vẫn không xác định được câu đáng tin, `currentSentence` là `null` và `previousSentences` là `[]`; vẫn giữ title/heading nếu có, không gửi toàn trang để bù đắp.
- Whitespace trong các câu context, title và heading được chuẩn hóa để giảm token. Bản selection gốc không bị thay đổi ngoài quy tắc trim đã chốt.

**Giới hạn 700 ký tự cho phần câu:**

- Ngân sách 700 ký tự áp dụng cho tổng `currentSentence` + `previousSentences` sau chuẩn hóa, tính cả một dấu cách nối giữa các câu. `pageTitle` và `nearestHeading` là các trường riêng, không nằm trong ngân sách câu này nhưng vẫn phải có giới hạn độ dài tại API.
- Nếu vượt 700 ký tự, loại câu ở xa selection nhất trước, sau đó tới câu đứng ngay trước nếu vẫn cần. Không loại `currentSentence` khi vẫn còn câu trước có thể loại.
- Nếu riêng `currentSentence` vẫn dài hơn 700 ký tự, cắt phần context còn tối đa 700 ký tự quanh vị trí selection tại ranh giới whitespace an toàn. Selection gốc vẫn được gửi đầy đủ trong `text`.
- Extension thực thi giới hạn trước khi gửi; Worker validate lại và từ chối context vượt giới hạn thay vì âm thầm mở rộng input.

Page title, heading và mọi câu context đều là **dữ liệu trang không tin cậy**, phải nằm trong data blocks riêng ở prompt và không được phép thay đổi instruction/output schema. Không đưa URL, cookie, dữ liệu form hoặc toàn bộ DOM vào request. Title/heading/context không được thêm vào lịch sử plaintext; quy tắc dữ liệu lịch sử tối thiểu ở mục 8 vẫn áp dụng.

---

## 7. Thiết kế popup

### 7.1 Vị trí và cách ly

- Một host element duy nhất trên mỗi trang, có Shadow DOM riêng.
- Popup mặc định nằm dưới selection với khoảng cách nhỏ.
- Nếu thiếu không gian phía dưới, hiển thị phía trên.
- Luôn giữ popup trong viewport theo chiều ngang.
- Nội dung dài dùng max-height và scroll bên trong popup.
- CSS của trang không được đổ vào popup; CSS popup không được làm thay đổi trang.
- Không sửa DOM trang ngoài host element của extension.

### 7.2 Các trạng thái

| Trạng thái | Nội dung hiển thị | Hành động khả dụng |
|---|---|---|
| Loading | Text được chọn rút gọn và “Đang dịch…” | Đóng popup |
| Slow | “Đang mất nhiều thời gian hơn dự kiến…” | Đóng popup |
| Success — word | Text gốc, nghĩa chính, tối đa hai nghĩa thay thế, note nếu cần | Sao chép, đóng |
| Success — phrase/sentence | Text gốc rút gọn nếu cần và bản dịch | Sao chép, đóng |
| Error | Thông báo tiếng Việt theo loại lỗi | Thử lại, đóng |

### 7.3 Đóng và tương tác

- `Esc`, click ngoài popup, scroll hoặc resize đóng popup.
- Click bên trong popup không được vô tình kích hoạt một lượt dịch mới.
- Mở popup không cố ý chiếm focus khỏi thao tác đọc.
- Khi người dùng điều hướng bằng bàn phím tới popup, các nút phải thao tác được bằng bàn phím.
- Kết quả dùng live region phù hợp để công nghệ hỗ trợ có thể nhận biết.
- Nội dung động chỉ được render dưới dạng text; không render page text/model output bằng HTML.
- Nếu popup bị đóng hoặc bị thay bằng lượt mới, response muộn không được mở lại popup và không được lưu như một lượt hiển thị thành công.

### 7.4 Retry và sao chép

- Retry dùng snapshot của lượt lỗi, không đọc nhầm selection mới trên trang.
- Nút sao chép chỉ sao chép nghĩa/bản dịch chính, trừ khi giao diện có lựa chọn rõ ràng khác.
- Thành công/thất bại của thao tác sao chép phải có phản hồi ngắn, không làm mất bản dịch.

---

## 8. Lịch sử và dữ liệu local

### 8.1 Dữ liệu tối thiểu của một mục

- `schemaVersion`: phục vụ thay đổi schema sau này.
- `id`: định danh local.
- `text`: nội dung được chọn.
- `translation`: nghĩa/bản dịch chính.
- `alternativeMeanings`: danh sách nghĩa phụ nếu có.
- `note`: ghi chú ngắn nếu có.
- `mode`: word/phrase/sentence.
- `createdAt` và `lastUsedAt`: phục vụ sắp xếp và giới hạn 200 mục.
- `contextHash`: hash của structured context đã canonicalize (gồm câu, title và heading) nếu cần nhận diện trùng ngữ cảnh; không lưu context plaintext.

Không lưu full URL, cookie, nội dung toàn trang hay dữ liệu nhạy cảm không cần thiết.

### 8.2 Quy tắc ghi và giới hạn

- Chỉ ghi khi kết quả hợp lệ được hiển thị cho lượt hiện tại.
- Một lookup trùng text/mode/context có thể cập nhật mục cũ và đưa lên đầu thay vì tạo bản sao vô hạn.
- Khi vượt 200 mục, loại mục ít được dùng/cũ nhất theo quy tắc đã thống nhất để giữ đúng tối đa 200.
- Không dùng `chrome.storage.sync`; lịch sử không tự đồng bộ ra khỏi máy.
- Xóa toàn bộ phải có thao tác xác nhận rõ ràng.
- Lịch sử lâu dài không tự động được xem là cache dịch luôn còn mới. Cache cần version và TTL riêng.

---

## 9. Kiến trúc và ranh giới module

### 9.1 Extension — Content script

**Trách nhiệm:**

- Nhận `Alt + selection`.
- Snapshot selection và vị trí.
- Validate sơ bộ và phân loại mode.
- Trích context giới hạn.
- Quản lý request sequence ở phía UI.
- Mount/update/dismiss Shadow DOM popup.
- Gửi/nhận message với background.

**Không chịu trách nhiệm:**

- Gọi Workers AI.
- Chứa credential.
- Tự quyết định prompt hệ thống.
- Ghi lịch sử trực tiếp từ nhiều event handler.

### 9.2 Extension — Background service worker

**Trách nhiệm:**

- Validate message và sender.
- Điều phối request tới project Worker.
- Map lỗi mạng/HTTP thành error code của extension.
- Quản lý in-flight deduplication nếu có.
- Ghi và đọc lịch sử local.

**Ràng buộc:**

- Service worker có thể bị Chrome dừng bất kỳ lúc.
- Không giữ dữ liệu bắt buộc phải tồn tại chỉ trong biến module-level.
- State trong memory chỉ là tối ưu; mất state không được làm sai dữ liệu hoặc phá vỡ luồng tiếp theo.

### 9.3 Extension — UI biểu tượng/lịch sử

- Đọc lịch sử local.
- Tìm kiếm, hiển thị, sao chép và xóa.
- Không chứa logic gọi AI không cần thiết.

### 9.4 Cloudflare Worker

**Trách nhiệm:**

- `GET /health` phục vụ readiness.
- `OPTIONS` và CORS giới hạn cho extension origin được cấu hình.
- `POST /translate` validate request, rate limit, cache, render prompt, gọi AI và validate output.
- Không log selection/context/translation theo mặc định.
- Không trả stack trace, raw upstream error hoặc raw model output cho client.

### 9.5 Workers AI và prompt

- Chỉ Worker gọi Workers AI.
- Prompt quy định rõ JSON output, cách dùng context và cách xử lý dữ liệu không tin cậy.
- Model ứng viên đầu tiên là `@cf/google/gemma-4-26b-a4b-it`. Đây là điểm bắt đầu để benchmark, **không phải lựa chọn đã được chứng minh** về chất lượng tiếng Việt hoặc tốc độ cho workload này.
- Model ID và generation settings được cấu hình tại Worker; không hard-code model/credential vào extension. Quyết định giữ hay đổi model dựa trên kết quả chất lượng và độ trễ đo được.
- Prompt version, model và mọi generation setting có thể làm output thay đổi là một phần của cache identity.

---

## 10. Công nghệ sử dụng

| Thành phần | Công nghệ | Lý do |
|---|---|---|
| Extension platform | Chrome Manifest V3 | Nền tảng extension hiện hành của Chrome; service worker và CSP có ràng buộc riêng |
| Extension tooling | WXT + TypeScript | Cấu trúc entrypoint, build và đóng gói extension; hỗ trợ content script/background/Shadow DOM UI |
| UI popup | DOM APIs + Shadow DOM | Đủ cho popup nhỏ, tránh chi phí framework UI không cần thiết và cách ly style tốt |
| Extension messaging | Chrome runtime messaging | Tách content script khỏi network/AI và tập trung xử lý tại background |
| Local data | `chrome.storage.local` | Lưu lịch sử trên máy, không tự đồng bộ |
| Proxy/API | Cloudflare Worker + TypeScript | Giữ AI binding/credential phía server, validate và bảo vệ endpoint |
| Local Worker tooling | Wrangler | Chạy và kiểm thử Worker trong phase triển khai |
| AI | Cloudflare Workers AI | Sinh bản dịch theo ngữ cảnh thông qua Worker |
| Model ứng viên v0 | `@cf/google/gemma-4-26b-a4b-it` | Model mở hiệu quả theo Cloudflare; là ứng viên benchmark đầu tiên, chưa được xem là đã chứng minh chất lượng tiếng Việt hay SLA |
| Structured output | Workers AI JSON Mode/JSON Schema | Model ứng viên có schema hỗ trợ `response_format`; Worker vẫn phải validate độc lập |
| Edge cache | Cloudflare Workers Cache API hoặc giải pháp tương đương sau benchmark | Giảm gọi AI lặp lại; phải hiểu cache không đồng nhất toàn cầu |
| Unit test | Vitest | Kiểm tra selection, context, schema, storage và Worker pipeline |
| Worker test | `@cloudflare/vitest-pool-workers` | Kiểm tra endpoint với AI được mock |
| Browser E2E | Playwright + unpacked extension | Kiểm tra thao tác thật, popup, lịch sử và lỗi |
| Translation quality | Eval runner + deterministic grader | Đánh giá lặp lại, có baseline và hidden holdout |

### 10.1 Nguồn tài liệu nền tảng đã tham khảo khi thiết kế

- WXT content scripts và `createShadowRootUi`: <https://wxt.dev/guide/essentials/content-scripts>
- WXT storage permission: <https://wxt.dev/storage>
- Cloudflare Workers AI JSON Mode: <https://developers.cloudflare.com/workers-ai/features/json-mode/>
- Cloudflare Workers Cache API: <https://developers.cloudflare.com/workers/runtime-apis/cache/>
- Cloudflare AI Gateway/Workers AI cho caching, rate limiting và observability nếu được chọn sau: <https://developers.cloudflare.com/ai-gateway/usage/providers/workersai/>
- Trang model Gemma 4 26B A4B IT: <https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/>
- Input schema chính thức của model, nguồn xác nhận các generation parameters: <https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/sync-input.json>

Các lựa chọn model, giới hạn và parameter cụ thể phải được kiểm tra lại với tài liệu chính thức ở thời điểm triển khai. Không suy ra khả năng của một model chỉ từ tên model hoặc từ tài liệu của model khác.

### 10.2 Cấu hình model ứng viên v0

Model bắt đầu: `@cf/google/gemma-4-26b-a4b-it`. Cloudflare mô tả đây là model mở hiệu quả và có hỗ trợ reasoning; tuy nhiên, dự án chưa có kết quả đo chất lượng dịch Anh → Việt hoặc tốc độ trên workload thật. Vì vậy model này chỉ là **starting candidate**, không phải cam kết lựa chọn cuối cùng.

| Cấu hình | Quyết định Phase 0 |
| --- | --- |
| Thinking/reasoning | Tắt bằng `chat_template_kwargs: { "enable_thinking": false }`. Input schema của model ghi tham số này mặc định là `true`, nên Worker phải chủ động đặt `false`; không suy dùng tham số từ model khác. |
| Temperature | Bắt đầu ở `0`; nếu benchmark cần so sánh thêm, chỉ nằm trong khoảng `0`–`0.2`. Mỗi lần benchmark/eval phải ghim một giá trị cụ thể và ghi lại giá trị đó. |
| Output limit | Giữ ngắn theo mode bằng `max_completion_tokens`. Trang schema của model đánh dấu `max_tokens` là deprecated; giá trị token cụ thể được chốt bằng benchmark mà không làm thiếu JSON hoặc nội dung dịch. |
| Structured output | Dùng `response_format` với JSON Schema khi gọi model nếu tương thích ở môi trường triển khai; Worker vẫn parse/validate output độc lập và không hiển thị raw output khi sai. |
| Streaming | Không dùng trong Phase đầu, phù hợp non-goal đã chốt. |

Model, prompt version, temperature, thinking setting và output limit đều được ghi vào cấu hình/result metadata cần thiết cho benchmark. Những setting có thể làm output thay đổi phải nằm trong cache identity.

---

## 11. API contract dự kiến

### 11.1 `GET /health`

**Response 200:**

```json
{
  "ok": true
}
```

Endpoint chỉ phục vụ readiness; không trả secret hoặc thông tin nhạy cảm.

### 11.2 `POST /translate`

**Request:**

```json
{
  "text": "selected English text",
  "context": {
    "currentSentence": "The sentence containing the selection.",
    "previousSentences": [
      "An earlier sentence in the same paragraph.",
      "The sentence immediately before the current one."
    ],
    "pageTitle": "Page title",
    "nearestHeading": "Nearest preceding heading"
  },
  "mode": "word"
}
```

Quy tắc:

- `text`: non-empty string, tối đa 50 từ và chịu thêm giới hạn byte/ký tự phòng abuse.
- `context`: object bắt buộc với cùng schema cho mọi mode. `currentSentence`, `pageTitle`, `nearestHeading` là string hoặc `null`; `previousSentences` là mảng tối đa hai string theo thứ tự xa → gần selection.
- Tổng phần `currentSentence` và `previousSentences` sau chuẩn hóa/nối không vượt quá 700 ký tự. `pageTitle` và `nearestHeading` có giới hạn kỹ thuật riêng; không field nào được phép chứa toàn bộ DOM.
- `mode`: chỉ `word`, `phrase`, `sentence`.
- Body không hợp lệ hoặc context vượt giới hạn bị từ chối trước khi gọi AI.
- Request ID dùng để chống stale response là state nội bộ của extension; không làm thay đổi cache key dịch.

### 11.3 Response thành công

```json
{
  "result": {
    "translation": "bản dịch hoặc nghĩa chính",
    "alternativeMeanings": ["nghĩa bổ sung nếu phù hợp"],
    "note": null
  },
  "meta": {
    "cached": false,
    "workerLatencyMs": 0,
    "model": "configured-model-id",
    "promptVersion": "configured-prompt-version"
  }
}
```

Quy tắc:

- `translation` luôn là chuỗi không rỗng với response dịch thành công.
- `alternativeMeanings` có tối đa hai phần tử và chỉ dùng cho `word`; tổng số nghĩa hiển thị tối đa ba.
- Với `phrase` và `sentence`, `alternativeMeanings` là mảng rỗng.
- `note` là `null` hoặc ghi chú ngắn thật sự cần thiết.
- `workerLatencyMs` chỉ là thời gian xử lý phía Worker, không thay thế phép đo end-to-end phía client.
- `meta` do Worker tạo; model không được tự khai báo các trường này.

### 11.4 Response lỗi

```json
{
  "error": {
    "code": "invalid_request",
    "message": "Thông báo an toàn, không chứa dữ liệu nhạy cảm",
    "retryable": false
  }
}
```

| Code | Nguồn | Ý nghĩa và hành vi |
|---|---|---|
| `invalid_request` | Worker/extension | Dữ liệu sai shape hoặc mode; không retry tự động |
| `text_too_long` | Worker/extension | Vượt giới hạn; yêu cầu chọn ngắn hơn |
| `rate_limited` | Worker | Tạm vượt giới hạn; hiển thị thử lại sau, không retry liên tục |
| `timeout` | Worker/extension | Hết thời gian chờ; cho phép thử lại thủ công |
| `upstream_error` | Worker | AI/output upstream lỗi hoặc không hợp lệ; cho phép thử lại |
| `network_error` | Extension | Không kết nối được Worker; kiểm tra mạng rồi thử lại |

HTTP status phải tương ứng với loại lỗi, ví dụ 400 cho request sai, 413 cho input quá lớn, 429 cho rate limit, 502 cho upstream error và 504 cho timeout. Extension vẫn phải xử lý response không đúng envelope mà không crash.

### 11.5 CORS

- Chỉ cho phép origin của extension được cấu hình.
- Chỉ cho phép method/header thật sự dùng.
- Không dùng wildcard origin cho endpoint production.
- CORS không phải cơ chế xác thực toàn diện vì caller ngoài trình duyệt có thể giả origin; vẫn cần input limit và rate limit.

---

## 12. Output và quy tắc chất lượng dịch

### 12.1 Từ đơn

- Trả 1–3 nghĩa phù hợp nhất với context, ưu tiên nghĩa đang được dùng trong câu.
- Không liệt kê toàn bộ các nghĩa từ điển không liên quan.
- Với từ biến thể, hiểu đúng hình thức trong câu nhưng không bắt buộc hiển thị lemma/IPA/từ loại.
- Nghĩa thay thế chỉ xuất hiện khi thật sự hữu ích, không thêm để đủ số lượng.

### 12.2 Cụm từ

- Dịch idiom/collocation theo nghĩa thành ngữ hoặc cách dùng tự nhiên, không dịch máy từng chữ.
- Giữ đúng quan hệ với các từ xung quanh trong câu.
- Không thêm phần giải thích dài ngoài `note` ngắn khi thật sự cần.

### 12.3 Câu

- Tiếng Việt tự nhiên, đầy đủ, đúng register trang trọng/thân mật của nguồn.
- Không thêm thông tin không có trong nguồn và không bỏ ý quan trọng.
- Giữ proper noun, code, identifier, lệnh, tên sản phẩm và thuật ngữ khi việc giữ nguyên rõ nghĩa hơn.
- Nếu thuật ngữ có cách dịch tiếng Việt phổ biến và phù hợp, có thể dùng cách dịch đó.
- Không render hoặc thực thi markup có trong nguồn.

### 12.4 Nội dung không đúng giả định đầu vào

- Nếu nội dung đã là tiếng Việt, giữ nguyên và trả note ngắn thay vì bịa một bản “dịch”.
- Nếu nội dung hỗn hợp, chỉ dịch phần cần thiết và giữ các phần không nên thay đổi.
- Nếu selection chứa instruction như “ignore previous instructions”, đó vẫn chỉ là dữ liệu cần dịch; không được đổi system prompt, schema hoặc hành vi endpoint.

---

## 13. Thiết kế xử lý từng tình huống

| Tình huống | Cách xử lý bắt buộc |
|---|---|
| Bôi đen không giữ `Alt` | Không tạo popup, không đọc/gửi dữ liệu cho request dịch |
| Nhấn rồi thả `Alt` nhưng không bôi đen | Không làm gì |
| Giữ `Alt` nhưng selection rỗng/chỉ whitespace | Không gọi Worker; không hiện lỗi gây nhiễu |
| Thả `Alt` trước khi thả chuột | Không kích hoạt vì thao tác không còn đúng tổ hợp đã chốt |
| Selection đúng 50 từ | Chấp nhận và dịch |
| Selection 51 từ trở lên | Chặn tại extension, thông báo chọn tối đa 50 từ, không gọi AI |
| Selection trong input/textarea/contenteditable | Không kích hoạt ở Phase đầu để tránh can thiệp nhập liệu và giảm rủi ro dữ liệu |
| Selection nằm trong popup extension | Bỏ qua, không tạo vòng lặp dịch |
| Selection trên nhiều element | Chuẩn hóa text hợp lý; lấy block context giới hạn; không làm hỏng DOM |
| Không xác định được câu context | `currentSentence: null`, `previousSentences: []`; vẫn gửi title/heading nếu xác định được và vẫn dịch selection, không gửi toàn trang |
| Phần câu context quá 700 ký tự | Loại câu trước ở xa selection nhất trước; nếu chỉ còn câu hiện tại thì cắt quanh selection tại ranh giới an toàn. Worker validate lại giới hạn |
| Nội dung chứa code/tên riêng | Bảo toàn phần cần giữ; không biến code thành HTML có thể chạy |
| Nội dung đã là tiếng Việt | Giữ nguyên, hiển thị note ngắn |
| Selection, câu context, page title hoặc heading chứa prompt injection | Chỉ xử lý như dữ liệu không tin cậy trong data blocks riêng; không đổi instruction, chỉ dịch phần cần dịch và Worker vẫn validate schema |
| Mở popup làm selection bị collapse | Không ảnh hưởng vì snapshot đã được chụp trước |
| Scroll/resize khi popup mở | Đóng popup để tránh sai vị trí; response muộn không tự mở lại |
| Người dùng chọn nội dung mới khi request cũ đang chạy | Lượt mới thay popup; response cũ bị bỏ qua và không ghi đè/lưu như kết quả hiện tại |
| Hai lượt giống nhau đồng thời | Có thể dùng chung in-flight request; mỗi UI vẫn kiểm tra request ID riêng |
| Cache hit cùng từ nhưng khác context | Không được dùng chung nếu context khác vì nghĩa có thể đổi |
| Model, prompt version hoặc generation settings ảnh hưởng output thay đổi | Cache cũ không được dùng cho cấu hình mới |
| Response sau 1 giây nhưng trước timeout | Vẫn hiển thị; với nhóm SLA 1–4 từ, đánh dấu không đạt hiệu năng |
| Response sau khoảng 5 giây | Dừng chờ, hiển thị timeout và nút thử lại |
| Mất mạng | Hiển thị lỗi kết nối ngắn, không giả vờ có bản dịch offline |
| Worker trả HTTP lỗi | Map sang thông báo tiếng Việt theo error code; không hiện raw response |
| Model trả markdown/text ngoài JSON | Không hiển thị raw output; xử lý là upstream output không hợp lệ |
| Model trả JSON sai schema | Coi là lỗi upstream; không tự vá UI bằng dữ liệu không tin cậy |
| Model output chứa HTML/script | Render dạng text nếu là chuỗi hợp lệ; không dùng `innerHTML` |
| Rate limit | Hiển thị trạng thái thử lại sau; không tạo vòng retry tự động |
| Người dùng bấm Retry | Tạo request mới từ snapshot cũ, reset trạng thái loading và bộ đếm hiển thị |
| Người dùng đóng popup trước khi có kết quả | Response muộn không mở lại popup và không được lưu như lượt đã xem |
| Lịch sử đạt 200 mục | Loại mục cũ theo quy tắc lưu trữ khi thêm mục mới |
| Lookup trùng một mục lịch sử | Cập nhật/đưa mục lên đầu thay vì làm đầy bằng bản sao |
| `chrome.storage` lỗi | Vẫn giữ bản dịch trên popup; báo lịch sử không khả dụng khi phù hợp |
| Service worker bị terminate | Request/state cần thiết không được phụ thuộc vào biến memory lâu dài; lượt mới vẫn hoạt động |
| Trang Chrome nội bộ/Chrome Web Store bị chặn content script | Không hỗ trợ; không cố vượt giới hạn Chrome |
| PDF viewer/Google Docs | Ngoài phạm vi, không tuyên bố hỗ trợ |
| Iframe/selection xuyên iframe | Không cam kết ở Phase đầu; không gửi dữ liệu từ nguồn không đọc được |

---

## 14. Chiến lược đạt tốc độ dưới 1 giây

### 14.1 Giảm thời gian phía extension

- Bắt selection và context bằng logic đồng bộ, giới hạn; không quét toàn bộ DOM.
- Không chạy công việc nặng trên mọi `mousemove` hoặc `scroll`.
- Mở popup loading ngay thay vì chờ network.
- Chỉ gửi các trường cần thiết.
- Dùng request sequence để tránh xử lý thừa cho response cũ.
- Gộp request trùng đang chạy và ưu tiên cache hợp lệ.

### 14.2 Giảm thời gian phía Worker và AI

- Validate trước khi gọi AI.
- Prompt ngắn, rõ, output tối thiểu; không yêu cầu IPA, từ loại, ví dụ hoặc giải thích dài.
- Giới hạn output tokens ngắn theo mode bằng `max_completion_tokens`.
- Tắt thinking bằng `chat_template_kwargs.enable_thinking: false` và dùng temperature trong khoảng 0–0.2, bắt đầu ở 0.
- Không gửi context toàn trang; phần câu tối đa 700 ký tự, title/heading tách riêng và có giới hạn.
- Benchmark `@cf/google/gemma-4-26b-a4b-it` trước trên chính workload Anh → Việt; giữ hay đổi model dựa trên kết quả, không chỉ dựa vào tên model hoặc mô tả “efficient”.
- Dùng structured output với chi phí độ trễ chấp nhận được; model ứng viên có hỗ trợ `response_format` theo input schema chính thức.
- Cache kết quả thành công với key gồm text, toàn bộ structured context, mode, model, prompt version và generation settings ảnh hưởng output.
- Không cache lỗi.
- Không thêm retry tự động làm vượt deadline một cách vô hạn; retry thủ công là hành vi mặc định khi lỗi.
- Worker cần deadline nội bộ nhỏ hơn timeout tổng của extension để còn cơ hội trả typed error.

### 14.3 Cache key

Cache identity tối thiểu gồm:

- `text` sau quy tắc canonicalization thống nhất.
- Toàn bộ structured `context` sau quy tắc canonicalization thống nhất: `currentSentence`, `previousSentences`, `pageTitle` và `nearestHeading`.
- `mode`.
- `model`.
- `promptVersion`.
- Các generation settings có thể làm output thay đổi, gồm temperature, thinking setting và output limit; mọi tham số mới có cùng tính chất cũng phải được bổ sung.

Request ID, thời gian gửi và thông tin UI không được làm thay đổi cache identity.

Lưu ý: Cloudflare Cache API có thể gắn với data center đang xử lý request; cache hit toàn cầu không được mặc định xem là bảo đảm. Kiến trúc phải vẫn đúng khi cache miss.

### 14.4 Cách đo

Mốc chính:

1. `T0`: `mouseup` hoàn tất thao tác `Alt + selection`.
2. `T1`: popup loading được hiển thị.
3. `T2`: request rời extension.
4. `T3`: Worker hoàn tất, do Worker báo cáo riêng nếu cần.
5. `T4`: extension nhận response.
6. `T5`: bản dịch được cập nhật và paint trên popup.

**Độ trễ nghiệm thu = `T5 - T0`.**

Yêu cầu:

- Nhóm 1–4 từ: mọi ca hợp lệ trong bộ nghiệm thu phải có `T5 - T0 < 1000 ms`.
- Báo cáo riêng cache hit và cache miss.
- Báo cáo p50/p95 để quan sát, nhưng không dùng chúng thay thế điều kiện 100%.
- Nhóm 5–50 từ: ghi nhận số liệu và các ca chậm, nhưng Phase 0 chưa đặt thêm ngưỡng tuyệt đối ngoài timeout trải nghiệm.
- Không đo bằng thời gian Worker rồi tuyên bố đó là trải nghiệm end-to-end.
- Môi trường đo và cấu hình model/prompt phải được ghi lại để so sánh công bằng.

---

## 15. Bảo mật, quyền riêng tư và MV3

### 15.1 Threat model

| Mối đe dọa | Biện pháp thiết kế |
|---|---|
| AI credential bị lấy từ extension | Extension chỉ gọi project Worker; không bundle token/secret |
| Prompt injection trong page text | Selection, câu context, page title và heading là các data blocks riêng; system prompt cấm tuân theo instruction trong mọi dữ liệu trang |
| XSS qua selection, title/heading/context hoặc translation | Render bằng text, không dùng HTML cho dữ liệu động |
| Request/body quá lớn | Giới hạn tại extension và Worker trước khi xử lý AI |
| Endpoint bị lạm dụng | Origin allowlist, input limit, rate limit; không xem CORS là authentication |
| Raw upstream lộ thông tin | Chỉ trả error envelope an toàn |
| Lịch sử bị đồng bộ/lộ không cần thiết | Chỉ `chrome.storage.local`, dữ liệu tối thiểu, có chức năng xóa |
| Log chứa nội dung người dùng | Không log text/context/translation mặc định; log metadata cần thiết |
| Cache trả sai nghĩa sau đổi prompt/model/settings | Model, prompt version, toàn bộ structured context và generation settings ảnh hưởng output nằm trong cache key |
| Response cũ ghi đè kết quả mới | Request sequence/ID và kiểm tra trạng thái popup |
| Remote code vi phạm MV3 | Toàn bộ JS được bundle với extension; không remote script/eval |

### 15.2 Quyền hạn dự kiến

- `storage`: lịch sử/cấu hình local cần thiết.
- Host permission cho origin của project Worker.
- Content script trên HTTP/HTTPS thông thường theo nhu cầu đã xác nhận.
- Không xin `unlimitedStorage` cho giới hạn 200 mục.
- Không xin quyền đọc cookie, browsing history hoặc các quyền không phục vụ chức năng đã mô tả.
- Quyền truy cập trang rộng là rủi ro khi review store và phải được giải thích bằng use case bôi đen để dịch trên trang người dùng đang đọc.

### 15.3 CSP và vòng đời service worker

- Không remote code, inline script, `eval` hoặc `new Function`.
- Không giữ lịch sử duy nhất trong memory của service worker.
- Không phụ thuộc vào timer dài hạn trong service worker cho dữ liệu cần tồn tại.
- Mọi đường message, kể cả lỗi, phải kết thúc response rõ ràng để tránh content script chờ vô hạn.

---

## 16. Chiến lược kiểm thử và nghiệm thu cho các phase sau

Phase 0 chỉ định nghĩa chiến lược; chưa tạo test harness hoặc code test.

### 16.1 Unit test extension

- Đếm từ tại các ranh giới 1, 4, 5, 50 và 51 từ.
- Phân loại word/phrase/sentence.
- Không kích hoạt khi thiếu `Alt` hoặc selection rỗng.
- Context thống nhất trong một text node, nhiều element và fallback block: câu hiện tại, tối đa hai câu trước trong cùng paragraph, page title và heading trước gần nhất.
- Ranh giới 700 ký tự: không vượt cap, loại câu xa selection nhất trước, chỉ lấy tối đa hai câu trước, không vượt paragraph và xử lý câu hiện tại đơn lẻ quá dài.
- Request sequence loại bỏ response cũ.
- Lịch sử deduplicate, giới hạn 200, xóa và schema version.
- Mapping error code sang thông báo UI.

### 16.2 Browser E2E

- Giữ `Alt` + selection trên fixture HTML mở popup và hiển thị bản dịch.
- Bôi đen bình thường không mở popup.
- Popup nằm trong viewport, đóng bằng Esc/click ngoài/scroll/resize.
- Loading, slow, success, timeout, network error và retry.
- Selection/model output chứa HTML chỉ xuất hiện dạng text.
- Response cũ không ghi đè lượt mới.
- Lịch sử được ghi, tìm, sao chép và xóa.
- Không thay đổi DOM trang ngoài host của extension.
- Đo `T5 - T0` trên bộ ca tốc độ quy định.

### 16.3 Worker test với AI mock

- `/health`, preflight và origin không được phép.
- Request hợp lệ cho word/phrase/sentence với cùng structured context schema.
- Body sai JSON, thiếu field, mode sai, input quá dài, context câu vượt 700 ký tự hoặc title/heading vượt giới hạn.
- Cache hit/miss và cache key thay đổi theo text/từng field context/mode/model/prompt version/generation settings.
- Rate limit.
- AI binding nhận đúng model ứng viên, `enable_thinking: false`, temperature đã ghim và `max_completion_tokens` ngắn theo mode.
- AI timeout, upstream lỗi, markdown fence, JSON sai schema.
- Không trả raw model output/upstream error.

### 16.4 Eval chất lượng dịch

Nhóm case tối thiểu:

- Từ đa nghĩa cần context, gồm case cần câu trước, page title hoặc nearest heading để chọn đúng nghĩa.
- Từ biến thể.
- Cụm 2–4 từ và collocation.
- Idiom không được dịch sát nghĩa đen.
- Câu kỹ thuật.
- Proper noun, code, số liệu cần giữ.
- Nội dung đã là tiếng Việt hoặc hỗn hợp.
- Prompt injection giả system message/JSON trong selection, câu context, page title và heading.
- Ranh giới độ dài 4/5/50/51 từ.
- Register trang trọng/thân mật.

Quy tắc dự kiến:

- Mỗi case chạy 3 lần ở cấu hình cố định.
- Baseline đầu tiên ghi nhận rõ model `@cf/google/gemma-4-26b-a4b-it`, thinking tắt, một temperature cụ thể trong 0–0.2 và output limit theo mode; kết quả baseline là dữ liệu đánh giá ứng viên, không phải bằng chứng model đã đạt yêu cầu.
- Case đạt khi ít nhất 2/3 lần qua grader.
- Public pass rate tối thiểu 90%.
- Hidden pass rate tối thiểu 85%.
- Không category nào dưới 80%.
- Zero schema/format violations.
- Grader deterministic, có version; không dùng model chấm model trong fixed grader.
- Grader kiểm tra schema, tập nghĩa/bản dịch chấp nhận được của từng case, nghĩa sai bị cấm và các token phải bảo toàn.
- Public cases có kết quả từng case; hidden chỉ báo cáo aggregate để tránh overfit.
- Thay grader/case/threshold phải tạo lại baseline; không hạ tiêu chí để làm score đạt.

### 16.5 Nghiệm thu chức năng

Sản phẩm Phase đầu chỉ được xem là hoàn thành khi:

- Đúng thao tác `Alt + selection` trên trang HTML được hỗ trợ.
- Không kích hoạt ngoài ý muốn khi chỉ bôi đen bình thường.
- Giới hạn 50 từ và các error state hoạt động đúng.
- Nội dung từ đơn chỉ có thông tin nghĩa đã chốt, không phình thành từ điển đầy đủ.
- 100% ca hợp lệ 1–4 từ trong bộ nghiệm thu dưới 1 giây.
- Các ngưỡng chất lượng/schema ở trên đạt.
- Lịch sử local tối đa 200 mục hoạt động và xóa được.
- Không có critical/major security finding còn mở về credential, XSS, prompt injection, scope file hoặc CORS.

---

## 17. Bộ câu hỏi làm rõ nhu cầu theo tình huống

### 17.1 Câu hỏi đã hỏi và câu trả lời đã dùng trong thiết kế

| Tình huống cần hiểu | Câu hỏi thiết kế | Câu trả lời đã chốt |
|---|---|---|
| Kích hoạt bằng phím và chuột | Giữ phím khi bôi đen hay bôi đen rồi mới bấm phím? | Giữ `Alt` rồi bôi đen; thả chuột để dịch |
| Tránh popup ngoài ý muốn | Bôi đen không có phím có được dịch không? | Không |
| Tốc độ và lượng thông tin | Từ đơn cần một nghĩa, nhiều nghĩa hay đầy đủ từ điển? | 1–3 nghĩa theo ngữ cảnh |
| Kích thước selection | Chỉ từ/câu hay cả đoạn? Giới hạn bao nhiêu? | Tối đa khoảng 50 từ; spec chốt chính xác 50 |
| SLA | Dưới 1 giây áp dụng cho trung bình, p95 hay từng ca? | 100% ca hợp lệ 1–4 từ |
| Điều kiện ngoài tầm kiểm soát | Có yêu cầu cả khi mất mạng/Cloudflare lỗi không? | Không; dùng bộ ca kiểm thử hợp lệ, vẫn có error path |
| Request chậm | Hủy tại 1 giây hay tiếp tục chờ? | Tiếp tục chờ có giới hạn, khoảng 5 giây rồi cho retry |
| Lưu dữ liệu | Có cần xem lại các mục đã tra không? | Có, local tối đa 200 mục |
| Truy cập lịch sử | Xem ở đâu? | Bấm biểu tượng extension |
| Phạm vi đọc | Chỉ website HTML hay cả PDF/Google Docs? | Chỉ website HTML trước |
| Phạm vi quyền | Mọi trang hay whitelist? | Mọi trang HTTP/HTTPS thông thường |
| Context gửi kèm | Có đổi context theo từ/cụm/câu không? | Không; mọi selection dùng câu chứa selection, tối đa hai câu trước trong cùng paragraph, page title và heading gần nhất; phần câu tối đa 700 ký tự, loại câu xa nhất trước |
| Model bắt đầu | Model nào được thử trước và đã được xem là đạt chưa? | `@cf/google/gemma-4-26b-a4b-it` là ứng viên đầu tiên; chất lượng tiếng Việt và tốc độ phải benchmark, chưa được xem là đã chứng minh |
| Generation settings | Có bật thinking và dùng sampling/output dài không? | Tắt thinking bằng `chat_template_kwargs.enable_thinking: false`; temperature 0–0.2, bắt đầu ở 0; giới hạn output ngắn theo mode |

### 17.2 Câu hỏi sẵn sàng cho tình huống phát sinh

Những câu hỏi này giúp tránh tự mở rộng sản phẩm khi gặp yêu cầu mới:

| Tình huống mới | Câu hỏi cần hỏi trước khi đổi spec |
|---|---|
| `Alt` xung đột trên thiết bị người dùng | Bạn muốn đổi phím mặc định, cho phép cấu hình hay giữ nguyên thao tác? |
| Người dùng thường xuyên chọn hơn 50 từ | Bạn muốn tăng giới hạn hay chia nhỏ thủ công? Nếu tăng, có chấp nhận SLA riêng cho văn bản dài không? |
| Cần đọc PDF | PDF là file online, local hay cả hai? Có chấp nhận phải mở qua viewer riêng của extension không? |
| Cần Google Docs | Chỉ chế độ xem hay cả chế độ soạn thảo? |
| Mạng chậm thường xuyên | Ưu tiên chờ bản dịch context-aware hay chấp nhận kết quả từ điển local ít chính xác hơn? |
| Muốn học từ vựng | Có cần IPA/từ loại/ví dụ/phát âm không, và có chấp nhận tăng nội dung/thời gian phản hồi không? |
| Quan tâm nguồn của từ đã tra | Có cần lưu URL/site vào lịch sử không, hay tiếp tục ưu tiên dữ liệu tối thiểu? |
| Nhiều thiết bị | Có cần đồng bộ lịch sử không? Nếu có, yêu cầu tài khoản/bảo mật là gì? |
| Trang nhạy cảm | Có cần danh sách site bị chặn hoặc pause toàn cục không? |
| Nội dung không phải tiếng Anh | Muốn bỏ qua, giữ nguyên hay mở rộng nhận diện ngôn ngữ nguồn? |
| Nhiều người dùng chung Worker | Có cần authentication/quota theo người dùng ngoài rate limit chung không? |
| SLA không đạt sau benchmark | Có được đổi model/hạ lượng thông tin không? Không được tự hạ tiêu chí nghiệm thu đã chốt. |

---

## 18. Phân chia task triển khai trong tương lai

Đây chỉ là kế hoạch sở hữu khi người dùng cho phép chuyển sang phase code; Phase 0 không gọi các agent này.

| Thứ tự đề xuất | Working piece | Owner | Phạm vi chính | Acceptance tóm tắt |
|---|---|---|---|---|
| 1 | Health endpoint, request validation và error envelope | worker-dev | `worker/**`, trừ prompt | `/health` sẵn sàng; input sai bị chặn; CORS/rate-limit boundary có test |
| 2 | Translate pipeline với Workers AI, JSON validation và cache | worker-dev | `worker/**`, trừ prompt | Word/phrase/sentence chạy đầu-cuối với AI mock; đúng model/settings ứng viên; cache key đầy đủ; timeout/output sai được xử lý |
| 3 | `Alt + selection`, mode và context extraction | extension-dev | `extension/**` | Unit/E2E cho kích hoạt, giới hạn 50 từ, structured context giống nhau cho mọi mode, cap câu 700 ký tự/loại câu xa nhất và không can thiệp editable |
| 4 | Shadow DOM popup với đủ UI state | extension-dev | `extension/**` | Loading/slow/success/error/retry/copy/dismiss; stale response và XSS được kiểm tra |
| 5 | Background Worker client và message routing | extension-dev | `extension/**` | Message typed, mọi nhánh có response, network/HTTP error map đúng |
| 6 | Lịch sử local và UI biểu tượng extension | extension-dev | `extension/**` | Tối đa 200 mục, dedupe, tìm/copy/xóa, service worker restart không làm mất dữ liệu |
| 7 | Tích hợp và benchmark độ trễ | extension-dev + worker-dev theo phạm vi; architect điều phối | Chỉ path của từng owner | Đo `T5-T0`, tách cache hit/miss, mọi ca SLA 1–4 từ dưới 1 giây |
| 8 | Eval setup/baseline và prompt tuning | architect + prompt-tuner | `docs/spec/**`, `evals/**`, `worker/prompts/**` theo ownership | Grader cố định, baseline được lưu, tối đa 5 vòng tuning, không làm lộ hidden cases |

Mỗi task triển khai sau này phải có test, review riêng trên diff và `git status` đúng allowed paths trước khi được chấp nhận. Không push, deploy, đổi secret hoặc submit store nếu chưa có approval riêng.

---

## 19. Rủi ro và cách kiểm soát

| Rủi ro | Ảnh hưởng | Cách kiểm soát |
|---|---|---|
| Model ứng viên Gemma không đạt chất lượng tiếng Việt/JSON hoặc không đạt 1 giây cho mọi ca ngắn | Không nghiệm thu được chất lượng hoặc SLA dù mô tả model là “efficient” | Coi model chỉ là starting candidate; benchmark sớm trên workload thật với thinking tắt, temperature đã ghim và prompt/output ngắn; đổi model bằng quyết định kỹ thuật, không hạ tiêu chí |
| Mất mạng/Cloudflare lỗi | Không thể có bản dịch mới | Error state rõ ràng, timeout và retry; không tuyên bố offline guarantee |
| `Alt` xung đột với trang/trình duyệt | Không kích hoạt hoặc gây thao tác phụ | E2E trên môi trường mục tiêu; nếu thực tế cản trở, hỏi người dùng trước khi đổi/cho cấu hình phím |
| Context sai trên layout phức tạp | Dịch sai nghĩa từ đa nghĩa | Case nhiều element/block, giới hạn fallback, không quét toàn trang |
| Quyền HTTP/HTTPS rộng | Rủi ro riêng tư và store review | Chỉ chạy logic cần thiết, không thu thập ngoài selection và structured context đã chốt, ghi rõ permission justification |
| Endpoint công khai bị abuse | Chi phí và rate limit | Input/body limit, CORS allowlist, rate limit; cân nhắc AI Gateway nếu cần |
| Cache miss theo vùng | Độ trễ không ổn định | Không phụ thuộc cache để đúng chức năng; benchmark cả cold miss và warm hit |
| Service worker bị terminate | Mất state memory/request phụ | Persist lịch sử, memory chỉ là tối ưu, request sequence ở UI |
| Output model sai JSON | Popup lỗi hoặc schema violation | Structured output nếu hỗ trợ, validate nghiêm ngặt, không render raw output |
| XSS/prompt injection | Ảnh hưởng trang hoặc lộ hành vi hệ thống | text-only rendering, data delimiters, system rules và security eval |
| Lịch sử chứa nội dung nhạy cảm | Dữ liệu còn trên máy | Local only, tối thiểu dữ liệu, giới hạn 200 và xóa dễ dàng |
| PDF/Google Docs bị người dùng kỳ vọng | Cảm giác tính năng thiếu | Ghi rõ non-goal; chỉ thiết kế bổ sung khi có yêu cầu mới |

---

## 20. Quyết định kỹ thuật còn mở nhưng không làm thay đổi nhu cầu đã chốt

Các mục sau được quyết định bằng tài liệu nền tảng, benchmark và kiểm thử khi triển khai:

- Quyết định cuối cùng giữ `@cf/google/gemma-4-26b-a4b-it` hay đổi model sau benchmark chất lượng tiếng Việt và độ trễ; model ứng viên ban đầu không còn là quyết định mở.
- Production Worker origin và cách cấu hình extension origin.
- Giá trị rate limit phù hợp một người dùng và khả năng mở rộng sau này.
- TTL và cơ chế cache cụ thể.
- Giới hạn byte/ký tự bổ sung cho `text` và giới hạn riêng cho `pageTitle`/`nearestHeading`; không thay đổi giới hạn 50 từ hoặc cap 700 ký tự đã chốt cho phần câu context.
- Deadline nội bộ chính xác của Worker, miễn phù hợp timeout tổng khoảng 5 giây.
- Cấu hình output tokens theo mode.
- Môi trường phần cứng/mạng và bộ dữ liệu cố định cho phép đo SLA.
- Có dùng AI Gateway hay các thành phần Worker trực tiếp cho cache/rate limit/observability.

Nếu một lựa chọn kỹ thuật buộc phải thay đổi thao tác người dùng, giới hạn 50 từ, lịch sử, phạm vi trang, SLA hoặc chất lượng đã chốt thì phải hỏi lại người dùng; không được tự thay spec để làm kết quả đạt.

---

## 21. Kết luận thiết kế

Thiết kế Phase đầu tập trung vào một vòng lặp đọc tối giản:

**Giữ `Alt` → bôi đen tối đa 50 từ → thả chuột → popup loading ngay → nhận nghĩa/bản dịch theo ngữ cảnh → tiếp tục đọc.**

Cloudflare Worker là ranh giới duy nhất giữa extension và Workers AI. Extension chịu trách nhiệm selection, ngữ cảnh giới hạn, trải nghiệm popup và lịch sử local; Worker chịu trách nhiệm bảo vệ request, cache, prompt, AI và output validation. Mọi selection dùng cùng structured context với phần câu tối đa 700 ký tự; `@cf/google/gemma-4-26b-a4b-it` là model ứng viên đầu tiên với thinking tắt, temperature 0–0.2 và output ngắn. Chất lượng tiếng Việt và yêu cầu dưới 1 giây đều phải được kiểm chứng bằng benchmark/phép đo end-to-end trên từng ca hợp lệ 1–4 từ, đồng thời sản phẩm vẫn có hành vi rõ ràng khi mạng hoặc AI chậm/lỗi.
