# ENGG1120 Linear Algebra for Engineers

**Phase 1 foundations | 24-Week Weekend Bootcamp | Priority: ★★★**

ENGG1120 是 CUHK 工程學院 3-unit 課程，目標是掌握線性代數基本概念，並把方法用於簡單工程問題。官方列出的範圍包括線性方程組、高斯消去、矩陣分解、矩陣運算、行列式、特徵值與特徵向量、對角化、向量空間、Gram–Schmidt 正交化和線性變換。[1] 此指南依照這個課程範圍編排；最小平方、SVD 與機械手 Jacobian 用作工程延伸與整合練習，不取代當學期教師提供的 syllabus。[1]

**Learning outcomes / 學習成果：** 能解釋線性代數基本物件與定理；能選擇合適方法解小型工程問題；能用 NumPy 驗證結果並說明數值限制。Gilbert Strang 在 MIT 18.06SC Fall 2011 課程把正交投影、最小平方和特徵值放在同一學習脈絡，以下亦採幾何與計算互相檢驗的教法。[2]
CUHK 官方推薦閱讀包括 Steven J. Leon 的 *Linear Algebra with Applications* 第七版（2006）。[1]

## 5MM — 五個核心心智模型

### MM1. 矩陣是線性映射，不是數字表格

對線性映射 \(T:V\to W\)，選定基底後才得到矩陣 \([T]\)。它必須滿足 \(T(\alpha x+\beta y)=\alpha T(x)+\beta T(y)\)。例如
\[
A=\begin{bmatrix}2&1\\0&3\end{bmatrix},\quad T(x)=Ax,\quad T\begin{bmatrix}1\\2\end{bmatrix}=\begin{bmatrix}4\\6\end{bmatrix}.
\]
先作用右側變換：若 \(A\) 後接 \(B\)，合成矩陣是 \(BA\)，不是 \(AB\)。矩陣乘法次序代表映射次序。學習時應把矩陣代數連回映射組合，而非只背乘法規則。

### MM2. 解 \(Ax=b\) 是檢查可達性與自由度

若 \(A\in\mathbb R^{m\times n}\)，每一欄是輸入方向對輸出的貢獻。方程有解當且僅當 \(b\in\operatorname{Col}(A)\)。解存在時，自由方向由 \(\operatorname{Null}(A)\) 描述。例：
\[
A=\begin{bmatrix}1&2\\2&4\end{bmatrix},\quad b=\begin{bmatrix}3\\6\end{bmatrix}.
\]
所有解為 \(x_1+2x_2=3\)，即 \(x=(3-2t,t)^T\)。秩為 1，零空間維度為 1。Rank–Nullity 定理給出 \(\operatorname{rank}(A)+\operatorname{nullity}(A)=n\)。

### MM3. 基底轉換改座標，不改向量或物理映射

令 \(P=[p_1\ p_2]\) 的欄為新基底向量，以標準基底表示。座標關係是 \(x_{std}=P x_{new}\)，故 \(x_{new}=P^{-1}x_{std}\)。同一線性算子在新基底的矩陣為 \(A_{new}=P^{-1}A_{std}P\)。例如 \(P=\begin{bmatrix}1&1\\0&1\end{bmatrix}\)、\(A=\operatorname{diag}(2,3)\)，可得 \(A_{new}=\begin{bmatrix}2&-1\\0&3\end{bmatrix}\)。這是相似變換；跡、行列式和特徵值不變。

### MM4. 特徵向量是方向不變的模態

若 \(Av=\lambda v\)，則沿 \(v\) 的分量經映射只縮放 \(\lambda\)。對離散系統 \(x_{k+1}=Ax_k\)，模態沿特徵向量按 \(\lambda^k\) 演化；\(|\lambda|<1\) 衰減，\(|\lambda|>1\) 增長。例：\(A=\begin{bmatrix}0&-1\\1&0\end{bmatrix}\) 是平面 90° 旋轉，實數域沒有實特徵方向；複數特徵值為 \(i,-i\)，模長皆為 1。不要把「有特徵值」等同「可實對角化」。

