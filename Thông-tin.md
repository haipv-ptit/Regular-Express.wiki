
|Loại|Mô tả|Regex|
|---|---|---|
|Số chứng minh thư nhân dân|Xuất hiện chữ CMT, CMTND|`(?:CMT\|CMND).*?([0-9]+)`|
|Họ tên|Ông (bà)|`(?:Ông \(bà\)\|Ông\(bà\))\s*.*?([^\n\r]+)`|
|Sinh năm|Sinh năm:|`Sinh năm:\s*.*?([\d]{4})`|
|Ngày cấp|Cấp ngày:|`(?:Cấpngày\|Cấp ngày):\s*(0?[1-9][0-9]?\/0?[1-9][0-9]?\/\d\d\d\d)[^\n\r]`|
|Địa chỉ thường trú|`Địa chỉ thường trú:|`Địa chỉ thường trú:\s*.*?([^\n\r]+)`|
|Số thửa|Thửa đất số:|`Thửa đất số:\s*?([0-9]+)`|
|Số tờ|Tờ bản đồ số:|`(?:Tờ bản đồ\|Tờbản đồ số):\s*?([0-9]+)`|
|Diện tích sử dụng riêng|Sử dụng riêng:|`Sử dụng riêng:\s*([0-9]+)`|
|Diện tích sử dụng chung|Sử dụng chung:|`Sử dụng chung:\s*([0-9]+)`|
|Mục đích sử dụng|Mục đích sử dụng:|`Mục đích sử dụng:\s*.*?([^\n\r]+)?`|
|Thời hạn sử dụng|Thời hạn sử dụng:|`Thời hạn sử dụng:\s*.*?([^\n\r]+)?`|
|Nguồn gốc sử dụng|Nguồn gốc sử dụng:|`Nguồn gốc sử dụng:\s*.*?([^\n\r]+)?`|
|Diện tích xây dựng|Diện tích xây dựng:|`Diện tích xây dựng:\s*([0-9]+)`|