root@1-0002:~/lab3# for n in 1 2; do sudo systemd-run --quiet --scope -p CPUQuota=50% bin/enrolld -burn $n -for 10s; done
cgroup：/sys/fs/cgroup/system.slice/run-rec9601486e57486b8cb5e0466e896b98.scope
cpu.max：配额 0.50 核，周期 100ms（每个周期最多 50 ms CPU 时间）
GOMAXPROCS=2，忙线程 1 个，计数 10.0 秒
实际用核 0.50；周期 101 个，被节流 101 个（100%）；被停共 5.04 秒（按 CPU 累计）
每个线程每个周期被停：实测 49.9 ms，算术 50.0 ms
cgroup：/sys/fs/cgroup/system.slice/run-r39aa08e076b84ed2a9dd0fcbb3963186.scope
cpu.max：配额 0.50 核，周期 100ms（每个周期最多 50 ms CPU 时间）
GOMAXPROCS=2，忙线程 2 个，计数 10.0 秒
实际用核 0.50；周期 100 个，被节流 100 个（100%）；被停共 14.85 秒（按 CPU 累计）
每个线程每个周期被停：实测 74.3 ms，算术 75.0 ms


root@1-0002:~/lab3# scripts/run.sh a2-base -url http://127.0.0.1:8081/api/courses/1 -rates 30,60 -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a2-base/）
loadgen：GET http://127.0.0.1:8081/api/courses/1，2 个阶段共 40s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/2：目标 30 请求/秒，已发出 575，已成功 574，在途 1，压测机 CPU 1%
阶段 2/2：目标 60 请求/秒，已发出 1270，已成功 1270，在途 0，压测机 CPU 1%
等待在途的 0 个请求结束（最多 2s）…
step  target_rps  sent    ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          30   575   575      0.0000     7.29    7.25    9.22   10.83    1.0000        1.07            1  
   2          60  1270  1270      0.0000     7.40    7.22   11.13   14.85    1.0000        1.12            1  
 all              1845  1845      0.0000     7.37    7.22   10.80   14.85    1.0000        1.08            1  
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     30          29.0714     0                  9.96219        6.47015         0.2           4.79704         6.85               2           1               0.139459      0               0                  256           7.35938             12.4609     3.2049       0                    0.0714286
2     60          63.5714     0                  9.96115        6.51982         0.333333      4.61427         8.46522            2           1               0.293335      0               0                  256           6.92969             12.5        3.06548      0                    0.142857
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     30          0.1125        0.1125        0          0.0005      2.66667            0.0285307     2054.89               0              3.7           21.6            0.513514         0.4           0.25             0.0019       0.0005
2     60          0.1765        0.1765        0          0.0005      3.33333            0.0498921     2054.51               0              4.5           31.6            0.644444         0.4           0                0.0029       0.0004
完成：runs/a2-base


root@1-0002:~/lab3# scripts/table.sh runs/a2-base \
  ok_rps error_rate p99_ms \
  cpu_ms_per_req gomaxprocs \
  cg_limit_cores cg_cpu_cores throttle_ratio
| step | target_rps | ok_rps | error_rate | p99_ms | cpu_ms_per_req | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 30 | 28.8 | 0.0000 | 9.22 | 4.79704 | 2 | 1 | 0.139459 | 0 |
| 2 | 60 | 63.5 | 0.0000 | 11.13 | 4.61427 | 2 | 1 | 0.293335 | 0 |
| all | - | 46.1 | 0.0000 | 10.80 | - | - | - | - | - |


预测：
\[
R\approx\frac{0.4}{0.00461427}
\approx86.7\text{ 请求/秒}
\]

R=86.7

cpu配额保持100%不变，以R再次执行上述基线


