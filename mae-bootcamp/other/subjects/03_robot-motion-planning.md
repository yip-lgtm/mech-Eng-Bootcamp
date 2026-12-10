# 03 Robot Motion Planning

> 自學指南｜Self-study guide. 本頁是 `other/subjects/` 的課程指南，不是 CUHK 正式課程大綱。它把幾何建模、可行性搜尋、動力學可執行性和回授執行串成一條學習路徑。Penn 的 MEAM 620 曾以運動學、組態空間、離散搜尋、取樣式規劃、微分約束及回授規劃組織相關主題。[1]

## 學習成果與先備知識

完成本指南後，學習者應能把機器人與環境寫成狀態空間問題，建立組態空間障礙集合；在網格上實作 BFS、Dijkstra 與 A*，並說清楚啟發式的可採納條件；實作具碰撞檢查的 RRT；分辨可行性、機率完備性與漸近最優性；為移動機器人或機械臂說明幾何路徑如何轉成符合速度、加速度限制的軌跡，並規劃感測、回授與重規劃流程。

建議先備：Python 3、向量與矩陣、基本機率、圖搜尋、剛體位姿概念。每週約 4–6 小時；以下 12 週是自學安排，不是任何大學的官方週次。

## 12 週路線圖

| 週次 | 主題與工作 | 可檢查成果 |
|---|---|---|
| 1 | 問題定義；狀態、動作、起點、目標、障礙與成本 | 一頁問題規格，含單位與假設 |
| 2 | 組態空間 C；平移障礙膨脹；圓盤機器人幾何 | 手繪工作空間與 C-space 障礙對照 |
| 3 | 網格圖、BFS、Dijkstra | 在 20×20 地圖輸出可行路徑與成本 |
| 4 | A*、可採納啟發式、tie-breaking | 比較節點擴展數，證明 Manhattan heuristic 下界 |
| 5 | 碰撞檢查、線段離散化、解析碰撞測試 | 障礙邊界案例測試至少 6 組 |
| 6 | PRM 與多查詢情境 | 同一場景多個起終點的路網實驗 |
| 7 | RRT 與探索偏置 | 2D 障礙場景，固定 seed，記錄成功率 |
| 8 | RRT-Connect、路徑簡化與代價 | 對比首次可行路徑與簡化後長度 |
| 9 | RRT*、PRM* 與漸近最優性 | 隨樣本數繪製 best-so-far 路徑成本 |
| 10 | 非完整約束與 kinodynamic planning | 比較全向與最小轉彎半徑車輛路徑 |
| 11 | 動態障礙、時空規劃、重規劃 | 障礙移動時，展示安全停車與重新規劃 |
| 12 | 整合、測試與報告 | 可重現專題：地圖、指標、失敗案例、影片或圖 |

## 5MM：五個心智模型

### 1. 規劃在組態空間發生

**English.** A robot configuration is a point in a state space, not merely the robot’s position in the workspace. For a planar rigid body, `q=(x,y,θ)` and the configuration space is `SE(2)`. A collision-free path is a continuous map `σ:[0,1]→C_free` with `σ(0)=q_start` and `σ(1)=q_goal`. For a translating disk of radius `r` and a workspace obstacle `O`, the forbidden center positions are the Minkowski sum `O_C = O ⊕ B_r`.

**中文。** 規劃的節點代表機器人的完整組態，而不一定只是位置。平面剛體要同時記錄 `(x,y,θ)`。若機器人是半徑 `0.20 m` 的圓盤，半徑 `0.10 m` 的圓障礙膨脹後，中心必須距障礙中心至少 `0.30 m`。組態空間把「機器人有尺寸」轉成「點不能進入膨脹障礙」；非圓形或會轉向的機器人則要處理姿態依賴的碰撞幾何。[2]

### 2. 離散搜尋的保證來自圖與成本定義

**English.** BFS is optimal only when every edge has equal cost. Dijkstra handles nonnegative edge costs. A* uses `f(n)=g(n)+h(n)`; if `h` never overestimates the remaining optimal cost, graph-search A* with correct reopening/consistency handling can return an optimal path. On a 4-connected grid with unit moves, Manhattan distance is admissible. With diagonal moves of cost `√2`, use the octile lower bound rather than plain Manhattan distance.

**中文。** BFS 的最短是「邊數最少」，不必然是距離最短。A* 的 `g` 是已走成本，`h` 是剩餘成本下界。20×20、每格 `0.10 m` 的四連通地圖上，從 `(1,1)` 到 `(8,6)` 的 Manhattan 距離是 `12` 格，即 `1.20 m`；任何障礙只會令真實路徑更長。若對角步成本不一致，啟發式也必須配合成本模型。

