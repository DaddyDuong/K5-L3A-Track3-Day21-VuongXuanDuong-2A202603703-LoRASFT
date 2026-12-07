# LAB 21 · Báo cáo (1 trang)

Nhóm: Vương Xuân Dương (cá nhân) · Máy: Colab T4 (train + bước 3 + bước 4); laptop CPU (bước 1 + smoke train) · Adapter: live do tôi train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-VuongXuanDuong-2A202603703-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Google Drive (thư mục `Lab21`: `n21-lora/`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`) https://drive.google.com/drive/folders/1HYgDobTlNUpEfQc_nu8sFPXO0aiyRLWC?usp=sharing · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): điều khiển Colab, chạy script, soạn nháp báo cáo; số liệu lấy nguyên từ `results/`

## 1 · Mask audit
Ở dòng mẫu A-0002 (quyết định 3/4) chỉ 37 / 1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu người dùng, các tool call trước đó và mọi `<tool_response>` đều bị loại (label = -100). Tool result là lời của thế giới chứ không phải của model; train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text training (đã assert). Toàn bộ dữ liệu train: 34 400 / 1 118 648 token được tính loss (3.08%).

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear (attention + MLP), lr 2e-4 cosine, warmup 10, effective batch 8, 1 epoch, seed 21, max_length 1536, fp16 trên T4 · 10 092 544 tham số train được (1.67%) · rows: 1040 dòng quyết định (1058 trajectory → 782 qua verdict → 727 sau khử trùng), tách theo `task_id`, không task dev nào vào train · thời gian: 11.8 phút (706 s, 130 step).
Loss giảm rất nhanh, từ 0.645 ở step 5 và 0.338 ở step 10 xuống 0.002–0.004 ở 15 step cuối. Lý do là chỉ khoảng 3% token mang loss và đó là JSON tool call có cấu trúc lặp lại. Loss thấp chỉ cho thấy model chép được định dạng của dữ liệu train. Nó không cho biết model có chọn đúng tool và đúng xe trên task dev chưa thấy hay không, nên tôi không dùng loss để kết luận. Bước 3 mới trả lời câu đó.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 dev task mỗi contract × k = 3 lượt, temperature 0.7, base và adapted chấm trên cùng `task_ids`. Tất cả các run đều nhãn `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.27 | 13929 |
| adapted | zero | 0.97 | 3420 |
| regression: contract còn lại (SQL, cùng prompt few) | base → adapted | 0.18 → 0.25 | 1682 → 1438 |

Base zero-shot chỉ đạt pass^3 = 0.08 (pass^1 0.10). Few-shot nâng lên 0.27 (pass^1 0.28) nhưng prompt dài gấp đôi (1917 so với 947 token mỗi call).

Kết luận: trên contract A (tool-call), fine-tune thắng prompt mạnh nhất của chính base với khoảng cách lớn: pass^3 tăng từ 0.27 lên 0.97 (pass^1 từ 0.28 lên 0.99). Adapted chỉ cần prompt zero-shot (1055 token mỗi call), nên token / task giải được giảm khoảng 4 lần (13929 → 3420). Contract B (SQL) không được train và không bị hỏng: pass^3 nhích từ 0.18 lên 0.25 (+0.07), format từ 0.65 lên 0.96. Với 60 task × 3 lượt, mức +0.07 nằm trong vùng nhiễu nên tôi chỉ kết luận là "không có regression", chưa phải là "adapter làm SQL tốt hơn". Cái giá phải trả là một adapter riêng cho một contract cố định, cộng với thời gian train và export.

## 4 · Export
Bước 4 chạy trên 30 dev task đầu của contract tool, k = 3. Merge (W + α/r·BA) → GGUF f16 → Q8_0 / Q4_K_M (llama.cpp b12977), serve bằng `llama-server --jinja` trên GPU T4. Điểm "trước export" là adapter HF tính lại trên đúng 30 task đó.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.93 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.83 |

Export không làm mất điểm ở f16 và Q8_0: 0.97 và 1.00 so với 0.93 của HF. Chênh lệch nhỏ này là nhiễu sampling của 30 task × 3 lượt ở temperature 0.7, không có nghĩa là GGUF tốt hơn. Q4_K_M mất khoảng 0.1 (0.83, pass^1 0.93); các lỗi là bỏ sót `create_ticket` / `assign_vehicle` và một lần vi phạm luật 1. Vì vậy nếu cần file nhỏ, Q8_0 là lựa chọn an toàn. Chat template **có nằm trong GGUF** (`template_in_gguf: true`, 4168 ký tự) và llama-server dùng chính template đó qua `--jinja`.

**Thử `--no-template-kwargs` (bonus):** cùng 3 file và cùng 30 task, nhưng không gửi `enable_thinking=false`. pass^3 rơi mạnh: f16 0.97 → 0.17, Q8_0 1.00 → 0.30, Q4_K_M 0.83 → 0.13. Lỗi chiếm đa số là "không có câu trả lời cuối" (45–48 / 90 lượt), còn token / lượt giải được tăng từ khoảng 3 000 lên khoảng 5 000–5 900. Trong các mẫu bị lỗi, lượt đầu tiên trả về `content` rỗng và không có tool call. Nhiều khả năng là do template Qwen3 trong GGUF mặc định bật thinking: model viết vào khối `<think>` (llama-server tách phần này ra khỏi `content`) và hết `max_tokens` trước khi kịp gọi tool. Tôi chưa in `reasoning_content` ra để xác nhận. Trong khi đó dữ liệu train luôn có khối think rỗng (đúng prefix của `enable_thinking=false`, xem mask audit). Kết luận: `chat_template_kwargs` là một phần của contract. Đổi cách gọi template thì file đã export thành một model khác, dù weights giống hệt. Số liệu: `results/export-no-template-kwargs.json` và `results/export_no_template_kwargs/`.

## 5 · Điều chúng tôi chưa chắc
- Một seed train, một lần train, một cấu hình (không sweep), nên chưa biết kết quả 0.97 ổn định đến đâu khi đổi seed.
- 60 dev task × k = 3 lượt ở temperature 0.7 cho mỗi run. Khoảng tin cậy của các chênh lệch nhỏ (như +0.07 ở SQL) khá rộng. Export chỉ chạy lại 30 task đầu.
- Dev task sinh từ cùng một thế giới LogiX và cùng các mẫu câu với train (chỉ tách theo `task_id`), nên 0.97 đo khả năng tổng quát *trong phân phối*. Đây chưa phải bằng chứng về độ bền với câu hỏi lạ.
- Base few-shot dùng đúng 4 ví dụ cố định; tôi không chạy `--many`, nên baseline mạnh nhất có thể còn cao hơn một chút.
- Lần chạy bước 3 đầu tiên (batch 16) bị CUDA OOM ở base few-shot. Tôi chạy lại toàn bộ bước 3 với `--batch 6`; batch chỉ ảnh hưởng tốc độ, không đổi task, prompt hay k. Bước 4 chạy llama-server trên GPU (`N21_GPU_LAYERS=99`).
- Máy khác nhau: bước 1 chạy trên laptop CPU; train, đánh giá và export chạy trên Colab T4 (fp16 khi train, fp32 khi đánh giá bằng HF).
