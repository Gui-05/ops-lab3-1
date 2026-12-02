C=83.93



root@1-0002:~/lab3# taskset -c 0 bin/lbd
2026/12/01 19:34:00 lbd 监听 127.0.0.1:8080（管理接口 127.0.0.1:8090）；rr；健康检查 /readyz 每 1s，超时 500ms，fall 3、rise 2；被动摘除 false；事件写入 data/lbd-events.csv
2026/12/01 19:34:46 127.0.0.1:8101 added init=down
2026/12/01 19:34:46 127.0.0.1:8102 added init=down
2026/12/01 19:34:46 127.0.0.1:8103 added init=down
2026/12/01 19:35:48 127.0.0.1:8101 up 连续成功 2 次
2026/12/01 19:35:48 127.0.0.1:8102 up 连续成功 2 次
2026/12/01 19:35:48 127.0.0.1:8103 up 连续成功 2 次


sudo taskset -c 0 bin/scaler \
  -mode fixed \
  -replicas 3 \
  -cpus 1
2026/12/01 19:34:25 scaler：固定 3 个实例；实例 25% CPU、128M 内存、核 1；拉镜像 20s；决策周期 15s；日志在 /root/lab3/data
2026/12/01 19:34:25 127.0.0.1:8101 v1 created 补足到 3 个
2026/12/01 19:34:25 127.0.0.1:8102 v1 created 补足到 3 个
2026/12/01 19:34:25 127.0.0.1:8103 v1 created 补足到 3 个
2026/12/01 19:34:46 127.0.0.1:8101 v1 started 进程已启动，预热中
2026/12/01 19:34:46 127.0.0.1:8102 v1 started 进程已启动，预热中
2026/12/01 19:34:46 127.0.0.1:8103 v1 started 进程已启动，预热中
2026/12/01 19:35:49 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 19:35:49 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 19:35:49 127.0.0.1:8103 v1 ready lbd 判为健康


scripts/run3.sh d1-naive \
  -url http://127.0.0.1:8080/api/courses/1 \
  -plan 168@180s


root@1-0002:~# curl -sS -X POST \
  'http://127.0.0.1:8091/rollout?version=v2&mode=naive'
开始滚动发布

root@1-0002:~/lab3# scripts/run3.sh d1-naive \
  -url http://127.0.0.1:8080/api/courses/1 \
  -plan 168@180s
== loadgen（结果写进 runs/d1-naive/）
loadgen：GET http://127.0.0.1:8080/api/courses/1，1 个阶段共 3m0s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/1：目标 168 请求/秒，已发出 30509，已成功 20948，在途 2，压测机 CPU 3%
等待在途的 2 个请求结束（最多 2s）…
step  target_rps   sent     ok  error_rate  mean_ms  p50_ms  p99_ms   max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1         168  30509  20950      0.3133    34.46    6.72  617.02  1994.18    0.6539        1.17            3  
 all              30509  20950      0.3133    34.46    6.72  617.02  1994.18    0.6539        1.17            3  
# d1-naive

负载共 180 秒；时间都是负载开始后的秒数。

## 缺口（出错，或 p99 > 200 ms 的秒）

| 起 | 止 | 秒数 | 发出 | 错误 | 慢（成功但超过阈值） |
|---|---|---|---|---|---|
| 39 | 43 | 4 | 713 | 176 | 0 |
| 44 | 113 | 69 | 11659 | 9383 | 999 |

缺口共 73 秒；第一段从第 39 秒到第 43 秒。
全程发出 30509 个请求，错误 9559 个（31.33%），成功但超过阈值 999 个（3.27%）。

## 实例

实例·分钟（从创建算起，只计负载期间）：9.0；同时存在的实例最多 3 个。