root@1-0002:~/lab3# scripts/run.sh a2-q100   -url http://127.0.0.1:8081/api/courses/1   -rates 87,87   -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a2-q100/）
loadgen：GET http://127.0.0.1:8081/api/courses/1，2 个阶段共 40s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/2：目标 87 请求/秒，已发出 1790，已成功 1790，在途 0，压测机 CPU 2%
阶段 2/2：目标 87 请求/秒，已发出 1696，已成功 1696，在途 0，压测机 CPU 2%
等待在途的 0 个请求结束（最多 2s）…
step  target_rps  sent    ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          87  1790  1790      0.0000     7.54    7.25   11.63   19.32    1.0000        1.55            2  
   2          87  1696  1696      0.0000     7.69    7.29   13.62   24.55    1.0000        1.35            2  
 all              3486  3486      0.0000     7.61    7.26   12.47   24.55    1.0000        1.43            2  
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     87          91.7857     0                  9.98882        6.59179         0.533333      4.51273         7.7                2           1               0.414204      0               0                  256           8.00781             13.1719     3.15734      0                    0.142857
2     87          81.9286     0                  12.5214        6.68891         0.533333      4.56933         7.95556            2           1               0.374376      0               0                  256           8.08984             13.168      3.16879      0                    0.142857
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     87          0.241         0.241         0          0           4.66667            0.0692541     2032.28               0              3.3           20              0.606061         0.7           0.142857         0.0021       0.0007
2     87          0.2335        0.2335        0          0.001       2.33333            0.0661116     2023.73               0              2.5           35.2            1.64             1             0                0.0042       0.0027
完成：runs/a2-q100


root@1-0002:~/lab3# scripts/table.sh runs/a2-q100 \
  ok_rps error_rate p50_ms p99_ms server_p99_ms \
  cpu_ms_per_req gomaxprocs \
  cg_limit_cores cg_cpu_cores \
  throttle_ratio throttled_s_per_s
| step | target_rps | ok_rps | error_rate | p50_ms | p99_ms | server_p99_ms | cpu_ms_per_req | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 87 | 89.5 | 0.0000 | 7.25 | 11.63 | 9.98882 | 4.51273 | 2 | 1 | 0.414204 | 0 | 0 |
| 2 | 87 | 84.8 | 0.0000 | 7.29 | 13.62 | 12.5214 | 4.56933 | 2 | 1 | 0.374376 | 0 | 0 |
| all | - | 87.2 | 0.0000 | 7.26 | 12.47 | - | - | - | - | - | - | - |


root@1-0002:~/lab3# sudo systemctl set-property --runtime lab3-a CPUQuota=50%
root@1-0002:~/lab3# curl -fsS http://127.0.0.1:8081/metrics \
  | grep -E '^(cgroup_cpu_limit_cores|go_gomaxprocs) '
go_gomaxprocs 2
cgroup_cpu_limit_cores 0.5


root@1-0002:~/lab3# scripts/run.sh a2-q50 \
  -url http://127.0.0.1:8081/api/courses/1 \
  -rates 87,87 \
  -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a2-q50/）
loadgen：GET http://127.0.0.1:8081/api/courses/1，2 个阶段共 40s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/2：目标 87 请求/秒，已发出 1790，已成功 1790，在途 0，压测机 CPU 2%
阶段 2/2：目标 87 请求/秒，已发出 1696，已成功 1696，在途 0，压测机 CPU 2%
等待在途的 0 个请求结束（最多 2s）…
step  target_rps  sent    ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          87  1790  1790      0.0000     9.86    7.39   51.76   86.87    0.9866        1.27            2  
   2          87  1696  1696      0.0000     9.17    7.33   45.55   71.40    0.9929        1.44            2  
 all              3486  3486      0.0000     9.52    7.36   50.53   86.87    0.9897        1.31            2  
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     87          91.3571     0                  57.3667        8.13293         0.466667      4.53855         9.74848            2           0.5             0.414639      0.371429        0.100428           256           7.96875             13.3672     3.1149       0                    0.214286
2     87          82.0714     0                  39.05          7.45278         0.6           4.54268         9.082              2           0.5             0.372749      0.142857        0.0407566          256           8.03125             13.375      3.06994      0                    0.142857
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     87          0.237         0.237         0          0           2.66667            0.113259      2027.2                0              8.4           44.4            0.559524         0.4           0                0.0046       0.0008
2     87          0.226         0.226         0          0           3                  0.0923411     2027.2                0              1.5           18.8            0.533333         0.4           0                0.0008       0.0003
完成：runs/a2-q50
root@1-0002:~/lab3# scripts/table.sh runs/a2-q50 ok_rps p50_ms p99_ms server_p99_ms gomaxprocs cg_limit_cores cg_cpu_cores throttle_ratio throttled_s_per_s
| step | target_rps | ok_rps | p50_ms | p99_ms | server_p99_ms | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 87 | 89.5 | 7.39 | 51.76 | 57.3667 | 2 | 0.5 | 0.414639 | 0.371429 | 0.100428 |
| 2 | 87 | 84.8 | 7.33 | 45.55 | 39.05 | 2 | 0.5 | 0.372749 | 0.142857 | 0.0407566 |
| all | - | 87.2 | 7.36 | 50.53 | - | - | - | - | - | - |


