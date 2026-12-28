# CHANGELOG

## [1.1.0] — Bộ đo mở rộng `p=1..nproc`, kiểm chứng giả thuyết và demo
- **Bộ đo & kiểm chứng:** thêm `scripts/bench_p12.sh` (tự lấy `nproc`, fallback `plot_svg.py` nếu thiếu `matplotlib`), `scripts/check_p12.sh`, `scripts/bench_extra.py` (`io`, `malloc`, `ht`, `hw`, `skew`) và `scripts/exp_malloc.cpp`.
- **Demo & dữ liệu mẫu:** thêm `scripts/demo.sh` và `data/sample/mid_100.txt` (100 từ).
- **Tương thích CLI:** `scripts/run_bench.py` thêm alias `--repeats`; `scripts/extra_bench.sh` dùng `MAX_P=${MAX_P:-$(nproc)}`.
- **Hoàn thiện tài liệu nộp:** loại bỏ các tệp nháp không còn dùng, đồng bộ `README.md`, `CONTRIBUTIONS.md`, `AI_USAGE.md`, `DEVELOPMENT_LOG.md` khớp với kho mã nguồn và dữ liệu đo thực tế.

## [1.0.1] — Vá kỹ thuật sau phát hành & đo xen kẽ
- **A2:** `struct alignas(64) Trace` tránh false sharing; từ chối `--trace` đã tồn tại ngay trước khi quét (`tests/test_a2.py` 9/9 PASS).
- **Runner & tổng hợp:** `scripts/run_bench.py` chạy xen kẽ các cấu hình theo từng lượt; thêm `scripts/summarize.py` và `scripts/plot_svg.py`.
- **Kết quả đo:** chạy lại đợt đo xen kẽ và thí nghiệm bổ sung trên WSL2 tại `results/2026-12-27/`, cập nhật `TEST_REPORT.md` và `results/ENV.md`; `.gitignore` thêm `.venv/`.

## [1.0.0] — Phát hành chính thức
- Mở rộng `tests/test_a2.py` bắt 4 lỗi biên thật và vá trong `src/a2_dict/main.cpp` (`const unsigned char*`, `read_line()` 1 MiB, xử lý CR cuối file, `parse_timeout`).
- Đồng bộ kiểm tra dòng 1 MiB trong `scripts/run_bench.py`; đo thực nghiệm trên WSL2, lưu `results/ENV.md`, `results/*.csv`, `results/run_manifest.sha256` và `TEST_REPORT.md`.

## [0.3.0] — Song song hóa A2 & Bộ đo benchmark
- Song song hóa A2 bằng OpenMP (`schedule(runtime)`, `atomic` early-exit, `critical`, `--timeout`, `--trace`).
- Bổ sung `scripts/run_bench.py` (CSV 23 cột), `plot_bench.py`, `plot_trace.py`, `tests/test_bench.py`, `tests/test_plot_bench.py`.

## [0.2.0] — Tích hợp thư viện băm & A2 tuần tự
- Nhúng `Cra3z/hashlib 1.1.2` (MIT); cài đặt A2 `seq`, cập nhật `scripts/build.sh` và `tests/test_a2.py`.

## [0.1.0] — Khởi tạo dự án, Bài chung A1 & sinh dữ liệu A2
- Dựng khung repo, tài liệu kiến trúc, `scripts/build.sh`, cài đặt & kiểm thử A1 (`src/a1_dotproduct/`, `tests/test_a1.cpp`, `tests/test_a1_cli.py`).
- Thêm `scripts/gen_data.py`.
