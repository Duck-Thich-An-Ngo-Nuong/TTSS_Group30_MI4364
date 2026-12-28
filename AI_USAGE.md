# AI_USAGE — Công khai việc sử dụng công cụ AI

Nhóm tuân thủ nguyên tắc minh bạch khi sử dụng công cụ AI hỗ trợ lập trình và rà soát kỹ thuật. Mọi số liệu benchmark, log kiểm thử và mã băm SHA-256 đều phát sinh trực tiếp từ binary C++ OpenMP chạy thật trên máy đo của nhóm, không tạo số liệu giả.

Phân loại mức độ hỗ trợ:
- **Mức 1:** Gợi ý khung mã/boilerplate hoặc mẫu test.
- **Mức 2:** Thảo luận kiến trúc, đánh đổi kỹ thuật (nhóm tự quyết định và kiểm chứng).
- **Mức 3:** Rà soát độc lập, phát hiện lỗi cạnh biên và đề xuất bản vá (bắt buộc build + test thật).

| Mốc | Thành viên | Mức độ | Nội dung AI hỗ trợ | Phần tiếp nhận / bác bỏ | Cách kiểm chứng thực tế |
|---|---|---|---|---|---|
| `v0.1.0` (A1 & Data) | Đức, Long | Mức 2 → Mức 1 | Thiết kế sinh dữ liệu A1, khung `build.sh` và CLI `argparse` cho `gen_data.py` | Bác bỏ lưu file `.txt` & `float`; chốt `std::mt19937`, `double`, kiểm CLI, probe thread và chống ghi đè wordlist | `build.sh`, `./build/test_a1`, `tests/test_a1_cli.py`, kiểm 4 vị trí x 2 thuật toán |
| `v0.2.0` (A2 seq) | An | Mức 2 → Mức 1 | Chọn thư viện băm & khung lõi A2 tuần tự | Bác bỏ link OpenSSL `-lcrypto`; chọn `Cra3z/hashlib 1.1.2` header-only (MIT) | `build.sh`, `tests/test_a2.py` (`seq`) |
| `v0.3.0` (A2 OpenMP & Bench) | An, Long | Mức 2 → Mức 3 | Cơ chế dừng sớm OpenMP, `--trace`, runner CSV 23 cột và script vẽ biểu đồ | Bác bỏ `omp cancel` (tắt mặc định) và đổi stdout `a2` sang CSV; chốt `std::atomic<bool>` + `critical(a2_result)` và giữ `key=value` | `tests/test_a2.py`, `tests/test_bench.py`, `tests/test_plot_bench.py` |
| `v1.0.0` (QA & Benchmark) | Long, An, Đức | Mức 3 | Rà soát lỗi cạnh biên A2 và đồng bộ giới hạn đọc dòng 1 MiB trong runner | Bắt 4 lỗi thật (UTF-8 64B, dòng >1 MiB, CR cuối file, timeout `nan`), vá `unsigned char*` + `read_line()` 1 MiB + `parse_timeout()` | `tests/test_a2.py` FAIL → PASS 100%, đo thật trên WSL2, `sha256sum -c results/run_manifest.sha256` OK |
| `v1.0.1` (Vá sau release) | Long, An | Mức 3 | Đề xuất `alignas(64)` cho `Trace`, kiểm `--trace` fail-fast, chạy xen kẽ trong `run_bench.py`, `summarize.py`, `plot_svg.py` | Đọc từng diff, giữ nguyên thay đổi hợp lý và tự chạy đo lại toàn bộ trên máy đo WSL2 (`results/2026-12-27/`) | `tests/test_a2.py` 9/9 PASS, `summarize.py --self-check` PASS, đối chiếu bảng `TEST_REPORT.md` với CSV thô |
| `v1.1.0` (Bộ đo & Demo) | Long, An, Đức | Mức 3 | Bổ sung `bench_p12.sh`, `check_p12.sh`, `bench_extra.py`, `exp_malloc.cpp`, `demo.sh`, `data/sample/mid_100.txt`, alias `--repeats` | Tự kiểm cú pháp, biên dịch và chạy thử trên WSL2 trước khi hợp nhất | `bash -n`, `py_compile`, `build.sh`, 5 bộ test PASS, `demo.sh`, `exp_malloc` |
