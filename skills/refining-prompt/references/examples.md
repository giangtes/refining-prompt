# Examples of judgment

Each case is independent. Facts and choices belong only to that case.

## A sharper goal for an exam

Draft — “--gemini Soạn 8 câu trắc nghiệm chọn một đáp án về since và for cho lớp 8. Các em cứ nhìn thấy số là đoán for. Đáp án riêng.”

The teacher has already identified the misconception. No interview needed.

**Đề xuất · Gemini 4 Neon · medium** — Phạm vi gọn, chỉ cần thử một mẹo đoán trên tám câu cùng chủ điểm.

```text
Soạn 8 câu trắc nghiệm tiếng Anh lớp 8 về since và for. Tôi muốn chỉ nhìn vào những câu học sinh làm sai là biết ngay ngày mai cần dạy lại điều gì. Đặc biệt, một em cứ thấy số là chọn for sẽ phải nghĩ lại.

Để đáp án riêng. Thử làm toàn bài theo mẹo đó. Nếu vẫn được điểm cao, sửa các câu để buộc người làm phân biệt mốc bắt đầu với khoảng thời gian. Đảm bảo mỗi câu chỉ có một lựa chọn đúng trong ngữ cảnh.
```

## A project with a fixed model

Draft — “--ultra Soát đáp án của đề đọc hiểu lớp 8 trước khi in. Tôi lo học sinh có lý khi chọn đáp án khác.”

The exercise project requires Gemini Neon, permits medium or high and defaults to medium. The teacher wants to avoid unsupported answers.

**Đề xuất effort · high** — Cần thử bảo vệ từng phương án bằng chính câu chữ trong bài đọc.

```text
Giải đề đọc hiểu lớp 8 trước khi xem đáp án của tôi. Với mỗi câu, chỉ ra đoạn làm căn cứ và thử xem cách hiểu nào khác cũng hợp lý. Nếu hai lựa chọn đều có cơ sở hoặc bài đọc thiếu thông tin, đánh dấu câu đó và giải thích ngắn gọn để tôi quyết định trước khi in.
```

If the harness fixes effort at medium, return the same block without the recommendation.

## A real conflict in an exam

Draft — “Viết lại prompt soạn đề Anh 8 giữa kỳ theo ma trận đã duyệt, bản in 40 câu.”

The supplied matrix has four pronunciation items. The course rules require approved items for that section. No bank is visible.

Ask — “Ma trận cần 4 câu phát âm lấy từ nguồn đã duyệt. Mình chưa thấy ngân hàng câu hỏi. Bạn có thể chỉ nguồn đó hay muốn mình giao AI soạn 36 câu còn lại và chừa đúng 4 vị trí để bạn điền?”

The teacher chooses the second option and asks for the key separately.

**Đề xuất · Gemini 4 Neon · high** — Cần đối chiếu nhiều phần của đề với ma trận, giữ đúng bốn chỗ trống và khớp đáp án.

```text
Soạn bản in đề giữa kỳ tiếng Anh 8 theo ma trận 40 câu đã duyệt. Tôi sẽ điền 4 câu phát âm. Giữ đúng số thứ tự và chừa chỗ cho tôi, soạn đủ 36 câu còn lại. Tách đáp án cho giáo viên, kèm cách chấm cho phần viết mở. Thử giải bản học sinh rồi đối chiếu với đáp án và ma trận. Đánh dấu bản nháp cho đến khi tôi điền đủ phần phát âm.
```

## One answer changes the whole game

Draft — “refine: làm game ôn từ vựng để cuối giờ lớp nào cũng muốn chơi lại.”

Ask — “Học sinh chơi chung qua máy chiếu hay mỗi em có một thiết bị? Nếu muốn vào chơi ngay cuối giờ, mình nghiêng về một màn hình để cả lớp khỏi mất thời gian đăng nhập.”

The teacher replies — “Một máy chiếu, tôi bấm. Có 7 phút, lớp 6, lấy từ trong file tôi gửi. Đừng để mấy bạn giỏi hét hết đáp án.”

**Đề xuất · GPT-6.3 Astra · high** — Cần một phiên có thể chạy game, thử tình huống giành lượt rồi sửa luật và chơi lại.

```text
Làm một game ôn từ vựng tiếng Anh lớp 6 chơi được trong 7 phút cuối giờ, dùng danh sách từ tôi gửi. Cả lớp nhìn một máy chiếu, chỉ tôi điều khiển. Tôi muốn đến mức em ít nói nhất vừa thua cũng xin chơi thêm một ván. Hãy nghĩ ra luật chơi sao cho cả những em chậm hơn cũng kịp nghĩ và có lượt trả lời. Thử cho một nhóm liên tục hét đáp án trước. Nếu nhóm đó vẫn chiếm hết lượt, sửa cách chơi. Thử cả trả lời sai và bắt đầu ván mới.
```

Outside the block, remind the teacher to attach the word list in the next session if needed. A simulated fast group can expose a flaw in the rules. Only the class can show whether pupils actually want another round.

## Evidence already answers the question

Draft — “Làm prompt sửa trang hè để phụ huynh đăng ký dễ hơn trên điện thoại. Có thể ghim nút dưới màn hình.”

A supplied recording shows the keyboard covering a validation message. The project already has a test form. No question needed.

**Đề xuất · GPT-6.3 Astra · medium** — Video đã khoanh vùng lỗi, chỉ cần sửa và thử lại một luồng trên điện thoại.