上述实验中，第一阶段的平均CPU用量较大，为0.414639

\[
0.414639/0.7\approx0.5923
\]


因此预测：将配额提高至60%，预计节流减少，p99降低


root@1-0002:~/lab3# sudo systemctl set-property --runtime lab3-a CPUQuota=60%


root@1-0002:~/lab3# scripts/run.sh a2-q60 \
  -url http://127.0.0.1:8081/api/courses/1 \
  -rates 87,87 \
  -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a2-q60/）
loadgen：GET http://127.0.0.1:8081/api/courses/1，2 个阶段共 40s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/2：目标 87 请求/秒，已发出 1790，已成功 1790，在途 0，压测机 CPU 2%
阶段 2/2：目标 87 请求/秒，已发出 1696，已成功 1696，在途 0，压测机 CPU 2%
等待在途的 0 个请求结束（最多 2s）…
step  target_rps  sent    ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          87  1790  1790      0.0000     8.12    7.37   25.45   40.03    1.0000        1.68            2  
   2          87  1696  1696      0.0000     7.95    7.36   16.13   50.64    0.9994        1.34            2  
 all              3486  3486      0.0000     8.04    7.36   23.39   50.64    0.9997        1.51            2  
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     87          91.7857     0                  19.7069        7.00306         0.4           4.57002         7.55               2           0.6             0.419423      0.0928571       0.0176556          256           7.94531             13.4219     3.04076      0                    0.142857
2     87          81.6429     0                  12.1417        6.78536         0.6           4.604           8.13421            2           0.6             0.375864      0.0357143       0.00698457         256           8.10156             13.4258     3.03521      0                    0.142857
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     87          0.257         0.257         0          0.0005      2.66667            0.0814606     2015.82               0              3             40              0.6              1.2           0                0.0018       0.001
2     87          0.2275        0.2275        0          0           3                  0.0653765     2015.51               0              6.4           37.6            0.71875          0.4           0                0.0046       0.001
完成：runs/a2-q60


root@1-0002:~/lab3# scripts/table.sh runs/a2-q60 \
  ok_rps error_rate p50_ms p99_ms server_p99_ms \
  gomaxprocs cg_limit_cores cg_cpu_cores \
  throttle_ratio throttled_s_per_s
| step | target_rps | ok_rps | error_rate | p50_ms | p99_ms | server_p99_ms | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 87 | 89.5 | 0.0000 | 7.37 | 25.45 | 19.7069 | 2 | 0.6 | 0.419423 | 0.0928571 | 0.0176556 |
| 2 | 87 | 84.8 | 0.0000 | 7.36 | 16.13 | 12.1417 | 2 | 0.6 | 0.375864 | 0.0357143 | 0.00698457 |
| all | - | 87.2 | 0.0000 | 7.36 | 23.39 | - | - | - | - | - | - |



root@1-0002:~/lab3# sudo systemctl stop lab3-a