| 实例 | 版本 | 创建 | 启动 | 就绪 | 结束 | 拉镜像 s | 启动到就绪 s | 创建到就绪 s | 重启 |
|---|---|---|---|---|---|---|---|---|---|
| 127.0.0.1:8101 | v1 | -274.5 | -253.4 | -190.5 | 39.6 | 21.0 | 63.0 | 84.0 | 0 |
| 127.0.0.1:8102 | v1 | -274.5 | -253.4 | -190.5 | 44.7 | 21.1 | 62.9 | 84.0 | 0 |
| 127.0.0.1:8103 | v1 | -274.5 | -253.4 | -190.5 | 49.8 | 21.1 | 62.9 | 84.0 | 0 |
| 127.0.0.1:8101 | v2 | 39.6 | 39.6 | 102.5 | - | 0.0 | 62.9 | 62.9 | 0 |
| 127.0.0.1:8102 | v2 | 44.7 | 44.7 | 107.5 | - | 0.0 | 62.9 | 62.9 | 0 |
| 127.0.0.1:8103 | v2 | 49.8 | 49.8 | 112.5 | - | 0.0 | 62.8 | 62.8 | 0 |

完成：runs/d1-naive

2026/12/01 19:39:00 负载开始于 19:39:00；定时表从这时算起
2026/12/01 19:39:39 滚动发布到 v2（naive），共 3 个实例
2026/12/01 19:39:39 127.0.0.1:8101 v1 stopped SIGKILL（直接替换）
2026/12/01 19:39:39 127.0.0.1:8101 v2 created 直接替换
2026/12/01 19:39:39 127.0.0.1:8101 v2 started 同一端口上的新版本，不等就绪
2026/12/01 19:39:40 127.0.0.1:8101 v2 assumed-up 直接替换，未等就绪，lbd 仍按健康分流量
2026/12/01 19:39:43 127.0.0.1:8101 v2 unready lbd 判为不健康
2026/12/01 19:39:44 127.0.0.1:8102 v1 stopped SIGKILL（直接替换）
2026/12/01 19:39:44 127.0.0.1:8102 v2 created 直接替换
2026/12/01 19:39:44 127.0.0.1:8102 v2 started 同一端口上的新版本，不等就绪
2026/12/01 19:39:45 127.0.0.1:8102 v2 assumed-up 直接替换，未等就绪，lbd 仍按健康分流量
2026/12/01 19:39:48 127.0.0.1:8102 v2 unready lbd 判为不健康
2026/12/01 19:39:49 127.0.0.1:8103 v1 stopped SIGKILL（直接替换）
2026/12/01 19:39:49 127.0.0.1:8103 v2 created 直接替换
2026/12/01 19:39:49 127.0.0.1:8103 v2 started 同一端口上的新版本，不等就绪
2026/12/01 19:39:50 127.0.0.1:8103 v2 assumed-up 直接替换，未等就绪，lbd 仍按健康分流量
2026/12/01 19:39:51 127.0.0.1:8103 v2 unready lbd 判为不健康
2026/12/01 19:39:54 滚动发布到 v2 完成
2026/12/01 19:40:42 127.0.0.1:8101 v2 ready lbd 判为健康
2026/12/01 19:40:46 127.0.0.1:8101 v2 unready lbd 判为不健康
2026/12/01 19:40:47 127.0.0.1:8102 v2 ready lbd 判为健康
2026/12/01 19:40:49 127.0.0.1:8101 v2 ready lbd 判为健康
2026/12/01 19:40:50 127.0.0.1:8102 v2 unready lbd 判为不健康
2026/12/01 19:40:52 127.0.0.1:8102 v2 ready lbd 判为健康
2026/12/01 19:40:52 127.0.0.1:8103 v2 ready lbd 判为健康


root@1-0002:~/lab3# cd ~/lab3
export GEN_CPUS=0

scripts/run3.sh d1-graceful \
  -url http://127.0.0.1:8080/api/courses/1 \
  -plan 168@420s
