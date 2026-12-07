# LAB 21 · Báo cáo (1 trang)

Nhóm: Cao Phạm Tân Khải (2A202603883) · Máy: Colab A100 (SXM4-40GB) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-CaoPhamTanKhai-2A202603883-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1gZ38X87gnmv40bv8Xews1TiwUUhDnSXi?usp=sharing · Công cụ AI đã dùng: Antigravity (hỗ trợ kiểm tra môi trường, sửa lỗi `use_kernels=False` và rà soát báo cáo)

## 1 · Mask audit
Ở mode `decision`, loss chỉ tính trên **37 / 1194 token (3.1%)** thuộc quyết định cuối của assistant (`<tool_call>…</tool_call><|im_end|>`). Toàn bộ system prompt, câu hỏi người dùng, các lượt trước và `<tool_response>` bị loại (`-100`) vì tool result là dữ liệu từ môi trường bên ngoài, train lên nó sẽ khiến model tự bịa kết quả thay vì chờ quan sát thật.

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `effective_batch=8` · rows: 1040 · thời gian: 4.7 phút (280.0s).
Train loss giảm từ `0.6779` (step 5) xuống `0.0044` (step 130), tuy nhiên loss thấp trên tập train chỉ cho thấy model khớp dữ liệu mẫu chứ chưa chứng minh được model giải đúng task end-to-end trên tập dev held-out.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 13565 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (SQL) | base → adapted | 0.18 → 0.38 | |

Kết luận: LoRA SFT thắng áp đảo prompt mạnh nhất của base trên contract `tool` (`pass^3` tăng từ `0.25` lên `1.00`), đồng thời giảm ~4 lần lượng token tiêu tốn cho mỗi lượt giải đúng (`13565` → `3396`). Trên contract không train (`sql`, cùng prompt `few`), adapter không gây quên kiến thức mà còn tăng nhẹ (`0.18` → `0.38`, `delta = +0.20`) nhờ tuân thủ format ` ```sql``` ` đạt `1.00` (so với `0.72` của base).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Export sang GGUF và lượng tử hoá xuống `Q8_0` / `Q4_K_M` (giảm ~3× dung lượng) không làm giảm điểm trên dev slice 30 task (`pass^3` giữ nguyên `1.00`), và chat template đã được nhúng đầy đủ trong file GGUF (`template_in_gguf: true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo mới thực hiện với `k = 3` (`temperature = 0.7`), 1 seed train (`seed = 21`) trên bộ dev synthetic của LogiX-VN (60 task cho bước 3 và giới hạn `--limit 30` task cho bước 4 sau export); chưa chạy thêm `--many` (many-shot) cho base hoặc thử nghiệm quét nhiều cấu hình `r` / `lr` khác nhau.