root@1-0002:~/lab3# sudo systemd-run --unit=lab3-a \
  --setenv=GOMAXPROCS=1 \
  -p CPUQuota=50% \
  -p MemoryMax=256M \
  "$PWD/bin/enrolld" \
  -addr 127.0.0.1:8081 \
  -data "$PWD/data/a" \
  -work 2000000
Running as unit: lab3-a.service; invocation ID: 2d71b953bd4e4429946e03039966deae

root@1-0002:~/lab3# curl -fsS http://127.0.0.1:8081/metrics \
  | grep -E '^(cgroup_cpu_limit_cores|go_gomaxprocs) '
go_gomaxprocs 1
cgroup_cpu_limit_cores 0.5


root@1-0002:~/lab3# scripts/run.sh a2-q50-p1 \
  -url http://127.0.0.1:8081/api/courses/1 \
  -rates 87,87 \
  -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a2-q50-p1/）
loadgen：GET http://127.0.0.1:8081/api/courses/1，2 个阶段共 40s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/2：目标 87 请求/秒，已发出 1790，已成功 1790，在途 0，压测机 CPU 2%
阶段 2/2：目标 87 请求/秒，已发出 1696，已成功 1696，在途 0，压测机 CPU 2%
等待在途的 0 个请求结束（最多 2s）…
step  target_rps  sent    ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          87  1790  1790      0.0000    11.35    9.01   51.94   76.49    0.9899        1.07            2  
   2          87  1696  1696      0.0000    10.42    8.95   43.44   83.52    0.9935        1.07            2  
 all              3486  3486      0.0000    10.90    8.98   48.95   83.52    0.9917        1.07            2  
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     87          91.7143     0                  40.16          8.16838         0.533333      4.39648         32.2294            1           0.5             0.403219      0.257143        0.0452334          256           7.11328             12.4961     3.31286      0                    0.142857
2     87          81.7143     0                  21.8667        7.72563         0.666667      4.44893         11.0333            1           0.5             0.363543      0.142857        0.0186585          256           7.17578             12.5586     3.37844      0                    0.142857
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     87          0.241         0.241         0          0.0005      3                  0.0698431     1992.52               0              3.5           33.2            0.6              1             0                0.0022       0.0007
2     87          0.2345        0.2345        0          0           1.33333            0.0540855     1995.84               0              1.5           21.2            0.533333         0.4           0                0.0008       0.0004
完成：runs/a2-q50-p1


root@1-0002:~/lab3# scripts/table.sh runs/a2-q50-p1 \
  ok_rps error_rate p50_ms p99_ms server_p99_ms \
  cpu_ms_per_req gomaxprocs cg_limit_cores cg_cpu_cores \
  throttle_ratio throttled_s_per_s
| step | target_rps | ok_rps | error_rate | p50_ms | p99_ms | server_p99_ms | cpu_ms_per_req | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 87 | 89.5 | 0.0000 | 9.01 | 51.94 | 40.16 | 4.39648 | 1 | 0.5 | 0.403219 | 0.257143 | 0.0452334 |
| 2 | 87 | 84.8 | 0.0000 | 8.95 | 43.44 | 21.8667 | 4.44893 | 1 | 0.5 | 0.363543 | 0.142857 | 0.0186585 |
| all | - | 87.2 | 0.0000 | 8.98 | 48.95 | - | - | - | - | - | - | - |


root@1-0002:~/lab3# sudo systemd-run --unit=lab3-a \
  -p MemoryMax=200M \
  -p MemorySwapMax=0 \
  "$PWD/bin/enrolld" \
  -addr 127.0.0.1:8081 \
  -data "$PWD/data/a"
Running as unit: lab3-a.service; invocation ID: 0828c9acb1f24fed9f49df2e1337d2b9


root@1-0002:~/lab3# scripts/run.sh a3-oom \
  -url 'http://127.0.0.1:8081/api/report?mb=8&ms=500' \
  -rates 10,20,30 \
  -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a3-oom/）
