# ChartPanel 图表系统

`core.ChartPanel` 是 matplotlib / pyqtgraph 双引擎的统一抽象层。**所有传感器模块的图表一律通过 `ChartPanel` 绘制**，禁止直接使用 matplotlib `Figure`/`FigureCanvas` 或 pyqtgraph `PlotWidget`——绕过抽象会导致设置页引擎热切换对该模块失效。

## 引擎选择与热切换

- 构造时读 `app_cfg.chartEngine` 并经 `resolve_chart_engine()` 按可用性解析；配置的引擎被卸载时自动降级到另一个。
- `set_engine(engine)`：运行时重建底层控件并**重放最近一次提交的事务**（内部缓存 `_last`），切换引擎曲线不丢。
- 设置页与 `MainWindow.change_chart_engine` 都以 `chart_engine_available()` 守卫，未安装引擎的切换请求被拒绝（设置页中该选项灰显并标注「未安装」）。

| 引擎 | 特点 |
|------|------|
| matplotlib（默认） | 静态渲染、出版级美观；字体（微软雅黑）在 `core.py` 全局设置 |
| pyqtgraph | 高性能交互，内置缩放/平移，悬停数值标签 |

## 事务式绘制 API

绘制必须在 `begin()` 与 `end()` 之间进行，`end()` 时一次性提交渲染。引擎差异（matplotlib「清空-重建-绘制」全量流程 vs pyqtgraph `setData` 增量）由面板内部吸收。

```python
c = ChartPanel(n_plots=1)            # n_plots=2 时上下双子图

c.begin()                             # 开启一次绘制事务
c.plot(x, y, color='#0078d4', width=2, label='温度', index=0)
c.hline(7.0, color='r', style='dash', alpha=0.5, label='中性')   # 水平参考线
c.set_labels('时间 (秒)', 'pH值')     # 轴标签（index 指定子图）
c.set_title('滴定曲线')
c.set_xlim(0, 60)                     # 可选，默认自动范围
c.set_ylim(0, 14)
c.legend()                            # 有 label 的曲线进图例
c.end()                               # 提交渲染
```

### API 一览

| 方法 | 说明 |
|------|------|
| `begin()` | 开启事务 |
| `plot(x, y, color, width, label, index)` | 画曲线；`index` 寻址多子图 |
| `hline(y, color, style, alpha, label, index)` | 水平参考线 |
| `set_labels(xname, yname, index)` | 轴标签 |
| `set_title(title, index)` | 子图标题 |
| `set_xlim(a, b)` / `set_ylim(a, b)` | 范围（不调用则自动） |
| `legend(index)` | 图例 |
| `end()` | 提交渲染（并缓存事务供引擎切换重放） |
| `clear_chart()` | 清空图表与悬停记录 |
| `apply_chart_theme(dark)` | 切换亮/暗配色（双引擎均生效） |
| `set_engine(engine)` | 热切换引擎并重放 `_last` 事务 |

颜色写法：单字母缩写（`'r'`/`'b'` 等）与 `'#rrggbb'` 均可，面板内部把缩写规范为十六进制（pyqtgraph 不识别缩写）。

## 悬停交互（pyqtgraph）

- 鼠标移动时自动定位最近数据点：垂直虚线指示线 + 跟随标签（横轴名/时间 + 各曲线数值）。点靠近上沿时标签翻到下方防出界。
- 最近点定位对时间序列（横坐标递增）走**二分查找**（5 万点单次 < 0.1ms），非递增序列退回线性扫描。
- 面板记录最近悬停位置（`_pg_hover_view`），每次 `_commit_pg` 高频重绘后在新数据上重新定位恢复——实时采集时鼠标不动，标签也持续显示且数值跟随最新数据，不随重绘闪烁消失。
- 主题切换时按新配色重建悬停元素；多子图场景自动迁移；`clear_chart()` 清除记录。

## 图例管理（内部细节，二次开发需知）

- pyqtgraph 图例条目每次重绘前显式 `legend.clear()`——旧版 pyqtgraph 的 `pi.clear()` 不清图例，实时更新会无限累积条目。
- **参考线（InfiniteLine）不得直接加入图例**：它没有 `opts` 属性，旧版 pyqtgraph 的 `ItemSample.paint` 会崩溃并拖垮整棵控件树的绘制链（图表异常、点击后界面空白）。图例样本用同款画笔的空 `PlotDataItem` 代替。

## 引擎缺失时的优雅降级

- `CHART_ENGINE_AVAILABLE`：core 导入时用 `importlib` 探测一次的引擎可用性字典（损坏的安装同样视为不可用）。
- `chart_engine_available(engine)`：查询接口。`resolve_chart_engine(engine)`：把期望引擎解析为实际可用引擎，两个都缺返回 `None`。
- 占位模式（`_engine is None`）：`_build_placeholder_widget()` 显示「未检测到图表引擎」提示（含安装命令）；绘制 API 变为空操作（事务仍记录到 `_last`）；`clear_chart()` / `apply_chart_theme()` / `set_engine()` 全部安全。数据采集、保存等其余功能不受影响。

## 多子图示例

```python
self.chart = ChartPanel(n_plots=2)    # 位移 + 速度上下双图

c = self.chart
c.begin()
c.plot(t, x, color='#0078d4', label='位移', index=0)
c.set_labels('时间 (s)', '位移 (cm)', index=0)
c.plot(t, v, color='#e74c3c', label='速度', index=1)
c.set_labels('时间 (s)', '速度 (cm/s)', index=1)
c.legend(index=0); c.legend(index=1)
c.end()
```