== loadgen（结果写进 runs/d1-graceful/）
loadgen：GET http://127.0.0.1:8080/api/courses/1，1 个阶段共 7m0s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/1：目标 168 请求/秒，已发出 70726，已成功 70725，在途 1，压测机 CPU 3%
等待在途的 1 个请求结束（最多 2s）…
step  target_rps   sent     ok  error_rate  mean_ms  p50_ms  p99_ms  max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1         168  70726  70726      0.0000     7.19    6.22   16.49   34.15    1.0000        1.17            3  
 all              70726  70726      0.0000     7.19    6.22   16.49   34.15    1.0000        1.17            3  
# d1-graceful

负载共 420 秒；时间都是负载开始后的秒数。

## 缺口（出错，或 p99 > 200 ms 的秒）

没有缺口。
全程发出 70726 个请求，错误 0 个（0.00%），成功但超过阈值 0 个（0.00%）。

## 实例

实例·分钟（从创建算起，只计负载期间）：25.3；同时存在的实例最多 4 个。

| 实例 | 版本 | 创建 | 启动 | 就绪 | 结束 | 拉镜像 s | 启动到就绪 s | 创建到就绪 s | 重启 |
|---|---|---|---|---|---|---|---|---|---|
| 127.0.0.1:8101 | v2 | -414.4 | -414.4 | -351.5 | 121.1 | 0.0 | 62.9 | 62.9 | 0 |
| 127.0.0.1:8102 | v2 | -409.3 | -409.3 | -346.5 | 206.7 | 0.0 | 62.9 | 62.9 | 0 |
| 127.0.0.1:8103 | v2 | -404.2 | -404.2 | -341.4 | 293.0 | 0.0 | 62.8 | 62.8 | 0 |
| 127.0.0.1:8104 | v3 | 35.3 | 55.6 | 118.6 | - | 20.3 | 63.0 | 83.3 | 0 |
| 127.0.0.1:8101 | v3 | 121.1 | 141.6 | 204.6 | - | 20.5 | 63.0 | 83.5 | 0 |
| 127.0.0.1:8102 | v3 | 206.7 | 227.6 | 290.6 | - | 20.9 | 63.0 | 83.9 | 0 |

完成：runs/d1-graceful

2026/12/01 19:46:35 负载开始于 19:46:34；定时表从这时算起
2026/12/01 19:47:09 滚动发布到 v3（graceful），共 3 个实例
2026/12/01 19:47:09 127.0.0.1:8104 v3 created 滚动发布
2026/12/01 19:47:29 127.0.0.1:8104 v3 started 进程已启动，预热中
2026/12/01 19:48:32 127.0.0.1:8104 v3 ready lbd 判为健康
2026/12/01 19:48:32 127.0.0.1:8101 v2 draining lbd 不再分新请求
2026/12/01 19:48:35 127.0.0.1:8101 v2 stopped SIGTERM（优雅停止）
2026/12/01 19:48:35 127.0.0.1:8101 v3 created 滚动发布
2026/12/01 19:48:55 127.0.0.1:8101 v3 started 进程已启动，预热中
2026/12/01 19:49:58 127.0.0.1:8101 v3 ready lbd 判为健康
2026/12/01 19:49:58 127.0.0.1:8102 v2 draining lbd 不再分新请求
2026/12/01 19:50:00 127.0.0.1:8102 v2 stopped SIGTERM（优雅停止）
2026/12/01 19:50:00 127.0.0.1:8102 v3 created 滚动发布
2026/12/01 19:50:21 127.0.0.1:8102 v3 started 进程已启动，预热中
2026/12/01 19:51:24 127.0.0.1:8102 v3 ready lbd 判为健康
2026/12/01 19:51:24 127.0.0.1:8103 v2 draining lbd 不再分新请求
2026/12/01 19:51:27 127.0.0.1:8103 v2 stopped SIGTERM（优雅停止）
2026/12/01 19:51:27 滚动发布到 v3 完成


