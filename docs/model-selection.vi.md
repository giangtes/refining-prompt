# Chọn model và effort cho việc thực thi

[Hướng dẫn trong skill](../skills/refining-prompt/references/models.md) · Đối chiếu ngày 28/12/2026

Mình dùng tài liệu hãng để xác định **mức nào có thể chọn**, thử nghiệm độc lập để xem **khi nào tăng effort đáng công**, và các dự án thực tế để tìm **phần khó cần giao cho AI**. Những lựa chọn cho lớp học bên dưới là đề xuất để thử. Chưa có thử nghiệm đối đầu cả bốn model trên đề thi, lớp học hay dự án của bạn.

## Áp dụng trong từng project

Trước khi dùng các ví dụ bên dưới, chỉ giữ những cặp model và effort mà cả harness lẫn project thực thi cho phép. Cấu hình mặc định là điểm bắt đầu. Cấu hình bắt buộc thì giữ nguyên. Nếu chỉ còn một cặp hợp lệ, skill bỏ phần đề xuất. Xem [ví dụ project bài tập](../skills/refining-prompt/references/examples.md#a-project-with-a-fixed-model).

## Những kết quả làm thay đổi cách chọn

**Gemini 4 Neon.** Trong [thử nghiệm của Artificial Analysis](https://artificialanalysis.ai/articles/gemini-4-neon-intelligence-gain), Neon `high` đạt 33,4% trên GDP.pdf, so với 28,0% ở `xhigh`. Trên chỉ số tổng hợp của cùng đợt đo, Neon `high` ngang Carbon `high` với chi phí mỗi nhiệm vụ dưới một nửa theo giá chuẩn lúc đo. Đây là lý do thử Neon `high` trước khi tổng hợp sách, bảng điểm và ma trận. Kết quả PDF chưa cho biết model nào viết câu hỏi sư phạm tốt hơn.

**Gemini 4 Carbon.** [Artificial Analysis](https://artificialanalysis.ai/articles/gemini-4-carbon-new-number-1) ghi nhận thế mạnh ở các bài khoa học, kiến thức và suy luận khó. [Latent Space](https://latent.space/p/ainews-gemini-4-carbon/) tổng hợp những khác biệt giữa kiểm tra kiến thức, xử lý không gian và lập trình, đồng thời nêu rõ công cụ chạy thử. Mình ưu tiên Carbon khi cần thử nhiều cách giải thích mâu thuẫn. Số lượng trang hoặc tên môn học riêng lẻ chưa đủ để quyết định.

**GPT-6.3 Astra.** [Vals AI](https://www.vals.ai/research/gpt-6-3-astra-evaluation) thấy `high` cách `max` không quá hai điểm trên 12/21 bộ thử. Thời gian trung bình tăng từ 16,8 lên 56,6 phút khi chuyển từ `high` lên `max`. Một số việc xây dựng phần mềm dài lại hưởng lợi rõ, như Vibe Code Bench tăng 11,1 điểm. Vì vậy hãy thử `high` cho sản phẩm chạy được, cân nhắc tăng khi nhiều thành phần tương tác và có cách kiểm chứng. Các con số trên chỉ mô tả bộ thử của Vals.

**Claude Opus 5.6.** [Vals AI](https://www.vals.ai/research/claude-opus-sonnet-5-6-evaluation) đo chi phí trung bình tăng từ 10,98 lên 27,30 USD mỗi bài khi chuyển từ `high` lên `max`, trong khi điểm tổng hợp chênh lệch trong sai số. Trong bài chuyển đổi mã có hạn năm giờ, nhiều lần chạy ở `max` hết giờ. Riêng một bài tăng tốc thuật toán, cả ba lượt `high` thất bại và cả ba lượt `max` thành công. [Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) cũng thấy Opus rất mạnh về lập trình và tự động hóa ở `max`. Hai bộ thử dùng tiêu chí khác nhau. Khi đã có phép đo và lần thử trước gặp giới hạn suy luận, tăng effort có cơ sở hơn.

## Bài viết thực hành

- [Ethan Mollick](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep) giao Astra phân tích video gõ trên mặt bàn và thêm chữ chuyển động. Ông cũng giao Opus làm game có luật thay đổi theo thời kỳ và thể loại. Hai ví dụ gợi ý phân biệt khâu đồng bộ hình với chuyển động và khâu sáng tạo luật chơi. Đây là các dự án minh họa, không phải phép so sánh cùng đầu vào.
- [Addy Osmani](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) khuyên đưa hình gốc và nói rõ mức hoàn thiện mong muốn. Với poster A3, nên cho AI xem bản xuất để kiểm tra dấu tiếng Việt và khả năng đọc từ xa trước khi tăng effort.
- [Bài về chọn effort trong Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) phân biệt trường hợp bỏ sót bước kiểm tra với trường hợp đã đọc đủ nhưng chọn sai cách giải. Nếu thiếu bản ghi thì cần cung cấp bản ghi. Nếu AI có bản ghi mà bỏ qua khâu nghe lại, tăng effort và yêu cầu đối chiếu có thể hữu ích.
- [Vals AI về khả năng tự đánh giá](https://www.vals.ai/research/models-dont-know-what-theyre-good-at) phát hiện nhiều model dự đoán kém kết quả của chính mình. Lý do gợi ý cần gắn với một việc có thể quan sát. Khi có dữ liệu từ lớp học hay dự án của bạn, ưu tiên dữ liệu đó.

## Cùng chủ đề, khác phần khó

| Việc giao cho phiên sau | Thử trước | Phép kiểm quyết định |
| --- | --- | --- |
| Soạn sáu câu nghe từ bản ghi | Neon · high | Tắt tiếng xem có đoán được, sau đó nghe để đối chiếu. |
| Phản biện đáp án bài đọc | Carbon · high | Thử bảo vệ từng phương án bằng câu trong bài. |
| Sửa hai câu trong đề đã duyệt | Giữ phiên · vừa | So hai câu và đáp án mới, kiểm tra 38 câu còn lại. |
| Tìm kẽ hở trong luật chia lượt | Carbon · medium | Mô phỏng nhóm luôn nói trước. |
| Thiết kế tương tác mới từ phác thảo game | Opus · high | Nhìn một lượt có hiểu ai đang chơi và vì sao được điểm? |
| Làm game có âm thanh, nhịp và điểm | Astra · high | Thử thao tác ngay trước và sau thời điểm tính điểm. |
| Sửa biểu mẫu đã xác định lỗi | Astra · medium | Mở bàn phím, sửa lỗi, gửi lại mà vẫn giữ dữ liệu. |
| Dựng nhanh hai bố cục để chọn cùng khách hàng | Neon · medium | Thử trên màn hình nhỏ trong lúc trao đổi. |
| Làm poster chỉnh sửa được từ hai mẫu | Opus · high | Đổi ngày giờ rồi kiểm tra bản in và logo. |
| Tối ưu xuất bảng điểm sau khi cách cũ thất bại | Carbon · high | Đo cùng dữ liệu và so cả định dạng lẫn nội dung. |
| Chuyển đổi ứng dụng nhiều mô-đun, có bộ kiểm thử và dư thời gian | Astra · xhigh | Kiểm tra các luồng liên mô-đun và đối chiếu hành vi với bản cũ. |
| Đưa mô tả thẳng vào trình tạo ảnh | Bỏ gợi ý | Chỉ trả nội dung công cụ đó nhận. |

## Cách cập nhật và kiểm chứng

Đối chiếu [Google AI Studio](https://aistudio.google.com/docs/choosing-a-model), [OpenAI API](https://developers.openai.com/api/docs/guides/reasoning), [ChatGPT và Codex](https://developers.openai.com/codex/models/), [Claude API](https://platform.claude.com/docs/en/build-with-claude/effort) và [Claude Code](https://code.claude.com/docs/en/model-config). Các mức trong bảng của skill là tên API. Ví dụ, Carbon dừng ở `high`, trong khi Neon có `xhigh`. Với Astra, Responses API có `max`, còn ChatGPT có thể hiển thị các tên khác tùy gói. Không tự quy đổi giữa các thang.

Khi thử [các tình huống](../evals/evals.json), tách hai câu hỏi. Đầu tiên, gợi ý có đúng ràng buộc, model và mức khả dụng không? Sau đó dùng cùng prompt, tệp, công cụ và thời hạn trong các phiên sạch. Giữ model cố định để thử hai mức effort. Khi so hai model, chọn mức phù hợp cho từng model trong cùng ngân sách. Chấm ẩn tên theo phép kiểm bên trên, ghi cả thời gian, chi phí nếu biết và số lần phải sửa tay. Lặp lại với nhiều đầu vào trước khi đổi khuyến nghị chung.
