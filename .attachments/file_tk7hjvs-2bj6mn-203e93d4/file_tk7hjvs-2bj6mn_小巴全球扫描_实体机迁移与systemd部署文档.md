# 小巴全球扫描｜实体机迁移与 systemd 部署文档

适用对象：把 WorkBuddy 沙箱中的四市场扫描任务迁移到常驻实体机（Linux / macOS / Windows WSL 均可，systemd 部分适用于 Linux）。  
打包基线：2026-12-27，源文件 `小巴全球扫描_迁移包_20261227.zip`。

---

## 一、迁移前现状

| 市场     |     已深研 |     待研究 | 配套核验任务           |
| ------ | ------: | ------: | ---------------- |
| 港股 HK  |      56 |      64 | 120 只通过者补审计财报    |
| 美股 US  |      21 |      48 | SEC 财报样本扩至 700 家 |
| 越南 VN  |       5 |       0 | 行情样本核验、财务扩池      |
| 马来 MY  |      98 |       0 | 98 只补审计 OCF 与成交额 |
| **合计** | **180** | **112** | 4 项维护任务          |

检查点 `daemon_state.json` 已清空运行时 `pid` 并把原 7 个运行中任务重置为 `pending`，解压后可直接续跑，不会重复或丢失已完成结果。

---

## 二、迁移步骤

### 步骤 1：解压到固定目录

建议放在 `/opt`，不要放在会被同步或清理的临时目录：

```bash
sudo mkdir -p /opt
sudo unzip 小巴全球扫描_迁移包_20261227.zip -d /opt/
cd /opt/buffett_scan_global
```

脚本已改为以自身所在目录为工作根目录（`BASE = Path(__file__).resolve().parents[1]`），**不依赖 `/workspace` 路径**，解压到任意目录都能运行。

### 步骤 2：准备 Python 环境

需要 Python 3.10 或更高版本：

```bash
python3 --version
python3 -m pip install --upgrade requests pandas openpyxl akshare yfinance beautifulsoup4 lxml
```

如系统 Python 受外部管理限制（Debian/Ubuntu 22.04+ 常见），建议建独立虚拟环境：

```bash
python3 -m venv /opt/buffett_scan_venv
/opt/buffett_scan_venv/bin/pip install requests pandas openpyxl akshare yfinance beautifulsoup4 lxml
```

### 步骤 3：准备研究代理

主控制器通过 WorkBuddy CLI 启动研究 worker，逐家公司联网核验并写回结构化 JSON：

```bash
codebuddy --version
codebuddy login     # 按提示完成登录
```

如果实体机不使用 WorkBuddy CLI，可改为你自己的代理入口：打开 `scripts/persistent_scan.py`，替换 `run_job()` 与 `run_maintenance()` 中的 `cmd` / `prompt` 调用命令。输出仍须是包含规定字段的 JSON 对象，字段名与校验规则见 `merge_result()`：

```
code,name,market,review_date,verdict,business,moat,management,risks,
valuation,next_action,sources,munger_falsification,ajit_stress
```

要求：`sources` 至少 2 条真实 URL，`munger_falsification` 至少 3 条，`ajit_stress` 含 `extreme/liquidity/position_cap`。

### 步骤 4：先做只读校验

```bash
cd /opt/buffett_scan_global
python3 scripts/persistent_scan.py status
python3 scripts/persistent_scan.py plan

for m in hk us vn my; do
  printf "%s 已深研=%s\n" "$m" "$(wc -l < "$m/research_notes.jsonl")"
done
```

`status` 中的 `pending` 包含研究任务和 4 项维护任务，比纯研究队列多 4；以 `PENDING_TASKS.csv` 的 `type` 列区分。

### 步骤 5：前台试跑一条（可选但推荐）

先确认代理、网络和写回链路都通：

```bash
cd /opt/buffett_scan_global
python3 scripts/persistent_scan.py once
```

成功后 `logs/daemon.log` 会出现「已原子合并 ...」，对应市场 `research_notes.jsonl` 行数加 1。确认无误后再交给 systemd 常驻。

---

## 三、systemd 常驻部署（Linux）

这一层是迁移的核心目的：由操作系统负责拉起和重启，**不再依赖任何会话或后台任务**，机器重启、进程异常退出都能自动恢复。

### 1. 创建 service 文件

假设运行用户是 `ubuntu`，目录是 `/opt/buffett_scan_global`，Python 是 `/usr/bin/python3`。按实际环境替换 `<USER>`、`<DIR>`、`<PYTHON>`：

```bash
sudo tee /etc/systemd/system/buffett-scan.service > /dev/null <<'EOF'
[Unit]
Description=Buffett Global Value Scan Watchdog
Documentation=file:///opt/buffett_scan_global/MIGRATION.md
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<USER>
WorkingDirectory=<DIR>
Environment=PYTHONUNBUFFERED=1
Environment=PYTHONIOENCODING=utf-8
ExecStart=<PYTHON> <DIR>/scripts/scan_watchdog.py
Restart=always
RestartSec=10
KillMode=process
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
EOF
```

一个填写好的示例（用户 `ubuntu`、目录 `/opt/buffett_scan_global`、系统 Python）：

```bash
sudo tee /etc/systemd/system/buffett-scan.service > /dev/null <<'EOF'
[Unit]
Description=Buffett Global Value Scan Watchdog
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/buffett_scan_global
Environment=PYTHONUNBUFFERED=1
Environment=PYTHONIOENCODING=utf-8
ExecStart=/usr/bin/python3 /opt/buffett_scan_global/scripts/scan_watchdog.py
Restart=always
RestartSec=10
KillMode=process
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
EOF
```