### 3. 取樣器探索的是可行連通性

**English.** PRM builds a graph for repeated queries; RRT grows a tree for a single query. In RRT, a random sample biases expansion toward unexplored regions through nearest-neighbor extension. “Probabilistically complete” means the probability of finding a path approaches one as samples grow, under stated assumptions and for robustly feasible problems; it is not a finite-time guarantee. LaValle introduced RRT in June 1998 and published technical report TR 98-11 in October 1998.[3]

**中文。** RRT 每次抽樣後，從樹中最近的節點朝樣本方向延伸有限距離，再檢查新邊是否碰撞。窄通道可能使抽樣效率很低。機率完備不是「每次都成功」，而是在假設成立、解有足夠間隙且抽樣持續增加時，失敗機率趨近零。PRM 適合環境固定而查詢多次；RRT 常適合單次起終點問題。[2][3]

### 4. 可行不等於最優，也不等於可執行

**English.** Basic RRT seeks a feasible path, not a shortest one. Karaman and Frazzoli showed in 2011 that RRT is not asymptotically optimal in general, and introduced RRT* and PRM* with asymptotic-optimality guarantees under their assumptions.[4] A geometric path also omits timing and actuator limits. A valid deployment pipeline must check collision, kinematic/dynamic constraints, time parameterization, tracking error, and the robot’s actual scene.

**中文。** 第一條找到的路徑可能繞遠，而且折線轉角可能無法由有速度與加速度限制的機器人追蹤。RRT* 可隨樣本增加改善成本，但理論上的漸近最優不代表有限時間必得全域最短，也不代表軌跡已符合硬體限制。MoveIt 的 OMPL 介面會用離散狀態檢查運動邊；檢查解析度太粗會漏掉小障礙，太細則會拖慢規劃。[4][5]

### 5. 規劃是閉迴路系統中的一層

**English.** A plan is made against a model and a snapshot of the world. Execution faces sensing noise, latency, model error, and moving obstacles. Replanning alone does not ensure safety: the system needs state estimation, collision margins, bounded stopping behavior, and a policy for stale plans. LaValle’s text distinguishes open-loop plans from feedback plans that respond to execution deviations.[2]

**中文。** 規劃器產生的是模型下的候選行動，不是對真實世界的承諾。實機系統應持續估計位姿、更新障礙、監測追蹤偏差；在新路徑確認前，採取安全停車或可驗證的避障策略。評估結果時要分開報告規劃時間、碰撞、路徑成本、軌跡追蹤誤差與任務成功率。

## 3DG：三個設計分歧

### 1. 格點搜尋 vs. 連續取樣

**格點觀點：** A* 可重現且能在離散圖上提供最優性，但格距決定計算量與幾何誤差。窄通道可能被格點封死。**取樣觀點：** PRM/RRT 不必預先枚舉整個高維空間，卻有隨機波動與狹窄可行區域效率問題。選擇要依維度、地圖重用次數、可接受解析度和保證需求，而非只比單次執行速度。[2][5]

### 2. 快速找到解 vs. 持續改善解

**RRT 觀點：** 優先取得可行路徑，簡單且常很快。**RRT* 觀點：** 額外鄰域連接與重接成本換取漸近最優保證。Karaman 與 Frazzoli 的分析指出，經典 RRT 的成本一般不會收斂到最優成本；RRT*、PRM* 在其條件下會漸近收斂。[4] 即時任務應以截止時間、最壞情形及可接受次優差距作決策，不能把「最優」當作免費特性。

### 3. 幾何規劃 vs. 動力學可行規劃

**幾何觀點：** 在 C-space 避開障礙，快速回答「能否連通」。**動力學觀點：** 狀態要納入速度等變數，控制輸入遵守 `ẋ=f(x,u)` 與限制，解才可能被實際執行。全向點機器人能原地改向；最小轉彎半徑 `ρ=0.50 m` 的車輛不能。前者簡化規劃，後者計算較重但更貼近硬體。[1][2]

## 10Q：由淺入深

