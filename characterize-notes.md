# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Hoàng Văn Chung
- Lớp: CNTT1

Mức AI: AI-0 (tự hỏi mã bằng `node -e`, tự viết test, không hỏi agent).

## Điều README nói và điều mã làm

Mỗi dòng một điều của bảng giá trong `README.md` em đã thử. Cột "Lệnh" ghi lệnh `node -e` đã chạy (trong dấu backtick). Cột cuối ghi `Khớp` hoặc `Chỗ lạ`.

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg, tối thiểu 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `45000 Giặt sấy 3 kg x 15.000đ = 45.000đ` | Khớp |
| Giặt ủi 25.000đ/kg, tối thiểu 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `75000 Giặt ủi 3 kg x 25.000đ = 75.000đ` | Khớp |
| Cân làm tròn lên 0,5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:3.2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `88000 Giặt ủi 3,5 kg x 25.000đ = 88.000đ` | Khớp |
| Ủi 12.000đ/kg, tối thiểu 2 kg | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:1.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `24000 Ủi 2 kg x 12.000đ = 24.000đ` | Khớp |
| Giặt khô 60.000đ/món | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `120000 Giặt khô 2 món x 60.000đ = 120.000đ` | Khớp |
| Gấp trong ngày: giặt sấy cộng 50% | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:4,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `90000 Giặt sấy 4 kg x 15.000đ, gấp +50% = 90.000đ` | Khớp |
| Gấp trong ngày: ủi cộng 30% | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:2,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `31000 Ủi 2 kg x 12.000đ, gấp +30% = 31.000đ` | Khớp |
| Tổng làm tròn đến nghìn đồng | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:2,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `31000` (31.200đ làm tròn thành 31.000đ) | Khớp |
| Khách thành viên giảm 10% cho đơn từ 5 kg (thử đúng 5 kg) | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `75000 Giặt sấy 5 kg x 15.000đ = 75.000đ` | Chỗ lạ |
| Khách thành viên giảm 10% cho đơn từ 5 kg (thử 6 kg) | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:6,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `81000 Giặt sấy 6 kg x 15.000đ, thành viên -10% = 81.000đ` | Khớp |
| Khách thành viên giảm 10% giặt khô từ 5 món (thử đúng 5 món) | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `300000 Giặt khô 5 món x 60.000đ = 300.000đ` | Chỗ lạ |
| Dịch vụ không có trong bảng giá | `node -e "const p=require('./src/pricing'); const d={service:'steam',kg:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `-1 Dịch vụ không rõ: steam` | Chỗ lạ |

## Kết quả

- Tệp test bao quanh, số test: `test/pricing-characterization.test.js`, 13 test.
- Chỗ lạ đã ghi lại (chưa sửa), test nào ghi: Mã dùng điều kiện `> 5` thay vì `>= 5` nên khách thành viên đúng 5 kg hoặc giặt khô đúng 5 món không được giảm 10% như README nói "từ 5 kg"/"từ 5 món"; ghi trong test `bao quanh: thành viên đúng 5 kg không được giảm (chỗ lạ, ghi lại, chưa sửa)` và `bao quanh: thành viên giặt khô đúng 5 món không được giảm (chỗ lạ, ghi lại, chưa sửa)`. Ngoài ra dịch vụ không có trong bảng giá trả `-1` kèm dòng `Dịch vụ không rõ: ...` và giặt khô thiếu `item_count` coi như 0 món, ghi trong test `bao quanh: dịch vụ không có trong bảng giá trả -1 (chỗ lạ, ghi lại, chưa sửa)` và `bao quanh: giặt khô thiếu item_count coi như 0 món`.
- Kết quả lệnh broken (bản sai nào đỏ, bản nào xanh): Cả 3/3 bản sai đều đỏ; không có bản nào xanh. `broken_1_member_from_5.js` đỏ 2 test (thành viên đúng 5 kg và đúng 5 món), `broken_2_round_up.js` đỏ 1 test (ủi 2 kg gấp 31.000đ thành 32.000đ), `broken_3_iron_rush_50.js` đỏ 1 test (ủi gấp +30% thành +50%).
