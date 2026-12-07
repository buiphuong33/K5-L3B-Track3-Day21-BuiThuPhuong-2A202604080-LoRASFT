# LAB 21 · Báo cáo (1 trang)

Nhóm: Bùi Thu Phương (cá nhân, 2A202604080) · Máy: Colab T4 (bước 2–4); laptop CPU (bước 0–1) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-BuiThuPhuong-2A202604080-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1I1hKx6IHkNyR9_UVr6falM0-JcR66Md4?usp=drive_link (adapter n21-lora + GGUF) · Công cụ AI đã dùng: Claude (Claude Code): hỗ trợ cài đặt, đọc lỗi (OOM, encoding), hướng dẫn chạy và soạn nháp

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3.1%) của row mẫu A-0002 mang loss: đúng lệnh `<tool_call>` cuối cùng và `<|im_end|>`. System prompt, câu của user, các lượt gọi tool trước và mọi `<tool_response>` bị loại. Tool result là dữ liệu của database chứ không phải lời của model; train lên nó sẽ dạy model tự bịa observation thay vì gọi tool. Prompt lúc inference là prefix của text train (`True`), còn render cả trajectory thì chỉ 1/4 lượt khớp prefix, nên mỗi quyết định được tách thành một dòng.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch, contract A (tool) · rows: 1040 · thời gian: 11.5 phút (11 phút 28 giây, Colab T4).
Loss giảm chỉ cho biết model khớp tốt hơn với token quyết định trong dữ liệu train, không cho biết lệnh tool có đúng trên task chưa thấy hay không. Vì vậy adapter được đánh giá bằng pass^k trên dev task (task dev không có trong train) ở bước 3, không chọn theo loss.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.27 | 13283 |
| adapted | zero | 0.95 | 3451 |
| regression: contract còn lại (sql, few) | base → adapted | 0.17 → 0.23 | 1816 → 1453 |

Kết luận: Trên contract A (tool-call), adapter thắng rõ prompt mạnh nhất của base: pass^3 0.95 so với 0.27 (base few-shot), trong khi base zero-shot chỉ 0.07. Adapter chạy prompt zero nên mỗi call ngắn hơn (1055 so với 1920 token), và token cho mỗi task giải được giảm khoảng 3.8 lần (3451 so với 13283). Contract B (SQL, không train) không bị regression: pass^3 tăng nhẹ 0.17 → 0.23 (+0.07), và tỉ lệ đúng format tăng 0.68 → 0.96. Phần tăng này có thể chủ yếu đến từ format (khối ```sql```) hơn là khả năng viết SQL; với k=3 và một seed, chênh lệch +0.07 chưa đủ để kết luận adapter làm SQL tốt hơn. Cái giá phải trả: cần GPU để train và phải giữ thêm một adapter cho model.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 10 task) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

Round-trip chạy trên 10 dev task đầu (`--limit 10`, k = 3, cùng task IDs với bản HF): pass^3 giảm từ 1.00 (HF) xuống 0.90 với f16 và 0.80 với Q4_K_M, format vẫn đúng 100%. Chat template có nằm trong GGUF (`template_in_gguf: true`), và llama-server chạy với `--jinja`. Bản f16 lẽ ra gần như giống hệt bản HF, nên mức giảm ở f16 có thể do sampling (temperature 0.7) hoặc do llama.cpp render template/tool khác HF; Q4_K_M giảm thêm do nén 4-bit. Với 10 task, mỗi task lệch tương ứng 0.10 điểm, nên đây chỉ là tín hiệu, chưa phải kết luận chắc chắn.

## 5 · Điều chúng tôi chưa chắc
- Chỉ một lần train, một seed, k = 3 lượt mỗi task, temperature 0.7: chênh lệch nhỏ (như +0.07 ở SQL) có thể nằm trong nhiễu.
- Dev task cùng phân phối với train (cùng thế giới LogiX synthetic, cùng 6 tool và 5 luật); kết quả không nói gì về dữ liệu thật hay task khác dạng.
- Base chỉ được thử zero và few-shot (4 ví dụ), chưa thử many-shot (`--many`); prompt tốt hơn có thể thu hẹp khoảng cách.
- Bước 0–1 chạy trên laptop CPU, bước 2–4 trên Colab T4; bước 3 chạy với `--batch 4` để tránh OOM (không đổi task, k hay prompt).
- Round-trip GGUF chỉ chạy 10 dev task (`--limit 10`, chỉ f16 và Q4_K_M, bỏ Q8_0) vì llama-server ban đầu chạy trên CPU (~35 phút mỗi file): bản CUDA của llama.cpp thiếu `libcudart`/`libcublas` trên Colab, phải thêm `LD_LIBRARY_PATH` và `N21_GPU_LAYERS=99`.
