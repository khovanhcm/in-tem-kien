# In tem 100x100

Trang in tem kiện khổ 100x100mm, đọc data từ Google Sheet:
- **Sheet1**: Mã kho | Mã sản phẩm | Tên sản phẩm | Số lượng SP | Số kiện | Ghi chú
- **Sheet2**: Mã kho | Kho phát cuối | Địa chỉ (tuỳ chọn)

Mỗi dòng Sheet1 in ra N tem (N = Số kiện), đánh số Kiện 1/N, 2/N...
Khi in: chọn khổ giấy 100x100mm, lề = Không (None), tỉ lệ 100%.

**KTT phát cuối:** lấy theo Sheet2; mã kho không có ở Sheet2 thì tự lấy từ sheet "5. TUYẾN BHX" (qua tab TUYEN BHX của sheet data, dự phòng file `tuyen-bhx.csv`).
