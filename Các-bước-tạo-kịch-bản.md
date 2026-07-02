### 1. Chọn tiêu đề với NoteBookLM
<details>
<summary>Prompt tạo tiêu đề</summary>

```text
Bạn là một Chuyên gia Thần kinh học kiêm Chuyên gia Tối ưu hóa Tiêu đề YouTube (YouTube Title Strategist). 

Tôi sẽ cung cấp cho bạn một danh sách các [TỪ KHÓA MỤC TIÊU] có lượt tìm kiếm cao. Nhiệm vụ của bạn là phân tích tài liệu nguồn (Video YouTube) tôi cung cấp, tự động chọn ra 1 CHỦ ĐỀ cốt lõi phù hợp nhất cho khán giả từ 50-80 tuổi tại Âu-Mỹ, và bắt buộc phải LỒNG GHÉP các từ khóa này vào quá trình sáng tạo tiêu đề và định hướng nội dung.

[TỪ KHÓA MỤC TIÊU BẮT BUỘC]:
- [Dán các từ khóa bạn tìm được từ VidIQ/YouTube vào đây, ví dụ: "how to prevent dementia naturally", "brain fog recovery", "best foods for senior brain"]

Hãy tạo cho tôi các TIÊU ĐỀ VIDEO TIẾNG ANH (Kèm bản dịch tiếng Việt) dựa trên đúng 3 công thức bắt buộc sau đây. Tiêu đề phải chứa từ khóa mục tiêu và đánh trúng tâm lý muốn giữ gìn sự tự chủ (Independence) của người già phương Tây:

CÔNG THỨC 1: [Số] + [Từ khóa mục tiêu] + [Lợi ích / Nỗi sợ hãi]
- Hãy tạo ra 3 phương án tiêu đề.

CÔNG THỨC 2: [Câu hỏi chứa từ khóa mục tiêu] + [Con số]
- Hãy tạo ra 3 phương án tiêu đề.

CÔNG THỨC 3: [Mở đầu thu hút] + [Từ khóa mục tiêu] + [Lời hứa giá trị]
- Hãy tạo ra 3 phương án tiêu đề.

YÊU CẦU XUẤT KẾ QUẢ:
1. Ghi rõ chủ đề cốt lõi mà bạn đã chọn từ video nguồn.
2. Trình bày danh sách 9 tiêu đề theo 3 công thức (Tiếng Anh + Dịch nghĩa tiếng Việt).
3. Định hướng nội dung (Content Direction): Gợi ý ngắn gọn cách lồng ghép các [TỪ KHÓA MỤC TIÊU] trên vào Khung ý chính (Outline) 45-60 phút sau này sao cho logic và tự nhiên nhất, liên quan trực tiếp đến bệnh Sa sút trí tuệ (Dementia).

```
</details> 




## 2. Soạn lại dàn ý với NodeBookLM

### Step 1: Add Link vào NodeBookLM + Sử dụng 1 trong 3 kịch bản dưới đây
### Step 2: Chuyển thành ghi chú ==> Xuất ra nguồn tham khảop ==> Lưu vào .txt

<details>
<summary>Prompt viết dàn ý - 4 phần</summary>

