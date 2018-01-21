
|Loại|Mô tả|Regex|
|---|---|---|
|Số chứng minh thư nhân dân| Có 9, hoặc 12 chữ số<br/>Pre CMT, CMTND<br/>General search|([0-9]{12}?\|[0-9]{9})<br/>(?:CMT\|CMND).\*<br>(?:CMT\|CMND).*?([0-9]+)|
|Họ tên|Ông (bà)|(?:Ông \(bà\)\|Ông\(bà\))\s*.*?([^\n\r]+)|
|Sinh năm|Sinh năm:|Sinh năm:\s*.*?([^\s.\n\r]+)|