1. What is a configuration? **Answer / 答：** 能唯一決定機器人幾何姿態的廣義座標；平面剛體是 `(x,y,θ)`。
2. 為何用 C-space obstacle 而不是把機器人當點？**答：** 把機器人形狀與障礙膨脹合併，避免中心點安全但本體碰撞。
3. BFS、Dijkstra、A* 各在甚麼成本條件下適用？**答：** BFS 等成本邊；Dijkstra 非負成本；A* 另用可採納啟發式引導搜尋。
4. 四連通格點上 `(1,1)` 到 `(8,6)`、格距 `0.10 m` 的障礙自由下界是多少？**答：** `(|8−1|+|6−1|)×0.10=1.20 m`。
5. RRT 的 nearest 與 steer 分別做甚麼？**答：** 找樹中離樣本最近的節點；限制延伸距離產生新候選狀態。
6. 為何只檢查 RRT 邊的兩端點不夠？**答：** 線段中段可能穿越障礙，必須做連續或足夠密的邊碰撞檢查。
7. 「機率完備」是否代表一秒內必找到路？**答：** 否；它描述樣本數增加時的漸近成功機率，不提供固定時間保證。
8. RRT* 相對基本 RRT 多付出甚麼？**答：** 鄰近節點選父節點及重接樹枝的計算，換取漸近改善路徑成本的性質。
9. 為何最短幾何路徑未必是最快或安全的實際軌跡？**答：** 未含速度、加速度、曲率、制動距離、動態障礙與追蹤誤差。
10. 動態障礙環境要增加哪些設計？**答：** 時間狀態或短時域重規劃、即時感知、安全停車條件及延遲測試；只重用靜態路徑不足。

## 5DD：深入理解

### 1. C-space 幾何與 Minkowski 和

**English.** Let a robot body be `A` and an obstacle be `O`. A translation `t` is in collision when `(A+t)∩O≠∅`. Equivalently, the forbidden translations are `O⊕(−A)`. For a disk, `−A=A`, so expanding each obstacle by the robot radius reduces the robot to a point. This derivation explains why a clearance margin must include robot footprint and uncertainty rather than only sensor-point distance. In orientation-varying problems, the obstacle slice depends on `θ`, so a 2D inflated map is not generally exact.

**中文。** 設機器人形狀為 `A`、障礙為 `O`。平移量 `t` 發生碰撞的條件是 `(A+t)∩O≠∅`，等價於 `t∈O⊕(−A)`。圓盤對稱，因此可把障礙膨脹半徑 `r`，再把圓盤中心當點規劃。這個轉換只在幾何模型及姿態假設吻合時成立；長方形機械臂連桿旋轉時，障礙截面會隨角度變，不能僅靠固定 2D 膨脹圖代表。

### 2. A* 保證取決於啟發式與圖模型

**English.** A* orders frontier nodes by `f=g+h`. For 4-connected unit-cost grids, `h=|x−x_g|+|y−y_g|` is admissible because every legal move changes at most one coordinate by one. If a move costs `0.10 m`, multiply grid distance by `0.10 m`. With diagonal moves, Manhattan distance may overestimate; for costs `1` and `√2`, the octile lower bound is `max(dx,dy)+(√2−1)min(dx,dy)`. Optimality is only with respect to the graph and edge costs supplied, not automatically the continuous robot problem.

**中文。** A* 的正確性不由演算法名稱保證，而由圖、邊權重、啟發式和搜尋處理方式共同決定。四連通每步成本 `0.10 m` 時，Manhattan heuristic 乘以 `0.10 m` 是合法下界。若可以斜走，必須以斜向成本建立下界。即使圖上找到最優路徑，粗格點仍可能錯過連續空間中的捷徑或窄通道；結果只是離散模型的最優解。

### 3. 可行路徑、平滑化與控制

**English.** A collision-free polyline is a geometric object. A time-parameterized trajectory `q(t)` must additionally respect limits such as `|q̇_i|≤v_i,max` and `|q̈_i|≤a_i,max`; a car-like robot also has curvature bounds. Smoothing can shorten or round a path, but every changed segment must be rechecked for collision and feasibility. In a feedback system, the controller tracks a trajectory using measured state and must trigger a safe response when tracking error exceeds its envelope.

**中文。** 幾何路徑只列出經過哪些組態，沒有說何時到達、速度多少。時間參數化後，關節需滿足速度與加速度上限；車輛還有曲率限制。平滑化可能穿入障礙或違反曲率，所以每次改動後要重做碰撞與動力學檢查。實機追蹤另需用量測狀態閉迴路修正，並定義誤差過大時減速、停車或重規劃的界線。

### 4. 隨機規劃的保證與實驗設計

