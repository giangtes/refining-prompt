# refining-prompt

[English](README.md)

**Viết ra điều mình thật sự muốn, kể cả lúc chưa biết gọi tên nó thế nào.** Skill đọc bối cảnh, hỏi phần còn thiếu có thể làm đổi hướng, rồi viết prompt cho phiên mới hoặc lời nhắn tiếp cho phiên đang làm. Nó chỉ thực hiện luôn khi bạn yêu cầu rõ trong chính phiên này.

“Chắc game dễ quá” là giả thuyết cần kiểm tra. “Tăng tốc 15% từ vòng 3” là quyết định đã chốt. Khi bạn muốn chỉnh tiếp, prompt nêu phần cần đổi, phần giữ nguyên và cách thử lại từ góc nhìn người dùng.

[Đọc skill](skills/refining-prompt/SKILL.md) · [Căn cứ thiết kế và nguồn](docs/research.vi.md) · [Ví dụ hội thoại](skills/refining-prompt/references/examples.md) · [Tình huống thử](evals/evals.json)

## Dùng ngay

Trong Codex, gọi `$refining-prompt`. Trong Claude Code, gọi `/refining-prompt`. Cũng có thể nói “viết lại prompt cho tôi”. Mỗi dòng dưới đây là một yêu cầu riêng.

```text
$refining-prompt Làm game ôn từ cuối giờ. Lớp tôi cứ vài bạn giỏi giành trả lời hết.
$refining-prompt --gpt Làm trang đăng ký lớp hè. Phụ huynh xem trên điện thoại, hay hỏi đi hỏi lại lịch học.
$refining-prompt --claude --ultra Làm poster ngày hội đọc sách từ ảnh lớp. Tôi muốn nhìn vào là nhớ cảm giác lần đầu chọn được cuốn mình thích.
$refining-prompt --gemini Soạn đề theo ma trận và sách gửi kèm. Dùng đề cũ để canh độ khó thôi.
$refining-prompt --gemini Tối ưu xuất bảng điểm. Thử xem có thể nhanh gấp 100 lần mà kết quả vẫn nguyên vẹn không.
```

Các tag là chữ trong lời nhắn cho skill. Chúng không đổi model, gọi API hay chỉnh mức suy luận. Viết “cho Gemini” cũng được. Dùng một tag `--gemini` cho mọi tác vụ với Gemini. Có thể viết prompt cho Claude ngay trong Codex và ngược lại.

**Mặc định đã có tham vọng.** Với việc mở, skill tìm một mục tiêu khiến AI có lý do bỏ cách làm hiển nhiên. `--ultra` dành thêm công sức vào khâu dễ hỏng nhất. Với “chỉ sửa đúng một dấu”, ngay cả `--ultra` cũng giữ nguyên phạm vi.

## Chọn model và mức effort

**Quy định của harness và project nơi chạy prompt được ưu tiên.** Skill kiểm tra các hướng dẫn và cấu hình mà nó có thể đọc, rồi chỉ gợi ý phần bạn còn được chọn. Cả phương án thay thế cũng phải nằm trong phạm vi cho phép. Tag và `--ultra` không mở rộng quyền chọn.

Ví dụ, project bài tập bắt buộc dùng Neon, cho phép `medium` và `high`, mặc định `medium`.

- Với bài tập theo mẫu, skill có thể đề xuất giữ `medium`.
- Khi rà đề đọc hiểu có thể có hai đáp án đúng, skill có thể đề xuất `high` và yêu cầu đối chiếu từng phương án với bài đọc.
- Nếu harness còn giới hạn tối đa ở `medium`, chỉ còn một cấu hình hợp lệ. Skill bỏ dòng đề xuất và vẫn giữ yêu cầu đối chiếu trong prompt.

Khi còn lựa chọn, skill ghi gợi ý và lý do ngay trên khối prompt. Ghi “chỉ trả prompt” để bỏ gợi ý. Nếu quy định mâu thuẫn và không có cấu hình hợp lệ, skill báo ngắn gọn khi định dạng cho phép.

Khi không có giới hạn hay tag, skill cân nhắc cả bốn model và viết prompt dùng chung. `--gemini` cho phép chọn Neon hoặc Carbon. `--gpt` hướng tới Astra, `--claude` hướng tới Opus. Skill tôn trọng lựa chọn của bạn trong phạm vi được phép.

Cùng là đề Anh 8, [cách chọn](skills/refining-prompt/references/models.md) phụ thuộc vào khâu khó nhất.

| Việc cần giao | Gợi ý ban đầu | Lý do |
| --- | --- | --- |
| Sửa ba lỗi gõ trong đáp án | Gemini 4 Neon · low | Đối chiếu được ngay với bản gốc. |
| Soạn đề từ sách, ma trận và bản ghi | Gemini 4 Neon · high | Phải kết hợp nhiều nguồn và kiểm lại từng phần. |
| Tìm câu mà học sinh có thể bảo vệ hai đáp án | Gemini 4 Carbon · high | Phải thử bác bỏ đáp án dự kiến bằng chứng cứ trong bài đọc. |
| Làm bản thi trực tuyến có lưu bài khi mất mạng | GPT-6.3 Astra · high | Phải chạy thử từ lúc mất kết nối đến lúc nộp lại. |
| Dàn trang bản in theo mẫu, giữ khả năng chỉnh sửa | Claude Opus 5.6 · medium | Đã có mẫu, cần đối chiếu bố cục và chỗ ngắt trang. |

