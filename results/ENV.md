# Môi trường chạy benchmark (P08, đo thật trên WSL2)

- Ngày đo: 2026-12-27T12:57:41+00:00
- CPU: Intel(R) Core(TM) i7-10750H CPU @ 2.60GHz
- CPU logic: 12
- RAM: 5.8Gi total, 5.3Gi available
- OS / Kernel: Linux Dafi 6.6.87.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun  5 18:30:46 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
- Compiler: g++ (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
- Cờ build: -std=c++17 -O3 -fopenmp -Wall -Wextra (không -march=native)
- Thư viện băm: Cra3z/hashlib 1.1.2 (MIT), rev 54518dd569e434cc262c31409e35be411e237527
- OpenMP: OMP_PROC_BIND=true, OMP_PLACES=cores
- Giới hạn: repo ở WSL2 ext4 (~/ttss-sim-dien-tap), cắm sạc, warm cache sau khi sinh wordlist