**English.** Probabilistic completeness and asymptotic optimality answer different questions. Completeness concerns eventual discovery of a feasible solution. Asymptotic optimality concerns convergence of solution cost toward the optimum as samples increase. Neither claim alone specifies wall-clock performance on a particular robot. Compare planners using identical maps, collision checkers, start-goal pairs, time limits, and random-seed sets; report success fraction, time-to-first-solution, final cost, collision-check count, and variance.

**中文。** 機率完備回答「增加抽樣後，能否找到存在的可行解」；漸近最優回答「樣本增加時，解成本是否趨向最優」。兩者都不是某台電腦上固定秒數的效能承諾。公平比較要固定地圖、碰撞檢查器、起終點及時間上限，並使用多組 random seed。只報最好一次的路徑成本會掩蓋失敗率與變異。

### 5. 動態環境中的計畫有效期

**English.** A path is valid only relative to a world model and time. A moving obstacle turns static collision checking into a space-time question: a robot can pass through a location safely at one time and collide there later. A receding-horizon system repeatedly estimates state, plans over a bounded horizon, executes a short prefix, and replans. It still needs a stopping-distance constraint and a safe fallback if perception or planning misses its deadline.

**中文。** 動態環境下，碰撞不只由位置決定，也取決於抵達時間。機器人可以在障礙尚未到達前通過同一位置，也可能之後相撞。滾動時域方法反覆估計狀態、規劃有限時域，只執行短段再更新；但它仍要確保制動距離與計算截止時間，並在感知失效或規劃超時時有安全退路。

## 10SL：可執行練習與完整解答

以下 10 題由手算到整合。程式以 Python 3 標準函式庫執行；第 1–8 題可在同一個程式區塊中執行。數值採 SI 單位或無因次格點成本，視題目而定。

1. **圓形障礙膨脹。** 障礙半徑 `0.10 m`、機器人半徑 `0.20 m`。算中心點禁入半徑。**解：** `0.10+0.20=0.30 m`。程式輸出此半徑。
2. **Manhattan 下界。** 四連通單位格，起點 `(1,1)`，目標 `(8,6)`。**解：** `12` 格；格距 `0.10 m` 時 `1.20 m`。
3. **BFS 路徑。** 在附程式的小地圖求最少步數。**解：** 使用佇列和父節點回溯；結果包含起點與目標。
4. **Dijkstra。** 邊 `S-A=2, S-B=1, B-A=0.5, A-G=2, B-G=5`。**解：** `S-B-A-G` 成本 `3.5`，低於 `S-A-G=4`。
5. **A* 的估價。** 若目前 `g=0.7 m`，剩餘 Manhattan 下界 `h=1.2 m`，求 `f`。**解：** `1.9 m`。
6. **點與圓碰撞。** 點 `(0.8,0.5)`，膨脹圓心 `(0.5,0.5)`、半徑 `0.3 m`。**解：** 位於邊界；採閉集合安全規則時視為碰撞。
7. **線段離散檢查。** 線段長 `1.0 m`，檢查間距不大於 `0.05 m`。**解：** 至少 20 段、21 個取樣點（含端點）。這仍是離散近似，不是連續碰撞證明。
8. **RRT 延伸。** 最近節點 `(0,0)`、樣本 `(3,4)`、步長 `η=1 m`。**解：** 距離為 `5 m`，新點 `(0.6,0.8)`。
9. **取樣數比較。** 以相同地圖與 30 個 seed 比較 RRT、RRT-Connect 和 RRT*，每次上限 2 秒。**答案檢查：** 報成功率、首次解時間中位數與 IQR、2 秒內最佳路徑成本分布；不可只寫「RRT* 較好」。
10. **整合交付。** 對具障礙 2D 場景提供 A* 與 RRT 基線，再選一個真實平台（Webots、MoveIt/OMPL 或自製模擬器）展示一項限制。**答案檢查：** 路徑每段無碰撞；路徑成本與成功率可重現；若提實機，另列速度/加速度限制與安全停車條件。

