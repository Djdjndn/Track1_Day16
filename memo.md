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


## §3. Ba dự đoán hướng đi của Gemini Notebook trong 6–12 tháng tới

### Dự đoán 1 *(loại: Mở rộng tính năng)*

- **Dự đoán:** Gemini Notebook sẽ phát triển từ công cụ “hiểu tài liệu” thành **research agent**, có thể tự lập kế hoạch, tìm và đánh giá nguồn, phân tích dữ liệu, sau đó tạo báo cáo, bảng tính hoặc slide hoàn chỉnh.
- **Lập luận:** §1 cho thấy sản phẩm liên tục mở rộng từ hỏi đáp văn bản sang Audio, Video và nhiều dạng đầu ra. [Bản cập nhật tháng 06/2026](https://blog.google/innovation-and-ai/products/notebooklm/better-research-notebooklm/) đã bổ sung suy luận nâng cao, tìm nguồn, chạy code và tạo nhiều loại file; bước tiếp theo hợp lý là kết nối các khả năng này thành workflow nghiên cứu đầu-cuối.

### Dự đoán 2 *(loại: Mở rộng segment)*

- **Dự đoán:** Google sẽ tăng các tính năng cộng tác như phân quyền theo vai trò, cập nhật nguồn tự động, lịch sử thay đổi và notebook dùng chung, đưa sản phẩm từ công cụ cá nhân thành **knowledge hub cho nhóm, lớp học và doanh nghiệp**.
- **Lập luận:** §2 cho thấy tệp người dùng đã mở rộng từ nhà nghiên cứu cá nhân sang sinh viên và nhóm làm việc. [NotebookLM Plus](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-business-tips/) đã có shared notebooks, tùy chỉnh phản hồi và các use case như onboarding; do đó sản phẩm có khả năng tiếp tục phát triển thành trung tâm tri thức nội bộ cho trường học và doanh nghiệp.

### Dự đoán 3 *(loại: Mô hình kiếm tiền)*

- **Dự đoán:** Phiên bản cơ bản sẽ tiếp tục miễn phí để thu hút sinh viên và người dùng phổ thông, trong khi các agent nâng cao, giới hạn lớn, phân tích, bảo mật và cộng tác sẽ nằm trong các gói **Google AI Pro, Ultra hoặc Workspace**.
- **Lập luận:** §1 cho thấy Google đã đi từ sản phẩm thử nghiệm miễn phí sang NotebookLM Plus rồi đổi tên thành Gemini Notebook. Việc [notebook đồng bộ với Gemini](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/) và [các gói hiện tại phân tầng giới hạn, chia sẻ và quyền truy cập mô hình](https://support.google.com/gemininotebook/answer/16213268?hl=en) cho thấy Google có xu hướng kiếm tiền bằng **bundle hệ sinh thái** thay vì bán Notebook như một sản phẩm độc lập.

**§4. AI Log**

| Việc | AI làm hay nhóm làm? | Nhóm kiểm chứng/phán đoán lại thế nào? |
|---|---|---|
| Xây dựng timeline các cập nhật lớn của NotebookLM | AI hỗ trợ tìm và tổng hợp các cột mốc, gợi ý context và nguyên lý sản phẩm; nhóm chọn các mốc quan trọng để đưa vào bài | Nhóm mở lại các bài công bố chính thức của Google, kiểm tra ngày phát hành và tính năng, loại các cập nhật nhỏ hoặc trùng ý |
| Phân tích tệp người dùng, JTBD và bốn lực chuyển đổi | Nhóm tự phân tích và hoàn thiện nội dung, không sử dụng AI | Nhóm thảo luận dựa trên các tính năng trong timeline và trải nghiệm thực tế, sau đó thống nhất đặc điểm người dùng, JTBD và bốn lực chuyển đổi |
| Đề xuất ba dự đoán trong 6–12 tháng tới | AI hỗ trợ brainstorm các hướng về tính năng, phân khúc và mô hình kiếm tiền, đồng thời gợi ý cách liên kết với §1 và §2; nhóm lựa chọn và viết kết luận cuối | Nhóm kiểm tra tín hiệu từ các cập nhật và gói sản phẩm hiện tại, đánh giá mức độ hợp lý của từng dự đoán và chỉ giữ các dự đoán có bằng chứng hỗ trợ |
| Biên tập và trình bày memo | Nhóm tự biên tập, sắp xếp bảng và hoàn thiện cách trình bày, không sử dụng AI | Nhóm đọc chéo toàn bài, kiểm tra liên kết, thuật ngữ và tính nhất quán giữa các phần trước khi nộp |
