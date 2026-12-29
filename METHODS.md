# 评测方法与复算

[返回项目首页](README.md) · [逐回合记录](trials.csv) · [测量摘要](measurements.csv)

## 哪些条件彼此可比

- **参考组**含 5 个场景种子，每个种子下两种摆法、两本目标书，共 20 回合。每对目标共享同一初始布局，所以只有 10 个不同的初始布局。沿用同一预训练策略检查点、推理精度、指令模板和固定动作噪声种子，物理在模型预测期间暂停。
- **配对组**选取前两个场景种子，按种子、目标和摆法一一匹配。16 个条件中复用 8 条参考记录和 2 条先前的左移无外力记录，另补 6 条左移记录。表中共 20 + 8 = 28 个回合。配对扩展未增加 16 次独立运行。
- **位姿**指仿真中机械臂根部固定的位置。左移沿横向平移 0.02 米，书架保持不动，前、上相机随基座，腕部相机随运动链。大部分机械臂连杆碰撞在原场景中关闭。没有模拟车轮接近、制动或整机避碰。
- **标签**中 S1 至 S5 对应不同的布局随机种子，A、B 代指两本书。same 和 swap 指两本书的原始和互换摆法。匿名标签只用于相同条件的匹配。

## 何时算通过

每个回合最多 200 个控制步。目标书在仿真世界坐标中的 x < 0.34 m、z > 0.20 m，夹爪关节读数 > 0.010 m，另一本书相对初始位置的三维位移 < 0.02 m，四项需同时满足。这些阈值来自原评测，没有依据结果重新选择。它们不能证明整本书完全离架。

首次达标时停止生成新动作，保持最后的执行器目标，继续推进 1 秒仿真物理，每个物理步都检查相同判据。

| 字段 | 解释 |
|---|---|
| first_step | 首次满足全部条件的控制步，空白表示到上限仍未达标 |
| hold_1s | pass 为全秒满足，loss 为期间至少一次丢失，not_reached 为未进入保持 |
| first_loss_ms | 从保持开始到首次丢失判据的仿真毫秒数，仅 loss 有值 |

保持通过率用所有任务作分母。左移组为 5/8。若问题变成“已达标的任务里有多少保持住了”，答案是 5/6。第 72 步达标的案例在保持 5 毫秒后丢失判据，这个信号本身不能证明掉书。

## 只读复算

将两个 CSV 放在同一目录。用 Python 3 在该目录运行下段示例即可复算指标。只使用本页给出的文本表，不接触设备，也不加载模型。

```python
import csv
from statistics import median

def read_csv(name):
    with open(name, encoding="utf-8", newline="") as f:
        return list(csv.DictReader(f))

trials = read_csv("trials.csv")
def by_pose(pose):
    rows = [r for r in trials if r["pose"] == pose]
    indexed = {(r["seed"], r["target"], r["layout"]): r for r in rows}
    assert len(indexed) == len(rows)
    return indexed

ref, left = by_pose("reference"), by_pose("left_2cm")
assert len(ref) == 20 and len(left) == 8 and left.keys() <= ref.keys()
for group in (ref, {k: ref[k] for k in left}, left):
    hits = sum(bool(r["first_step"]) for r in group.values())
    held = sum(r["hold_1s"] == "pass" for r in group.values())
    print(len(group), hits, held)

times = [r for r in read_csv("measurements.csv") if r["unit"] == "s"]
cpu, = [float(r["value"]) for r in times if r["series"] == "CPU"]
warm = [float(r["value"]) for r in times if r["metric"].startswith("warm_")]
assert len(warm) == 3
print(round(cpu / median(warm), 2))
```

输出应依次为 `20 20 20`、`8 8 8`、`8 6 5` 和 `13.89`。前三行依次列出总数、首次达标数和连续保持通过数，末行为同机推理耗时比。

## 设备测量的范围

1. 同一机载设备上用 FP32、同一输入、同一噪声、同一权重比较一次 50 步动作块预测。另列 GPU 首次预测，未计入热态中位数。CPU 参考仅一次，GPU 热态三次，不能据此估计持续吞吐量。浮点输出最大绝对差约 5.66 × 10⁻⁷，按原容差检查通过。模型量纲下的误差不能替代关节执行误差。
2. 空场两轮各 200 步。每步发送后取第二关节目标与即时反馈之差的绝对值，再取每轮最大值。时间对齐、控制响应等因素都会影响这个数值，未做稳态误差判定。六轴回基准不代表夹爪状态完全一致。
3. 两条 RGB-D 记录分别含 263、358 组已记录的彩色、对齐深度和原生深度图。三个手工多边形样例来自第一条首帧、第二条首帧和第二条第 65 号帧。深度非零比例是多边形内非零像素数除以像素总数，不能代表深度准确率或全序列平均数。
4. 以上各项是不同阶段的独立核查。空场试验用一路彩色图像并屏蔽另两路输入。后续 RGB-D 采集与模型尝试单独记录，尚无可报告的实机取书成功率。仓库可以复算摘要，无法据此重跑原仿真或实机。
