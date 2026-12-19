# Đề 4 – Phân tích dữ liệu bán lẻ trực tuyến (Online Retail)

Kho lưu trữ: `https://github.com/jinbin2211-pixel/NH-M-4---TIBNL-TR-C-TUY-N`

## 1. Nguồn dữ liệu
- Bộ dữ liệu: UCI Online Retail (`Online-Retail.xlsx`)
- Dữ liệu gốc giữ nguyên tại `data/raw/Online-Retail.xlsx` (hoặc `dữ liệu/thô`).

## 2. Cấu trúc dự án
- `data/` (`dữ liệu/thô`): dữ liệu gốc.
- `notebooks/` (`sổ tay`):
  - `01_lay_du_lieu.ipynb`: đọc dữ liệu, kiểm tra số dòng/cột và giá trị thiếu.
  - `02_lam_sach.ipynb`: lọc đơn huỷ, chuẩn hoá kiểu dữ liệu, tính doanh thu.
  - `03_phan_tich.ipynb`: phân tích doanh thu theo tháng, mặt hàng nổi bật, tỷ lệ đơn huỷ và xuất biểu đồ.
- `figures/` (`hình ảnh`): `doanh_thu_theo_thang.png`.

## 3. Các chỉ số & kết quả chính
- **Doanh thu theo tháng:** `[Tháng cao nhất – Giá trị]` (xem biểu đồ `figures/doanh_thu_theo_thang.png`).
- **Mặt hàng doanh thu cao nhất:** `[Tên sản phẩm]`.
- **Tỷ lệ đơn huỷ (theo `InvoiceNo` duy nhất):** `[X%]`.

## 4. Cách chạy lại
1. Mở môi trường Python/Jupyter (hoặc Codespaces).
2. Chạy lần lượt `01_lay_du_lieu.ipynb` -> `02_lam_sach.ipynb` -> `03_phan_tich.ipynb`.

## 5. Giới hạn dữ liệu
- Một số bản ghi thiếu `CustomerID`.
- Đơn vị tiền tệ và các mã hoá đơn đặc biệt (`C...` cho đơn huỷ) phụ thuộc vào quy ước của bộ dữ liệu gốc.
