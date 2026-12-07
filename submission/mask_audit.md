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

Trong mode `decision`, loss chỉ được tính trên **37 / 1194 token (3.1%)** tương ứng với quyết định cuối cùng của assistant (`<tool_call>{"name": "assign_vehicle", ...}</tool_call><|im_end|>`), trong khi toàn bộ system prompt, tin nhắn người dùng, các lượt gọi tool trước đó, cặp thẻ `<think>\n\n</think>` rỗng và đặc biệt là mọi `<tool_response>` đều bị gắn nhãn `-100` (loại khỏi loss). Kết quả trả về của tool (`tool result`) không bao giờ được tính loss vì đó là dữ liệu do môi trường/database trả về chứ không phải phát ngôn của model; nếu tính loss lên nó, model sẽ bị dạy cách tự bịa observation (hallucinate kết quả tool) thay vì chờ môi trường phản hồi. Nếu dùng mode `everything` (tính loss trên toàn bộ 1194 token), ~97% tín hiệu gradient sẽ bị pha loãng vào việc học thuộc system prompt, định dạng câu hỏi và nội dung DB giả lập, làm model học kém hơn rất nhiều trên đúng kỹ năng ra quyết định gọi tool. Ngoài ra, việc tách mỗi quyết định thành một dòng riêng đảm bảo prompt lúc inference luôn là prefix khớp tuyệt đối của chuỗi training (`True`), tránh lệch format giữa lúc train và lúc suy luận (khác với render cả trajectory chỉ khớp được `1/4` lượt).