loadgen：GET http://127.0.0.1:8081/api/report?mb=8&ms=500，3 个阶段共 1m0s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/3：目标 10 请求/秒，已发出 182，已成功 177，在途 5，压测机 CPU 0%
阶段 2/3：目标 20 请求/秒，已发出 396，已成功 37，在途 0，压测机 CPU 0%
这一阶段成功返回的不到 50%，后面 1 个阶段不再进行（-stop-below）
等待在途的 0 个请求结束（最多 2s）…
step  target_rps  sent   ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          10   182  182      0.0000   503.43  502.37  508.75  510.90    0.0000        1.06            0  
   2          20   396   37      0.9066   504.05  502.54  507.95  507.95    0.0000        1.06            0  
 all               578  219      0.6211   503.53  502.41  508.46  510.90    0.0000        1.06            0  
curl: (7) Failed to connect to 127.0.0.1 port 8081 after 0 ms: Couldn't connect to server
警告：结束时取不到 /metrics
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     10          8.64286     0                  995            502.225         4.4           2.76845         0.930714           2           0               0.0239181     NaN             0                  200           131.652             136.973     105.367      7                    1.71429
2     20          -           -                  -              -               -             -               -                  -           -               -             -               -                  -             -                   -           -            -                    -
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     10          0.0425        0.0425        0          0.0005      1                  0.0104955     1874.43               0              0.5           6.4             0.8              0.4           0.25             0.0003       0.0003
2     20          0.0315        0.0315        0          0.001       1.66667            0.0071592     2023.06               0              22.2          136.4           0.626126         1             0                0.014        0.0024
完成：runs/a3-oom

root@1-0002:~/lab3# scripts/table.sh runs/a3-oom ok_rps error_rate p99_ms inflight_avg report_inflight_max rss_max_mb heap_max_mb mem_current_max_mb mem_limit_mb
| step | target_rps | ok_rps | error_rate | p99_ms | inflight_avg | report_inflight_max | rss_max_mb | heap_max_mb | mem_current_max_mb | mem_limit_mb |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 | 9.1 | 0.0000 | 508.75 | 4.4 | 7 | 136.973 | 105.367 | 131.652 | 200 |
| 2 | 20 | 1.9 | 0.9066 | 507.95 | - | - | - | - | - | - |
| all | - | 5.5 | 0.6211 | 508.46 | - | - | - | - | - | - |


root@1-0002:~/lab3# systemctl show -p ActiveState,Result,ExecMainStatus lab3-a; journalctl -u lab3-a --no-pager | tail -n 5
Result=oom-kill
ExecMainStatus=9
ActiveState=failed
Dec 01 18:47:39 1-0002 systemd[1]: Started lab3-a.service - /root/lab3/bin/enrolld -addr 127.0.0.1:8081 -data /root/lab3/data/a.
Dec 01 18:47:39 1-0002 enrolld[932549]: 2026/12/01 18:47:39 enrolld v1 监听 127.0.0.1:8081；GOMAXPROCS=2；cgroup /sys/fs/cgroup/system.slice/lab3-a.service；预热 0s；读：work=200000、pool=32、db-ms=2；写：sync=each
Dec 01 18:48:34 1-0002 systemd[1]: lab3-a.service: A process of this unit has been killed by the OOM killer.
Dec 01 18:48:34 1-0002 systemd[1]: lab3-a.service: Main process exited, code=killed, status=9/KILL
Dec 01 18:48:34 1-0002 systemd[1]: lab3-a.service: Failed with result 'oom-kill'.


root@1-0002:~/lab3# sudo dmesg | grep -i oom-kill | tail -n 2
[2927088.315827] enrolld invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
[2927088.316235] oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,mems_allowed=0,oom_memcg=/system.slice/lab3-a.service,task_memcg=/system.slice/lab3-a.service,task=enrolld,pid=932549,uid=0



root@1-0002:~/lab3# sudo systemctl stop lab3-a; sudo systemctl reset-failed lab3-a
root@1-0002:~/lab3# sudo systemd-run --unit=lab3-a -p MemoryMax=320M -p MemorySwapMax=0 $PWD/bin/enrolld -addr 127.0.0.1:8081 -data $PWD/data/a
Running as unit: lab3-a.service; invocation ID: b0a9f57c122846229ab2410aeaef9861


