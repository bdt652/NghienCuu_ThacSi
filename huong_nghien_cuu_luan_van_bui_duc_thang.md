# Hướng nghiên cứu luận văn -- Bùi Đức Thắng

## Tên đề tài chốt

**Phân cụm hành vi học tập của sinh viên từ dữ liệu LMS bằng mô hình
GA--KMeans nhằm hỗ trợ học tập cá nhân hóa**

## Bối cảnh dữ liệu

-   LMS sử dụng thực tế: **Moodle**
-   Khai thác event logs và dữ liệu học tập: hoạt động/truy cập, tài
    nguyên, quiz, assignment, completion, forum, timestamps, điểm số.
-   Ưu tiên biểu diễn dữ liệu theo **sinh viên × tuần × đặc trưng hành
    vi**.

## Hướng nghiên cứu cốt lõi

**Moodle Data → Feature Engineering → GA Optimization → GA--KMeans
Clustering → Dynamic Behavioral Trajectory → Early Warning →
Explainability → Personalized Intervention**

### 1. GA--KMeans Behavioral Clustering

-   Trích xuất các đặc trưng hành vi từ Moodle.
-   GA có thể tối ưu: **lựa chọn đặc trưng, trọng số đặc trưng, số cụm
    K/tham số**.
-   Phân cụm thành các behavioral profiles, ví dụ: Engaged, Regular,
    Passive, Procrastinator, At-risk.
-   So sánh với baseline: K-Means, K-Means++, GMM, HDBSCAN.

### 2. Dynamic Behavioral Trajectory

Không coi sinh viên thuộc một cụm cố định cả kỳ mà theo dõi trạng thái
theo tuần.

Ví dụ: **Engaged → Engaged → Passive → Procrastinator → At-risk**

Mục tiêu: phát hiện **sự chuyển đổi hành vi** và các dấu hiệu suy giảm
sớm.

### 3. Early Warning

Dùng hành vi/trajectory ở những tuần đầu để dự báo nguy cơ học tập.

Thử nghiệm theo mốc: **Week 2 → Week 4 → Week 6 → Week 8**

Mục tiêu: xác định **thời điểm sớm nhất có thể cảnh báo đáng tin cậy**.

### 4. Explainability

Không chỉ dự báo `Risk = High`, mà giải thích nguyên nhân, ví dụ: - hoạt
động theo tuần giảm; - học không đều; - nộp bài sát/trễ deadline; - điểm
quiz giảm; - completion thấp.

Có thể sử dụng SHAP hoặc phương pháp giải thích phù hợp với mô hình dự
báo.

### 5. Personalized Intervention

Chuyển kết quả phân tích thành hỗ trợ phù hợp từng sinh viên.

Ví dụ: - Procrastinator → nhắc deadline + kế hoạch học theo tuần. -
Passive → gợi ý tài liệu/hoạt động cần hoàn thành. - Quiz yếu → bài
tập/tài liệu bổ sung. - At-risk kéo dài → cảnh báo giảng viên/cố vấn.

## 4 câu hỏi nghiên cứu chính

1.  Có thể phát hiện những kiểu hành vi học tập nào từ dữ liệu Moodle?
2.  Các trạng thái hành vi thay đổi như thế nào theo thời gian?
3.  Behavioral trajectory có giúp dự báo sớm nguy cơ tốt hơn dữ liệu
    hành vi tĩnh không?
4.  Có thể giải thích nguy cơ và chuyển kết quả thành hỗ trợ học tập cá
    nhân hóa như thế nào?

## Contribution mục tiêu

1.  **GA-optimized Behavioral Clustering** -- tối ưu phân cụm hành vi từ
    dữ liệu Moodle.
2.  **Dynamic Behavioral Modeling** -- mô hình hóa sự chuyển đổi trạng
    thái hành vi theo thời gian.
3.  **Trajectory-based Early Warning** -- dùng quỹ đạo hành vi để cảnh
    báo sớm và hỗ trợ cá nhân hóa.

## Thí nghiệm nên có

1.  So sánh các thuật toán clustering.
2.  Ablation cho GA và các nhóm feature.
3.  So sánh **Static Behavior vs Dynamic Trajectory**.
4.  Dự báo sớm tại Week 2/4/6/8.
5.  Phân tích Explainability và một số case study can thiệp cá nhân hóa.

## Nguyên tắc phát triển

-   **GA--KMeans là lõi phân cụm, không phải toàn bộ luận văn.**
-   Không thêm thuật toán chỉ để đề tài trông hiện đại.
-   Chỉ sử dụng những dữ liệu Moodle thực tế có thể thu thập.
-   Một contribution được kiểm chứng chắc chắn tốt hơn nhiều kỹ thuật
    ghép lại.
-   Causal AI chỉ xem là hướng phát triển sau nếu chưa có dữ liệu
    intervention phù hợp.

## Câu nhớ nhanh

**Discover → Track → Predict → Explain → Intervene**

-   **Discover:** Sinh viên đang có kiểu hành vi nào?
-   **Track:** Hành vi thay đổi ra sao?
-   **Predict:** Ai có nguy cơ?
-   **Explain:** Tại sao?
-   **Intervene:** Nên hỗ trợ thế nào?
