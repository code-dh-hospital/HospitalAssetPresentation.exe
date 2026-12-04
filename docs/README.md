<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.4.26.1204.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAssetPresentationexe%2F42612041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAssetPresentationexe%2F42612041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAssetPresentationexe%2F42612041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [YEUCAU#1031] Tích hợp menu ngữ cảnh "Tự động sinh mã" (Janus UIContextMenu) trực tiếp vào nút "Thực hiện" (btnThuchien), hỗ trợ tất cả định dạng Excel (.xls, .xlsx) và bổ sung cơ chế kiểm soát dữ liệu nghiêm ngặt (chặn lưu và cảnh báo chi tiết khi còn dòng trống mã mats hoặc tên tents) khi áp danh mục từ file Excel (FrmApTS) cho cả phân hệ Danh mục tài sản (Loai=0) và Danh mục y dụng cụ (Loai=1).
- ✨: [LOI#1099] Bổ sung khả năng tùy chỉnh tình trạng tài sản trên MultiColumnCombo mcboTinhTrang khi Thêm hoặc Sửa; chuyển đổi khởi tạo Excel.Application sang cơ chế lazy-load trong TaiSanAdapter.
- 🐛: [YEUCAU#1031] Khắc phục tình trạng không thể áp file Excel khi thiếu cột mã tài sản (mats) hoặc để trống cột mã; hỗ trợ đọc file Excel định dạng .xlsx lưu từ Desktop; ngăn ngừa lỗi lưu dữ liệu không toàn vẹn khi thiếu mã hoặc tên thiết bị; phòng ngừa lỗi NullReferenceException do oTaiSan chưa khởi tạo và ngăn chặn hoàn toàn việc trùng lặp mã tài sản.
- 🐛: [LOI#1099] Khắc phục lỗi ô combo Tình trạng (mcboTinhTrang) bị khóa cứng ReadOnly tại form Danh mục tài sản (FrmTSDmTaiSan) khi bấm Sửa hoặc Thêm do gọi cưỡng bức ClsCommon.setAttrControl(this.mcboTinhTrang, false).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1031 | https://i.dh-his.com/hdhiswork/LOI/issues/1099 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/387
- 📗: [YEUCAU#1031] Bảng equip.dmtaisan (PostgreSQL). Đối soát tính duy nhất 2 tầng: kiểm tra tồn tại mã trong DB (Exists, GetMaxBy) và kiểm tra đối soát trên tập dữ liệu bộ nhớ đang nạp từ Excel (HashSet). Đọc Excel qua ExcelDataReader và SharpZipLib cho cả định dạng nhị phân (.xls) và OpenXml (.xlsx). Ràng buộc toàn vẹn kiểm tra chặt chẽ mats và tents trước khi mở transaction insert.
- 📗: [LOI#1099] Bảng equip.dmtinhtrang (matt, tentt) và bảng equip.dmtaisan (cột matt lưu mã tình trạng).
- 📕: [YEUCAU#1031] Cán bộ quản lý thiết bị mở form "Áp danh mục từ Excel", chọn file Excel (.xls hoặc .xlsx). Người dùng có thể click chuột phải hoặc bấm mũi tên tại nút "Thực hiện" để chọn menu sinh mã (chỉ dòng chưa có / tất cả các dòng). Khi bấm nút "Thực hiện", hệ thống kiểm tra bắt buộc tất cả các dòng phải có đủ mã số và tên; nếu còn dòng trống sẽ thông báo chi tiết vị trí dòng và chặn không cho lưu cho đến khi người dùng bổ sung đầy đủ. Đặc tả tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-ly-tai-san-thiet-bi/Mo-ta-Tu-dong-sinh-ma-tai-san-y-dung-cu-khi-ap-excel.md
- 📕: [LOI#1099] Vào Equipment -> Danh mục -> Danh mục tài sản -> Danh mục tài sản (FrmTSDmTaiSan): khi bấm Thêm hoặc Sửa, ô Tình trạng mở ra cho phép chọn tình trạng tương ứng từ danh mục và lưu vào hệ thống.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-canhbao-thieu-mats.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-tudong-sinh-ma-thanh-cong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-tudong-sinh-ma-excel.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmmain-fullflow-ap-excel.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1099/debug-image-equip-frmdmtaisan-chinh-tinh-trang-tai-san.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1099/debug-image-equip-frmmain-fullflow-danh-muc-tai-san.png)
![](https://i.vgy.me/QQy5us.png)
- Build lại lần 2

## [v.4.26.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAssetPresentationexe%2F42612030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAssetPresentationexe%2F42612030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAssetPresentationexe%2F42612030-NasDHSolutions.json)</sup></sup></sub>
- ✨: [YEUCAU#1031] Tích hợp menu ngữ cảnh "Tự động sinh mã" (Janus UIContextMenu) trực tiếp vào nút "Thực hiện" (btnThuchien), hỗ trợ tất cả định dạng Excel (.xls, .xlsx) và bổ sung cơ chế kiểm soát dữ liệu nghiêm ngặt (chặn lưu và cảnh báo chi tiết khi còn dòng trống mã mats hoặc tên tents) khi áp danh mục từ file Excel (FrmApTS) cho cả phân hệ Danh mục tài sản (Loai=0) và Danh mục y dụng cụ (Loai=1).
- ✨: [LOI#1099] Bổ sung khả năng tùy chỉnh tình trạng tài sản trên MultiColumnCombo mcboTinhTrang khi Thêm hoặc Sửa; chuyển đổi khởi tạo Excel.Application sang cơ chế lazy-load trong TaiSanAdapter.
- 🐛: [YEUCAU#1031] Khắc phục tình trạng không thể áp file Excel khi thiếu cột mã tài sản (mats) hoặc để trống cột mã; hỗ trợ đọc file Excel định dạng .xlsx lưu từ Desktop; ngăn ngừa lỗi lưu dữ liệu không toàn vẹn khi thiếu mã hoặc tên thiết bị; phòng ngừa lỗi NullReferenceException do oTaiSan chưa khởi tạo và ngăn chặn hoàn toàn việc trùng lặp mã tài sản.
- 🐛: [LOI#1099] Khắc phục lỗi ô combo Tình trạng (mcboTinhTrang) bị khóa cứng ReadOnly tại form Danh mục tài sản (FrmTSDmTaiSan) khi bấm Sửa hoặc Thêm do gọi cưỡng bức ClsCommon.setAttrControl(this.mcboTinhTrang, false).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1031 | https://i.dh-his.com/hdhiswork/LOI/issues/1099 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/387
- 📗: [YEUCAU#1031] Bảng equip.dmtaisan (PostgreSQL). Đối soát tính duy nhất 2 tầng: kiểm tra tồn tại mã trong DB (Exists, GetMaxBy) và kiểm tra đối soát trên tập dữ liệu bộ nhớ đang nạp từ Excel (HashSet). Đọc Excel qua ExcelDataReader và SharpZipLib cho cả định dạng nhị phân (.xls) và OpenXml (.xlsx). Ràng buộc toàn vẹn kiểm tra chặt chẽ mats và tents trước khi mở transaction insert.
- 📗: [LOI#1099] Bảng equip.dmtinhtrang (matt, tentt) và bảng equip.dmtaisan (cột matt lưu mã tình trạng).
- 📕: [YEUCAU#1031] Cán bộ quản lý thiết bị mở form "Áp danh mục từ Excel", chọn file Excel (.xls hoặc .xlsx). Người dùng có thể click chuột phải hoặc bấm mũi tên tại nút "Thực hiện" để chọn menu sinh mã (chỉ dòng chưa có / tất cả các dòng). Khi bấm nút "Thực hiện", hệ thống kiểm tra bắt buộc tất cả các dòng phải có đủ mã số và tên; nếu còn dòng trống sẽ thông báo chi tiết vị trí dòng và chặn không cho lưu cho đến khi người dùng bổ sung đầy đủ. Đặc tả tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-ly-tai-san-thiet-bi/Mo-ta-Tu-dong-sinh-ma-tai-san-y-dung-cu-khi-ap-excel.md
- 📕: [LOI#1099] Vào Equipment -> Danh mục -> Danh mục tài sản -> Danh mục tài sản (FrmTSDmTaiSan): khi bấm Thêm hoặc Sửa, ô Tình trạng mở ra cho phép chọn tình trạng tương ứng từ danh mục và lưu vào hệ thống.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-canhbao-thieu-mats.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-tudong-sinh-ma-thanh-cong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-tudong-sinh-ma-excel.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmmain-fullflow-ap-excel.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1099/debug-image-equip-frmdmtaisan-chinh-tinh-trang-tai-san.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1099/debug-image-equip-frmmain-fullflow-danh-muc-tai-san.png)
![](https://i.vgy.me/QQy5us.png)
- Build lại

## [v.4.26.1124.0]()
- ✨: Tích hợp menu ngữ cảnh "Tự động sinh mã" (Janus UIContextMenu) trực tiếp vào nút "Thực hiện" (btnThuchien), hỗ trợ tất cả định dạng Excel (.xls, .xlsx) và bổ sung cơ chế kiểm soát dữ liệu nghiêm ngặt (chặn lưu và cảnh báo chi tiết khi còn dòng trống mã mats hoặc tên tents) khi áp danh mục từ file Excel (FrmApTS) cho cả phân hệ Danh mục tài sản (Loai=0) và Danh mục y dụng cụ (Loai=1).
- 🐛: Khắc phục tình trạng không thể áp file Excel khi thiếu cột mã tài sản (mats) hoặc để trống cột mã; hỗ trợ đọc file Excel định dạng .xlsx lưu từ Desktop; ngăn ngừa lỗi lưu dữ liệu không toàn vẹn khi thiếu mã hoặc tên thiết bị; phòng ngừa lỗi NullReferenceException do oTaiSan chưa khởi tạo và ngăn chặn hoàn toàn việc trùng lặp mã tài sản.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1099 | https://i.dh-his.com/hdhiswork/YEUCAU/issues/1031 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/387
- 📗: Bảng equip.dmtaisan (PostgreSQL). Đối soát tính duy nhất 2 tầng: kiểm tra tồn tại mã trong DB (Exists, GetMaxBy) và kiểm tra đối soát trên tập dữ liệu bộ nhớ đang nạp từ Excel (HashSet). Đọc Excel qua ExcelDataReader và SharpZipLib cho cả định dạng nhị phân (.xls) và OpenXml (.xlsx). Ràng buộc toàn vẹn kiểm tra chặt chẽ mats và tents trước khi mở transaction insert.
- 📕: Cán bộ quản lý thiết bị mở form "Áp danh mục từ Excel", chọn file Excel (.xls hoặc .xlsx). Người dùng có thể click chuột phải hoặc bấm mũi tên tại nút "Thực hiện" để chọn menu sinh mã (chỉ dòng chưa có / tất cả các dòng). Khi bấm nút "Thực hiện", hệ thống kiểm tra bắt buộc tất cả các dòng phải có đủ mã số và tên; nếu còn dòng trống sẽ thông báo chi tiết vị trí dòng và chặn không cho lưu cho đến khi người dùng bổ sung đầy đủ. Đặc tả tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-ly-tai-san-thiet-bi/Mo-ta-Tu-dong-sinh-ma-tai-san-y-dung-cu-khi-ap-excel.md
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-canhbao-thieu-mats.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-tudong-sinh-ma-thanh-cong.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmapts-tudong-sinh-ma-excel.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1031/debug-image-equip-frmmain-fullflow-ap-excel.png)

## [v.4.26.1119.0]()
- ✨: Bổ sung khả năng tùy chỉnh tình trạng tài sản trên MultiColumnCombo mcboTinhTrang khi Thêm hoặc Sửa; chuyển đổi khởi tạo Excel.Application sang cơ chế lazy-load trong TaiSanAdapter.
- 🐛: Khắc phục lỗi ô combo Tình trạng (mcboTinhTrang) bị khóa cứng ReadOnly tại form Danh mục tài sản (FrmTSDmTaiSan) khi bấm Sửa hoặc Thêm do gọi cưỡng bức ClsCommon.setAttrControl(this.mcboTinhTrang, false).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1099
- 📗: Bảng equip.dmtinhtrang (matt, tentt) và bảng equip.dmtaisan (cột matt lưu mã tình trạng).
- 📕: Vào Equipment -> Danh mục -> Danh mục tài sản -> Danh mục tài sản (FrmTSDmTaiSan): khi bấm Thêm hoặc Sửa, ô Tình trạng mở ra cho phép chọn tình trạng tương ứng từ danh mục và lưu vào hệ thống.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1099/debug-image-equip-frmdmtaisan-chinh-tinh-trang-tai-san.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1099/debug-image-equip-frmmain-fullflow-danh-muc-tai-san.png)
![](https://i.vgy.me/QQy5us.png)

## [v.4.26.0120.0]()
- ✨: Bổ sung trang in danh mục tài sản tự thiết kế, hỗ trợ xóa phiếu khấu hao tài sản

## [v.4.25.1229.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575
	- Cập nhật:
		- Fix lỗi Chức năng điều chuyển ở quản lý tài sản lưu lại thì mất danh sách các phiếu điều chuyển khác

		![](https://files.catbox.moe/llsaii.gif)

		- Fix lỗi in: chọn vào group --> lỗi ngày tháng --> chọn vào group hay chi tiết đều lấy ngày làm việc làm ngày in. Khi có yêu cầu mới sẽ tiếp

		![](https://i.vgy.me/tDxyQe.png)
		![](https://i.vgy.me/XFX9n1.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1224.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575

	- Fix Lỗi Điều chuyển tài sản không thấy tài sản để chuyển

	![](https://i.vgy.me/h5aiNU.gif)

	- Fix lỗi in phiếu điều chuyển sai ngày

	![](https://i.vgy.me/Ti1LUc.png)

	- Duyệt điều chuyển: khi cấu hình nhiều kho và có phiếu điều điển thì cần duyệt điều chuyển, hủy điều chuyển. Hiện tại chỉ có BV12 xài chức năng này. Nên khi không cấu hình nhiều kho --> ẩn chứng năng này.

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1222.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575

	- Fix Lỗi Điều chuyển tài sản không thấy tài sản để chuyển

	![](https://i.vgy.me/Xfo6Db.gif)

	- Fix lỗi xuất phân bổ

	![](https://i.vgy.me/qI098v.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1218.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575

	- Fix Lỗi danh mục tài sản: nguồn kinh phí: 
	1. Không hiển thị lên lưới danh sách tài sản
	2. Bấm xem nguồn kinh phí không bỏ check đóng lại thì mất
	3. Khi check chọn bấm đồng ý thì không hiển thị thông tin lên form
	
	![](https://files.catbox.moe/isn5n0.gif)

	- Fix Danh mục tài sản: nhà cung cấp vẫn còn hiển thị nhà cung cấp y cụ

	![](https://i.vgy.me/zjnc3B.png)
	![](https://i.vgy.me/rtqapt.png)

	- Fix Lỗi in Xuất kho tài sản:

	![](https://i.vgy.me/53pPX8.gif)

	- Fix Lỗi in Xuất trả nhà cung cấp

	![](https://files.catbox.moe/sez1k8.gif)

	- Fix Lỗi In Xuất khoa phòng:

	![](https://i.vgy.me/y6GEws.gif)

	- Fix Lỗi In Xuất hư hỏng:

	![](https://files.catbox.moe/qzolsn.gif)

	P/S: Lỗi Điều chuyển tài sản không thấy tài sản để chuyển: ĐANG TEST lại qui trình và cập nhật ở bảng sau

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1216.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575

	- Fix thiếu: model, soseri, dieukienbh

	![](https://i.vgy.me/srwhch.png)
	![](https://i.vgy.me/NkzXgf.png)

	- Fix danh mục loại tiền

	![](https://i.vgy.me/fjqj5O.png)
	![](https://i.vgy.me/jZtnPt.png)

	- Danh mục mức độ hư hổng, nguồn kinh phí, khóa mục loại để người dùng không thể can thiệp

	![](https://i.vgy.me/KNuGmu.png)

	- Danh mục tình trạng (danh mục cứng)

	Hướng dẫn người dùng nhập đúng danh mục, hoặc hỗ trợ script và khóa danh mục. Hiện tại hướng người dùng tự nhập theo danh mục chỉ định, đỡ hỗ trợ hơn.
	![](https://i.vgy.me/ampyMs.png)

	```sql
	TRUNCATE TABLE equip.dmtinhtrang;
	INSERT INTO equip.dmtinhtrang ("matt", "tentt")
	VALUES 
	  (E'00', E'Chưa sử dụng'),
	  (E'01', E'Đang sử dụng'),
	  (E'02', E'Hư hỏng và đang sửa chữa'),
	  (E'03', E'Không sửa chữa được'),
	  (E'05', E'Đang chờ thanh lý'),
	  (E'06', E'Đã thanh lý');
	```

	- Fix lỗi hiển thị nhà cung cấp đã ngưng cung cấp

	![](https://i.vgy.me/5onri6.png)

	- Danh mục y dụng cụ: fix lỗi import dữ liệu không lấy được khocp

	![](https://i.vgy.me/BLyzfG.png)
	![](https://i.vgy.me/BLyzfG.png)

	- Fix Form nhập y dụng cụ: Nguồn hiển thị tình trạng hư hỏng, Nhà PP hiển thị nhà PP đã ngừng cung cấp

	![](https://i.vgy.me/VbJWcO.png)
	![](https://i.vgy.me/QDIngf.png)

	- Xuất kho y dụng cụ: Fix Lỗi chỉnh lưu hóa đơn xuất kho y dụng cụ

	![](https://files.catbox.moe/0iljyg.gif)

	- Xuất kho y dụng cụ: Nút in phiếu xuất kho y dụng cụ không hoạt động

	![](https://i.vgy.me/Rbw0YM.gif)

	- Xuất y cụ: chức năng in không hoạt động, Sai tiêu đề form

	![](https://i.vgy.me/Rbw0YM.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1214.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575
	- Cấu hình kho:

	![](https://i.vgy.me/30etuZ.png)

	- Người đại diện:

	![](https://i.vgy.me/0s8UeI.png)

	- Fix lỗi nhập từ excel

	![](https://i.vgy.me/M2jRYu.png)
	![](https://i.vgy.me/W2P7nh.png)


	- Fix lấy nguồn kinh phí, lưu ý loại = 1
	![](https://i.vgy.me/3sjBcz.png)

	- Bổ sung danh mục loại tiền
	- Bổ sung danh mục nước sản xuất
	![](https://i.vgy.me/29356m.png)


	- Tình trạng: không hiệu chỉnh được là do: quá trình điều chuyển, thanh lý quyết định trạng thái của tài sản

	- Fix load nhà cung cấp đã ngưng cưng cấp

	![](https://i.vgy.me/GgCD1g.png)

	- Fix in xuất hư hỏng

	![](https://i.vgy.me/R101OA.gif)

	- Fix Xuất hư hổng và sửa chữa load nguồn kinh phí, bổ sung danh mục mức độ hư hổng, lưu ý: loai = 0

	![](https://i.vgy.me/cozXcu.png)

	- Fix in nhập trả y cụ

	![](https://i.vgy.me/jKK2g2.png)

	- Fix in tình hình thiết bị tại đơn vị

	![](https://i.vgy.me/vQpxXt.png)

	- Fix in mẫu S22H

	![](https://i.vgy.me/YFuMY4.png)

	Hiện tại, diễn giải chưa ghi nhận, chỉ hiển thị cột trống

	- Chứng từ bị tách thành nhiều dòng theo số tài sản trên chứng từ

	![](https://i.vgy.me/X4Wyp1.png)

	- Chức năng nhận tài sản: có nhiều kho quản lý tài sản, không chính nhập từ chứng từ và xuất xuống các kho phụ, hiện tại chức năng này chỉ BV Q12 được sử dụng, chức năng riêng.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1209.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575
	- Cập nhật:
		+ Cập nhật cấu trúc:
		
		![](https://i.vgy.me/wdFKmm.png)

		+ Nhập đầy đủ các danh  mục:
		
		![](https://i.vgy.me/R5osjt.png)
		![](https://i.vgy.me/gOGafT.png)
		![](https://i.vgy.me/bWWp4I.png)

		+ Cập nhật/thêm kho:

		![](https://i.vgy.me/jcX2zE.png)
		![](https://i.vgy.me/NoOqeU.png)

		+ Nhập tồn tồn y cụ:

		![](https://i.vgy.me/Y4SRXa.png)

		+ Nhập y cụ:

		![](https://i.vgy.me/vZmLl6.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1124.0]()
- ✨: Yêu Cầu - Thực hiện quản lý key sử dụng cho phân hệ DHG.Hospital Equiment #575
	- Cập nhật sử dụng module theo key được cấp

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/575

## [v.4.25.1113.0]()
- ✨: Lỗi - HospitalAssetPresentation nhập danh mục tài sản BV YHCT CT #612
	- Cập nhật thêm tài sản từ excel:
	![](https://i.vgy.me/SddQyf.gif)
P/s: BV đã lâu không sử dụng --> phát sinh lỗi nhiều, nay bv đang cần sử dụng --> khách hàng đề nghị được test trực tiếp khách --> để nhanh chóng phát hiện lỗi và fix lỗi
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/612

## [v.4.25.1111.0]()
- ✨: Lỗi - HospitalAssetPresentation nhập danh mục tài sản BV YHCT CT #612
	- Cập nhật script:
	![](https://i.vgy.me/CucetV.png)

	- TEST LỖI:
	![](https://files.catbox.moe/563tz9.gif)
	![](https://files.catbox.moe/x2pq7f.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/612

## [v.4.25.0926.0]()
- 🐛: LỖI - EQUIPMENT - Vào Quản lý tài sản và Quản lý y dụng cụ lỗi #532
	- Cập nhật:
		- Script:
		![](https://i.vgy.me/2FgaU0.png)
		![](https://i.vgy.me/Xkxw1p.gif)

		P/s: do dữ liệu thiếu cấu trú nên đề nghị test kỹ
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/532

## [v.4.25.0818.12]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.11]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416
<<<<<<< HEAD

## [v.4.25.0818.10]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.9]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.8]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.7]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.6]()
- ✨- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.5]()
- ✨- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.4]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.3]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.2]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.1]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416

## [v.4.25.0818.0]()
- ✨: Yêu cầu - Equipment: Mở phân hệ hỗ trợ BV ĐKTP Cần Thơ sử dụng #416
	- Cập nhật bổ sung:
		- 92004: BVĐK TP Cần Thơ
		- 92007: TTYT Khu Vực Ô Môn

		Khi chạy phần mềm nếu có báo lỗi:
		![](https://i.vgy.me/UtlhRP.png)

		Cập nhật script hỗ trợ:
		![](https://i.vgy.me/pl8vZn.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/416
=======

## [v.4.25.0818.0]()
- ✨: Cập nhật thử
>>>>>>> c29b8282c0c7e51575bd4d18ce799e5f949ac22d