### MM5. 正交投影將不相容資料變成最佳近似

對超定系統，最小平方解 \(\hat x=\arg\min_x\|Ax-b\|_2\) 使殘差 \(r=b-A\hat x\) 與 \(\operatorname{Col}(A)\) 正交，因而滿足 \(A^Tr=0\) 及正常方程 \(A^TA\hat x=A^Tb\)。例：以資料點 \((0,1),(1,2),(2,2)\) 擬合直線 \(y=c+mx\)，\(A=[[1,0],[1,1],[1,2]]\)、\(b=[1,2,2]^T\)，解為 \((c,m)=(7/6,1/2)\)。MIT OCW 說明最小平方由正交投影導出；LAPACK 提供以 SVD 解超定與欠定最小平方的例程。[2] [4]

## 3DG — 三個有根據的教學／工程取捨

### DG1. 先幾何還是先消去法？

幾何優先的路徑先看欄空間、零空間和投影，能解釋方程是否相容以及最小平方殘差為何正交。消去法優先則先學 pivot、rank 與解方程，能快速完成手算。兩者不是互斥的數學主張：本課每個線性系統先做消去，再用子空間圖像解釋結果。MIT 18.06 把 Ax=b、四個基本子空間、投影和特徵值分單元鋪排，支持這種往返安排。[2]

### DG2. 手算正常方程還是用 QR／SVD？

手算 \(A^TAx=A^Tb\) 短小直觀，適合展示正交條件；但形成 \(A^TA\) 會平方二範數條件數，近共線欄可能放大浮點誤差。實作宜用 QR 或 SVD；LAPACK 的 DGELSS 以 SVD 解最小平方並估計秩。[4] 在 2×2 教學例可手算正常方程，在病態或大型問題則用穩定分解並檢查殘差。

### DG3. 特徵分解還是 SVD？

方陣的特徵分解適合分析線性動力系統及可對角化結構；它可能沒有完整特徵向量基底，非正規矩陣也可能對微小擾動敏感。任意長方矩陣的 SVD \(A=U\Sigma V^T\) 則給出奇異值、秩與最小平方資訊，但不直接表示原系統的特徵模態。Eckart 與 Young 於 1936 年研究矩陣的最佳低秩近似，奠定以奇異方向截斷理解近似的經典結果。[5] 選擇取決於問題，不存在對所有目的都較優的分解。

## 10Q — 深度問題

1. 對 \(A\in\mathbb R^{m\times n}\)，為何 \(Ax=b\) 可解等價於 \(b\in\operatorname{Col}(A)\)？
2. 當 \(A\) 不可逆時，如何用 rank 與 nullity 判斷解的自由度？
3. 為何列交換可改變行列式符號，卻不改變方程組的解集合？
4. 為何相似矩陣 \(P^{-1}AP\) 必有相同特徵多項式？
5. 哪些條件保證實對稱矩陣可用正交矩陣對角化？
6. Gram–Schmidt 中出現零向量時，代表原向量組哪一種線性關係？
7. 最小平方殘差與欄空間正交，如何從一階最優條件推出？
8. 若 Jacobian 降秩，末端速度空間與關節速度自由度各受何影響？
9. 為何小奇異值使反解對量測誤差敏感？如何用截斷 SVD 改變解？
10. 仿射映射 \(f(x)=Ax+c\) 在甚麼條件下不是線性映射？

## 5DD — 五個中英對照深讀

### DD1. 線性映射與座標 / Linear maps and coordinates

**English.** A matrix is the coordinate representation of a linear map after bases are chosen in its domain and codomain. If \(P\) converts new coordinates to standard coordinates, then an operator changes representation by \(P^{-1}AP\). The physical operator stays the same. Similarity preserves the characteristic polynomial because \(\det(\lambda I-P^{-1}AP)=\det(P^{-1}(\lambda I-A)P)=\det(\lambda I-A)\).