root@1-0002:~/lab3# scripts/run.sh a3-oom-p1  -url 'http://127.0.0.1:8081/api/report?mb=8&ms=500' -rates 10,20,30 -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a3-oom-p1/）
loadgen：GET http://127.0.0.1:8081/api/report?mb=8&ms=500，3 个阶段共 1m0s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/3：目标 10 请求/秒，已发出 182，已成功 177，在途 5，压测机 CPU 0%
阶段 2/3：目标 20 请求/秒，已发出 396，已成功 388，在途 8，压测机 CPU 1%
阶段 3/3：目标 30 请求/秒，已发出 623，已成功 7，在途 0，压测机 CPU 1%
等待在途的 0 个请求结束（最多 2s）…
step  target_rps  sent   ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          10   182  182      0.0000   503.34  502.32  508.29  508.37    0.0000        1.06            0  
   2          20   396  396      0.0000   503.16  502.22  508.67  509.04    0.0000        1.07            1  
   3          30   623    7      0.9888   502.10  502.03  502.69  502.69    0.0000        1.08            1  
 all              1201  585      0.5129   503.20  502.23  508.38  509.04    0.0000        1.07            0  
curl: (7) Failed to connect to 127.0.0.1 port 8081 after 0 ms: Couldn't connect to server
警告：结束时取不到 /metrics
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     10          8.71429     0                  995            502.098         4.4           2.54116         0.1915             2           0               0.0221451     NaN             0                  320           127.426             132.473     121.371      7                    1.71429
2     20          20.0714     0                  995            502.232         10.1333       2.52104         0.298333           2           0               0.0505952     NaN             0                  320           310.145             314.824     185.503      18                   1.85714
3     30          -           -                  -              -               -             -               -                  -           -               -             -               -                  -             -                   -           -            -                    -
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     10          0.0465        0.0465        0          0           1                  0.0117717     1853.23               0              3.6           32.8            0.722222         1             0                0.0026       0.0009
2     20          0.057         0.057         0          0.0005      1.66667            0.0176537     1694.62               0              2             24.4            0.6              0.4           0                0.0012       0.0007
3     30          0.0315        0.0315        0          0           1.33333            0.0080951     1984.52               0              0.5           5.2             0.6              0.4           0                0.0002       0.0001
完成：runs/a3-oom-p1

root@1-0002:~/lab3# scripts/table.sh runs/a3-oom-p1 ok_rps error_rate p99_ms inflight_avg report_inflight_max rss_max_mb heap_max_mb mem_current_max_mb mem_limit_mb
| step | target_rps | ok_rps | error_rate | p99_ms | inflight_avg | report_inflight_max | rss_max_mb | heap_max_mb | mem_current_max_mb | mem_limit_mb |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 | 9.1 | 0.0000 | 508.29 | 4.4 | 7 | 132.473 | 121.371 | 127.426 | 320 |
| 2 | 20 | 19.8 | 0.0000 | 508.67 | 10.1333 | 18 | 314.824 | 185.503 | 310.145 | 320 |
| 3 | 30 | 0.3 | 0.9888 | 502.69 | - | - | - | - | - | - |
| all | - | 9.8 | 0.5129 | 508.38 | - | - | - | - | - | - |

root@1-0002:~/lab3# sudo systemctl stop lab3-a; sudo systemctl reset-failed lab3-a
root@1-0002:~/lab3# sudo systemd-run --unit=lab3-a -p MemoryMax=200M -p MemorySwapMax=0 $PWD/bin/enrolld -addr 127.0.0.1:8081 -data $PWD/data/a -report-max 9
Running as unit: lab3-a.service; invocation ID: 9cd3ebd349ba43aaac5197b4ee309b6d


