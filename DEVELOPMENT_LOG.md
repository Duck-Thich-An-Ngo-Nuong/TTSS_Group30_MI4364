# DEVELOPMENT_LOG — Nhật ký quyết định kỹ thuật & kiểm chứng

## `v0.1.0` — Khung repo, Bài chung A1 và sinh dữ liệu A2
- **A1 (Đức):** Bác bỏ phương án đọc vector từ file `.txt` lớn và kiểu `float`; chốt cấp phát trong RAM bằng `std::mt19937(seed)`, kiểu `double`, ngưỡng sai số hỗn hợp `atol + rtol * |a|`, cố định luồng bằng `omp_set_dynamic(0)` kèm probe thread trước khi bấm giờ.
- **Data A2 (Long):** Xây dựng `scripts/gen_data.py` sinh từ điển tổng hợp theo `seed` cố định, chống ghi đè tệp đã có và kiểm tra chính xác số lượng hash khớp trước khi ghi.

## `v0.2.0` — Lõi băm & Bài riêng A2 tuần tự
- **Thư viện băm (An):** Bác bỏ liên kết OpenSSL `-lcrypto` để tránh lệch môi trường giữa các máy; nhúng `Cra3z/hashlib 1.1.2` (header-only, MIT) kèm `LICENSE` và `SOURCE.md`.
- Chốt định dạng đầu ra 9 dòng `key=value` và cơ chế nạp theo lô (`memory`/`stream`) sẵn sàng cho OpenMP.

## `v0.3.0` — Song song hóa A2 & Bộ đo benchmark
- **Dừng sớm hợp tác (An):** Bác bỏ `#pragma omp cancel for` do mặc định bị tắt khi thiếu `OMP_CANCELLATION=true`; chọn cờ `std::atomic<bool> found` (`memory_order_relaxed`) bỏ qua phép băm ở các vòng lặp còn lại kết hợp `#pragma omp critical(a2_result)` khi ghi `result`.
- **Runner benchmark (Long):** Giữ nguyên stdout `key=value` của `a2`; `scripts/run_bench.py` ghi CSV 23 cột, tự kiểm độc lập `target_pos` và tách rõ speedup cùng khối lượng việc (`none` / `early-exit off`) với trường hợp dừng sớm (`early-exit on`).

## `v1.0.0` — Kiểm thử cạnh biên, vá 4 lỗi thật & đo thực nghiệm
- **QA phát hiện 4 lỗi (Long):** Bổ sung test biên trong `tests/test_a2.py` tái hiện 4 lỗi: (1) sai mã băm UTF-8 ≥ 64 byte do `hashlib` sign-extend `char` có dấu; (2) `std::getline` không chặn dòng > 1 MiB trước khi cấp phát RAM; (3) cắt nhầm `` ở cuối file không có LF; (4) `std::stod` chấp nhận `nan`/`inf` cho `--timeout`.
- **Vá lỗi (An):** Ép `const unsigned char*`, viết `read_line()` đệm cố định `1 MiB + 3`, sửa điều kiện cắt `` và thêm `parse_timeout()` → toàn bộ `test_a2.py` chuyển FAIL → PASS.
- **Đo thật & phát hành (Long, Đức):** Đồng bộ giới hạn 1 MiB trong `run_bench.py`, đo benchmark thật trên WSL2 (`results/a1_bench.csv`, `results/a2_*.csv`, `results/ENV.md`, `results/run_manifest.sha256`), clean build và chốt `v1.0.0`.

## `v1.0.1` — Vá kỹ thuật sau phát hành & đo xen kẽ
- **A2 & Runner (Long, An review):** Thêm `alignas(64)` cho `Trace` tránh false sharing; kiểm tra `--trace` đã tồn tại ngay trước khi quét (+test mới); sửa `run_bench.py` chạy xen kẽ các cấu hình theo từng lượt; bổ sung `summarize.py` và `plot_svg.py`; đo lại trên WSL2 (`results/2026-12-27/`) và cập nhật `TEST_REPORT.md`.

## `v1.1.0` — Bộ công cụ đo mở rộng & Demo nhanh
- **Công cụ & Demo (Long, An review, Đức merge):** Bổ sung `bench_p12.sh`, `check_p12.sh`, `bench_extra.py`, `exp_malloc.cpp`, `demo.sh`, `data/sample/mid_100.txt`; thêm alias `--repeats` cho `run_bench.py` và bỏ hardcode `--max-p 4` trong `extra_bench.sh`.