```python
"""Small, dependency-free motion-planning exercises. Run: python3 this_file.py"""
from collections import deque
from heapq import heappush, heappop
from math import hypot


def inflate_radius(obstacle_radius, robot_radius):
    return obstacle_radius + robot_radius


def manhattan(a, b, cell=1.0):
    return (abs(a[0] - b[0]) + abs(a[1] - b[1])) * cell


def bfs(grid, start, goal):
    rows, cols = len(grid), len(grid[0])
    queue = deque([start])
    parent = {start: None}
    for_node = ((1, 0), (-1, 0), (0, 1), (0, -1))
    while queue:
        u = queue.popleft()
        if u == goal:
            path = []
            while u is not None:
                path.append(u)
                u = parent[u]
            return list(reversed(path))
        for dr, dc in for_node:
            v = (u[0] + dr, u[1] + dc)
            if (0 <= v[0] < rows and 0 <= v[1] < cols
                    and grid[v[0]][v[1]] == 0 and v not in parent):
                parent[v] = u
                queue.append(v)
    return None


def dijkstra(edges, start, goal):
    graph = {}
    for u, v, w in edges:
        graph.setdefault(u, []).append((v, w))
        graph.setdefault(v, []).append((u, w))
    dist, parent = {start: 0.0}, {start: None}
    heap = [(0.0, start)]
    while heap:
        cost, u = heappop(heap)
        if cost != dist[u]:
            continue
        if u == goal:
            path = []
            while u is not None:
                path.append(u)
                u = parent[u]
            return cost, list(reversed(path))
        for v, w in graph.get(u, []):
            candidate = cost + w
            if candidate < dist.get(v, float("inf")):
                dist[v], parent[v] = candidate, u
                heappush(heap, (candidate, v))
    return float("inf"), None


def astar_cost(start, goal, g, h):
    return g + h


def point_in_closed_circle(point, center, radius):
    return hypot(point[0] - center[0], point[1] - center[1]) <= radius + 1e-12


def segment_sample_count(length, max_spacing):
    # Number of subsegments; sample points include both endpoints.
    from math import ceil
    return ceil(length / max_spacing)


def steer(start, sample, eta):
    dx, dy = sample[0] - start[0], sample[1] - start[1]
    distance = hypot(dx, dy)
    scale = min(eta, distance) / distance
    return start[0] + scale * dx, start[1] + scale * dy


if __name__ == "__main__":
    assert abs(inflate_radius(0.10, 0.20) - 0.30) < 1e-12
    assert abs(manhattan((1, 1), (8, 6), 0.10) - 1.20) < 1e-12
    grid = [[0] * 5 for _ in range(5)]
    grid[1][1] = grid[1][2] = grid[1][3] = 1
    path = bfs(grid, (0, 0), (4, 4))
    assert path is not None and path[0] == (0, 0) and path[-1] == (4, 4)
    assert len(path) - 1 == 8
    edges = [("S", "A", 2), ("S", "B", 1), ("B", "A", 0.5),
             ("A", "G", 2), ("B", "G", 5)]
    cost, route = dijkstra(edges, "S", "G")
    assert cost == 3.5 and route == ["S", "B", "A", "G"]
    assert astar_cost((0, 0), (1, 1), 0.7, 1.2) == 1.9
    assert point_in_closed_circle((0.8, 0.5), (0.5, 0.5), 0.3)
    assert segment_sample_count(1.0, 0.05) == 20
    new = steer((0, 0), (3, 4), 1.0)
    assert abs(new[0] - 0.6) < 1e-12 and abs(new[1] - 0.8) < 1e-12
    print("All motion-planning exercise checks passed; BFS path:", path)
```

## 5MR：本課專屬圖表

### 1. 問題建模：工作空間到 C-space

```mermaid
flowchart LR
    A[Robot geometry A] --> C[Configuration q]
    B[Workspace obstacles O] --> D[Inflate by reflected robot shape]
    D --> E[C-space obstacle O plus minus A]
    C --> F{q in C-free?}
    E --> F
    F -->|yes| G[Search a path sigma]
    F -->|no| H[Reject state]
```

### 2. 演算法選擇決策樹

```mermaid
flowchart TD
    A[Planning query] --> B{Discrete grid model acceptable?}
    B -->|yes| C{Edge costs equal?}
    C -->|yes| D[BFS]
    C -->|no| E{Admissible heuristic available?}
    E -->|yes| F[A-star]
    E -->|no| G[Dijkstra]
    B -->|no| H{Many queries in fixed scene?}
    H -->|yes| I[PRM roadmap]
    H -->|no| J{Need improving path quality?}
    J -->|yes| K[RRT-star or informed variant]
    J -->|no| L[RRT or RRT-Connect]
```

### 3. RRT 單次擴展狀態流程

```mermaid
stateDiagram-v2
    [*] --> Sample
    Sample --> Nearest
    Nearest --> Steer
    Steer --> EdgeCheck
    EdgeCheck --> Reject: collision
    Reject --> Sample
    EdgeCheck --> AddVertex: valid edge
    AddVertex --> GoalTest
    GoalTest --> Sample: not connected
    GoalTest --> Reconstruct: connected
    Reconstruct --> [*]
```