**中文。** 矩陣是選定定義域與值域基底後，線性映射的座標表示。若 \(P\) 把新座標轉成標準座標，同一算子的表示便是 \(P^{-1}AP\)。物理映射沒有改變。相似變換保留特徵多項式，因為 \(\det(\lambda I-P^{-1}AP)=\det(P^{-1}(\lambda I-A)P)=\det(\lambda I-A)\)。

### DD2. 四個基本子空間與可解性 / Four fundamental subspaces and solvability

**English.** For an \(m\times n\) matrix, the column space lies in \(\mathbb R^m\), while the null space lies in \(\mathbb R^n\). The row space is orthogonal to the null space; the left null space is orthogonal to the column space. The rank–nullity equation counts independent input directions: \(r+(n-r)=n\). A requested output outside the column space cannot be produced exactly.

**中文。** 對 \(m\times n\) 矩陣，欄空間位於 \(\mathbb R^m\)，零空間位於 \(\mathbb R^n\)。列空間與零空間互相正交；左零空間與欄空間互相正交。秩–零度定理 \(r+(n-r)=n\) 計算獨立輸入方向。若目標輸出不在欄空間，系統便無法精確產生該輸出。

### DD3. 正交投影與最小平方 / Orthogonal projection and least squares

**English.** Least squares chooses the point \(A\hat x\) in the column space closest to \(b\). The error \(r=b-A\hat x\) is perpendicular to every column, hence \(A^Tr=0\). For full-column-rank \(A\), this yields \(\hat x=(A^TA)^{-1}A^Tb\). In computation, do not explicitly invert a matrix; solve via QR or SVD. MIT OCW presents projections as the geometric basis of least squares.[2]

**中文。** 最小平方是在欄空間內選出離 \(b\) 最近的點 \(A\hat x\)。誤差 \(r=b-A\hat x\) 與每一欄垂直，所以 \(A^Tr=0\)。若 \(A\) 滿列秩，便導出 \(\hat x=(A^TA)^{-1}A^Tb\)。實作時不要明確計算逆矩陣，應用 QR 或 SVD 求解。MIT OCW 以投影幾何解釋最小平方。[2]

### DD4. 特徵、穩定性與對角化 / Eigenstructure and stability

**English.** If \(A=V\Lambda V^{-1}\), then \(A^k=V\Lambda^kV^{-1}\), so each eigenvalue controls a modal factor in a discrete linear system. Diagonalization requires a complete eigenvector basis. A repeated eigenvalue alone does not guarantee it. For a real symmetric matrix, the spectral theorem guarantees an orthonormal eigenbasis. Stability claims also depend on the system model and the discrete- or continuous-time convention.

**中文。** 若 \(A=V\Lambda V^{-1}\)，則 \(A^k=V\Lambda^kV^{-1}\)，每個特徵值控制離散線性系統的一個模態因子。對角化需要完整特徵向量基底；重根本身不足以保證可對角化。實對稱矩陣依譜定理必有正交特徵基底。穩定性判斷亦取決於系統模型及離散或連續時間定義。

### DD5. SVD、秩與機械手可操作性 / SVD, rank and robot manipulability

**English.** The singular values of a Jacobian quantify how joint-velocity directions are stretched into task-space velocity. For \(\dot x=J\dot q\), a small singular value means some task direction requires a large joint rate to achieve a given Cartesian speed. At exact rank loss, at least one task direction is unreachable instantaneously. SVD exposes this geometry and gives a numerical rank estimate; LAPACK DGELSS uses SVD for least-squares systems.[4]