root@1-0002:~/lab3# cat runs/d1-graceful/steps.csv
step,target_rps,start_unix,end_unix,start_local,sent,ok,http_err,timeout,net_err,dropped,ok_rps,error_rate,mean_ms,p50_ms,p90_ms,p99_ms,max_ms,slo_good,lag_p99_ms,gen_cpu_pct,codes,warn
1,168,1796125594,1796126014,19:46:34,70726,70726,0,0,0,0,168.4,0.0000,7.19,6.22,10.96,16.49,34.15,1.0000,1.17,3,,
all,,1796125594,1796126014,19:46:34,70726,70726,0,0,0,0,168.4,0.0000,7.19,6.22,10.96,16.49,34.15,1.0000,1.17,3,,



root@1-0002:~/lab3# sudo taskset -c 0 bin/scaler \
  -mode fixed \
  -replicas 3 \
  -cpus 1 \
  -restart on-failure \
  -memory 64M \
  -args "-warmup 10s -work 1000000 -leak-kb 16"
2026/12/01 19:58:12 scaler：固定 3 个实例；实例 25% CPU、64M 内存、核 1；拉镜像 20s；决策周期 15s；日志在 /root/lab3/data
2026/12/01 19:58:12 负载开始于 19:46:34；定时表从这时算起
2026/12/01 19:58:12 127.0.0.1:8101 v1 created 补足到 3 个
2026/12/01 19:58:12 127.0.0.1:8102 v1 created 补足到 3 个
2026/12/01 19:58:12 127.0.0.1:8103 v1 created 补足到 3 个
2026/12/01 19:58:33 127.0.0.1:8101 v1 started 进程已启动，预热中
2026/12/01 19:58:33 127.0.0.1:8102 v1 started 进程已启动，预热中
2026/12/01 19:58:33 127.0.0.1:8103 v1 started 进程已启动，预热中
2026/12/01 19:58:46 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 19:58:46 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 19:58:46 127.0.0.1:8103 v1 ready lbd 判为健康


root@1-0002:~/lab3# for port in 8101 8102 8103; do
  echo "实例端口：$port"
  curl -sS "http://127.0.0.1:$port/metrics" |
    grep -E '^(process_resident_memory_bytes|go_memstats_heap_alloc_bytes|cgroup_.*memory)'
done
实例端口：8101
process_resident_memory_bytes 1.1624448e+07
cgroup_memory_current_bytes 6.10304e+06
cgroup_memory_max_bytes 6.7108864e+07
cgroup_memory_max_events_total 0
cgroup_memory_oom_kills_total 0
实例端口：8102
process_resident_memory_bytes 1.1616256e+07
cgroup_memory_current_bytes 6.086656e+06
cgroup_memory_max_bytes 6.7108864e+07
cgroup_memory_max_events_total 0
cgroup_memory_oom_kills_total 0
实例端口：8103
process_resident_memory_bytes 1.1587584e+07
cgroup_memory_current_bytes 6.057984e+06
cgroup_memory_max_bytes 6.7108864e+07
cgroup_memory_max_events_total 0
cgroup_memory_oom_kills_total 0


root@1-0002:~/lab3# for port in 8101 8102 8103; do
  echo "实例端口：$port"
  systemctl show -p NRestarts "lab3-inst-$port"
done
实例端口：8101
NRestarts=0
实例端口：8102
NRestarts=0
实例端口：8103
NRestarts=0


root@1-0002:~/lab3# scripts/run3.sh d2-heal \
  -url http://127.0.0.1:8080/api/courses/1 \
  -plan 168@480s