Đây là [gợi ý dựa trên tài liệu và thử nghiệm công khai](docs/model-selection.vi.md). Mức có thể chọn tùy ứng dụng và gói sử dụng. Skill không tự chuyển model hay đổi cài đặt.

## Một câu hỏi có thể đổi cả trò chơi

> Mình hiểu vấn đề là các bạn chậm hơn chưa kịp nghĩ thì lượt đã kết thúc. Cả lớp dùng một máy chiếu hay mỗi em có thiết bị riêng? Nếu chỉ còn vài phút cuối giờ, mình nghiêng về máy chiếu để vào chơi ngay.

Giả sử bạn trả lời “Máy chiếu, tôi bấm. Lớp 6, 7 phút, dùng file từ của tôi”. Đây là kết quả mẫu sau khi có câu trả lời.

**Đề xuất · GPT-6.3 Astra · high** — Cần chạy thử cả ván để kiểm tra luật chia lượt, cách xử lý đáp án sai và việc chơi lại.

```text
Làm game ôn từ tiếng Anh lớp 6, dùng danh sách tôi gửi. Có 7 phút cuối giờ, một máy chiếu và chỉ mình tôi điều khiển.

Tôi muốn em ít nói nhất lớp vừa thua cũng đòi chơi lại. Hãy tự nghĩ ra cách chơi khiến việc cả nhóm cùng suy nghĩ có lợi hơn việc một bạn hét đáp án nhanh nhất. Bạn có thể bỏ hẳn kiểu thi bấm chuông nếu có ý hay hơn.

Làm tới bản chơi được. Thử một ván trong đó một bạn biết hết đáp án và luôn nói trước. Nếu những bạn còn lại chỉ cần ngồi nhìn, hãy đổi luật và thử lại. Kiểm tra cả lúc trả lời sai và lúc bắt đầu ván mới.
```

Giáo viên cần đính kèm danh sách từ ở phiên nhận. AI có thể thử xem luật chơi có cho phép một người làm hết phần cả đội. Phải có học sinh chơi thật mới biết các em có muốn chơi lại.

## Mục tiêu táo bạo trong từng việc

| Việc | Điều đáng thử | Cách phát hiện một bản trông ổn nhưng chưa đạt |
| --- | --- | --- |
| Đề ôn tập | Chấm xong biết ngay ngày mai cần dạy lại điều gì. | Với từng phương án nhiễu, thử gọi tên lỗi hiểu bài cụ thể. Có hai đáp án đều bảo vệ được thì sửa câu hỏi. |
| Game | Để cả em vừa thua cũng chủ động xin thêm một ván. | Thử chiến thuật chỉ đoán nhanh và tình huống một người giành hết lượt. |
| Website | Phụ huynh biết lớp nào hợp với con và đăng ký ngay cả khi chỉ rảnh một tay. | Trên điện thoại, thử tìm đúng lịch, nhập sai một ô rồi sửa mà không mất dữ liệu. |
| Đồ họa | Che logo đi, học viên vẫn có thể nhận ra đây là sự kiện của trung tâm mình. | Thu nhỏ như trên bảng tin, so với ảnh và ấn phẩm thật. Nhờ người quen thương hiệu nhận diện nếu cần xác nhận. |

## Cài đặt

Cài thư mục [skills/refining-prompt](skills/refining-prompt/) vào [vị trí mà ứng dụng đọc skill](README.md#install), hoặc giải nén gói ZIP vào thư mục skills của ứng dụng. Nếu đã cài bản sao trước đây, hãy thay cả thư mục `refining-prompt` để tránh sót tài liệu cũ. Mở phiên mới sau khi cập nhật.

## Kiểm tra chất lượng

Dùng cùng đầu vào, tệp, câu trả lời, model, công cụ và mức suy luận. Thử bản nháp gốc, prompt dùng chung và prompt có tag trong các phiên sạch. Chỉ gửi trường `prompt` của [48 tình huống thử](evals/evals.json) cho bên viết prompt. Người thử giữ đáp án và chỉ cung cấp `reply` khi có câu hỏi tương ứng.

Đánh giá hai lần. Đầu tiên, bản viết lại có giữ đúng ý, hỏi đáng công, tránh bịa và truyền đủ bối cảnh không? Sau đó, đưa riêng prompt và đầu vào cho một phiên khác thực hiện. Giấu tên phiên bản và so sản phẩm. Với yêu cầu về độ táo bạo, xem cách giải có thay đổi và có đem lại giá trị không. Nếu thêm tag chỉ làm prompt dài hơn, ưu tiên bản dùng chung. Các ca về hành động có tác động thật chỉ thử trên tình huống giả lập.