**中文。** Jacobian 的奇異值量度關節速度方向映射到任務空間速度時的伸縮。對 \(\dot x=J\dot q\)，小奇異值表示要達到指定笛卡兒速度，某些方向需要很大的關節速度。若完全降秩，至少一個任務空間方向無法即時到達。SVD 能揭示這種幾何並估計數值秩；LAPACK DGELSS 使用 SVD 解最小平方系統。[4]

## 10SL — 十個解題與可執行 Python 練習

以下各程式均可獨立執行；安裝 NumPy 後以 `python3 file.py` 執行。預期輸出列在程式後。計算用雙精度浮點數。

### SL1. 高斯消去：兩未知數靜力平衡

解 \(2x+y=5, x-y=1\)。手算列運算得到 \((x,y)=(2,1)\)。

```python
import numpy as np
A = np.array([[2., 1.], [1., -1.]])
b = np.array([5., 1.])
x = np.linalg.solve(A, b)
print(x)
assert np.allclose(A @ x, b)
```

預期：`[2. 1.]`。`solve` 對方陣解線性系統，不需先計算 \(A^{-1}\)。

### SL2. 奇異矩陣：相容與不相容右側

\(A=[[1,2],[2,4]]\) 秩為 1。對 \(b=[3,6]^T\) 有無限多解；對 \(b=[3,7]^T\) 無解。

```python
import numpy as np
A = np.array([[1., 2.], [2., 4.]])
for b in (np.array([3., 6.]), np.array([3., 7.])):
    x, residuals, rank, s = np.linalg.lstsq(A, b, rcond=None)
    print("rank", rank, "x", x, "residual", np.linalg.norm(A @ x - b))
```

預期 rank 均為 1；第一個殘差約 0，第二個殘差為 \(1/\sqrt5\approx0.4472\)。

### SL3. 矩陣乘法次序：平移前旋轉與旋轉前平移

\(R\) 為 90° 旋轉、\(S=\operatorname{diag}(2,1)\)，向量 \(v=(1,0)^T\)。\(RSv\ne SRv\)。

```python
import numpy as np
R = np.array([[0., -1.], [1., 0.]])
S = np.diag([2., 1.])
v = np.array([1., 0.])
print(R @ S @ v)
print(S @ R @ v)
```

預期分別為 `[0. 2.]` 與 `[0. 1.]`。非交換性代表先後次序有物理後果。

### SL4. 行列式、面積縮放與可逆性

\(A=[[2,1],[1,1]]\) 的行列式為 1，保留有向面積並可逆。

```python
import numpy as np
A = np.array([[2., 1.], [1., 1.]])
print(np.linalg.det(A))
print(np.linalg.solve(A, np.array([1., 0.])))
```

預期行列式 `1.0`，解為 `[1. -1.]`。數值上宜用分解／求解，不以 determinant 大小作一般病態度檢驗。

### SL5. Gram–Schmidt 正交化

正交化 \(a=(1,1,0)^T,b=(1,0,1)^T\)，並檢驗單位正交。

```python
import numpy as np
A = np.array([[1., 1.], [1., 0.], [0., 1.]])
Q, R = np.linalg.qr(A)
print(np.round(Q.T @ Q, 12))
print(np.round(Q @ R, 12))
```

預期 \(Q^TQ=I\)，且 \(QR=A\)（浮點誤差範圍內）。QR 是較穩健的實作方式之一。

### SL6. 特徵值與離散系統

\(A=\operatorname{diag}(0.8,1.2)\) 的兩個模態分別衰減與增長。

```python
import numpy as np
A = np.diag([0.8, 1.2])
values, vectors = np.linalg.eig(A)
print(values)
print(np.linalg.matrix_power(A, 5))
```

預期特徵值 `{0.8, 1.2}`，五步後對角元素約 `0.32768, 2.48832`。此例明確限定為離散時間系統。

### SL7. 最小平方擬合感測器校正線

用三筆讀數擬合 \(y=c+mx\)：\((0,1),(1,2),(2,2)\)。答案 \(c=7/6,m=1/2\)。