== loadgen（结果写进 runs/d2-heal/）
loadgen：GET http://127.0.0.1:8080/api/courses/1，1 个阶段共 8m0s，到达过程 poisson，超时 2s，GOMAXPROCS=1
阶段 1/1：目标 168 请求/秒，已发出 80799，已成功 67577，在途 1，压测机 CPU 3%
等待在途的 1 个请求结束（最多 2s）…
step  target_rps   sent     ok  error_rate  mean_ms  p50_ms  p99_ms   max_ms  slo_good  lag_p99_ms  gen_cpu_pct  
   1         168  80799  67578      0.1636    13.33    6.34   54.19  1928.68    0.8296        1.16            3  
 all              80799  67578      0.1636    13.33    6.34   54.19  1928.68    0.8296        1.16            3  
# d2-heal

负载共 480 秒；时间都是负载开始后的秒数。

## 缺口（出错，或 p99 > 200 ms 的秒）

| 起 | 止 | 秒数 | 发出 | 错误 | 慢（成功但超过阈值） |
|---|---|---|---|---|---|
| 63 | 77 | 14 | 2363 | 2230 | 0 |
| 138 | 153 | 15 | 2618 | 2390 | 0 |
| 216 | 230 | 14 | 2336 | 2255 | 0 |
| 293 | 307 | 14 | 2417 | 2313 | 0 |
| 370 | 385 | 15 | 2520 | 2225 | 68 |
| 443 | 446 | 3 | 501 | 139 | 0 |
| 447 | 461 | 14 | 2319 | 1669 | 483 |

缺口共 89 秒；第一段从第 63 秒到第 77 秒。
全程发出 80799 个请求，错误 13221 个（16.36%），成功但超过阈值 551 个（0.68%）。

## 实例

实例·分钟（从创建算起，只计负载期间）：24.0；同时存在的实例最多 3 个。

| 实例 | 版本 | 创建 | 启动 | 就绪 | 结束 | 拉镜像 s | 启动到就绪 s | 创建到就绪 s | 重启 |
|---|---|---|---|---|---|---|---|---|---|
| 127.0.0.1:8101 | v1 | -461.9 | -440.8 | -427.9 | - | 21.0 | 13.0 | 34.0 | 6 |
| 127.0.0.1:8102 | v1 | -461.9 | -440.8 | -427.9 | - | 21.1 | 12.9 | 34.0 | 6 |
| 127.0.0.1:8103 | v1 | -461.9 | -440.8 | -427.8 | - | 21.1 | 12.9 | 34.0 | 6 |

完成：runs/d2-heal

