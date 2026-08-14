# Memo Teardown — [NoteBookLM]

**Nhóm:** Default Duck · **Thành viên:** Giang Minh Phú, Lê Thị Thuý, Trần Thị Kiều Oanh

**Vì sao chọn sản phẩm này:** (1–2 câu)
NotebookLM là sản phẩm AI-native vì AI trực tiếp tạo ra giá trị cốt lõi: hiểu, tổng hợp và chuyển đổi tài liệu của người dùng. Sản phẩm có JTBD rõ, nhiều nguồn chính thức và đủ cột mốc để quan sát sự dịch chuyển từ công cụ nghiên cứu sang trợ lý học tập đa phương thức. 
**§1. Timeline các cập nhật lớn**

| Thời điểm | Cập nhật | Context lúc đó | Nguyên lý |
|---|---|---|---|
| **07/2023** | [Google ra mắt NotebookLM dưới dạng một “AI-first notebook”](https://blog.google/innovation-and-ai/technology/ai/notebooklm-google-ai/), chỉ trả lời dựa trên tài liệu người dùng cung cấp | Chatbot AI tổng quát phát triển nhanh nhưng câu trả lời có thể thiếu căn cứ và khó kiểm chứng. | **Source-grounded AI:** Giới hạn AI trong nguồn được chọn → tăng độ tin cậy và tạo khác biệt với chatbot tổng quát |
| **12/2023** | [Tích hợp Gemini Pro và mở rộng quyền truy cập tại Mỹ](https://blog.google/innovation-and-ai/products/notebooklm-new-features-availability/) | Người dùng cần AI hiểu được nhiều tài liệu, tìm quan hệ giữa các nguồn và thực hiện suy luận phức tạp hơn. | **Model capability enables product capability:** Nâng cấp mô hình nền → mở rộng chiều sâu của trải nghiệm nghiên cứu |
| **06/2024** | [Mở rộng tới hơn 200 quốc gia; hỗ trợ Google Slides, website và trích dẫn trực tiếp](https://blog.google/innovation-and-ai/products/notebooklm-goes-global-support-for-websites-slides-fact-check/) | Kiến thức của người dùng nằm rải rác trên nhiều định dạng; đồng thời, niềm tin vào nội dung AI vẫn là một rào cản. | **Trust through traceability:** Mở rộng nguồn đầu vào nhưng luôn giữ liên kết truy xuất về tài liệu gốc |
| **09/2024** | [Ra mắt Audio Overviews](https://blog.google/innovation-and-ai/products/notebooklm-audio-overviews/), biến tài liệu thành cuộc thảo luận dạng podcast giữa hai AI host | Trải nghiệm của NotebookLM chủ yếu dựa trên đọc và chat, chưa phù hợp với người muốn học khi di chuyển hoặc không có thời gian đọc. | **Content repurposing:** Dùng cùng một nguồn kiến thức nhưng chuyển sang định dạng dễ tiếp nhận hơn |
| **09/2024** | [Cho phép sử dụng video YouTube và tệp âm thanh làm nguồn](https://blog.google/innovation-and-ai/products/notebooklm-audio-video-sources/) | Nhiều kiến thức quan trọng tồn tại trong video, bài giảng và bản ghi âm chứ không chỉ trong PDF hay văn bản. | **Multimodal ingestion:** Đưa nhiều loại dữ liệu vào cùng một workflow → giảm việc người dùng phải chuyển đổi thủ công |
| **12/2024** | [Cho phép người dùng tương tác với AI host và giới thiệu NotebookLM Plus](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-new-features-december-2024/) | Audio Overviews ban đầu chỉ là trải nghiệm nghe một chiều; nhóm người dùng chuyên nghiệp cần giới hạn sử dụng và khả năng quản trị cao hơn. | **Passive-to-interactive:** Biến nội dung một chiều thành hội thoại; đồng thời phân tầng sản phẩm theo mức độ sử dụng |
| **05/2025** | [Ra mắt ứng dụng NotebookLM trên Android và iOS](https://blog.google/innovation-and-ai/products/notebooklm-app/) | Nhu cầu nghe Audio Overviews, hỏi về tài liệu và lưu nguồn phát sinh cả khi người dùng không ngồi trước máy tính. | **Meet users in context:** Đưa sản phẩm đến thiết bị và thời điểm người dùng thực sự cần |
| **07/2025** | [Ra mắt Video Overviews và nâng cấp Studio](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-video-overviews-studio-upgrades/) | Audio phù hợp với việc nghe, nhưng nhiều chủ đề phức tạp vẫn cần hình ảnh minh họa để hiểu và ghi nhớ. | **Multimodal output:** Chuyển cùng một knowledge base thành nhiều hình thức đầu ra phù hợp với các cách học khác nhau |

*(6–8 hàng, mỗi hàng kèm link nguồn gốc)*

**Vì sao chọn những mốc này:** (2–3 câu — đâu là mốc nhóm đã loại ra và vì sao)

**§2. Tệp user & JTBD**

| | Early adopters | Tệp hiện tại |
|---|---|---|
| Đặc điểm | Nghiên cứu sinh, nhà nghiên cứu và người viết chuyên môn tại Mỹ; thường xử lý nhiều PDF, ghi chú và bản ghi phỏng vấn; đã dùng Google Docs, Drive hoặc Zotero| Sinh viên đại học học từ slide, PDF, YouTube và bản ghi bài giảng; thường dùng điện thoại và cần ôn tập trong thời gian ngắn|
| JTBD chính | Khi nghiên cứu từ nhiều tài liệu, họ cần tổng hợp và đối chiếu thông tin kèm trích dẫn để tìm insight nhanh mà vẫn kiểm chứng được nguồn| Khi cần hiểu hoặc ôn một chủ đề phức tạp, họ muốn chuyển tài liệu thành nội dung dễ hiểu, dễ nhớ và phù hợp với cách học của mình|
| Trước đó họ làm bằng cách nào |Đọc từng PDF, đánh dấu, ghi chú trong Docs/Notion, quản lý nguồn bằng Zotero và tự lập bảng so sánh | Xem lại slide, nghe lại bài giảng, tự viết tóm tắt hoặc flashcard, tìm video giải thích và hỏi chatbot tổng quát|

**Dịch chuyển tệp:** cột mốc nào ở §1 gây ra sự dịch chuyển? Tại sao?

| Lực | Phân tích |
|---|---|
| **Push – Đẩy khỏi cách cũ** | Phải đọc quá nhiều tài liệu; thông tin phân tán; tự tóm tắt mất thời gian; chatbot tổng quát có thể trả lời không bám sát nguồn |
| **Pull – Kéo sang NotebookLM** | AI làm việc trên nguồn riêng, có trích dẫn; tự tạo podcast, video, mind map và study guide từ cùng một bộ tài liệu |
| **Habit – Giữ lại cách cũ** | Người dùng đã quen đọc PDF, ghi chú trong Docs/Notion, quản lý nguồn bằng Zotero và hỏi ChatGPT |
| **Anxiety – Cản trở chuyển đổi** | Lo AI bỏ sót hoặc đơn giản hóa nội dung; phải tải và sắp xếp nguồn; vẫn cần kiểm tra lại kết quả trước khi sử dụng |

**Switching cost (map 4 forces):** điều gì giữ user ở lại? Lực nào đang kéo họ đi / giữ họ lại?
Lực
Phân tích
Push – Đẩy khỏi cách cũ
Phải đọc quá nhiều tài liệu; thông tin phân tán; tự tóm tắt mất thời gian; chatbot tổng quát có thể trả lời không bám sát nguồn
Pull – Kéo sang NotebookLM
AI làm việc trên nguồn riêng, có trích dẫn; tự tạo podcast, video, mind map và study guide từ cùng một bộ tài liệu
Habit – Giữ lại cách cũ
Người dùng đã quen đọc PDF, ghi chú trong Docs/Notion, quản lý nguồn bằng Zotero và hỏi ChatGPT
Anxiety – Cản trở chuyển đổi
Lo AI bỏ sót hoặc đơn giản hóa nội dung; phải tải và sắp xếp nguồn; vẫn cần kiểm tra lại kết quả trước khi sử dụng