```python
import numpy as np
xdata = np.array([0., 1., 2.])
y = np.array([1., 2., 2.])
A = np.column_stack((np.ones_like(xdata), xdata))
beta, _, rank, _ = np.linalg.lstsq(A, y, rcond=None)
print(beta, rank, np.linalg.norm(A @ beta - y))
```

預期係數 `[1.16666667 0.5]`、rank 2、殘差範數約 `0.408248`。殘差與設計矩陣欄空間正交。

### SL8. SVD 與低秩近似

矩陣 \(A=[[3,0],[0,1]]\) 的最佳 rank-1 近似保留奇異值 3，Frobenius 誤差為 1。Eckart–Young 與 Young 1936 年研究此類最佳低秩近似。[5]

```python
import numpy as np
A = np.array([[3., 0.], [0., 1.]])
U, s, Vt = np.linalg.svd(A, full_matrices=False)
A1 = U[:, :1] @ np.diag(s[:1]) @ Vt[:1, :]
print(s)
print(A1)
print(np.linalg.norm(A - A1, "fro"))
```

預期奇異值 `[3. 1.]`，近似矩陣 `[[3,0],[0,0]]`，誤差 `1.0`。

### SL9. 三自由度平面臂 Jacobian 與奇異值

平面 3R 臂末端位置 \(p=(\sum L_i\cos\theta_{1:i},\sum L_i\sin\theta_{1:i})\)。取 \(L=(1,1,0.5)\) m、\(q=(0.2,0.5,-0.3)\) rad，用有限差分驗證解析 Jacobian。

```python
import numpy as np
L = np.array([1., 1., 0.5])
q = np.array([0.2, 0.5, -0.3])
def fk(q):
    a = np.cumsum(q)
    return np.array([np.sum(L*np.cos(a)), np.sum(L*np.sin(a))])
def jac(q):
    a = np.cumsum(q)
    return np.array([[-np.sum(L[ i:]*np.sin(a[i:])) for i in range(3)],
                     [ np.sum(L[ i:]*np.cos(a[i:])) for i in range(3)]])
J = jac(q); eps = 1e-6
Jfd = np.column_stack([(fk(q + eps*np.eye(3)[i])-fk(q-eps*np.eye(3)[i]))/(2*eps) for i in range(3)])
print(J)
print(np.linalg.svd(J, compute_uv=False))
print(np.max(np.abs(J-Jfd)))
```

單位：Jacobian 前兩列對角度的導數為 m/rad；奇異值亦為 m/rad。解析與差分最大差應小於 \(10^{-8}\)。本配置為 2×3 矩陣，任務速度平面可達時 nullity 至少為 1。

### SL10. 基底座標轉換與不變特徵值

取 \(P=[[1,1],[0,1]]\)、\(A=\operatorname{diag}(2,3)\)。新矩陣 \(P^{-1}AP\) 的特徵值仍為 2、3。

```python
import numpy as np
P = np.array([[1., 1.], [0., 1.]])
A = np.diag([2., 3.])
B = np.linalg.solve(P, A @ P)
print(B)
print(np.linalg.eigvals(A), np.linalg.eigvals(B))
```

預期 \(B=[[2,-1],[0,3]]\)，兩組特徵值相同。使用 `solve` 以避免手動形成 \(P^{-1}\)。

## 5MR — 五張課程專屬圖

### MR1. 線性系統：從模型到可解性判斷

```mermaid
flowchart TD
    A[建立 Ax = b] --> B{尺寸與單位一致嗎}
    B -- 否 --> C[修正模型或單位]
    B -- 是 --> D[列消去或數值分解]
    D --> E{rank A 與 rank 增廣矩陣}
    E -- 不相等 --> F[無精確解；檢查最小平方]
    E -- 相等且 rank = n --> G[唯一解]
    E -- 相等且 rank 小於 n --> H[無限多解；描述 null space]
```