2026/12/01 20:05:55 负载开始于 20:05:54；定时表从这时算起
2026/12/01 20:07:00 127.0.0.1:8101 v1 restarted systemd 第 1 次重启；上一次结果 success
2026/12/01 20:07:00 127.0.0.1:8102 v1 restarted systemd 第 1 次重启；上一次结果 success
2026/12/01 20:07:00 127.0.0.1:8103 v1 restarted systemd 第 1 次重启；上一次结果 success
2026/12/01 20:07:01 127.0.0.1:8101 v1 unready lbd 判为不健康
2026/12/01 20:07:01 127.0.0.1:8102 v1 unready lbd 判为不健康
2026/12/01 20:07:01 127.0.0.1:8103 v1 unready lbd 判为不健康
2026/12/01 20:07:12 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 20:07:12 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 20:07:12 127.0.0.1:8103 v1 ready lbd 判为健康
2026/12/01 20:08:16 127.0.0.1:8101 v1 restarted systemd 第 2 次重启；上一次结果 success
2026/12/01 20:08:16 127.0.0.1:8102 v1 restarted systemd 第 2 次重启；上一次结果 success
2026/12/01 20:08:16 127.0.0.1:8103 v1 restarted systemd 第 2 次重启；上一次结果 success
2026/12/01 20:08:17 127.0.0.1:8101 v1 unready lbd 判为不健康
2026/12/01 20:08:17 127.0.0.1:8102 v1 unready lbd 判为不健康
2026/12/01 20:08:17 127.0.0.1:8103 v1 unready lbd 判为不健康
2026/12/01 20:08:28 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 20:08:28 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 20:08:28 127.0.0.1:8103 v1 ready lbd 判为健康
2026/12/01 20:09:33 127.0.0.1:8101 v1 restarted systemd 第 3 次重启；上一次结果 success
2026/12/01 20:09:33 127.0.0.1:8102 v1 restarted systemd 第 3 次重启；上一次结果 success
2026/12/01 20:09:33 127.0.0.1:8103 v1 restarted systemd 第 3 次重启；上一次结果 success
2026/12/01 20:09:34 127.0.0.1:8101 v1 unready lbd 判为不健康
2026/12/01 20:09:34 127.0.0.1:8102 v1 unready lbd 判为不健康
2026/12/01 20:09:34 127.0.0.1:8103 v1 unready lbd 判为不健康
2026/12/01 20:09:45 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 20:09:45 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 20:09:45 127.0.0.1:8103 v1 ready lbd 判为健康
2026/12/01 20:10:50 127.0.0.1:8101 v1 restarted systemd 第 4 次重启；上一次结果 success
2026/12/01 20:10:50 127.0.0.1:8102 v1 restarted systemd 第 4 次重启；上一次结果 success
2026/12/01 20:10:50 127.0.0.1:8103 v1 restarted systemd 第 4 次重启；上一次结果 success
2026/12/01 20:10:51 127.0.0.1:8101 v1 unready lbd 判为不健康
2026/12/01 20:10:51 127.0.0.1:8102 v1 unready lbd 判为不健康
2026/12/01 20:10:51 127.0.0.1:8103 v1 unready lbd 判为不健康
2026/12/01 20:11:02 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 20:11:02 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 20:11:02 127.0.0.1:8103 v1 ready lbd 判为健康
2026/12/01 20:12:07 127.0.0.1:8101 v1 restarted systemd 第 5 次重启；上一次结果 success
2026/12/01 20:12:08 127.0.0.1:8101 v1 unready lbd 判为不健康
2026/12/01 20:12:08 127.0.0.1:8102 v1 restarted systemd 第 5 次重启；上一次结果 success
2026/12/01 20:12:08 127.0.0.1:8102 v1 unready lbd 判为不健康
2026/12/01 20:12:08 127.0.0.1:8103 v1 restarted systemd 第 5 次重启；上一次结果 success
2026/12/01 20:12:09 127.0.0.1:8103 v1 unready lbd 判为不健康
2026/12/01 20:12:19 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 20:12:20 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 20:12:20 127.0.0.1:8103 v1 ready lbd 判为健康
2026/12/01 20:13:20 127.0.0.1:8101 v1 restarted systemd 第 6 次重启；上一次结果 success
2026/12/01 20:13:21 127.0.0.1:8101 v1 unready lbd 判为不健康
2026/12/01 20:13:24 127.0.0.1:8102 v1 restarted systemd 第 6 次重启；上一次结果 success
2026/12/01 20:13:24 127.0.0.1:8103 v1 restarted systemd 第 6 次重启；上一次结果 success
2026/12/01 20:13:25 127.0.0.1:8102 v1 unready lbd 判为不健康
2026/12/01 20:13:25 127.0.0.1:8103 v1 unready lbd 判为不健康
2026/12/01 20:13:32 127.0.0.1:8101 v1 ready lbd 判为健康
2026/12/01 20:13:35 127.0.0.1:8101 v1 unready lbd 判为不健康
2026/12/01 20:13:36 127.0.0.1:8102 v1 ready lbd 判为健康
2026/12/01 20:13:36 127.0.0.1:8103 v1 ready lbd 判为健康
2026/12/01 20:13:38 127.0.0.1:8101 v1 ready lbd 判为健康


root@1-0002:~/lab3# for port in 8101 8102 8103; do
  echo "实例端口：$port"
  systemctl show \
    -p NRestarts \
    -p ActiveState \
    -p Result \
    "lab3-inst-$port"
