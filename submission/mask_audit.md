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

Ở dòng mẫu (task A-0002, quyết định 3/4), chỉ 37 / 1194 token (3.1%) mang loss: đúng một khối `<tool_call>{"name": "assign_vehicle", ...}</tool_call><|im_end|>`, tức quyết định cuối của dòng. Toàn bộ system prompt (luật + schema 6 tool), câu của người dùng, hai tool call trước đó và hai `<tool_response>` đều bị loại (label = -100), vì chúng là context mà model được cho sẵn lúc inference chứ không phải thứ model phải sinh ra. Tool result không được tính loss vì đó là lời của thế giới (database SQLite trả về): nếu train lên nó, model học cách tự bịa observation (ví dụ tự viết ra danh sách xe rảnh) thay vì chờ tool chạy thật. Với mode `everything` thì 1194 / 1194 token (100%) mang loss, nên gradient bị chi phối bởi việc chép lại system prompt dài và các tool_response, tín hiệu của quyết định thật chỉ còn khoảng 3%. Script cũng xác nhận prompt lúc inference là prefix của text training; còn khi render cả trajectory một lần thì chỉ 1/4 lượt có prefix đúng (template Qwen3 xử lý khối `<think>` khác nhau cho lượt cuối và lượt giữa), đó là lý do pipeline tách mỗi quyết định thành một dòng riêng.
