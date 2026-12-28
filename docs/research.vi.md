# Từ một ý còn mơ hồ đến việc đáng giao cho AI

Ghi chú nghiên cứu cho [refining-prompt](../README.vi.md) · 26/12/2026 · Đối chiếu với [bản lưu trong Git, commit f6d58f2](https://github.com/giangtes/refining-prompt/tree/f6d58f28f5a2fac316af10d89ed4632431b083bb)

## Nhận định chính

Giả sử bạn nói “làm game ôn từ vui hơn”. Một prompt rất chi tiết về màu sắc, tốc độ và bảng điểm vẫn có thể dẫn tới đúng thất bại cũ. Ba em giỏi chơi, cả lớp xem. Chi tiết có giá trị nhất có thể chỉ là câu bạn nói thêm trong lúc than phiền.

Vì thế, mình tách hai lần giao việc. Bạn giao cho **skill** việc hiểu điều gì đáng làm. Skill giao cho **phiên thực thi** một kết quả đủ hấp dẫn để nó có lý do thử cách khác, kèm bằng chứng có thể làm nó đổi ý. Trong ví dụ này, hãy cho một người biết hết đáp án chơi thử. Nếu những người khác chẳng cần suy nghĩ, cơ chế chưa đạt.

Mình sẽ ưu tiên một lõi dùng chung. Ai là người dùng cuối, họ muốn có trải nghiệm gì và điều gì phải giữ nguyên có ảnh hưởng lớn hơn tên model. Sau đó mới chỉnh vài chi tiết cho nơi nhận.

## Những thay đổi so với bản cũ

Mình đọc toàn bộ [skill](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/skills/refining-prompt/SKILL.md), bốn tài liệu tham chiếu, README, bảy ví dụ và lịch sử thay đổi. Bản cũ đã có những nguyên tắc đáng giữ từ các lần sửa sau Opus 5.5, nhất là bảo toàn ý gốc, đọc repo khi có liên quan, bỏ chỉ thị mô phỏng suy nghĩ, kiểm tra bằng sản phẩm thật và giữ prompt đủ độc lập cho phiên mới.

| Quan sát cụ thể | Hệ quả | Cách xử lý hiện tại |
| --- | --- | --- |
| [README](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/README.md) ghi tối đa một câu hỏi cho prompt ngắn. Lõi ghi hai. [Ví dụ đề thi](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/examples/03-english-test.md) còn có câu hỏi ngoại lệ ngoài bốn câu đã liệt kê. | Đếm số câu không bảo đảm hỏi đúng. | Thử hình dung hai câu trả lời khác nhau sẽ đổi prompt ở điểm nào. Không có khác biệt đáng kể thì bỏ câu đó. |
| Ví dụ đề thi phát hiện hạn chế ra câu phát âm nhưng phần giao việc vẫn có bốn câu, thiếu kết luận về ngoại lệ. Quy tắc một đáp án đúng áp dụng cho toàn đề. | Người nhận phải đoán cách xử lý. Câu viết mở nếu có sẽ bị chấm sai cách. | Ghi rõ nguồn đã duyệt hoặc để trống đúng phần theo quyết định của giáo viên. Tách câu chọn một đáp án khỏi bài viết mở. |
| [Ví dụ landing page](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/examples/01-landing-page-design.md) đưa danh sách kiểu thiết kế cần tránh vào prompt. Người đọc không thấy đâu là gu đã xác nhận. | Một ví dụ có thể bị bắt chước như luật thiết kế cho mọi dự án. | Xác định điều đáng học ở từng mẫu. Tách nội dung, bố cục, màu và cảm xúc. |
| [Ví dụ app](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/examples/02-app-feature.md) chuyển sang staging và giả định quyền của giáo viên. [Ví dụ pháp lý](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/examples/04-compliance-research.md) thêm biểu mẫu đồng ý. | Có thể hữu ích, nhưng thiếu dấu vết về việc người dùng đã chọn phạm vi ấy. | Phân biệt kết quả phải giao, cách làm được tự chọn và quyền chưa có. |
| [Ví dụ --ultra](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/examples/07-ultra-flag.md) lặp tới khi hài lòng. Lõi dừng sau ba lần sửa cùng lỗi. [Bản dài](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/skills/refining-prompt/references/full-brief.md) có mẫu bàn giao, checklist và phân việc. | Một việc nhỏ có thể kéo theo quy trình nặng. Lặp lại một giả định sai không giúp tiến bộ. | Chọn phép thử có thể bác bỏ cách làm. Giữ giới hạn do người dùng đặt và điểm duyệt thực sự cần thiết. |
| [Hướng dẫn đích](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/skills/refining-prompt/references/targets.md) ghép lệnh của từng ứng dụng vào skill. [Hướng dẫn chuyên môn](https://github.com/giangtes/refining-prompt/blob/f6d58f28f5a2fac316af10d89ed4632431b083bb/skills/refining-prompt/references/domain-guides.md) chưa có game. | Dễ nhầm năng lực model với công cụ phiên đang có. | Dùng tag tùy chọn. Tách prompt dán thẳng vào máy tạo ảnh khỏi prompt cho tác nhân có thể tự thao tác, xem lại và sửa. Thêm game, chuyển động và đề kiểm tra. |

## Cách phỏng vấn phù hợp với bạn

**Phuryn là nền tảng.** [`propose`](https://github.com/phuryn/product-engineering/blob/bf61f64818da7ee15a573716003d2140e499d11a/product/skills/propose/SKILL.md) phân biệt điều quan sát được, lựa chọn của chủ dự án, suy luận và giả định còn thiếu căn cứ. Tác giả đặt câu hỏi sau khi đã đọc và tìm hiểu. Trong [`work-humanizer`](https://github.com/phuryn/product-engineering/blob/bf61f64818da7ee15a573716003d2140e499d11a/work-humanizer/skills/work-humanizer/SKILL.md), chi tiết đáng hỏi thường là trải nghiệm chỉ người viết biết. Áp dụng vào soạn đề, “Lần trước học sinh làm đúng nhưng bạn vẫn nghi các em chưa hiểu ở dạng câu nào?” có thể hữu ích hơn yêu cầu điền một bảng tiêu chí.

**Matt Pocock giúp chọn thứ tự.** Ở phiên bản đã đọc, [`grill-me`](https://github.com/mattpocock/skills/blob/688f28b1fffc493a91d0d92f4a41ec1a8a853194/skills/productivity/grill-me/SKILL.md) chuyển sang [`grilling`](https://github.com/mattpocock/skills/blob/688f28b1fffc493a91d0d92f4a41ec1a8a853194/skills/productivity/grilling/SKILL.md). Tác giả gom các quyết định độc lập đã đủ dữ kiện, đợi trả lời rồi mới hỏi nhánh phụ thuộc. Skill mượn cách sắp thứ tự và đưa khuyến nghị. Phỏng vấn tới khi mọi nhánh đều đóng chỉ thích hợp khi bạn muốn khảo sát kỹ. Khi đã đủ ý để AI chủ động, skill dừng hỏi.

**Poteto giúp nâng mục tiêu.** [Field Manual](https://poteto.fyi/en/prompts#prompt-2126754224843473374) là bản tổng hợp có trích bài của Lauren Tan. Mình đọc bản này và đối chiếu [`sharpen`](https://github.com/cursor/plugins/blob/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack/skills/sharpen/SKILL.md), [`reframe`](https://github.com/cursor/plugins/blob/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack/skills/reframe/SKILL.md) và [`in-your-own-words`](https://github.com/cursor/plugins/blob/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack/skills/in-your-own-words/SKILL.md) trong pstack. [Bài X gốc](https://x.com/poteto/status/2126754224843473374) trả 403 khi truy cập trực tiếp.

Từ đó có ba cách nâng một prompt.

1. **Đẩy mục tiêu đến mức cách cũ khó đáp ứng.** Nếu phải nhanh gấp 100 lần thì có công đoạn nào có thể bỏ hẳn? Đo kết quả thực tế trên đầu vào tương đương. Giữ mốc bắt buộc nếu người dùng đặt mốc ấy.
2. **Mượn cách nhìn của ngành khác.** Game ôn từ có thể mượn nguyên tắc “mỗi người giữ một mẩu thông tin” của hoạt động giao tiếp ngoại ngữ. Một người giỏi không thể giải hộ cả nhóm nếu thiếu thông tin. Đây là một hướng minh họa, AI còn được nghĩ ra hướng khác.
3. **Tìm phép thử có thể làm mình đổi ý.** Với đề đọc hiểu, thử che đoạn văn. Nếu vẫn đoán đúng hàng loạt nhờ mẹo nhìn đáp án, câu hỏi đang đo nhầm kỹ năng. Với poster, thu nhỏ đúng kích thước người xem thấy trước khi bấm.

Tham vọng có giá trị khi làm thay đổi hướng tìm kiếm. “Thiết kế đẳng cấp thế giới” thường chưa cho AI đủ thông tin để biết phải đánh đổi điều gì. “Bố mẹ đang bế con, chỉ rảnh một tay, vẫn tìm đúng lớp và đăng ký được” gợi ngay những phương án thiết kế có thể so sánh.

## Các model và tag

Xem thêm [cách đề xuất model và effort cho phiên thực thi](model-selection.vi.md), gồm các tình huống thực tế và đối chiếu thử nghiệm độc lập.

Đây là cách mình diễn giải tài liệu cho công việc của bạn. Các tag giúp định hướng cách giao việc. Chưa có kết quả thực nghiệm xếp hạng model trên chính các tác vụ của bạn.

| Đích | Tài liệu nói gì | Cách viết cho cùng một việc sửa game |
| --- | --- | --- |
| `--gpt` | [GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/latest-model) khuyên thử bỏ dần chỉ dẫn chung, giữ tiêu chuẩn cần thiết, kiểm tra trên cùng nhiệm vụ. [Bài về skill](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) nhấn mạnh mô tả gọn, đọc khi cần và xác định lúc nào mới thực sự xong. | “Sửa đến khi chơi được trọn ván. Nếu cách tính điểm cũ vẫn ưu ái người bấm nhanh, bạn có thể thay cách tính trong phạm vi này. Chơi lại để kiểm tra.” |
| `--claude` | [Bài Opus 5.6 của Addy Osmani](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) khuyên giao trọn vấn đề, đưa hình gốc và chọn mức kiểm tra. [Tài liệu API](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) lưu ý chi phí của việc trau chuốt hình ảnh và kiểm tra quá mức. | “Xem video ván cũ. Làm thật kỹ khoảnh khắc một đội trả lời sai. Ở tốc độ chơi thật, cả lớp có nhìn ra chuyện vừa xảy ra và biết khi nào tới lượt tiếp theo không?” |
| `--gemini` | Google hướng dẫn [đưa ngữ cảnh vào prompt](https://aistudio.google.com/docs/prompting-strategies) và [làm việc với tài liệu](https://aistudio.google.com/docs/document-processing). Skill chọn cách kiểm tra theo loại việc. | “Danh sách từ quyết định nội dung. Video cho thấy cách lớp đang chơi. Thử thay cách thưởng tốc độ, rồi so hai bản trong cùng tình huống một người luôn nhanh nhất. Các bạn khác có cơ hội tham gia hơn không?” |

Các câu trong bảng là ví dụ do mình viết, chỉ dùng khi đầu vào và quyền tương ứng tồn tại. Những ý hay này dùng chéo được. Có thể viết cùng một câu cho nhiều model. Nếu không có tệp, trình duyệt, công cụ dựng hình hay khả năng chạy code thì tag không tạo ra các năng lực đó.

[Best practices của Codex](https://learn.chatgpt.com/guides/best-practices) phân biệt hướng dẫn dự án lâu dài, prompt của một việc và skill lặp lại. Cách để AI hiểu bạn dần là tận dụng các quyết định đã duyệt theo từng dự án. Ví dụ, “đề giữa kỳ luôn tách đáp án” nên đi cùng tài liệu khóa học. “Bài hôm nay được phát kèm đáp án để tự học” chỉ thuộc lần giao này. Skill không tự ghi trí nhớ hoặc biến một sở thích thành tiêu chuẩn chung.

## Kiểm chứng thay vì tin vào độ dài prompt

- [SkillsBench](https://arxiv.org/abs/2602.12670) báo cáo mức tăng trung bình 16,6 điểm phần trăm với skill được biên soạn trên 87 nhiệm vụ, đồng thời có 13 nhiệm vụ giảm điểm. [Nghiên cứu về AGENTS.md](https://arxiv.org/abs/2602.11988) ghi nhận chi phí cao hơn và không có lợi ích nhất quán trong các bài lập trình được khảo sát. Hai nghiên cứu đánh giá hai loại hướng dẫn khác nhau. Cả hai đều không chứng minh hiệu quả của riêng skill này.
- [LLMs Get Lost in Multi-Turn Conversation](https://arxiv.org/abs/2505.06120) ghi nhận rủi ro bám vào giả định sớm khi yêu cầu đến dần qua nhiều lượt. Skill gom lại quyết định hiện tại vào prompt cuối và loại bỏ phương án đã bị thay. Nghiên cứu này không xác lập số câu hỏi tối ưu cho các model trên.
- [Agent Skills](https://agentskills.io/skill-creation/evaluating-skills) gợi ý so với phiên bản trước hoặc không dùng skill. [Bộ thử](../evals/evals.json) cho phép kiểm hai lớp riêng biệt, chất lượng prompt và kết quả thực thi. Vấn đề cần thử nhất là khi thêm mục tiêu táo bạo, người nhận có tìm ra cách giải hữu ích hơn hay chỉ diễn đạt kêu hơn.

## Nguồn chuyên môn cho các phép thử

- **Đề thi** · [Waterloo về câu trắc nghiệm](https://uwaterloo.ca/centre-for-teaching-excellence/catalogs/tip-sheets/designing-multiple-choice-questions), [Carnegie Mellon về thang chấm](https://www.cmu.edu/teaching/assessment/assesslearning/rubrics.html), [The Carpentries về phương án nhiễu](https://github.com/carpentries/instructor-training/blob/de88d17a318fe936be9ddadd5d070b496c110f30/episodes/02-practice-learning.md). Các tài liệu này cung cấp nguyên tắc thiết kế câu hỏi. Ma trận và chuẩn nội dung vẫn phải lấy từ lớp cụ thể.
- **Game** · [MDA](https://users.cs.northwestern.edu/~hunicke/MDA.pdf) nối trải nghiệm mong muốn với hành vi khi chơi và luật tạo ra hành vi ấy. [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/basic/) có các tiêu chí về thao tác, chữ và nhịp đọc.
- **Web** · [Playwright](https://github.com/microsoft/playwright/blob/e37c0154b5ba3016ff215a628dd05238c6c993e7/docs/src/best-practices-js.md) đề xuất kiểm tra hành vi người dùng quan sát được. [W3C](https://www.w3.org/WAI/tutorials/forms/notifications/) giải thích phản hồi khi gửi biểu mẫu thành công hoặc thất bại.
- **Đồ họa** · [OpenAI Image Generation](https://github.com/openai/codex/blob/2c3aa99b28a441c46d5ccff3deb0e794d7cef93b/codex-rs/skills/src/assets/samples/imagegen/references/prompting.md) tách ảnh cần sửa khỏi ảnh chỉ để tham khảo. [Anthropic Frontend Design](https://github.com/anthropics/skills/blob/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design/SKILL.md) gợi ý tìm cá tính thị giác từ chính chủ đề.