done | tee runs/d2-heal/restarts-end.txt
实例端口：8101
Result=success
NRestarts=6
ActiveState=active
实例端口：8102
Result=success
NRestarts=6
ActiveState=active
实例端口：8103
Result=success
NRestarts=6
ActiveState=active

root@1-0002:~/lab3# cat runs/d2-heal/steps.csv
step,target_rps,start_unix,end_unix,start_local,sent,ok,http_err,timeout,net_err,dropped,ok_rps,error_rate,mean_ms,p50_ms,p90_ms,p99_ms,max_ms,slo_good,lag_p99_ms,gen_cpu_pct,codes,warn
1,168,1796126754,1796127234,20:05:54,80799,67578,13197,24,0,0,140.8,0.1636,13.33,6.34,11.53,54.19,1928.68,0.8296,1.16,3,502:2374 503:10823,
all,,1796126754,1796127234,20:05:54,80799,67578,13197,24,0,0,140.8,0.1636,13.33,6.34,11.53,54.19,1928.68,0.8296,1.16,3,502:2374 503:10823,

root@1-0002:~/lab3# curl -sS -G 'http://127.0.0.1:9090/api/v1/query'   --data-urlencode 'query=changes(process_start_time_seconds{job="instances"}[10m])'   | tee runs/d2-heal/restart-query.json
{"status":"success","data":{"resultType":"vector","result":[{"metric":{"group":"lab3","instance":"127.0.0.1:8102","job":"instances"},"value":[1796127410.814,"6"]},{"metric":{"group":"lab3","instance":"127.0.0.1:8101","job":"instances"},"value":[1796127410.814,"6"]},{"metric":{"group":"lab3","instance":"127.0.0.1:8103","job":"instances"},"value":[1796127410.814,"6"]}]}}


root@1-0002:~/lab3# journalctl \
  -u lab3-inst-8101.service \
  -u lab3-inst-8102.service \
  -u lab3-inst-8103.service \
  --since '@1796126754' \
  --until '@1796127234' \
  --no-pager \
  > runs/d2-heal/journal.txt
root@1-0002:~/lab3# grep -Ei 'oom|out of memory|killed|failed|main process exited|scheduled restart' \
  runs/d2-heal/journal.txt