### 4. 路徑到可執行軌跡的交付鏈

```mermaid
flowchart LR
    S[Scene and robot model] --> P[Geometric planner]
    P --> V[Validate every motion edge]
    V -->|invalid| P
    V -->|valid| T[Time parameterization]
    T --> L[Check velocity acceleration curvature]
    L -->|fails| T
    L -->|passes| C[Feedback controller]
    C --> M[Measure tracking and update scene]
    M -->|deviation or obstacle| P
```

### 5. 移動障礙下的滾動時域迴圈

```mermaid
sequenceDiagram
    participant S as Sensors
    participant E as State estimator
    participant P as Planner
    participant C as Controller
    participant R as Robot
    S->>E: timestamped robot and obstacle observations
    E->>P: state estimate and predicted obstacle motion
    P->>P: plan within finite horizon
    P->>C: validated short trajectory prefix
    C->>R: bounded velocity command
    R->>S: new measured motion
    alt obstacle or tracking deviation
        E->>P: updated state and scene
    else safe progress
        E->>P: next planning cycle
    end
```

## 每週進度紀錄

| 週 | 日期 | 狀態 | 證據／筆記 |
|---|---|---|---|
| 1 |  | ☐ |  |
| 2 |  | ☐ |  |
| 3 |  | ☐ |  |
| 4 |  | ☐ |  |
| 5 |  | ☐ |  |
| 6 |  | ☐ |  |
| 7 |  | ☐ |  |
| 8 |  | ☐ |  |
| 9 |  | ☐ |  |
| 10 |  | ☐ |  |
| 11 |  | ☐ |  |
| 12 |  | ☐ |  |

## 建議實作交付物與評量

期末交付一個可重現的規劃實驗。提交問題規格與機器人幾何、場景資料、程式與執行指令、至少三種方法的比較、seed 與時間上限、碰撞檢查解析度、成功率和成本統計，以及一個失敗案例分析。若接入 Webots，提交 world 與控制器；若使用 ROS/MoveIt，提交 robot model、planning group、規劃設定和版本資訊。MoveIt 文件指出 OMPL 提供多種取樣式規劃器，但碰撞檢查及可視化由外部整合元件負責；規劃設定和碰撞解析度會直接影響速度與漏檢風險。[5][6]

建議驗收：同一輸入可用固定 seed 重現；回報所有碰撞測試失敗；成本定義明確；路徑平滑或時間參數化後重新檢查；移動障礙測試中包含停止條件。模擬成功不應表述為實機安全認證。

## 核心參考資料

[1] University of Pennsylvania, MEAM 620, *Robotics and Motion Planning*, Spring 2007 official course page and tentative schedule. https://www.seas.upenn.edu/~meam620/ . 內容包含運動學、C-space、離散與取樣規劃、微分約束及回授規劃；頁面是 2007 年課程資料，不代表現行課綱。

[2] Steven M. LaValle, *Planning Algorithms*, Cambridge University Press, 2006, Chapters 3–8 and 14. 開放全文：https://msl.cs.uiuc.edu/planning/bookbig.pdf . 作為組態空間、取樣式規劃、動態問題及回授規劃的教材來源。

[3] Steven M. LaValle, “Rapidly-Exploring Random Trees: A New Tool for Path Planning,” Iowa State University Technical Report TR 98-11, October 1998. 作者研究頁記載於 June 1998 引入 RRT：https://lavalle.pl/rrtpubs.html . 原始報告：https://lavalle.pl/papers/Lav98c.pdf .

[4] Sertac Karaman and Emilio Frazzoli, “Sampling-Based Algorithms for Optimal Motion Planning,” *The International Journal of Robotics Research* 30(7), 846–894, 2011. DOI: https://doi.org/10.1177/0278364911406761 . 論文分析基本 RRT 非漸近最優，並證明 RRT*、PRM* 在指定假設下漸近最優。

[5] MoveIt Documentation, “OMPL Planner,” Humble documentation. https://moveit.picknik.ai/humble/doc/examples/ompl_interface/ompl_interface_tutorial.html . 說明 OMPL 規劃器、離散邊碰撞檢查、解析度與品質/速度取捨。此連結是 Humble 穩定版文件。

[6] Open Motion Planning Library, official project documentation. https://ompl.kavrakilab.org/ . OMPL 提供取樣式規劃演算法與抽象狀態空間；碰撞檢查及視覺化由整合系統提供。
