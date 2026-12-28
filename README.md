# BTL Tính toán song song (MI4364) — Nhóm 30 (`v1.1.0`)

Kho mã nguồn bài tập lớn học phần **Tính toán song song (MI4364)** — Lớp `174400`, Nhóm 30 (Đại học Bách khoa Hà Nội, Khoa Toán – Tin).

## Thành phần chính

- **Bài chung A1 (`src/a1_dotproduct/`):** Tích vô hướng hai vector `double` (tuần tự & OpenMP `reduction(+:sum)`).
- **Bài riêng A2 (`src/a2_dict/`, `src/vendor/hashlib/` MIT):** Mô phỏng tấn công từ điển SHA-1/MD5 học thuật bằng OpenMP (`static`/`dynamic`/`guided`, dừng sớm hợp tác `std::atomic<bool>`, `--timeout`, `--trace`, đọc dòng giới hạn 1 MiB).
- **Dữ liệu mẫu nhỏ (`data/sample/mid_100.txt`):** 100 từ tổng hợp, mật khẩu đích nằm ở giữa để chạy thử nhanh.
- **Sinh dữ liệu & Benchmark (`scripts/`):**
  - `gen_data.py`: sinh từ điển tổng hợp theo `seed` cố định (`first|mid|last|none`, `sha1|md5`).
  - `run_bench.py`: runner đo xen kẽ các cấu hình, xuất CSV 23 cột (hỗ trợ cả `--runs` và `--repeats`), tự xác minh `target_pos` và không ghi đè file cũ.
  - `summarize.py` & `plot_svg.py`: tổng hợp bảng median/min–max/IQR/std, speedup, hiệu suất, Amdahl `f` và vẽ đồ thị SVG (chỉ dùng Python chuẩn).
  - `plot_bench.py` & `plot_trace.py`: vẽ biểu đồ PNG tùy chọn (cần `matplotlib`).
  - `extra_bench.sh`, `bench_p12.sh`, `check_p12.sh`, `bench_extra.py`, `exp_malloc.cpp`: bộ script tái lập thí nghiệm mở rộng và kiểm chứng giả thuyết trên `p = 1..nproc`.
  - `demo.sh`: kịch bản chạy thử nhanh A2.

## Yêu cầu môi trường

Linux hoặc WSL2: `g++` hỗ trợ C++17 và OpenMP (đã kiểm trên `g++ 13.3.0`), Python ≥ 3.10. Không cần thư viện Python ngoài (trừ 2 script PNG tùy chọn cần `matplotlib`).

## Build & chạy toàn bộ kiểm thử

```bash
bash scripts/build.sh
./build/test_a1
python3 tests/test_a1_cli.py
python3 tests/test_a2.py
python3 tests/test_bench.py
python3 tests/test_plot_bench.py
python3 scripts/summarize.py --self-check
```

## Chạy nhanh A1, A2 & Demo

```bash
./build/a1 100000 4 42 omp
./build/a2 --wordlist data/sample/mid_100.txt --target c67107001ddb0dc5c063ada5f61015ef194d8ad4 \
  --algo sha1 --variant omp --threads 4 --sched dynamic --chunk 1 --early-exit on
bash scripts/demo.sh 4 100000 mid guided
```

Lưu ý: `a2` mặc định `--input-mode stream --chunk 1`; `run_bench.py` mặc định `--input-mode memory --chunk 64 --early-exit off`.

## Đo benchmark, tổng hợp & vẽ biểu đồ

```bash
python3 scripts/run_bench.py --kind a1 --sizes 100000,1000000 --runs 5 --output build/a1-bench.csv
python3 scripts/summarize.py build/a1-bench.csv --max-p "$(nproc)" --out build/a1-summary.md
python3 scripts/plot_svg.py build/a1-bench.csv --out build/a1-scaling.svg --title "A1 scaling"
```

## Kết quả thực nghiệm trong kho

Xem tổng hợp số liệu tại `TEST_REPORT.md` và thông số máy đo tại `results/ENV.md`:

| Đường dẫn | Nội dung |
|---|---|
| `results/a1_bench.csv`, `results/a2_*.csv` | Bộ đo chuẩn đợt 1 (`v1.0.0`, 27/12/2026, WSL2 ext4, i7-10750H 12 CPU logic, 5 lượt/cấu hình) |
| `results/run_manifest.sha256` | Manifest SHA-256 khóa mã nguồn, binary, script và wordlist đợt đo chuẩn |
| `results/2026-12-27/` | Đợt đo xen kẽ bổ sung (`v1.0.1`, 27/12/2026): 10 lượt xen kẽ, 8/16 luồng, `dynamic`/`guided`, early-exit, `alignas(64)` A/B, `OMP_PLACES`, bảng `*_summary.md` và biểu đồ SVG |
| `results/ENV.md` | Thông số phần cứng, OS/kernel, trình biên dịch và giới hạn môi trường đo |

Các tệp từ điển lớn nằm trong `.gitignore`; có thể sinh lại giống hệt bằng `scripts/gen_data.py --seed 42` và đối chiếu cột `dataset_id` (SHA-256) trong CSV.