Dec 01 20:06:57 1-0002 systemd[1]: lab3-inst-8103.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:06:57 1-0002 systemd[1]: lab3-inst-8103.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:06:57 1-0002 systemd[1]: lab3-inst-8103.service: Failed with result 'oom-kill'.
Dec 01 20:06:57 1-0002 systemd[1]: lab3-inst-8101.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:06:57 1-0002 systemd[1]: lab3-inst-8101.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:06:57 1-0002 systemd[1]: lab3-inst-8101.service: Failed with result 'oom-kill'.
Dec 01 20:06:58 1-0002 systemd[1]: lab3-inst-8102.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:06:58 1-0002 systemd[1]: lab3-inst-8102.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:06:58 1-0002 systemd[1]: lab3-inst-8102.service: Failed with result 'oom-kill'.
Dec 01 20:07:00 1-0002 systemd[1]: lab3-inst-8103.service: Scheduled restart job, restart counter is at 1.
Dec 01 20:07:00 1-0002 systemd[1]: lab3-inst-8102.service: Scheduled restart job, restart counter is at 1.
Dec 01 20:07:00 1-0002 systemd[1]: lab3-inst-8101.service: Scheduled restart job, restart counter is at 1.
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8102.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8102.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8102.service: Failed with result 'oom-kill'.
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8101.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8101.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8101.service: Failed with result 'oom-kill'.
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8103.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8103.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:08:13 1-0002 systemd[1]: lab3-inst-8103.service: Failed with result 'oom-kill'.
Dec 01 20:08:15 1-0002 systemd[1]: lab3-inst-8102.service: Scheduled restart job, restart counter is at 2.
Dec 01 20:08:15 1-0002 systemd[1]: lab3-inst-8101.service: Scheduled restart job, restart counter is at 2.
Dec 01 20:08:15 1-0002 systemd[1]: lab3-inst-8103.service: Scheduled restart job, restart counter is at 2.
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8101.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8101.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8101.service: Failed with result 'oom-kill'.
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8102.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8102.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8102.service: Failed with result 'oom-kill'.
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8103.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8103.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:09:30 1-0002 systemd[1]: lab3-inst-8103.service: Failed with result 'oom-kill'.
Dec 01 20:09:32 1-0002 systemd[1]: lab3-inst-8101.service: Scheduled restart job, restart counter is at 3.
Dec 01 20:09:32 1-0002 systemd[1]: lab3-inst-8102.service: Scheduled restart job, restart counter is at 3.
Dec 01 20:09:33 1-0002 systemd[1]: lab3-inst-8103.service: Scheduled restart job, restart counter is at 3.
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8101.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8101.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8101.service: Failed with result 'oom-kill'.
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8102.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8102.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8102.service: Failed with result 'oom-kill'.
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8103.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8103.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:10:47 1-0002 systemd[1]: lab3-inst-8103.service: Failed with result 'oom-kill'.
Dec 01 20:10:49 1-0002 systemd[1]: lab3-inst-8101.service: Scheduled restart job, restart counter is at 4.
Dec 01 20:10:50 1-0002 systemd[1]: lab3-inst-8102.service: Scheduled restart job, restart counter is at 4.
Dec 01 20:10:50 1-0002 systemd[1]: lab3-inst-8103.service: Scheduled restart job, restart counter is at 4.
Dec 01 20:12:04 1-0002 systemd[1]: lab3-inst-8101.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8101.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8101.service: Failed with result 'oom-kill'.
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8102.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8102.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8102.service: Failed with result 'oom-kill'.
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8103.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8103.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:12:05 1-0002 systemd[1]: lab3-inst-8103.service: Failed with result 'oom-kill'.
Dec 01 20:12:07 1-0002 systemd[1]: lab3-inst-8101.service: Scheduled restart job, restart counter is at 5.
Dec 01 20:12:07 1-0002 systemd[1]: lab3-inst-8102.service: Scheduled restart job, restart counter is at 5.
Dec 01 20:12:07 1-0002 systemd[1]: lab3-inst-8103.service: Scheduled restart job, restart counter is at 5.
Dec 01 20:13:17 1-0002 systemd[1]: lab3-inst-8101.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:13:17 1-0002 systemd[1]: lab3-inst-8101.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:13:17 1-0002 systemd[1]: lab3-inst-8101.service: Failed with result 'oom-kill'.
Dec 01 20:13:19 1-0002 systemd[1]: lab3-inst-8101.service: Scheduled restart job, restart counter is at 6.
Dec 01 20:13:21 1-0002 systemd[1]: lab3-inst-8102.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:13:21 1-0002 systemd[1]: lab3-inst-8102.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:13:21 1-0002 systemd[1]: lab3-inst-8102.service: Failed with result 'oom-kill'.
Dec 01 20:13:21 1-0002 systemd[1]: lab3-inst-8103.service: A process of this unit has been killed by the OOM killer.
Dec 01 20:13:21 1-0002 systemd[1]: lab3-inst-8103.service: Main process exited, code=killed, status=9/KILL
Dec 01 20:13:21 1-0002 systemd[1]: lab3-inst-8103.service: Failed with result 'oom-kill'.
Dec 01 20:13:23 1-0002 systemd[1]: lab3-inst-8102.service: Scheduled restart job, restart counter is at 6.
Dec 01 20:13:24 1-0002 systemd[1]: lab3-inst-8103.service: Scheduled restart job, restart counter is at 6.