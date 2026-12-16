# EVN Tiered Electricity Cost for Home Assistant (`evn_tiered`)

[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
[![Release](https://img.shields.io/github/v/release/binhtph/ha-evn-tiered)](https://github.com/binhtph/ha-evn-tiered/releases)
[![Validate](https://github.com/binhtph/ha-evn-tiered/actions/workflows/validate.yml/badge.svg)](https://github.com/binhtph/ha-evn-tiered/actions/workflows/validate.yml)
[![Tests](https://github.com/binhtph/ha-evn-tiered/actions/workflows/tests.yml/badge.svg)](https://github.com/binhtph/ha-evn-tiered/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/binhtph/ha-evn-tiered)](LICENSE)

[![Mở trong HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=binhtph&repository=ha-evn-tiered&category=integration)

Integration này tính tiền điện theo biểu giá bậc thang EVN từ bất kỳ sensor energy (kWh) nào. Mọi cài đặt đều làm trên giao diện, không cần YAML, Jinja hay shell script.

- Mặc định dùng biểu giá sinh hoạt **5 bậc từ 01/11/2026** (QĐ 2892/QĐ-BCT) và VAT 8%. Số bậc chỉnh được tới 6, giá và VAT sửa được bất cứ lúc nào.
- Có số liệu hôm nay, hôm qua, kỳ này, kỳ trước, năm nay, năm trước, dự tính cả kỳ, bậc hiện tại và đơn giá.
- Kỳ hóa đơn bắt đầu theo ngày tùy chọn (1–28).
- Khi chốt mỗi ngày và mỗi kỳ, integration lưu lại cả bảng giá và VAT lúc đó. Sau này đổi giá thì số tiền các kỳ cũ vẫn giữ nguyên.
- Gửi báo cáo qua Telegram và app điện thoại: tổng kết ngày, kỳ, năm; báo khi lên bậc; báo khi mất số liệu. Bật tắt từng loại tin và từng kênh bằng công tắc. Nội dung tin sửa được.
- Xuất CSV theo hai cách: link tải trên web, hoặc gửi file qua Telegram.
- Nhập được dữ liệu CSV của bộ "Energy Monitor" cũ.

## Cài đặt

**HACS:** bấm nút **Mở trong HACS** ở đầu trang (hoặc HACS → ⋮ → Custom repositories → dán link repo, chọn loại *Integration*) → Download → khởi động lại Home Assistant. Khi repo đã có trong kho mặc định của HACS, chỉ cần tìm tên integration trong HACS.

**Thủ công:** chép thư mục `custom_components/evn_tiered` vào `/config/custom_components/` → khởi động lại Home Assistant.

Sau khi khởi động lại: **Settings → Devices & services → Add integration → "EVN Tiered Electricity Cost"**. Đặt tên (ví dụ "Điện nhà"), chọn sensor energy và ngày bắt đầu kỳ.

## Cấu hình (nút Configure)

| Mục | Nội dung |
|---|---|
| Sensor nguồn và ngày chốt kỳ | Một hoặc nhiều sensor (cộng lại); ngày bắt đầu kỳ (1 = theo tháng dương lịch) |
| Giá điện và VAT | Tối đa 6 bậc. "Đến kWh" là hạn mức cộng dồn; bậc cuối để trống hạn mức; xóa đơn giá của một bậc để bỏ bậc đó |
| Thông báo | Kênh Telegram (notify entity của bot), app điện thoại (`mobile_app_*`), giờ gửi báo cáo, số giờ mất số liệu thì báo |
| Nội dung tin nhắn | Mẫu Jinja cho từng loại tin. Để trống thì dùng mẫu mặc định |

Sửa xong một mục thì bấm **Lưu và đóng**. Kỳ đang chạy được tính lại theo giá mới; các kỳ đã chốt giữ nguyên số cũ.

### Lịch gửi tin
- Hằng ngày, đúng giờ đã chọn: tổng kết hôm qua, lũy kế kỳ, bậc hiện tại, dự tính cả kỳ.
- Ngày đầu kỳ mới: gửi thêm tổng kết kỳ vừa xong, so sánh với kỳ trước đó.
- Kỳ đầu tiên của năm: gửi thêm tổng kết năm trước, kèm kỳ dùng nhiều nhất và ít nhất.
- Gửi ngay khi kỳ hiện tại sang bậc mới.
- Gửi khi sensor nguồn mất kết nối lâu hơn số giờ đã cài.

### Biến dùng trong mẫu tin
`ten`, `vat`, `ky` (gồm `ten`, `kwh_txt`, `bac`, `tien_txt`, `tien_chua_vat_txt`), `hom_qua` (gồm `ngay`, `kwh_txt`, `tien_txt`, `bac`), `du_tinh` (gồm `kwh_txt`, `tien_txt`), `ky_truoc`, `so_voi_ky_truoc`, `nam` (gồm `nam`, `kwh_txt`, `so_ky`, `tien_txt`, `cao_nhat`, `thap_nhat`), `don_gia_txt` (tin lên bậc), `nguon` và `so_gio` (tin mất số liệu). Các biến `*_txt` đã định dạng sẵn kiểu Việt Nam (`1.234.567`, `12,50`).

## Entity tạo ra (ví dụ tên "Điện nhà")

| Entity | Ý nghĩa |
|---|---|
| `sensor.dien_nha_energy_today`, `sensor.dien_nha_cost_today` | Điện và tiền hôm nay (tiền có VAT; thuộc tính có số chưa VAT) |
| `sensor.dien_nha_energy_yesterday`, `sensor.dien_nha_cost_yesterday` | Hôm qua |
| `sensor.dien_nha_period_energy`, `sensor.dien_nha_period_cost` | Kỳ này; thuộc tính có chi tiết từng bậc và tiền VAT |
| `sensor.dien_nha_projected_period_cost` | Dự tính tiền cả kỳ |
| `sensor.dien_nha_last_period_energy`, `sensor.dien_nha_last_period_cost` | Kỳ trước, kèm bảng giá lúc chốt |
| `sensor.dien_nha_year_energy`, `sensor.dien_nha_year_cost` | Năm nay |
| `sensor.dien_nha_last_year_energy`, `sensor.dien_nha_last_year_cost` | Năm trước, kèm kỳ cao nhất và thấp nhất |
| `sensor.dien_nha_current_tier`, `sensor.dien_nha_current_price` | Bậc và đơn giá có VAT đang áp dụng |
| `switch.dien_nha_*` | Bật tắt từng loại báo cáo và từng kênh gửi |
| `button.dien_nha_export_csv_download_link` | Tạo thông báo trên HA có link tải CSV (link dùng được 24 giờ) |
| `button.dien_nha_export_csv_to_telegram` | Gửi file CSV qua Telegram |
| `button.dien_nha_send_daily_report_now` | Gửi thử báo cáo ngày |

Tên hiển thị là tiếng Việt, còn entity_id sinh theo tiếng Anh. Kiểm tra entity_id thực tế ở Settings → Entities.

Dùng với **Energy dashboard**: trong mục Grid consumption, chọn "Use an entity with current price" rồi chọn `sensor.…_current_price`.

### Card Lovelace mẫu

```yaml
type: entities
title: Điện nhà
entities:
  - type: section
    label: Hôm nay
  - entity: sensor.dien_nha_energy_today
    name: Điện hôm nay
  - entity: sensor.dien_nha_cost_today
    name: Tiền hôm nay
  - type: section
    label: Hôm qua
  - entity: sensor.dien_nha_energy_yesterday
    name: Điện hôm qua
  - entity: sensor.dien_nha_cost_yesterday
    name: Tiền hôm qua
  - type: section
    label: Kỳ này
  - entity: sensor.dien_nha_period_energy
    name: Điện kỳ này
  - entity: sensor.dien_nha_period_cost
    name: Tiền kỳ này
  - entity: sensor.dien_nha_current_tier
    name: Bậc hiện tại
  - entity: sensor.dien_nha_current_price
    name: Đơn giá (có VAT)
  - entity: sensor.dien_nha_projected_period_cost
    name: Dự tính cả kỳ
  - type: section
    label: Năm
  - entity: sensor.dien_nha_year_energy
    name: Điện năm nay
  - entity: sensor.dien_nha_year_cost
    name: Tiền năm nay
  - entity: sensor.dien_nha_last_year_energy
    name: Điện năm trước
  - entity: sensor.dien_nha_last_year_cost
    name: Tiền năm trước
```

Biểu đồ theo ngày, tháng, năm: dùng card `statistics-graph`, chọn `stat_types: [change]`, `period: day`, `month` hoặc `year`, với entity `sensor.…_period_energy` hoặc `sensor.…_period_cost`.

## Dịch vụ (gọi trên bất kỳ sensor nào của integration)

| Dịch vụ | Dùng để |
|---|---|
| `evn_tiered.set_period_energy` | Đặt số kWh đã dùng trong kỳ, ví dụ cho khớp với công tơ EVN |
| `evn_tiered.set_day_energy` | (từ 1.3.0) Sửa điện năng một ngày, tính lại lũy kế và tiền điện trong kỳ, có chế độ xem trước |
| `evn_tiered.reset_period` | Chốt kỳ ngay và đếm lại từ 0 |
| `evn_tiered.import_legacy_csv` | Nhập CSV Energy Monitor cũ (mặc định đọc từ `/config/energy_monitor/history`). Thư mục phải nằm trong `allowlist_external_dirs` hoặc thư mục media, xem mục bên dưới |
| `evn_tiered.export_csv` | Tạo link tải CSV; tham số `telegram: true` để gửi file qua Telegram |
| `evn_tiered.send_report` | Gửi ngay một loại báo cáo: `daily`, `period` hoặc `year` |
| `evn_tiered.get_history` | (từ 1.2.0) Trả số liệu cho automation / script: tóm tắt, từng ngày của một kỳ hoặc từng kỳ của một năm |

### Hiệu chỉnh điện năng theo ngày (`set_day_energy`)

Trong **Tools → Actions**, chọn **EVN Tiered Electricity Cost → Set day energy** (Hiệu chỉnh điện năng theo ngày). Chọn một sensor của đúng tài khoản điện, chẳng hạn `sensor.dien_nha_period_cost`. Chọn ngày và nhập **tổng kWh đúng của ngày đó** với tối đa 3 chữ số thập phân. Nếu sửa hôm nay, nhập số đã dùng từ 0 giờ đến hiện tại. Công tơ nguồn vẫn tiếp tục đếm từ chỉ số gần nhất.

Bật **Chỉ xem trước** để xem kết quả. Tắt tùy chọn này rồi chạy lại để lưu. Ví dụ YAML trong Actions cho một ngày có mức tiêu thụ 9,14 kWh

```yaml
action: evn_tiered.set_day_energy
target:
  entity_id: sensor.dien_nha_period_cost
data:
  date: "2026-12-11"
  energy: 9.14
  preview: true
```

- `preview` mặc định là `false` (lưu). Phản hồi theo từng entity gồm `ngay`, `kwh_cu`, `kwh_moi`, `ky_bat_dau`, `ky_kwh`, `ky_tien` (có VAT), `bac` và `xem_truoc`. Trong script có thể dùng `response_variable` như với `get_history`.
- Mỗi lần sửa một ngày. Dịch vụ áp dụng chênh lệch vào tổng kỳ và lũy kế từ ngày đó, giữ kWh các ngày khác và ghi chú cũ. Ngày thiếu bản ghi được coi là 0 kWh khi nhập bù. Nếu kỳ đã bao gồm phần điện của ngày thiếu, hãy kiểm tra tổng khi xem trước để tránh cộng trùng.
- Kỳ đang chạy dùng giá và VAT hiện tại. Kỳ đã chốt dùng giá và VAT lúc chốt. Dịch vụ từ chối ngày tương lai, kỳ không xác định, giá cũ không thể xác minh hoặc lũy kế mâu thuẫn. Nên sao lưu trước khi sửa lịch sử.
- Kiểm tra bằng `evn_tiered.get_history` với `kind: days` hoặc xuất lại CSV. Dịch vụ chỉ sửa dữ liệu của EVN Tiered. Thống kê dài hạn đã ghi trong Home Assistant và lịch sử sensor nguồn vẫn giữ nguyên.

### Lấy số liệu trong automation (`get_history`)

```yaml
- action: evn_tiered.get_history
  target:
    entity_id: sensor.dien_nha_period_cost   # sensor bất kỳ của integration
  data:
    kind: days        # summary (mặc định) | days | periods
    # year: 2026      # days: cùng month để chọn kỳ bắt đầu trong tháng đó; periods: năm cần xem
    # month: 10
  response_variable: evn
- variables:
    so: "{{ evn['sensor.dien_nha_period_cost'] }}"
```

Mọi lần gọi đều có `hom_nay`, `hom_qua`, `ky` (kỳ này), `du_tinh`, `vat_phan_tram`, `bang_gia`. Tiền `tien` đã có VAT, `tien_chua_vat` thì chưa.

- `kind: days` thêm `ngay`: danh sách `{ngay, kwh, tien, tien_chua_vat, luy_ke_kwh, luy_ke_tien, bac, ghi_chu, hom_nay}`, cùng `ky_chon` (tổng của kỳ được chọn), `so_ngay_ky`, `so_ngay_thieu` (ngày không có dữ liệu). Kỳ đã chốt giữ đúng số tiền lúc chốt.
- `kind: periods` thêm `ky`: danh sách `{ky, bat_dau, ket_thuc, kwh, bac, tien, tien_chua_vat, so_ngay, dang_chay, nhap_tu_csv}`, cùng `nam` và `nam_truoc` (tổng năm).

Thiết bị của integration ghi phiên bản (`sw_version`), automation có thể kiểm tra `device_attr(device_id('sensor.dien_nha_period_cost'), 'sw_version')` trước khi gọi.

## Chuyển từ Energy Monitor cũ (`packages/energy.yaml`)

1. Cài integration và cấu hình kênh gửi. Chọn cùng sensor nguồn với bộ cũ, ví dụ `sensor.smart_energy_monitor_energy`.
2. Cho phép HA đọc thư mục CSV cũ. Vì lý do bảo mật, dịch vụ chỉ đọc thư mục HA cho phép; mặc định chỉ có `/config/www` và thư mục media (`/media`), nên `/config/energy_monitor/history` sẽ bị từ chối. Chọn một trong hai cách:
   - **Cách A: chép file vào thư mục media.** Chép `energy_daily_*.csv` và `energy_monthly.csv` vào `/media/energy_monitor/` (dùng add-on Samba hoặc File editor), rồi ở bước 3 dùng `folder: /media/energy_monitor`. Không cần khởi động lại HA.
   - **Cách B: thêm thư mục vào `allowlist_external_dirs`.** Thêm vào `configuration.yaml` rồi khởi động lại HA:
     ```yaml
     homeassistant:
       allowlist_external_dirs:
         - /config/energy_monitor/history
     ```
   Nếu thư mục không được phép, dịch vụ báo lỗi và không đọc file nào.
3. Vào Developer tools → Actions, chạy:
   ```yaml
   action: evn_tiered.import_legacy_csv
   target:
     entity_id: sensor.dien_nha_period_cost
   data:
     folder: /config/energy_monitor/history   # hoặc /media/energy_monitor nếu dùng cách A
     today_entity: sensor.dien_ngay
   ```
   Các tháng cũ giữ đúng số tiền đã chốt. Kỳ hiện tại được tính lại theo biểu giá mới. Số điện hôm nay lấy từ `sensor.dien_ngay`. Chạy lại lệnh này không bị nhân đôi số liệu.
4. Kiểm tra số liệu. Nếu đúng thì xóa `packages/energy.yaml`, `custom_templates/evn.jinja` và `energy_monitor/` (và `/media/energy_monitor/` nếu dùng cách A). Nếu dùng cách B, **xóa luôn dòng `allowlist_external_dirs` vừa thêm**, vì HA báo lỗi cấu hình khi thư mục trong danh sách không còn tồn tại. Sau đó khởi động lại HA.

## Lưu trữ

- Số đếm và lịch sử từng ngày, từng kỳ nằm ở `/config/.storage/evn_tiered.<entry_id>`. File này có trong bản sao lưu HA và không bị xóa khi recorder dọn dữ liệu cũ.
- Biểu đồ dùng long-term statistics của HA.
- File CSV gửi qua Telegram được ghi vào thư mục media, ví dụ `/media/evn_tiered/`.

## Giới hạn

Integration không tự chia hạn mức bậc theo số ngày khi kỳ hóa đơn lệch tháng, và không chia giá theo ngày khi EVN đổi giá giữa kỳ. Số tiền chỉ để tham khảo; số thực trả theo hóa đơn EVN.

## Giấy phép

MIT. Xem file [LICENSE](LICENSE).