root@1-0002:~/lab3# scripts/run.sh a3-oom-p2 -url 'http://127.0.0.1:8081/api/report?mb=8&ms=500' -rates 10,20,30 -step 20s
警告：loadgen（GEN_CPUS=0）和 enrolld（0,1）共用了核 0，结果会互相干扰
== loadgen（结果写进 runs/a3-oom-p2/）
loadgen：GET http://127.0.0.1:8081/api/report?mb=8&ms=500，3 个阶段共 1m0s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/3：目标 10 请求/秒，已发出 182，已成功 175，在途 5，压测机 CPU 0%
阶段 2/3：目标 20 请求/秒，已发出 396，已成功 279，在途 8，压测机 CPU 1%
阶段 3/3：目标 30 请求/秒，已发出 623，已成功 315，在途 8，压测机 CPU 1%
等待在途的 8 个请求结束（最多 2s）…
step  target_rps  sent   ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1          10   182  180      0.0110   503.75  502.44  510.21  513.13    0.0000        1.06            0  
   2          20   396  287      0.2753   502.54  502.14  508.00  508.41    0.0000        1.12            1  
   3          30   623  323      0.4815   502.15  501.93  507.56  508.25    0.0000        1.07            1  
 all              1201  790      0.3422   502.66  502.09  508.30  513.13    0.0000        1.08            1  
== 按阶段查询 Prometheus
-- red.csv
step  target_rps  server_rps  server_error_rate  server_p99_ms  server_mean_ms  inflight_avg  cpu_ms_per_req  sched_wait_p99_ms  gomaxprocs  cg_limit_cores  cg_cpu_cores  throttle_ratio  throttled_s_per_s  mem_limit_mb  mem_current_max_mb  rss_max_mb  heap_max_mb  report_inflight_max  gc_per_s
1     10          8.71429     0                  995            502.6           4.13333       2.95675         1.475              2           0               0.0257667     NaN             0                  200           130.797             136.973     121.373      7                    1.64286
2     20          19.5714     0.266423           993.184        367.884         7.86667       1.1562          0.532778           2           0               0.0226064     NaN             0                  200           149.004             154.09      137.363      9                    1.85714
3     30          31.2857     0.479452           990.395        260.907         7.86667       0.698274        0.5225             2           0               0.0218608     NaN             0                  200           149.07              154.145     121.382      9                    1.85714
-- use.csv
step  target_rps  svc_cpu_busy  all_cpu_busy  cpu_steal  cpu_iowait  procs_running_avg  cpu_psi_some  mem_available_min_mb  swap_in_per_s  disk_w_per_s  disk_wkb_per_s  disk_w_await_ms  disk_f_per_s  disk_f_await_ms  disk_aqu_sz  disk_util
1     10          0.0525        0.0525        0          0.0005      2.33333            0.0185683     1853.7                0              1.2           11.2            0.5              0.4           0                0.0006       0.0003
2     20          0.049         0.049         0          0           1.66667            0.0139609     1836.87               0              3.5           34.4            0.542857         1             0                0.0018       0.0007
3     30          0.046         0.046         0          0           1.66667            0.0142356     1833.91               0              1             12              0.4              0.4           0                0.0005       0.0002
完成：runs/a3-oom-p2


root@1-0002:~/lab3# scripts/table.sh runs/a3-oom-p2 ok_rps error_rate p99_ms inflight_avg report_inflight_max rss_max_mb heap_max_mb mem_current_max_mb mem_limit_mb
| step | target_rps | ok_rps | error_rate | p99_ms | inflight_avg | report_inflight_max | rss_max_mb | heap_max_mb | mem_current_max_mb | mem_limit_mb |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 10 | 9.0 | 0.0110 | 510.21 | 4.13333 | 7 | 136.973 | 121.373 | 130.797 | 200 |
| 2 | 20 | 14.3 | 0.2753 | 508.00 | 7.86667 | 9 | 154.09 | 137.363 | 149.004 | 200 |
| 3 | 30 | 16.1 | 0.4815 | 507.56 | 7.86667 | 9 | 154.145 | 121.382 | 149.07 | 200 |
| all | - | 13.2 | 0.3422 | 508.30 | - | - | - | - | - | - |