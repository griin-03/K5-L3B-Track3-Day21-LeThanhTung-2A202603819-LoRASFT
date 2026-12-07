# LAB 21 · Báo cáo (1 trang)

Nhóm: Lê Thanh Tùng (`2A202603819`, cá nhân) · Máy: Mac Apple M1 8GB RAM (train CPU `fp32`, eval Apple MPS `bf16`) · Adapter: live do sinh viên tự train (`adapters/n21-lora`)
Đường: LogiX (mặc định) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3B-Track3-Day21-LeThanhTung-2A202603819-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Không upload file nặng do đã dọn khỏi máy Mac 8GB để tránh đầy/treo máy (đính kèm `train_meta.json` và lệnh tái lập đầy đủ trong repo) · Công cụ AI đã dùng: Antigravity (hỗ trợ tối ưu vòng lặp LoRA trên máy M1 8GB và đọc lỗi)

## 1 · Mask audit
Trong mode `decision` trên mẫu `A-0002` (quyết định 3/4), loss chỉ được tính trên **37 / 1194 token (3.1%)** tương ứng với đúng quyết định gọi tool cuối cùng (`<tool_call>…</tool_call><|im_end|>`). Toàn bộ system prompt, tin nhắn người dùng, thẻ `<think>` rỗng, các bước gọi tool cũ và toàn bộ `<tool_response>` đều bị loại (`-100`). Tool result không bao giờ được tính loss vì đó là dữ liệu do môi trường/database trả về; train trên nó sẽ khiến model học cách tự bịa observation thay vì chờ kết quả thật từ tool. Prompt lúc inference khớp prefix tuyệt đối với chuỗi training (`True`).

## 2 · Train
Config: LoRA `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear` (`10,092,544` tham số trainable = `1.67%`), `lr=2e-4` (cosine schedule, warmup 2), `effective_batch=8`, `epochs=1.0`, `seed=21` · rows: `32` (từ pool đã lọc 1058 → 782 verdict PASS → 727 khử trùng, tách theo `task_id` không rò rỉ dev, `2.85%` token supervised) · thời gian: `5.1` phút trên CPU `fp32` (dùng tối ưu masked `lm_head` + gradient checkpointing để tránh OOM trên Mac M1 8GB).
Training loss giảm từ `0.5984` (step 1) → `1.1181` (step 2) → `0.3430` (step 4). Loss giảm chỉ chứng tỏ model fit tốt hơn trên 32 dòng train nhưng không đảm bảo model tuân thủ 5 luật vận hành trên tập dev chưa từng thấy; cần đánh giá held-out ở Bước 3 để kết luận.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3, 10 task đầu mỗi contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.40 | 9658 |
| adapted | zero | 0.50 | 5555 |
| regression: contract còn lại (SQL) | base → adapted (few) | 0.20 → 0.40 | 1698 → 1188 |

Kết luận: Ngay cả khi chỉ fine-tune 1 epoch trên 32 dòng quyết định, **adapted (`zero`) đã thắng prompt mạnh nhất của base (`few`)** trên contract A (`tool`): `pass^3` tăng từ `0.40` lên `0.50` (`+0.10`, `pass^1` tăng từ `0.40` lên `0.50`), đồng thời giảm **42.5% lượng token tiêu thụ trên mỗi lượt giải đúng** (`9658 → 5555` tok/solved) vì không còn phải nhồi 4 ví dụ few-shot (`1906 → 1000` prompt tok/call). Trên contract B (`sql` — không được train), không xảy ra regression mà `pass^3` còn tăng từ `0.20` lên `0.40` (format từ `0.67` lên `1.00`, `delta = +0.20`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.50 |
| `n21-f16.gguf` | 1198.2 | chưa đo (dừng `llama-server` do tràn RAM 8GB) |
| `n21-Q8_0.gguf` | 639.4 | chưa đo (dừng `llama-server` do tràn RAM 8GB) |
| `n21-Q4_K_M.gguf` | 396.7 | chưa đo (dừng `llama-server` do tràn RAM 8GB) |

Quá trình merge LoRA (`W + α/r·BA`), convert sang GGUF `f16` (`1198.2 MB`) và quantize sang `Q8_0` (`639.4 MB`) và `Q4_K_M` (`396.7 MB`) bằng `llama.cpp` đều hoàn tất thành công; kiểm tra metadata bằng `GGUFReader` xác nhận **chat template nằm đầy đủ trong file GGUF (`tokenizer.chat_template`: 4168 ký tự)**. Tuy nhiên, khi khởi chạy `llama-server --jinja -c 32768 -np 4` để đo lại round-trip trên dev slice, bộ nhớ unified 8GB của Mac M1 bị tràn gây đơ máy nên nhóm chủ động dừng bước serve (ghi nhận `null` trong `results/export.json`, không bịa số liệu).

## 5 · Điều chúng tôi chưa chắc
- **Quy mô tập train và tập dev bị giới hạn bởi phần cứng 8GB RAM:** Chỉ train trên `32` dòng (thay vì toàn bộ `1040` dòng) và chấm trên `--limit 10` task dev mỗi contract (`k = 3`, một seed cố định). Với `N = 10` task, chênh lệch `0.40 → 0.50` chỉ tương đương 1 task nên phương sai thống kê còn lớn; kết quả có thể dao động khi mở rộng lên đủ 60 task dev.
- **Chưa đo được round-trip sau quantize GGUF:** Do `llama-server` mặc định cấp phát `-c 32768 -np 4` vượt RAM 8GB, ta chưa xác nhận thực nghiệm liệu lượng tử hóa `Q4_K_M` có làm giảm `pass^3` so với bản HF `0.50` hay không — cần chạy lại trên Colab T4 hoặc máy ≥ 16GB RAM (hoặc giảm `-c 8192 -np 1`) để khép kín vòng kiểm chứng CP4.
