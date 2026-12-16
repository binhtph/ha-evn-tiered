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
- Mỗi ngày lưu sản lượng, tiền và VAT. Mỗi kỳ đã chốt còn lưu bảng giá để giữ nguyên chi phí khi bạn đổi giá.
- Hiệu chỉnh số kWh theo ngày hoặc tổng kỳ. Từ v1.3.1, CSV ngày có ghi chú cho mỗi lần thay đổi.
- Gửi báo cáo qua Telegram và app điện thoại: tổng kết ngày, kỳ, năm; báo khi lên bậc; báo khi mất số liệu. Bật tắt từng loại tin và từng kênh bằng công tắc. Nội dung tin sửa được.
- Xuất CSV theo hai cách: link tải trên web, hoặc gửi file qua Telegram.
- Nhập được dữ liệu CSV của bộ "Energy Monitor" cũ.

[Tra cứu 7 action](#hướng-dẫn-7-action) · [Hiệu chỉnh điện theo ngày](#set_day_energy) · [Script và automation mẫu](#script-và-automation)

## Cài đặt

**HACS:** bấm nút **Mở trong HACS** ở đầu trang (hoặc HACS → ⋮ → Custom repositories → dán link repo, chọn loại *Integration*) → Download → khởi động lại Home Assistant. Khi repo đã có trong kho mặc định của HACS, chỉ cần tìm tên integration trong HACS.

**Thủ công:** chép thư mục `custom_components/evn_tiered` vào `/config/custom_components/` → khởi động lại Home Assistant.

Sau khi khởi động lại: **Settings → Devices & services → Add integration → "EVN Tiered Electricity Cost"**. Đặt tên (ví dụ "Điện nhà"), chọn sensor energy và ngày bắt đầu kỳ.

## Khi công tơ gửi số cũ hoặc nhảy số (v1.3.2)

EVN Tiered theo dõi riêng từng sensor sau khi quy đổi về kWh. Khi mất kết nối, khởi động lại hoặc gặp giá trị âm, vô hạn hay không phải số, integration giữ chỉ số hợp lệ gần nhất.

- **Lùi nhẹ hoặc trả lại số cũ.** Với chuỗi `4120.83 → unavailable → 4120.82 → 4120.84`, chỉ cộng 0,01 kWh. Số lùi không hạ mốc đã ghi. Các mức giảm đến 0,01 kWh về một giá trị dương được bỏ qua.
- **Đặt lại công tơ.** Cần hai chỉ số thấp liên tiếp, chỉ số sau lớn hơn chỉ số trước. Ví dụ `4120 → 0 → 0.02` chỉ cộng 0,02 kWh. Với công tơ từ 10 kWh trở lên, cả hai số phải ở mức tối đa 10% mốc cũ. Với mốc nhỏ hơn, giới hạn là 1 kWh và tối đa một nửa mốc cũ. Số lùi bên ngoài khoảng này bị bỏ qua cho đến khi công tơ trở về mốc cũ hoặc có tín hiệu reset hợp lệ.
- **Tăng từ 1.000 kWh trong một lần đọc.** Chờ thêm một số cao hơn với mức tăng dưới 1.000 kWh để xác nhận. Nếu chỉ có một mẫu lỗi rồi số đo về bình thường, phần tăng được tính từ mốc hợp lệ trước đó. Các mức tăng nhỏ hơn 1.000 kWh từ mốc đã xác nhận vẫn được cộng bình thường.

Mẫu đang chờ được lưu qua lần tải lại integration. Đọc lại cùng một giá trị không xác nhận thay đổi. Phần điện chờ xác nhận được ghi vào ngày nhận mẫu xác nhận. Nếu thay công tơ bằng thiết bị có chỉ số ban đầu cao, hãy kiểm tra mốc đo và số liệu kỳ. Bộ lọc không sửa hồi tố các ngày cũ. Dùng [hiệu chỉnh theo ngày](#set_day_energy) nếu cần.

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

## Hướng dẫn 7 action

Trong Home Assistant, mở **Settings → Tools → Actions** (ở một số phiên bản là **Developer Tools → Actions**). Tìm `evn_tiered` trong **UI mode** hoặc chọn **YAML mode** và dán một ví dụ bên dưới. Bấm **Perform action** để chạy. Xem [hướng dẫn Actions của Home Assistant](https://www.home-assistant.io/docs/tools/dev-tools/#performing-an-action-in-yaml-mode).

**Chọn đúng thiết bị.** Mỗi lần chỉ chọn **một sensor do EVN Tiered tạo** cho thiết bị cần thao tác. Thay `sensor.dien_nha_period_cost` trong ví dụ bằng ID thực tế ở **Settings → Devices & services → Entities**. Sensor nguồn đo điện chỉ cung cấp chỉ số đầu vào. Chọn nhiều sensor của cùng thiết bị có thể khiến thao tác chạy nhiều lần.

| Bạn muốn làm gì? | Action và ví dụ | Phản hồi trong script |
|---|---|---|
| Xem tổng, từng ngày hoặc từng kỳ | [`evn_tiered.get_history`](#get_history) | Bắt buộc |
| Sửa một ngày bị nhảy số hoặc nhập bù | [`evn_tiered.set_day_energy`](#set_day_energy) | Tùy chọn |
| Đặt lại tổng kWh đã dùng từ đầu kỳ | [`evn_tiered.set_period_energy`](#set_period_energy) | Không có |
| Chốt kỳ ngay và bắt đầu đếm từ 0 | [`evn_tiered.reset_period`](#reset_period) | Không có |
| Tải CSV hoặc gửi file qua Telegram | [`evn_tiered.export_csv`](#export_csv) | Tùy chọn |
| Gửi báo cáo ngày, kỳ hoặc năm | [`evn_tiered.send_report`](#send_report) | Không có |
| Chuyển lịch sử từ Energy Monitor cũ | [`evn_tiered.import_legacy_csv`](#import_legacy_csv) | Tùy chọn |

Lần đầu sử dụng, hãy thử `get_history` để kiểm tra tên thiết bị và kỳ. Trước khi sửa lịch sử, nên sao lưu Home Assistant và tải CSV để đối chiếu. Chỉ `set_day_energy` có chế độ xem trước. Các action ghi dữ liệu khác áp dụng ngay khi chạy.

### get_history

**Lấy số liệu** (từ v1.2.0). Chỉ đọc dữ liệu. Ví dụ sau trả từng ngày của kỳ đang chạy.

```yaml
action: evn_tiered.get_history
target:
  entity_id: sensor.dien_nha_period_cost
data:
  kind: days
```

Chọn một trong ba cách truy vấn bằng cách thay phần `data`.

| Giá trị `data` | Kết quả cần xem |
|---|---|
| `{kind: summary}` hoặc bỏ `data` | `hom_nay`, `hom_qua`, `ky` hiện tại và `du_tinh` |
| `{kind: days, year: 2026, month: 12}` | `ngay` và `ky_chon` của kỳ bắt đầu trong tháng 12/2026 |
| `{kind: periods, year: 2026}` | Danh sách `ky` bắt đầu trong năm 2026, tổng `nam` và `nam_truoc` |

- `year` từ 2000 đến 2100, `month` từ 1 đến 12. Với `days`, bỏ cả hai để lấy kỳ hiện tại. Khi tra kỳ cũ, nên nhập cả hai. Với `periods`, bỏ `year` để lấy năm hiện tại.
- Kỳ tính theo **ngày bắt đầu**. Nếu ngày chốt là 2, kỳ tháng 11 bao gồm 02/11 đến hết 01/12. Trường `ket_thuc` là ngày bắt đầu kỳ sau.
- Phản hồi nằm dưới ID sensor đích. `tien` đã gồm VAT, `tien_chua_vat` chưa gồm VAT. `hom_qua` có thể là `null` khi thiếu bản ghi, `du_tinh` có thể là `null` khi kỳ chưa đủ một ngày.
- Với `days`, mỗi dòng có `ngay`, `kwh`, `tien`, `tien_chua_vat`, `luy_ke_kwh`, `luy_ke_tien`, `bac`, `ghi_chu` và `hom_nay`. Xem `so_ngay_ky` và `so_ngay_thieu` để kiểm tra dữ liệu. Khi tra kỳ cũ, đọc `ky_chon` để lấy tổng kỳ đó. `ky` vẫn là kỳ đang chạy.
- Với `periods`, `ky` chuyển thành danh sách. Mỗi phần tử có `ky`, `bat_dau`, `ket_thuc`, `kwh`, `bac`, `tien`, `tien_chua_vat`, `so_ngay`, `dang_chay` và `nhap_tu_csv`.

### set_day_energy

**Hiệu chỉnh điện năng theo ngày** (từ v1.3.0). Dùng khi biết ngày nào bị sai. Ví dụ dưới đây **chỉ xem trước** kết quả nếu sửa ngày 11/12/2026 thành 9,14 kWh.

```yaml
action: evn_tiered.set_day_energy
target:
  entity_id: sensor.dien_nha_period_cost
data:
  date: "2026-12-11"
  energy: 9.14
  note: "Ước tính do sensor nhảy số"
  preview: true
```

1. Nhập `date` theo dạng `"YYYY-MM-DD"` và `energy` là **tổng kWh đúng của ngày**. Cả hai đều bắt buộc. Dùng số từ 0 trở lên, tối đa 3 chữ số thập phân, dấu chấm trong YAML. Nếu chọn hôm nay, nhập lượng điện đã dùng từ 0 giờ đến hiện tại.
2. Bật **Chỉ xem trước**. Kiểm tra `ngay`, `kwh_cu`, `kwh_moi`, `ky_bat_dau`, `ky_kwh`, `ky_tien` (có VAT), `bac` và `xem_truoc` trong phản hồi.
3. Nếu đúng, đổi thành `preview: false` rồi chạy lại để lưu. **Bỏ qua `preview` cũng sẽ lưu ngay.**
4. Nếu nhiều ngày bị lỗi, lưu từng ngày rồi xem trước ngày tiếp theo. Hai lần xem trước liên tiếp không cộng dồn. Cuối cùng chạy [`get_history`](#get_history) với `kind: days` để đối chiếu từng ngày và tổng kỳ.

**Ghi chú từ v1.3.1.** Khi lưu thay đổi, EVN Tiered tự ghi thời điểm sửa theo giờ Home Assistant và số kWh trước, sau vào cột `Ghi_chu` của CSV ngày. Trường `note` (Lý do hiệu chỉnh) là tùy chọn. Nếu dùng v1.3.0, hãy bỏ dòng `note` trong cả hai action hiệu chỉnh.

| Ngay | kWh | Ghi_chu |
|---|---:|---|
| 11/12/2026 | 9.14 | Hiệu chỉnh ngày · 4088,16 → 9,14 kWh · 16/12/2026 14:30 (Ước tính do sensor nhảy số) |

Xem `ghi_chu` trong phản hồi hoặc trong từng dòng của `get_history` với `kind: days`. Chế độ xem trước hiển thị ghi chú dự kiến. Mỗi lần thay đổi được nối vào ghi chú cũ. Chạy lại cùng giá trị đã lưu sẽ không thêm ghi chú, kể cả khi chỉ đổi lý do.

EVN Tiered tính lại lũy kế, bậc và tiền điện từ ngày sửa trong cùng kỳ. Các ngày sau giữ nguyên kWh và ghi chú. Chỉ số công tơ nguồn và thống kê dài hạn đã ghi của Home Assistant vẫn giữ nguyên.

- **Ngày thiếu bản ghi** được tính là 0 kWh trước khi nhập bù. Nếu điện ngày đó đã gộp vào ngày khác, kiểm tra kỹ tổng kỳ để tránh cộng trùng.
- **Kỳ đang chạy** dùng giá và VAT hiện tại. **Kỳ đã chốt** dùng giá và VAT đã lưu. Nếu không xác minh được giá cũ hoặc lũy kế mâu thuẫn, hãy kiểm tra lịch sử và các lần đặt lại tổng kỳ. Action cũng từ chối ngày tương lai hoặc ngày không xác định được kỳ.

### set_period_energy

**Đặt điện năng kỳ hiện tại.** Dùng khi đã đối chiếu được **tổng kWh từ đầu kỳ đến lúc chạy** với công tơ. Ví dụ đặt tổng kỳ thành 152,5 kWh.

```yaml
action: evn_tiered.set_period_energy
target:
  entity_id: sensor.dien_nha_period_cost
data:
  energy: 152.5
  note: "Đối chiếu công tơ EVN"
```

`energy` bắt buộc, từ 0 kWh trở lên. Nếu công tơ hiển thị chỉ số tích lũy, lấy chỉ số hiện tại trừ chỉ số đầu kỳ để tính giá trị cần nhập. Nếu tổng mới thấp hơn điện hôm nay, số kWh hôm nay cũng bị hạ xuống bằng tổng mới.

Từ v1.3.1, khi tổng kỳ thay đổi, dòng **hôm nay** trong CSV ngày sẽ có ghi chú **Hiệu chỉnh tổng kỳ** kèm thời điểm, tổng cũ, tổng mới và lý do `note` nếu có. Hai số trong ghi chú là kWh của cả kỳ. Ghi chú hôm nay vẫn được lưu khi khởi động lại và khi chốt ngày.

Kiểm tra `ky.kwh`, `ky.tien` và `hom_nay.kwh` bằng `get_history` ở chế độ `summary`. Các ngày đã chốt giữ nguyên nên tổng các dòng ngày có thể khác tổng kỳ. Nếu đã biết ngày sai, ưu tiên [`set_day_energy`](#set_day_energy) và tránh chỉnh cùng một sai lệch hai lần.

### reset_period

**Bắt đầu kỳ mới.** Chỉ chạy khi muốn chốt ngay kỳ hiện tại. Action lưu tổng kỳ vừa chốt rồi đưa **cả điện kỳ này và điện hôm nay về 0**. Ngày bắt đầu kỳ định kỳ trong cấu hình vẫn giữ nguyên.

> **Lưu ý**
> Không dùng để xóa một ngày lỗi hoặc thử kết nối. Mỗi lần chạy đều chốt kỳ, kể cả khi gọi lại ngay. Hãy lưu bản sao và kiểm tra đúng thiết bị trước khi chạy.

```yaml
action: evn_tiered.reset_period
target:
  entity_id: sensor.dien_nha_period_cost
```

Action không cần `data`. Kiểm tra sensor điện kỳ trước, điện kỳ này và điện hôm nay. Khi công tơ gửi số mới, bộ đếm tiếp tục cộng phần tăng từ lần đọc gần nhất.

### export_csv

**Xuất CSV.** Ví dụ tạo liên kết tải cho năm 2026 trong thông báo Home Assistant.

```yaml
action: evn_tiered.export_csv
target:
  entity_id: sensor.dien_nha_period_cost
data:
  year: 2026
  telegram: false
```

- `year` tùy chọn. Giao diện cho chọn 2020–2100. Bỏ trống để tạo liên kết cho các năm có dữ liệu ngày và năm hiện tại.
- `telegram` mặc định `false`. Đặt `true` để gửi thêm hai file qua từng kênh Telegram đang bật. Nếu bỏ `year`, Telegram gửi dữ liệu ngày của **năm hiện tại** cùng file tổng kết các kỳ.
- Mở **Thông báo** để tải file trong vòng 24 giờ. `daily_YYYY.csv` chứa từng ngày, có thể kèm ngày đang đếm. `monthly.csv` chứa **tất cả các kỳ đã chốt**, kể cả khi đã chọn một năm. Tên file tải về có thêm tiền tố tên thiết bị.
- Trong phản hồi, `links` chứa đường dẫn tải có chữ ký và `telegram_files` đếm số lượt gửi file thành công qua các kênh. Nếu yêu cầu gửi mà kết quả là 0, kiểm tra công tắc Telegram, thư mục media được phép và nhật ký Home Assistant.

### send_report

**Gửi báo cáo ngay.** Kiểm tra kênh nhận trong **Configure → Thông báo** trước khi chạy. Action gửi tin thật đến các kênh Telegram và ứng dụng điện thoại đang bật.

```yaml
action: evn_tiered.send_report
target:
  entity_id: sensor.dien_nha_period_cost
data:
  kind: daily
```

| `kind` bắt buộc | Nội dung mặc định |
|---|---|
| `daily` | Điện hôm qua, lũy kế kỳ hiện tại và dự tính nếu có |
| `period` | Kỳ vừa chốt, so sánh với kỳ trước nữa nếu có. Khi chưa chốt kỳ nào, action bỏ qua việc gửi |
| `year` | Tổng kết năm dương lịch trước |

Kiểm tra tin ở kênh nhận. Công tắc từng loại báo cáo điều khiển lịch tự động. Khi gọi thủ công, công tắc từng **kênh nhận** vẫn có hiệu lực. Nếu chưa nhận được tin, kiểm tra mẫu tin có trả nội dung và xem nhật ký gửi.

### import_legacy_csv

**Nhập CSV Energy Monitor cũ.** Dùng khi chuyển từ `packages/energy.yaml`. Sao lưu trước khi nhập. Đặt các file `energy_daily_*.csv` và `energy_monthly.csv` trong cùng thư mục mà Home Assistant có quyền đọc. File ngày dùng định dạng `DD/MM/YYYY`, file tháng dùng `MM/YYYY`.

```yaml
action: evn_tiered.import_legacy_csv
target:
  entity_id: sensor.dien_nha_period_cost
data:
  folder: /media/energy_monitor
  today_entity: sensor.dien_ngay
```

- `folder` là đường dẫn tuyệt đối **trên máy Home Assistant**, mặc định `/config/energy_monitor/history`. Có thể chép file vào thư mục media như ví dụ. Nếu gặp `folder_not_allowed` hoặc `folder_not_found`, kiểm tra quyền đọc và đường dẫn trước khi thử lại.
- `today_entity` tùy chọn. Thay bằng sensor của bộ cũ đo điện **riêng hôm nay** hoặc bỏ dòng này. EVN Tiered chỉ dùng số đo này khi lớn hơn số kWh hôm nay đang ghi nhận.
- Phản hồi `thang` đếm số tháng thêm mới, `ngay` đếm số ngày được thêm hoặc thay thế. Tháng đã có sẽ được bỏ qua. Chỉ nhập ngày trước hôm nay và chỉ thay dòng cũ nếu kWh mới **lớn hơn**. Muốn giảm số liệu bị nhảy vọt, dùng [`set_day_energy`](#set_day_energy).
- Mỗi lần nhập đều tính lại tổng kỳ đang chạy từ các dòng ngày và điện hôm nay, kể cả khi không thêm dòng nào. Việc này có thể thay đổi tổng từng đặt bằng `set_period_energy`. Đối chiếu cả `kind: days` và `kind: periods` trước khi ngừng dùng bộ cũ.

### Script và automation

Trong script hoặc automation, dùng [`response_variable`](https://www.home-assistant.io/docs/automation/action/) để nhận kết quả của `get_history`. Có thể dùng thêm với `set_day_energy`, `export_csv` và `import_legacy_csv`. Những action còn lại không trả dữ liệu. Khi chạy trực tiếp trong **Tools → Actions**, dùng các mẫu đơn ở trên.

**Script xem nhanh kỳ này.** Dán cả khối vào trình sửa YAML của một script mới. Thay ID sensor ở cả hai vị trí trong mỗi mẫu. Khi chạy, script hiện thông báo ngay trong Home Assistant.

```yaml
alias: Xem điện kỳ này
sequence:
  - action: evn_tiered.get_history
    target:
      entity_id: sensor.dien_nha_period_cost
    data:
      kind: summary
    response_variable: evn
  - action: persistent_notification.create
    data:
      title: Điện kỳ này
      message: >-
        {% set ky = evn['sensor.dien_nha_period_cost']['ky'] %}
        Kỳ {{ ky.ten }} đã dùng {{ ky.kwh }} kWh,
        bậc {{ ky.bac }}, tạm tính {{ ky.tien }} đ gồm VAT.
```

**Automation nhắc kiểm tra số liệu.** Dán vào trình sửa YAML của một automation mới. Mỗi ngày lúc 07:15, Home Assistant nhắc nếu hôm qua dùng trên 30 kWh. Chỉnh ngưỡng theo mức tiêu thụ của nhà bạn. Automation bỏ qua ngày thiếu dữ liệu và chỉ tạo thông báo, giữ nguyên các chỉ số.

```yaml
alias: Kiểm tra điện tiêu thụ bất thường
triggers:
  - trigger: time
    at: "07:15:00"
actions:
  - action: evn_tiered.get_history
    target:
      entity_id: sensor.dien_nha_period_cost
    response_variable: evn
  - variables:
      qua: "{{ evn['sensor.dien_nha_period_cost']['hom_qua'] }}"
  - condition: template
    value_template: "{{ qua is not none and qua.kwh > 30 }}"
  - action: persistent_notification.create
    data:
      title: Kiểm tra công tơ điện
      message: >-
        Ngày {{ qua.ngay }} ghi nhận {{ qua.kwh }} kWh.
        Hãy đối chiếu với công tơ trước khi hiệu chỉnh.
```

**Ba nút gọi nhanh** trên thiết bị cũng dùng được trong script qua `button.press`. Nút tải CSV tương ứng với `export_csv` khi bỏ `year`. Nút gửi CSV bật thêm `telegram: true`. Nút gửi báo cáo ngày tương ứng với `send_report` và `kind: daily`. Các nút không nhận tham số.

```yaml
action: button.press
target:
  entity_id: button.dien_nha_export_csv_download_link
```

Để kiểm tra phiên bản trước khi dùng action mới, mở **Tools → Template** và thử `{{ device_attr(device_id('sensor.dien_nha_period_cost'), 'sw_version') }}`.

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
3. Chạy [`import_legacy_csv`](#import_legacy_csv) với đúng thư mục và sensor điện hôm nay nếu có. Kiểm tra số ngày và số tháng trong phản hồi.
4. So sánh tổng kỳ và lịch sử với bộ cũ. Khi đã khớp, tắt cấu hình cũ để tránh báo cáo trùng. Giữ bản sao CSV. Nếu dùng cách B và chuyển thư mục đi, gỡ đúng đường dẫn vừa thêm khỏi `allowlist_external_dirs` rồi khởi động lại Home Assistant.

## Lưu trữ

- Số đếm và lịch sử từng ngày, từng kỳ nằm ở `/config/.storage/evn_tiered.<entry_id>`. File này có trong bản sao lưu HA và không bị xóa khi recorder dọn dữ liệu cũ.
- Biểu đồ dùng long-term statistics của HA.
- File CSV gửi qua Telegram được ghi vào thư mục media, ví dụ `/media/evn_tiered/`.

## Giới hạn

Integration không tự chia hạn mức bậc theo số ngày khi kỳ hóa đơn lệch tháng, và không chia giá theo ngày khi EVN đổi giá giữa kỳ. Số tiền chỉ để tham khảo; số thực trả theo hóa đơn EVN.

## Giấy phép

MIT. Xem file [LICENSE](LICENSE).
