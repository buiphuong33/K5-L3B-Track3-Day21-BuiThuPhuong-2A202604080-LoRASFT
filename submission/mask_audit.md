# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

- Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng lệnh `<tool_call>` gọi `assign_vehicle(LX-0260, XL-89)` cùng `<|im_end|>`. System prompt, câu hỏi của user, lượt `get_shipment`/`find_vehicles` trước đó và mọi `<tool_response>` đều chỉ là context.
- Tool result không được tính loss vì đó là dữ liệu do database trả về, không phải lời của model. Nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự "biết" XL-89 có 3000 kg) thay vì gọi tool để lấy dữ liệu thật.
- Nếu dùng mode `everything`, 100% token (1194) mang loss và tool result bị supervise (`True`): phần lớn gradient đổ vào việc học thuộc system prompt lặp lại và dữ liệu thế giới, làm loãng tín hiệu học quyết định và khuyến khích hallucination.
- Prompt lúc inference là prefix của text train (`True`), nên model thấy cùng định dạng khi train và khi chạy. Ngược lại, nếu render cả trajectory thành một chuỗi thì chỉ 1/4 lượt khớp prefix (chat template của Qwen3 hiển thị lượt cũ khác lượt đang sinh), vì vậy lab tách mỗi quyết định thành một dòng.
