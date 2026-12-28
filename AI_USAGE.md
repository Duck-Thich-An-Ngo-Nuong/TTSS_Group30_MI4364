# AI_USAGE — Công khai việc sử dụng công cụ AI

Nhóm 30 (**MI4364 — Tính toán song song**, lớp `174400`) sử dụng công cụ AI ở vai trò hỗ trợ gợi ý khung mã, rà soát lỗi cạnh biên và chuẩn hóa tài liệu. Toàn bộ mã nguồn đều được thành viên đọc hiểu, kiểm thử độc lập; mọi số liệu benchmark (`results/`, `TEST_REPORT.md`) đều chạy thật từ binary C++ OpenMP trên WSL2, không dùng AI tạo số liệu giả.

## Nhật ký sử dụng theo từng mốc

| Mốc | Phạm vi AI hỗ trợ | Điều chỉnh & kiểm chứng của nhóm |
|---|---|---|
| `v0.1.0` | Gợi ý khung `build.sh`, CLI `gen_data.py`, tách pha đo A1 | Không đọc file `.txt` hay dùng `float`; chốt `mt19937`, `double`; `build.sh`, `test_a1`, `test_a1_cli.py` PASS. |
| `v0.2.0` | Gợi ý chọn thư viện SHA-1/MD5 và khung đọc lô A2 | Không link OpenSSL; nhúng `Cra3z/hashlib 1.1.2` (MIT); `test_a2.py` đối chiếu `hashlib` Python PASS. |
| `v0.3.0` | Thảo luận dừng sớm OpenMP, `--trace`, runner CSV 23 cột | Dùng `std::atomic<bool>` + `critical` thay cho `omp cancel`; chạy `test_a2.py`, `test_bench.py`, `test_plot_bench.py` PASS. |
| `v1.0.0` | Rà soát lỗi cạnh biên A2 và giới hạn dòng 1 MiB | Viết test tái hiện 4 lỗi thật (UTF-8 64B, dòng >1 MiB, `\r` EOF, `--timeout nan`), vá trong `main.cpp`, tự đo WSL2, `sha256sum -c` OK. |
| `v1.0.1` | Gợi ý `alignas(64)`, fail-fast `--trace`, chạy xen kẽ, `summarize.py`, `plot_svg.py` | Đọc diff, chạy `test_a2.py` (9/9 PASS), `summarize.py --self-check`, tự đo lại tại `results/2026-12-27/`. |
| `v1.1.0` | Hỗ trợ viết `bench_p12.sh`, `check_p12.sh`, `bench_extra.py`, `demo.sh`, chuẩn hóa tài liệu | Kiểm cú pháp (`bash -n`, `py_compile`), chạy 5 bộ test, `demo.sh`, `exp_malloc` PASS. |

## Nguyên tắc & Cam kết

- Không dùng AI để tạo hoặc chỉnh sửa số liệu đo, biểu đồ hay mã băm SHA-256.
- Mọi gợi ý từ AI đều được thành viên đọc hiểu, điều chỉnh và xác minh bằng biên dịch + kiểm thử tự động.
- Ba thành viên Nhóm 30 (**Nguyễn Đăng Đức — 20237312**, **Võ Hoàng An — 20237288**, **Đoàn Danh Long — 20237354**) chịu hoàn toàn trách nhiệm về mã nguồn và kết quả nộp.
