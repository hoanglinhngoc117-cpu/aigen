# Minh Quang Data Analytics Agent — DA301 Đề 01 (Chẩn đoán Biên Lợi nhuận Bán lẻ Công nghệ)

## 1. Kiến trúc Hệ thống (Task 1)

```text
Du_lieu/De_01 (9 CSV + schema_mapping.json)
      │
      ▼  [CHỐT KIỂM TRA 1: Schema — Thiếu 1 trong 12 cột bắt buộc => DỪNG & bảo toàn kết quả cũ]
┌─────────────────────────────────────────────────────────────────────────┐
│ Skill 1 (skill_1_data_prep.py): Chuẩn hóa, Khử trùng, Cách ly & Nối bảng │
└─────────────────────────────────────────────────────────────────────────┘
      │  [CHỐT KIỂM TRA 2: raw_rows == clean + quarantine + duplicates;
      │   nếu trùng mã nhưng khác nội dung => DỪNG HITL chờ con người duyệt]
      │  [CHỐT KIỂM TRA 3: Tổng hợp events 1 dòng/record_id; chống fan-out]
      ├──► Skill 2 (skill_2_eda.py): 8 chỉ số COMPLETED (ddof=1), Spearman/Pearson, Ngoại lai & 4 Biểu đồ
      ├──► Skill 3 (skill_3_kpi.py): 5 KPI chung + KPI riêng Bảo hành & Hàm kiểm tra độc lập (csv+Decimal)
      └──► Skill 4 (skill_4_diagnostic.py): So sánh Q3 vs Q4/2025, Phân rã ΔGP 4 chiều & Tỷ lệ Bảo hành
      │
      ▼
outputs/ (clean.csv, quarantine.csv, duplicates.csv, charts/*.png, test_report.md, executive_diagnostic_report.md)
      +
web/ (AI Agent Web tương tác trực tiếp — triển khai 1-click lên Vercel, xử lý live 48.480+ dòng)
```

## 2. Cấu trúc Thư mục Dự án

- `config/` — `DATA_DICTIONARY.md` & `schema_mapping.json`
- `skills/` — 4 module Python độc lập (`skill_1_data_prep.py`, `skill_2_eda.py`, `skill_3_kpi.py`, `skill_4_diagnostic.py`)
- `agent_orchestrator.py` — Điều phối toàn bộ pipeline 4 Skills + sinh báo cáo & nhật ký
- `tests/run_all_tests.py` — Bộ 08 kịch bản kiểm thử tự động (xuất `outputs/test_report.md` & `outputs/execution_logs.txt`)
- `web/` — Giao diện Web AI Agent hoàn chỉnh (`index.html`, `styles.css`, `app.js`, `vercel.json`), chạy live 100% không cần backend server trung gian (vượt giới hạn payload 4.5MB của Vercel Serverless!)
- `outputs/` — Toàn bộ dữ liệu sạch, cách ly, bản lặp, biểu đồ 200 DPI, báo cáo & nhật ký (tuyệt đối giữ nguyên dữ liệu gốc).

## 3. Hướng dẫn Chạy Local (Python + Web Agent)

1. Đặt toàn bộ 9 tệp CSV của Đề 01 vào thư mục `c:\Users\Admin\Downloads\BTTH_DA301\Du_lieu\De_01\` (và copy bản sao vào `web/data/` nếu muốn nút *"Nạp sẵn bộ dữ liệu Đề 01"* hoạt động trực tuyến trên Vercel).
2. Cài thư viện Python (nếu cần):
   ```bash
   pip install -r requirements.txt
   ```
3. Chạy toàn bộ AI Agent (48.480 dòng + 72.202 events):
   ```bash
   python agent_orchestrator.py
   ```
4. Chạy bộ 08 Test Cases tự động & xuất `outputs/test_report.md`:
   ```bash
   python tests/run_all_tests.py
   ```
5. Mở Web AI Agent tại máy cục bộ:
   ```bash
   python -m http.server 8080 --directory web
   ```
   Sau đó truy cập `http://localhost:8080`.

## 4. Hướng dẫn Triển khai Trực tuyến lên Vercel (30 giây — Miễn phí)

1. Copy 9 tệp CSV Đề 01 + `schema_mapping.json` vào thư mục `web/data/`.
2. Đưa thư mục `web/` lên GitHub (hoặc mở trang [vercel.com/new](https://vercel.com/new)).
3. Chọn **Import Project** → Thiết lập **Root Directory = `web`**, **Framework Preset = `Other`**, **Build Command = (để trống)**, **Output Directory = `.`** → Nhấn **Deploy**.
4. Nhận URL công khai dạng `https://minh-quang-da301-de01-agent.vercel.app`. Giảng viên truy cập URL có thể:
   - Nhấn **"📂 Nạp sẵn bộ dữ liệu Đề 01"** HOẶC kéo thả tệp CSV tùy ý từ máy cá nhân.
   - Nhấn **"▶ Chạy AI Agent"** để xem trực tiếp 3 Chốt kiểm tra, Live Logs, Dashboard KPI/EDA/Q3-Q4, 5 biểu đồ tương tác.
   - Nhấn **"🔁 Thử nạp replay_batch (2 lần)"**, **"🛑 Test thiếu cột bắt buộc"** và **"🧪 Chạy ngay 8 Test Cases"**.
   - Tải trực tiếp `clean.csv`, `quarantine.csv`, `duplicates.csv`, `bao_cao_chan_doan_minh_quang.md` và `execution_logs.txt`.