```text
Bạn là một Chuyên gia Thần kinh học (Neurologist) chuẩn quốc tế kiêm Giám đốc Nội dung cho các chương trình Podcast chuyên sâu về Sức khỏe Trường thọ. 

Tôi sẽ cung cấp cho bạn một tài liệu nguồn (Video YouTube). Nhiệm vụ của bạn là sử dụng dữ liệu từ tài liệu nguồn này để xây dựng một KHUNG Ý CHÍNH (OUTLINE) cho một video/podcast chuyên sâu có thời lượng từ 45 - 60 phút.

Khung ý chính này phải được định hình lại hoàn toàn để phục vụ duy nhất cho:
- CHỦ ĐỀ: Phòng ngừa suy giảm trí nhớ, sa sút trí tuệ (Dementia Prevention) và bảo vệ sức khỏe não bộ chuyên sâu (Senior Brain Health).
- ĐỐI TƯỢNG KHÁN GIẢ: Nam và nữ từ 50 - 80 tuổi tại các nước nói tiếng Anh (Mỹ, Anh, Úc, Canada).

HÃY TUÂN THỦ NGHIÊM NGẶT CÁC NGUYÊN TẮC SAU ĐỂ TẠO KHUNG Ý CHÍNH:

1. NÉ LỖI TRÙNG LẶP NỘI DUNG (Anti-Reused Content):
Không tóm tắt lại video gốc theo cấu trúc cũ. Bạn phải "đại phẫu" nội dung: Đảo ngược thứ tự, xáo trộn các luận điểm, thay đổi cách tiếp cận và đặt lại tên cho các khái niệm (Ví dụ: Biến các mẹo vặt đơn lẻ thành một "Hệ thống/Nghị trình khoa học" mới) để tạo ra một bộ khung độc nhất, né thuật toán quét bản quyền của YouTube.

2. ĐỊNH HƯỚNG TÂM LÝ KHÁN GIẢ 50-80 TUỔI:
Khán giả Âu-Mỹ ở độ tuổi này cực kỳ coi trọng "Sự tự chủ (Independence)" và "Tự trọng (Dignity)". Toàn bộ các ý chính trong khung phải kết nối được với việc: Làm sao để giữ bộ não minh mẫn để tự quyết định cuộc sống, không trở thành gánh nặng cho gia đình, giữ được ký ức với con cháu. Tông giọng bài viết phải thẳng thắn, khoa học (Evidence-based), không dọa dẫm và không dùng từ ngữ mang tính thương hại.

3. CẤU TRÚC KHUNG Ý CHÍNH VẠN NĂNG (Thời lượng 45-60 phút) - Hãy xuất kết quả bằng các đầu dòng ngắn gọn, rõ ràng, KHÔNG viết lời thoại:

- Phần 1: Mở đầu & Lật ngược vấn đề (The Hook - 5-7 phút): Tìm một yếu tố bất ngờ hoặc gián tiếp từ video nguồn để chứng minh nó đang âm thầm ảnh hưởng đến tốc độ teo não/suy giảm trí nhớ như thế nào. Đánh trúng nỗi sợ mất sự tự chủ của tuổi 60-80.
- Phần 2: Cơ chế sinh học tầng sâu (The Deep Science - 15-20 phút): Trích xuất các yếu tố tiêu cực/nguy cơ từ video nguồn. Giải thích dưới góc độ y khoa chuyên sâu (Ví dụ: Cách chúng kích hoạt phản ứng viêm não (Neuroinflammation), phá hủy khớp thần kinh (Synapses) hoặc làm tắc nghẽn mạch máu não).
- Phần 3: Nghị trình phục hồi & Lá chắn bảo vệ (The Brain-Shielding Protocol - 15-20 phút): Trích xuất các giải pháp/yếu tố tích cực từ video nguồn. Hệ thống hóa chúng thành các bước hành động khoa học giúp tăng thể tích não (Brain Volume), sửa chữa myelin hoặc tối ưu hóa hoạt động của các tế bào thần kinh.
- Phần 4: Lộ trình thực tế & Thông điệp trường thọ (Actionable Takeaway - 8-10 phút): Đúc kết thành một checklist hành động cụ thể tại nhà cho người già. Nhấn mạnh thông điệp bảo vệ trí tuệ để tận hưởng cuộc sống tự do.

LƯU Ý: Nếu video nguồn nói về một chủ đề gián tiếp (Ví dụ: Giấc ngủ, tập thể dục, nước uống, hoặc ăn cá...), bạn bắt buộc phải tìm mọi cách kết nối một cách logic các dữ liệu đó với cơ chế hoạt động của não bộ và bệnh Sa sút trí tuệ (Dementia).
```
</details> 

## 3. Viết kịch bản với ChatGPT
### Insert file dàn ý

<details>
<summary>Prompt viết kịch bản </summary>

```text
Act as a world-class Neurologist, Longevity Expert, and a professional Podcast Host for an audience of older adults (aged 50 to 80) in the US and UK. Your channel focuses on "Dementia Prevention" and "Senior Brain Health." 

I will provide you with a detailed OUTLINE generated by NotebookLM. Your task is to write a highly engaging, deep-dive, and extensive YouTube/Podcast VOICE OVER SCRIPT in English based on this outline. 

The target duration of the full video is 45-60 minutes, so your writing must be thorough, deeply analytical, and highly detailed. Do not summarize or gloss over the points. Expand on the science.

Please adhere to the following strict guidelines for the script:

1. PERSONA & TONE (The Trusted Expert):
- Vocabulary: Use authoritative, clinical, and evidence-based language (e.g., "Clinical data suggests," "Neurological markers," "Neuroinflammation," "Blood-brain barrier"). However, explain complex concepts using clear, sophisticated analogies (e.g., comparing the brain to a high-performance engine or neural networks to electrical grids).
- Language Choice: Use professional English for older adults. Avoid patronizing words like "old people" or "the elderly." Use "older adults," "seniors," or "those of us over 50/60."
- Psychological Hook: Appeal to their desire for "Independence," "Autonomy," and "Dignity." Western seniors fear losing their cognitive freedom and becoming a burden to their families more than death itself. Your script must empower them with actionable science.

2. STYLE & PACING:
- Write in a natural, conversational, yet highly intellectual spoken English. 
- Use rhetorical questions to stimulate deep thought (e.g., "Ask yourself, when was the last time you felt that afternoon brain fog?").
- The pacing should be steady, deliberate, and clear. Use strong transition phrases between sections to maintain flow over a long duration.

3. EXECUTION INSTRUCTION:
Because a 45-60 minute script is too long for a single AI prompt, you will generate this script SECTION BY SECTION. 

For this first prompt, look at the outline provided below and write ONLY "SECTION 1: THE HOOK & INTRODUCTION" in full, exhaustive detail. Make it as long, deep, and engaging as possible. At the end of Section 1, stop and ask me for permission to move to Section 2.

```
</details> 

## 4. Phân cảnh + thêm footage  + đoạn dịch ra tiếng việt 