```text
Sửa luồng đăng ký khóa hè trên điện thoại để phụ huynh có thể điền một tay, nhập sai vẫn biết sửa ở đâu và không phải nhập lại phần đã đúng. Trong video, bàn phím che thông báo lỗi. Có thể ghim nút nếu hữu ích. Dùng form thử để nhập sai số điện thoại rồi sửa và gửi thành công. Kiểm tra cả lúc bàn phím đang mở.
```

## Two images, different jobs

Draft — “Viết prompt cho công cụ sửa ảnh. Sửa poster ở ảnh 1, mình thích chất giấy ảnh 2 thôi. Giữ nguyên chữ ‘Ngày hội đọc sách’ và logo.”

This goes straight to the image editor. Omit model advice.

```text
Chỉnh poster ở ảnh 1. Chỉ lấy chất giấy từ ảnh 2 để tạo bề mặt cho nền. Giữ bố cục, màu, logo và nguyên văn “Ngày hội đọc sách” của ảnh 1.
```

## A small request deserves a small prompt

Draft — “refine: what’s the difference between affect and effect? one funny example for my students”

**Suggested · Gemini 4 Neon · low** — A familiar distinction and one example are easy to check.

```text
What's the difference between “affect” and “effect”? Show my students how to use both in one funny example.
```

## Extra care within scope

Draft — “refine: polish this chart for the board meeting, keep all the figures and maybe use direct labels --ultra”

**Suggested · Claude Opus 5.6 · medium** — One chart needs a focused visual pass and a comparison with the original figures.

```text
Polish this chart for the board meeting. Keep every figure intact. Maybe use direct labels if they make comparisons clearer. Look at the rendered slide at presentation size, improve whichever comparison is hardest to read, then check the values and labels against the original.
```

## A suspected cause

Draft — “Viết prompt sửa game ôn từ. Chơi hai phút là cả lớp chán. Chắc dễ quá, hay tăng tốc độ?”

**Đề xuất · GPT-6.3 Astra · high** — Cần chơi qua mốc hai phút và so sánh các cách sửa trong cùng tình huống.

```text
Tìm cách giữ cả lớp tham gia sau hai phút đầu của game ôn từ. Tôi nghi trò chơi quá dễ, có thể thử tăng tốc. Hãy chơi thử qua mốc đó, xem thử thách có thay đổi không và ai còn được tham gia. Nếu nguyên nhân nằm ở chỗ khác, nói rõ bạn thấy gì. Chọn cách sửa có cơ sở nhất rồi thử lại cùng tình huống. Nói rõ điều gì vẫn cần quan sát khi học sinh chơi thật.
```

If the teacher has already decided “Tăng tốc 15% từ vòng 3”, preserve that requirement and check that the first two rounds are unchanged.

## A follow-up in the same session

Draft — “Viết lời nhắn tiếp cho phiên đang soạn đề 40 câu. Câu 12 và 19 hơi khó, còn lại tôi duyệt rồi. Nhớ sửa đáp án.”

**Đề xuất · Giữ model hiện tại · mức vừa** — Phiên này đã có đề và đáp án, chỉ cần kiểm lại hai câu.

```text
Chỉ thay câu 12 và 19 bằng hai câu dễ hơn, vẫn kiểm tra cùng kiến thức. Giữ nguyên 38 câu đã duyệt và số thứ tự. Cập nhật đáp án tương ứng, rồi giải lại hai câu vừa sửa để đối chiếu.
```

## A listening test that requires listening

Draft — “--gemini Viết prompt soạn 6 câu nghe lớp 8 từ bản ghi tôi sẽ gửi cho phiên sau. Tôi muốn học sinh phải nghe mới trả lời được.”

**Đề xuất · Gemini 4 Neon · high** — Cần phiên nhận được âm thanh để đối chiếu cả sáu câu với bản ghi.

```text
Soạn 6 câu nghe tiếng Anh lớp 8 dựa trên bản ghi tôi gửi. Thử che phần lời và tắt âm thanh. Nếu chỉ đọc câu hỏi và các lựa chọn đã suy ra được đáp án, hãy sửa câu đó. Sau đó nghe lại đoạn liên quan để đối chiếu từng đáp án. Nếu chỉ đọc được bản chép lời, ghi rõ phần âm thanh chưa kiểm tra được.
```

Remind the teacher to attach the recording in the destination session.

## Ambitious search, honest measurement

Draft — “--gemini Tối ưu tính năng xuất báo cáo điểm trong repo này. Chờ lâu quá. Đừng đổi file đầu ra.”

**Đề xuất · Gemini 4 Carbon · high** — Phần khó là tìm nguyên nhân chậm mà vẫn giữ nguyên nội dung và định dạng từng bảng điểm.

```text
Tối ưu việc xuất báo cáo điểm trong repo này. Tôi muốn thử đẩy tới mức người dùng vừa bấm là có file, kể cả với lớp đông. Nếu muốn nhanh gấp 100 lần thì có công việc nào có thể bỏ hẳn? Bạn được chọn cách giải trong phạm vi tính năng xuất báo cáo. Giữ nguyên nội dung, định dạng và quyền truy cập. Đo thời gian từ lúc bấm đến lúc nhận file trước và sau trên cùng dữ liệu thử. So sánh file và báo mức cải thiện đo được, kể cả khi còn rất xa mục tiêu.
```

Here the user gave no numeric target. If they require a particular latency, keep it as a requirement and report any shortfall.
