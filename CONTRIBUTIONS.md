# Phân công & Đóng góp thành viên — Nhóm 30 (MI4364)

| MSSV | Họ và tên | Vai trò | Công việc phụ trách | Mức độ hoàn thành |
|---|---|---|---|---|
| 20237312 | Nguyễn Đăng Đức | Nhóm trưởng | Dựng khung dự án & `scripts/build.sh`; cài đặt & kiểm thử Bài chung A1 (`src/a1_dotproduct/`, `test_a1`, `test_a1_cli.py`); rà soát tài liệu release, merge PR & gắn tag các phiên bản (`v0.1.0`..`v1.1.0`); biên soạn & hoàn thiện báo cáo cuối kì | 100% |
| 20237288 | Võ Hoàng An | Core A2 & OpenMP | Tích hợp thư viện băm `Cra3z/hashlib 1.1.2` (MIT); cài đặt Bài riêng A2 tuần tự và song song OpenMP (`static`/`dynamic`/`guided`, `atomic` early-exit, `--timeout`, `--trace`); vá 4 lỗi cạnh biên (UTF-8 64B, đọc dòng 1 MiB, CR cuối file, timeout `nan`); review chéo mã nguồn | 100% |
| 20237354 | Đoàn Danh Long | Data, QA & Benchmark | Script sinh dữ liệu `scripts/gen_data.py`; bộ đo benchmark 23 cột & công cụ tổng hợp/vẽ (`run_bench.py`, `summarize.py`, `plot_svg.py`, `plot_bench.py`, `plot_trace.py`); bộ đo mở rộng & demo (`extra_bench.sh`, `bench_p12.sh`, `check_p12.sh`, `bench_extra.py`, `exp_malloc.cpp`, `demo.sh`, `data/sample/mid_100.txt`); viết test cạnh biên QA (`test_a2.py`, `test_bench.py`); chạy đo thực nghiệm trên WSL2 và khóa manifest SHA-256 | 100% |