> 若使用虚拟环境，把 `ExecStart` 改成 `/opt/buffett_scan_venv/bin/python /opt/buffett_scan_global/scripts/scan_watchdog.py`。  
> `codebuddy` CLI 需在 `<USER>` 的登录环境中可用；如 systemd 下找不到，可在 `[Service]` 加 `Environment=PATH=<codebuddy所在目录>:/usr/local/bin:/usr/bin:/bin`，或直接写 `ExecStart` 的绝对路径。

### 2. 启用并启动

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now buffett-scan
sudo systemctl status buffett-scan --no-pager
```

### 3. 验证自愈能力

```bash
# 查看主控制器心跳
cd /opt/buffett_scan_global && python3 scripts/persistent_scan.py status

# 人为杀掉主控制器，看门狗应在 15 秒内重新拉起
pkill -f 'persistent_scan.py run'
sleep 20
python3 scripts/persistent_scan.py status      # heartbeat 应为最新时间

# 人为重启看门狗，systemd 应自动恢复
sudo systemctl restart buffett-scan
sudo systemctl status buffett-scan --no-pager
```

看到 `heartbeat` 持续更新、`logs/daemon.log` 有新增「已原子合并」记录，即迁移成功。

---

## 四、日常运维命令

```bash
# 服务状态
sudo systemctl status buffett-scan --no-pager
sudo journalctl -u buffett-scan -n 50 --no-pager

# 扫描进度
cd /opt/buffett_scan_global && python3 scripts/persistent_scan.py status

# 各市场结果行数
for m in hk us vn my; do
  printf "%s %s\n" "$m" "$(wc -l < "$m/research_notes.jsonl")"
done

# 心跳与合并日志
tail -n 20 logs/daemon.log
tail -n 20 logs/watchdog.log

# 暂停 / 恢复
touch /opt/buffett_scan_global/STOP_DAEMON     # 有序停止
rm   /opt/buffett_scan_global/STOP_DAEMON     # 恢复
sudo systemctl stop buffett-scan              # 连 systemd 一起停
sudo systemctl start buffett-scan
```

---

## 五、验收口径（重要）

1. **不要只看“队列剩余 0”**。必须对比 `research_notes.jsonl` 中**唯一 code 数**与 `MIGRATION_SUMMARY.json` 的基线（180 家），并确认 112 条研究任务 + 4 项维护任务全部完成。
2. 4 项维护任务定义见 `scripts/persistent_scan.py` 的 `maintenance_jobs()`：
   - `hk:audit:top120`：港股 120 只通过者补审计财报
   - `my:audit:98`：马来 98 只补审计 OCF 与成交额
   - `vn:expand:quotes30`：越南行情样本核验（不冒充财务扩池）
   - `us:expand:sec700`：美股 SEC 样本扩至 700 家
3. 只有上述全部完成，且财报二次核验、市场覆盖缺口补齐，才能宣布四市场扫描整体完成。越南、马来当前队列虽已到末尾，仍不等于全市场覆盖完成。
4. 研究结论为价值投资底稿，不构成买卖建议；所有财务数据须来自真实来源，缺口如实写「超出能力圈」。

---

## 六、常见问题

| 现象                                        | 原因与处理                                                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------- |
| systemd 显示 `codebuddy: command not found` | 服务环境 PATH 不含 CLI，按上文补 `Environment=PATH=...` 或改用绝对路径                                      |
| `heartbeat` 长时间不更新                        | 单个研究任务最长 20 分钟（`CHILD_TIMEOUT=1200`），先查 `daemon_runs/*.log`；超过 20 分钟可重启服务                 |
| 结果重复写入                                    | 正常不会：`merge_result()` 按 code 去重且原子替换；如手动合并过请先核对唯一 code 数                                  |
| 想换 LLM 或代理                                | 改 `run_job()` / `run_maintenance()` 命令，保持输出 JSON 字段与校验规则不变                                |
| Windows 主机                                | 原生无 systemd，可放入 WSL2 按上文部署；或用「任务计划程序」每 5 分钟执行 `python3 scripts/scan_watchdog.py` 的存活巡检    |
| macOS 主机                                  | 用 `launchd`（`~/Library/LaunchAgents/*.plist`）替代 systemd，`RunAtLoad` + `KeepAlive` 设为 true |

---

## 七、迁移包清单

| 文件 / 目录                  | 说明                                 |
| ------------------------ | ---------------------------------- |
| `MIGRATION.md`           | 包内简版说明（与本文档互为参照）                   |
| `PENDING_TASKS.csv`      | 112 条研究 + 4 条维护任务明细                |
| `MIGRATION_SUMMARY.json` | 进度统计与待办明细 JSON                     |
| `daemon_state.json`      | 检查点与队列，已清除运行态                      |
| `hk/ us/ vn/ my/`        | 各市场筛选底稿、进度与 `research_notes.jsonl` |
| `scripts/`               | 主控制器、看门狗、筛选与扩池脚本（已改为相对路径）          |
| `logs/`                  | 历史心跳与续接记录                          |
| `progress_materials/`    | 观察池 CSV/HTML、科技部名单、跟踪清单、巴芒原则卡等     |

*有意排除约 1.4 GB 的 SEC 原始缓存（`us/facts_*.json`、`quote_*.json`）与历史代理日志，可由脚本重新生成，不影响续跑。*
