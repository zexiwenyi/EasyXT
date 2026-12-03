# EasyXT · 中文使用说明

> 面向 miniQMT/xtquant 的模块化量化交易工具集，把 API 封装、回测、因子分析、策略示例与 GUI 拆成低耦合模块，按需选用。
>
> 来源仓库：https://github.com/zexiwenyi/EasyXT ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-06-20 ｜ 文件数：611

## 一、这是什么

`EasyXT` 不是单一框架，而是一套围绕 miniQMT 的 `xtquant` 二次开发工具集。核心库 `easy_xt` 把复杂的 QMT 接口封装成简洁的 Python API；`easyxt_backtest` 提供可独立使用的回测框架；`101因子平台` 是基于 Streamlit 的因子研究 Web 应用；`strategies` 收录雪球跟单、网格交易、通达信预警等实战策略，另有 `学习实例` 教学案例与 GUI 应用。项目强调"按需选用、低耦合、清晰边界"，适合从入门学习到策略工程化的连续使用。

## 二、核心机制

- **模块化分层**：`easy_xt`（核心库，无其他模块依赖）、`easyxt_backtest`（回测，不依赖因子平台）、`101因子平台`（完全独立的 Web 应用）、`strategies` 与 `学习实例`（依赖 `easy_xt`）。
- **统一 API 入口**：`from easy_xt import get_api` / `EasyXT()` 获取数据与交易接口，屏蔽 QMT 参数差异；支持行情、财务、指数成分股、下单、持仓查询等。
- **特殊版 xtquant**：项目只支持从 releases 下载的特定版本 `xtquant.rar`，不能用 pip 官方版，否则会出现 `cannot import name 'datacenter' from 'xtquant'`。
- **数据源自动降级**：本地 QMT → xqshare 远程 → TDX（通达信）→ Eastmoney（东方财富）；Mac/Linux 通过 `xqshare` 远程客户端访问 Windows 上的 QMT。
- **数据与回测加速**：Tushare 数据下载命令支持增量更新；DuckDB 可选，用于市值/日线本地存储，指定 `duckdb_path` 可显著提速。
- **辅助能力**：QMT 自动登录（含验证码识别，`pywinauto` + `pyautogui`）、监控服务、诊断脚本、JQ2QMT / QKA 聚宽策略迁移服务。

## 三、目录结构

```
EasyXT/
├── easy_xt/                     # 核心 API 封装库（可独立使用）
├── easyxt_backtest/             # 回测框架（可独立使用）
├── 101因子/101因子分析平台/     # Streamlit 因子研究 Web 应用
├── strategies/                  # 策略集合：雪球跟单、网格、通达信预警、jq2qmt
├── 学习实例/                    # 教学案例：01_基础入门.py 等
├── core/auto_login/             # QMT 自动登录模块
├── data_manager/ factors/       # 数据管理与因子模块
├── gui_app/                     # GUI 应用主窗口
├── tushare_manager/             # Tushare 数据下载与管理
├── tools/                       # 诊断、演示与 DuckDB 初始化工具
├── config/ docs/ PYPlugins/     # 配置、文档与插件
├── .env.example                 # Token 与自动登录配置模板
├── requirements.txt             # 依赖列表
├── run_gui.py / start_qmt.py / start_monitor.py  # 各类启动脚本
├── INSTALL.md / SETUP_GUIDE.md / ARCHITECTURE.md / PATH_GUIDE.md  # 详细文档
└── xtquant/                     # 需手动放置的特殊版本（README 说明）
```

## 四、快速开始

环境要求：Python 3.9+、Windows（Mac/Linux 需 xqshare）、已安装 QMT 或 miniQMT 客户端。

```bash
# 克隆时加 --recursive，否则 code_converter/ 子模块为空
git clone --recursive https://github.com/zexiwenyi/EasyXT.git
cd EasyXT
git submodule update --init
```

1. 从 `https://github.com/quant-king299/EasyXT/releases/tag/v1.0.0` 下载 `xtquant.rar`，解压到项目根目录，形成 `xtquant/`；也可解压到自定义目录后设置 `XTQUANT_PATH`。
2. 安装核心库并验证：

```bash
python -c "from xtquant import xtdata; print('xtquant OK')"
pip install -e ./easy_xt
python -c "from easy_xt import get_api; print('easy_xt OK')"
```

3. 最小使用示例：

```python
from easy_xt import get_api

api = get_api()
data = api.get_price(['000001.SZ'], start='20240101', period='1d')
print(data)
```

4. 按需启用扩展（可选）：

```bash
# Windows PowerShell：把项目根目录加入 PYTHONPATH 以使用回测框架
$env:PYTHONPATH += ";C:\path\to\EasyXT"

# Tushare 数据：复制 .env.example 为 .env 并填写 TUSHARE_TOKEN
python -m tushare_manager.download_basic_data --all
python tools/setup_duckdb.py

# 因子平台
cd 101因子/101因子分析平台
python 启动增强版.py
```

5. 新手路线：`学习实例/01_基础入门.py` → `02_交易基础.py` → `04_策略回测.py`；完整说明见 `SETUP_GUIDE.md` 与 `docs/assets/TROUBLESHOOTING.md`。

## 五、注意事项

- **实盘警告**：本项目仅供学习和研究使用，不构成投资建议。真实交易风险自负，建议先在 QMT 模拟环境测试，控制仓位并设置止损止盈。
- **xtquant 版本**：必须使用项目 releases 中的特殊版本；pip 官方版会导致导入错误，排查见 `SETUP_GUIDE.md#1-xtquant-配置`。
- **敏感信息**：`.env` 中的 `TUSHARE_TOKEN`、QMT 账号密码等不要提交到 Git；原 README 的自动登录示例中含 `QMT_USER_ID=8888499999`、`QMT_PASSWORD=your_password` 占位值，实际使用时务必替换并忽略该文件。
- **仓库关系**：原 README 的项目主页、issues 与 xtquant 下载地址均指向 `https://github.com/quant-king299/EasyXT`，`code_converter/` 子模块上游为 `quant-king299/JQ2PTrade`，xqshare 支持来自贡献者 `jasonhu`。本仓库很可能是该项目的 fork 或转存，引用时请注明上游出处；本说明中的克隆地址已替换为当前仓库。
- **文档规模**：原 README 约 15.9K 字符，本说明按章节提炼核心；安装细节、数据下载速查表与 FAQ 请以原仓库文档为准。
- **合规**：使用数据源与自动交易功能时，请遵守相关法律法规和交易所规则。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/EasyXT
- 原 README 指向的上游项目：https://github.com/quant-king299/EasyXT
- 项目网站：https://www.ptqmt.com