### MR2. 四個基本子空間定位

```mermaid
flowchart LR
    X[R^n 輸入空間] -->|A| Y[R^m 輸出空間]
    X --- R[Row space 與 Null space 正交]
    X --- N[Null space: A x = 0]
    Y --- C[Column space: 可達輸出]
    Y --- L[Left null space 與 Column space 正交]
    N -. 維度 n-r .- X
    C -. 維度 r .- Y
```

### MR3. Gram–Schmidt 與 QR 的計算路徑

```mermaid
flowchart TD
    A[輸入獨立欄向量 a1...an] --> B[取 v1 = a1]
    B --> C[減去既有 q 方向投影]
    C --> D{新向量範數大於容差嗎}
    D -- 是 --> E[正規化成新 q 向量]
    E --> F{尚有欄向量嗎}
    F -- 是 --> C
    F -- 否 --> G[A = QR]
    D -- 否 --> H[偵測線性相依或秩不足]
```

### MR4. 最小平方的幾何證明

```mermaid
flowchart LR
    B[b 在 R^m] --> P[正交投影到 A 欄空間]
    C[A 欄空間] --> P
    P --> Ax[A xhat]
    B --> R[殘差 r = b - A xhat]
    Ax --> R
    R --> O[r 垂直於 A 欄空間]
    O --> N[A^T r = 0]
    N --> S[正常方程 A^T A xhat = A^T b]
```

### MR5. 3R 機械手由關節速率映到任務速度

```mermaid
flowchart LR
    Q[qdot in R^3] --> J[Jacobian matrix 2 by 3]
    J --> V[xdot in R^2]
    J --> S[SVD: U Sigma V transpose]
    S --> R[兩個奇異值描述平面伸縮]
    R --> C[小奇異值代表近奇異方向]
    C --> T[調姿態或限制反解速度]
```

## 三個週末的練習安排

**Weekend 1 — 線性系統與矩陣運算。** 手算兩個 2×2 系統；各自說明唯一解、無限多解或無解。執行 SL1–SL4。交付：一頁解題紙，標明 pivot 與秩。

**Weekend 2 — 子空間、基底、特徵。** 對 3×2 矩陣求欄空間、零空間和 rank；完成一次 Gram–Schmidt；比較相似矩陣特徵值。交付：SL5、SL6、SL10 執行結果與兩句幾何解釋。

**Weekend 3 — 最小平方與機械手連結。** 手算直線擬合的正常方程；執行 SL7–SL9；把有限差分結果與解析 Jacobian 比較。交付：殘差正交檢查、Jacobain 奇異值與 3R FK／Jacobian 程式連結。

## 與 24 週 bootcamp 混合系統的連結

- 正向運動學（FK）以旋轉矩陣與齊次變換組合姿態；注意矩陣乘法順序。
- Jacobian 把關節角速度映成末端速度。用 SVD 檢查可達方向、秩與接近奇異的姿態。
- 感測器標定和多筆量測擬合可寫成超定系統，再以最小平方估參。
- 在數值程式中使用 `numpy.linalg.solve`、`lstsq`、`qr`、`svd`；保留殘差、rank 或奇異值作為診斷量。

## References

[1]: https://www.cse.cuhk.edu.hk/wp-content/uploads/academics/ug/Courses/ENGG1120.pdf "CUHK ENGG1120 Course Outline and Learning Outcomes"
[2]: https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/pages/least-squares-determinants-and-eigenvalues/ "MIT OpenCourseWare 18.06SC Unit II"
[4]: https://www.netlib.org/lapack/explore-html/da/d55/group__gelss.html "LAPACK DGELSS Least Squares Using SVD"
[5]: https://ccrma.stanford.edu/~dattorro/eckart&young.1936.pdf "Carl Eckart and Gale Young, The Approximation of One Matrix by Another of Lower Rank, 1936"
