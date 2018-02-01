
|Loại|Mô tả|Regex|
|---|---|---|
|Số chứng minh thư nhân dân|Xuất hiện chữ CMT, CMTND|(?:CMT\|CMND).*?([0-9]+)|
|Họ tên|Ông (bà)|(?:Ông \\(bà\\)\|Ông\\(bà\\))\s*.*?([^\n\r]+)|
|Sinh năm|Sinh năm:|Sinh năm:\s*.*?([\d]{4})|
|Ngày cấp|Cấp ngày:|(?:Cấpngày\|Cấp ngày):\s*(0?[1-9][0-9]?\/0?[1-9][0-9]?\/\d\d\d\d)[^\n\r]|


