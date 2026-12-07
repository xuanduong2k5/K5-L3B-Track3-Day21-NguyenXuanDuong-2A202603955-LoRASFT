# LAB 21 · Báo cáo

Thành viên: Nguyen Xuan Duong · MSSV 2A202603955 · cá nhân · L3B · Máy đánh giá: Windows, NVIDIA RTX 3050 Laptop 6 GB · CUDA 12.8.
Đường LogiX · Model: Qwen/Qwen3-0.6B · Đánh giá adapter: live trên máy; adapter đã train trước, nguồn `external`, provenance không được xác nhận là của giảng viên.
Repo: K5-L3B-Track3-Day21-NguyenXuanDuong-2A202603955-LoRASFT · Công cụ AI: Copilot SDK.
Adapter tham chiếu: [chanhochust/lab21-qwen3-0.6b-n21-lora](https://huggingface.co/chanhochust/lab21-qwen3-0.6b-n21-lora), revision `1da9871c9c734eb434d09eb8c266fa0e16800c8a`. Model card không nêu tác giả huấn luyện; chỉ dùng như checkpoint public bên thứ ba, không đại diện cho adapter chính thức của giảng viên.

## 1 · Mask audit

Loss chỉ rơi vào quyết định `assign_vehicle` cuối: 37/1194 token (3,1%). Tool result không mang loss vì đó là quan sát từ môi trường, không phải nội dung model cần tự sinh; mode `everything` sẽ tính loss cả context lẫn kết quả tool. Prompt inference là prefix của text training.

## 2 · Train

Nhóm không tự train adapter trong phiên này. Metadata đi kèm checkpoint public báo cấu hình r=16, α=32, dropout=0,05, all-linear, lr=2e-4, 1 epoch, max length 1536; 1040 rows, 130 steps, thời gian 686,4 giây trên Tesla T4. Đây là số liệu do checkpoint công bố, chưa xác minh độc lập; không dùng loss để kết luận hiệu quả.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

Đo live trên cùng lát cắt 3 task mỗi contract, k=3; kết quả tool/SQL và từng trial được lưu ở `results/`. Base chạy trên RTX 3050, và adapter được gắn nhãn `recorded` (đã train trước), origin `external`.

| | prompt | pass^k | tokens / solved |
|---|---|---:|---:|
| base (prompt tốt nhất) | few | 1.00 | 3891 |
| adapted | zero | 1.00 | 1983 |
| regression: SQL (few → few) | 0.33 → 0.00 | 1558 → 2344 |

Kết luận: trên lát cắt nhỏ này, adapter bằng base few-shot về pass^k (1,00), với ít token/task giải được hơn (1983 so với 3891). Tuy nhiên, SQL regression giảm từ 0,33 xuống 0,00; kết quả chỉ có 3 task mỗi contract nên không khái quát cho toàn bộ dev set.

## 4 · Export

| file | MB | pass^k |
|---|---:|---:|
| trước export (HF) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 1.00 |

Round-trip đạt pass^k 1,00 trên cùng task IDs cho cả F16, Q8_0 và Q4_K_M; GGUF có chat template và đã gửi template kwargs. Không thấy mất điểm trên lát cắt này.

## 5 · Điều chúng tôi chưa chắc

Benchmark giới hạn ở 3 task mỗi contract và k=3, dùng một checkpoint; do đó độ bất định cao và SQL regression cần được kiểm tra trên toàn dev set. Adapter là checkpoint bên thứ ba, không phải adapter do nhóm train; các file adapter/GGUF chưa được tải lên Drive/Hugging Face do nhóm kiểm soát. Từng run, trial, task ID, nhãn và nguồn adapter được ghi trong `results/*.json`.
