# NCO-using2ram: Bộ tạo sóng sin dùng SRAM, từ RTL tới GDSII trên SkyWater sky130

[English](README.md) | **Tiếng Việt**

Dự án hiện thực vật lý (physical implementation) một bộ tạo sóng sin nhỏ theo kiểu NCO (numerically controlled oscillator). Thiết kế dùng hai macro SRAM OpenRAM làm bảng tra sóng sin. Toàn bộ flow từ netlist tới GDSII được chạy bằng **OpenLane 2 / OpenROAD** trên PDK **SkyWater sky130A**.

Lần chạy cuối đạt timing ở **192 MHz (5.2 ns)** tại mọi corner được phân tích, với **0 vi phạm setup/hold, 0 lỗi DRC của router, 0 vi phạm antenna và LVS sạch**.

<!-- Thêm ảnh chụp layout cuối ở đây, ví dụ:
![Layout cuối](docs/layout.png)
-->

---

## Mục lục

- [Tổng quan thiết kế](#tổng-quan-thiết-kế)
- [Giao tiếp (interface)](#giao-tiếp-interface)
- [Flow hiện thực](#flow-hiện-thực)
- [Cấu hình chính](#cấu-hình-chính)
- [Kết quả](#kết-quả)
- [Quá trình lặp thiết kế](#quá-trình-lặp-thiết-kế)
- [Hạn chế đã biết và hướng cải thiện](#hạn-chế-đã-biết-và-hướng-cải-thiện)
- [Cách chạy](#cách-chạy)
- [Cấu trúc repo](#cấu-trúc-repo)

---

## Tổng quan thiết kế

```mermaid
flowchart LR
    CLK[clk] --> CNT["Bộ đếm pha 9 bit<br/>tcout"]
    CNT -- "tcout[7:0] (địa chỉ đọc)" --> RAM0["mem_i0<br/>ram_256x16"]
    CNT -- "tcout[7:0] (địa chỉ đọc)" --> RAM1["mem_i1<br/>ram_256x16"]
    RAM0 -- dout1 --> MUX{"tcout[8]"}
    RAM1 -- dout1 --> MUX
    MUX --> REG["sine_out[15:0]<br/>(qua thanh ghi)"]
```

- **Bộ đếm pha 9 bit** (`tcout`) tăng 1 sau mỗi chu kỳ clock.
- Hai **SRAM hai cổng OpenRAM 256×16** (`mem_i0`, `mem_i1`) cùng lưu một **bảng sin 512 mẫu, mỗi mẫu 16 bit**.
  - Cổng 1 (đọc): địa chỉ là `tcout[7:0]`.
  - Cổng 0 (ghi): nạp bảng sin qua `addr0x`, `din0x` và `csb0x`.
- `tcout[8]` chọn RAM nào đưa dữ liệu ra. Một chu kỳ sóng đi hết 256 ô của `mem_i0`, rồi hết 256 ô của `mem_i1`.
- Ngõ ra: `sine_out[15:0]`, đi qua thanh ghi.

Vì bước pha cố định là +1, tần số ra là `f_out = f_clk / 512`, khoảng 375 kHz ở 192 MHz.

## Giao tiếp (interface)

| Port | Hướng | Độ rộng | Mô tả |
|---|---|---|---|
| `clk` | vào | 1 | Clock hệ thống (mục tiêu 192 MHz) |
| `rst` | vào | 1 | Reset |
| `csb00`, `csb01` | vào | 1 | Chip select cổng ghi của `mem_i0` / `mem_i1` (tích cực mức thấp) |
| `addr00`, `addr01` | vào | 8 | Địa chỉ ghi của `mem_i0` / `mem_i1` |
| `din00`, `din01` | vào | 16 | Dữ liệu ghi (các mẫu sin) |
| `sine_out` | ra | 16 | Mẫu sin ngõ ra |

## Flow hiện thực

| Hạng mục | Giá trị |
|---|---|
| Flow | OpenLane 2 (v2.3.3), OpenROAD, Yosys, Netgen |
| PDK | SkyWater `sky130A` |
| Thư viện cell chuẩn | `sky130_fd_sc_hd` |
| Macro | 2 × OpenRAM `ram_256x16` (GDS, LEF, Liberty TT 1.8 V 25 °C) |

Các bước: lint → tổng hợp (synthesis) → floorplan → đặt macro thủ công → chèn tap/endcap → tạo lưới nguồn (PDN) → global/detailed placement → CTS → sửa timing → global/detailed routing (kèm sửa antenna) → STA sau routing → LVS → GDSII.

## Cấu hình chính

Lấy từ [`counter.json`](counter.json):

| Tham số | Giá trị | Ghi chú |
|---|---|---|
| `CLOCK_PERIOD` | 5.2 ns | ≈ 192 MHz |
| `DIE_AREA` | 0 0 550 750 µm | Kích thước cố định (`FP_SIZING: absolute`) |
| `MACRO_PLACEMENT` | `mem_i0` tại (50, 50) N, `mem_i1` tại (50, 400) N | Macro đặt sát biên trái, chừa vùng giữa core cho cell chuẩn |
| `PDN_MACRO_CONNECTIONS` | `mem_i.* vccd1 vssd1 vccd1 vssd1` | Nối cả hai SRAM vào lưới nguồn của core |
| `STA_CORNERS` | `min/nom/max_ss_100C_1v60` | Các corner chậm để kiểm tra setup, cùng corner mặc định `nom_tt_025C_1v80` |
| `GRT_ANTENNA_ITERS` / `GRT_ANTENNA_MARGIN` | 10 / 15 | Sửa antenna trong bước global routing |
| `RUN_HEURISTIC_DIODE_INSERTION` | true | Chèn diode để xử lý antenna |

Ràng buộc timing nằm trong [`counter.sdc`](counter.sdc): propagated clock, input/output delay bằng 50% chu kỳ clock, max transition 0.75 ns, max capacitance 0.2 pF, max fanout 10.

## Kết quả

Lần chạy cuối: `runs/RUN_2025-03-04_18-59-06` (bản 2 RAM). Số liệu lấy từ `final/metrics.json`.

### Diện tích

| Chỉ số | Giá trị |
|---|---|
| Diện tích die / core | 412,500 µm² / 391,196 µm² |
| Số instance | 2,060 (2,058 cell chuẩn + 2 macro) |
| Diện tích macro | 247,031 µm² |
| Diện tích cell chuẩn | 4,422 µm² |
| Utilization (tính cả macro) | 64.3 % |
| Cell tap / filler | 1,530 / 10,188 |

### Timing (sau routing, clock 5.2 ns)

| Corner | Setup slack tệ nhất (ns) | Hold slack tệ nhất (ns) |
|---|---|---|
| nom_tt_025C_1v80 | +1.396 | +0.453 |
| nom_ss_100C_1v60 | +0.123 | +0.920 |
| min_ss_100C_1v60 | +0.210 | +0.914 |
| max_ss_100C_1v60 | **+0.068** | +0.924 |

WNS/TNS của setup và hold đều bằng **0** ở mọi corner, không có path nào vi phạm.

### Cây clock

| Chỉ số | Giá trị |
|---|---|
| Số clock sink | 29 |
| Số buffer CTS chèn thêm | 5 |
| Skew tệ nhất (setup / hold) | −0.28 ns / −0.25 ns |

### Routing và kiểm tra

| Kiểm tra | Kết quả |
|---|---|
| DRC của router (OpenROAD detailed router) | 74 → 20 → 19 → **0** sau 4 vòng lặp |
| Tổng chiều dài dây / số via | 31,235 µm / 1,900 |
| Antenna | **0** net vi phạm, **0** pin vi phạm |
| LVS (Netgen) | **Sạch** (0 khác biệt về device / net) |
| Lỗi flow | 0 |

## Quá trình lặp thiết kế

Dự án trải qua 14 lần chạy flow, từ 26/02 tới 04/03/2025:

1. **Bản 1 RAM** (`RUN_2025-02-26_06-21-21`): một SRAM 256×16, die 560 × 370 µm, 969 instance. Timing sạch ở cả 9 corner (ss/tt/ff).
2. **Mở rộng lên 2 RAM**: die tăng lên 550 × 750 µm để chứa SRAM thứ hai và bảng 512 mẫu.
3. **Lỗi PDN**: lần chạy `RUN_2025-03-04_15-08-23` dừng ở bước tạo lưới nguồn với lỗi `[PDN-0235] Design has unplaced macros`, vì hai macro mới chưa có vị trí.
4. **Cách sửa**: thêm cấu hình đặt macro thủ công và nối macro vào lưới nguồn, rồi chạy lại.
5. **Lần chạy cuối** (`RUN_2025-03-04_18-59-06`): flow chạy hết, timing, DRC của router, antenna và LVS đều sạch.

## Hạn chế đã biết và hướng cải thiện

| Vấn đề | Hiện trạng | Hướng sửa |
|---|---|---|
| Tên port trong SDC | `counter.sdc` ràng buộc `addr0`, `din0`, `csb0`, nhưng port thật ở top là `addr00/addr01`, `din00/din01`, `csb00/csb01`. STA cảnh báo `STA-0366 port not found`, nên các input này chưa được ràng buộc. | Ràng buộc `[all_inputs]` trừ `clk`, hoặc sửa đúng tên port, rồi chạy lại STA. |
| DRC signoff | DRC của Magic và KLayout đang tắt. Mới chỉ kiểm tra DRC của router. | Bật `RUN_MAGIC_DRC` / `RUN_KLAYOUT_DRC`. |
| Vi phạm điện (DRV) | Còn 88 vi phạm max-slew, 8 max-fanout và 1 max-cap. | Giảm max fanout, chèn buffer / tăng số vòng repair design. |
| IR drop | Báo cáo IR chưa hợp lệ vì chưa khai báo `VSRC_LOC_FILES` (vị trí nguồn cấp). | Khai báo vị trí nguồn rồi chạy lại phân tích IR tĩnh. |
| Biên setup | Chỉ dư +0.068 ns ở `max_ss_100C_1v60`. | Vẫn đạt ở 192 MHz. Có thể tối ưu placement và sizing để có thêm margin. |
| Điều khiển tần số | Bước pha cố định là +1. | Thêm bộ tích luỹ pha với tuning word: `f_out = f_clk × FTW / 2^N`. |

## Cách chạy

Cần cài [OpenLane 2](https://openlane2.readthedocs.io) và PDK sky130.

```bash
git clone https://github.com/nddocx/NCO-using2ram.git
cd NCO-using2ram
openlane --dockerized counter.json
```

Mở kết quả bằng KLayout:

```bash
openlane --dockerized --last-run --flow OpenInKLayout counter.json
```

## Cấu trúc repo

```
.
├── counter.v              # RTL top (bộ đếm pha + 2 instance SRAM)
├── counter.json           # Cấu hình OpenLane 2
├── counter.sdc            # Ràng buộc timing
├── mem_file.dat           # File dữ liệu bộ nhớ
├── ram_256x16/            # Macro OpenRAM: GDS, LEF, Liberty, model Verilog
└── runs/                  # Thư mục các lần chạy OpenLane (lần cuối: RUN_2025-03-04_18-59-06)
```

## Tác giả

**Duong Nguyen**: Kỹ sư Physical Design / IC Layout
