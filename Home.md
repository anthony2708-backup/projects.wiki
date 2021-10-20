# **Welcome to the SoftEng wiki!**

1. _**Framework: Django/Flask (Backend) + HTML/CSS/JS – Jinja2**_

2. _**Social icons: Font-awesome/Bootstrap 5 --> Bootstrap Icons**_

3. _**Prototype: Figma**_

4. _**Use-case: Draw.io**_

5. _**IDE: VS Code/VIM/Sublime Text**_
***

## Biên bản họp ngày 19/10/2021

**Ban tổ chức thi đấu thể thao (Cúp --> Đấu loại trực tiếp, Thể thức giống FIFA World Cup, AFC Asian Cup, AFF Suzuki Cup)**

### Guest
- Live-score (lịch thi đấu, thông tin và bảng tỷ số + bảng điểm trực tiếp)
- Highlight clip (không bắt buộc)

### User:
- Multi cups
- Đăng ký:
   - Gửi danh sách thành viên. Kiểm tra tính hợp lệ của các thành viên trong danh sách (số lượng, đối tượng, độ tuổi)
   - Nộp lệ phí, đăng ký bổ sung thông tin (màu áo chính-phụ). Xuất lỗi nếu sai sót
   - Đăng ký danh sách tham gia: Giới hạn số lượng cầu thủ
- Đăng ký danh sách thi đấu: Số lượng cầu thủ (Chính, dự bị, không thi đấu)
- Xem được: Danh sách, lịch thi đấu theo từng đội, xem bảng tổng sắp, xem danh sách cầu thủ.

### ADMIN:
- Sign-in (Multi-user) --> Database???
- Số lượng: Không giới hạn về đăng ký, có giới hạn về số lượng. (Initial Set-up, Recommendation)
- Thể thức thi đấu: Vòng bảng --> đấu loại trực tiếp (Cup)
- Giải thưởng: Vô địch, Á quân, Hạng 3 (Nhập liệu)
- Sân thi đấu: 2 sân (8 đội), 4 sân (16 đội), 6 sân (24 đội), 8 sân (32 đội) 
- Khóa form theo thời gian hoặc giới hạn số đội
- Xếp lịch thi đấu (2 giai đoạn). Sắp xếp ngẫu nhiên theo lịch thi đấu, đồng ý/không đồng ý
- Có địa điểm, thời gian cụ thể sắp xếp thi đấu trong khung (có thể cố định giờ thi đấu (Kick-off: 17h – 19h30), lưu ý: LƯỢT CUỐI các trận của các đội cùng bảng buộc phải diễn ra cùng giờ để đảm bảo tính công bằng).
- Vòng bảng: Vòng tròn tính điểm theo bảng, lấy hai đội nhất nhì (+4 đội hạng 3 có thành tích tốt nhất nếu 24 đội), dựa trên một số tiêu chí cụ thể (điểm (3/1/0), hiệu số (+/-), tổng số bàn thắng, thành tích đối đầu).
- Vòng loại trực tiếp: Loại 1/1, có hiệp phụ và luân lưu.
- Ghi nhận thông tin kết quả trận đấu, bàn thắng, thẻ phạt, thay người, hiệp phụ và sút luân lưu.
