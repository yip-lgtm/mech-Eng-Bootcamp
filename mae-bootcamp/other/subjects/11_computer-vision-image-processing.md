# 11 Computer Vision and Image Processing

**課程定位 / Course purpose.** 本指南適合機械與自動化工程自學者，以 Python 將影像轉成可量測、可解釋的視覺訊號，再連到機器人定位、檢測與視覺伺服。This guide moves from pixels to measurable visual evidence and then to detection, geometry, and robot perception. 建議先備：Python、NumPy、向量與矩陣、微積分、基本機率。建議 12 週，每週 4–6 小時；完成者應能建立一個有校正、有基準、有錯誤分析的視覺小專案。

## 學習成果 / Learning outcomes

完成後能解釋取樣與卷積如何影響影像；實作灰階、濾波、邊緣及形態學處理；用針孔模型與校正參數將像素連到相機座標；描述傳統特徵與深度模型的取捨；以 precision、recall、IoU、重投影誤差評估系統；交付可重現的 Python 程式及測試報告。

## 12 週路線 / 12-week roadmap

| Week | 主題與實作 / Topic and lab | Checkpoint |
|---|---|---|
| 1 | 數位影像、座標、色彩通道 / pixels, coordinates, color | 讀寫影像並檢查尺寸、dtype、通道順序 |
| 2 | 取樣、量化、直方圖 / sampling, quantization, histogram | 比較縮小前後的 aliasing |
| 3 | 線性濾波與卷積 / filtering and convolution | 實作均值與高斯平滑 |
| 4 | 梯度、Canny、形態學 / gradients, Canny, morphology | 分析一張零件邊界圖 |
| 5 | 閾值、連通元件、輪廓 / thresholding and contours | 輪廓面積與長寬比量測 |
| 6 | 相機模型與標定 / camera model and calibration | 棋盤格多視角標定，報告重投影誤差 |
| 7 | 單應性與影像配準 / homography and registration | 將平面工件透視校正 |
| 8 | 特徵、匹配與 RANSAC / features and matching | 以內點率比較錯誤匹配 |
| 9 | 分類與卷積網路 / classification and CNNs | 用固定資料切分建立基準 |
| 10 | 物件偵測與 IoU / detection and IoU | 評估預訓練模型並檢查失敗案例 |
| 11 | 時序、追蹤與視覺伺服概念 / tracking and visual servoing | 估算影像誤差方向與控制符號 |
| 12 | 整合專題 / capstone | 提交資料、程式、指標、限制與演示 |

## 五個心智模型 / 5 mental models (5MM)

### 1. 影像是取樣後的量測 / An image is a sampled measurement

連續場景亮度經光學系統、感光元件積分、取樣與量化後，才成為像素。Nyquist–Shannon sampling theorem 指出，若訊號最高頻率為 $f_{max}$，均勻取樣頻率需滿足 $f_s>2f_{max}$ 才能避免理想帶限條件下的混疊。實務上縮圖前先低通濾波，否則細密網格可能變成假條紋。Shannon 於 1949 年發表取樣定理的通訊理論形式。[1]

**數值例 / Worked intuition.** 影像有每像素 0.5 cycle 的棋盤交替訊號時，以 1 pixel 間隔取樣正好落在 Nyquist 邊界，細節極易混疊；先以 $\sigma=1$ pixel 高斯核平滑，再降採樣，可抑制高頻能量。像素值 0–255 是量化碼值，不是物理亮度單位。

### 2. 卷積把局部規則施加在影像 / Convolution applies local rules

二維離散卷積可寫成 $(I*K)[i,j]=\sum_m\sum_n I[i-m,j-n]K[m,n]$。核 $K$ 決定局部運算：高斯核平滑噪聲，Sobel 核估計梯度，拉普拉斯核強調二階變化。對 $5\times5$ 均勻核，係數皆為 $1/25$ 且總和為 1，因此常數區域保持原值。邊界填補方式會改變影像邊緣的結果，應納入實驗紀錄。

Canny 在 1986 年將邊緣偵測形式化為偵測率、定位精度及單一響應等準則，實作上先平滑，再找梯度峰值並用雙閾值連接邊緣。[2]

### 3. 幾何模型把像素連到世界 / Geometry links pixels to the world

針孔相機模型為 $s\,[u,v,1]^T=K[R\mid t][X,Y,Z,1]^T$，其中 $K$ 是內參矩陣，$R,t$ 描述世界到相機的外參，$s$ 是尺度。忽略畸變時，$u=f_xX_c/Z_c+c_x$、$v=f_yY_c/Z_c+c_y$。若 $f_x=800$ pixel、$X_c=0.10$ m、$Z_c=1.0$ m、$c_x=320$ pixel，則 $u=400$ pixel。單張影像的像素座標本身不能決定深度 $Z_c$；要加上已知尺寸、立體視覺或其他量測。

OpenCV 的 `calibrateCamera` 由多張標定板影像的已知平面點與觀測角點估計相機矩陣、畸變係數及每張影像姿態；重投影誤差是模型投影點與觀測點的像素差。[3]

### 4. 視覺估計要處理離群值 / Vision estimation must handle outliers

特徵匹配常有錯誤對應。RANSAC（Fischler 與 Bolles，1981）反覆抽取最小樣本、估計模型，再以幾何殘差計算內點；最後用內點重估模型。[4] 若每個抽樣點為內點的機率為 $w$，每次抽 $s$ 點，欲以成功率 $p$ 至少抽到一次全內點樣本，迭代次數為 $N=\lceil\log(1-p)/\log(1-w^s)\rceil$。例如 $w=0.5,s=4,p=0.99$，$N=72$ 次。高內點率仍不保證模型適合整體場景，須檢查殘差分布與幾何條件。

### 5. 模型表現是資料與門檻的函數 / Performance depends on data and thresholds

分類器輸出分數不是脫離情境的真理。資料切分、標註品質、照明與鏡頭變化都會改變結果。二元分類中 $precision=TP/(TP+FP)$，$recall=TP/(TP+FN)$。偵測框交並比 $IoU=|A\cap B|/|A\cup B|$；例如交集 600 pixel²、聯集 1000 pixel²，IoU 為 0.60。選閾值時需按漏檢與誤報成本決定，並在獨立驗證集報告指標。Stanford CS231n 的課程以影像分類、定位、偵測與深度網路為核心任務。[5]

## 三個根本分歧 / 3 divergent views (3DG)

### A. 傳統特徵 vs. 學習特徵 / Hand-crafted vs learned features

**手工方法立場：** Harris、SIFT 等方法把局部不變性與幾何先驗寫入演算法；Lowe 於 2004 年提出 SIFT 描述子，對尺度與旋轉變化具設計上的穩健性。[6] 資料少、需可檢查的幾何對應或部署資源受限時，傳統特徵容易診斷。

**學習方法立場：** CNN 由資料學習特徵，對複雜語義辨識可超越固定描述子；但其泛化仰賴標註、資料代表性及運算。Krizevsky、Sutskever 與 Hinton 於 2012 年報告 AlexNet 在 ImageNet 分類上的結果，推動深度卷積網路進入大規模視覺辨識。[7]

**工程決策：** 先建立可解釋基準，再比較同一資料切分上的學習模型；同時記錄延遲、記憶體、錯誤類型，不以單一精度決勝。

### B. 幾何可解釋 vs. 端到端方便 / Geometric interpretability vs end-to-end convenience

幾何管線以標定、座標轉換及殘差明確表達測量關係，適合尺寸量測與機器人定位。端到端網路能吸收複雜外觀變化，部署介面簡單，但輸出置信度不等於公制位置精度。機械應用常需混合：網路找目標，標定幾何負責轉換與安全邊界。

### C. 更平滑 vs. 保留邊界 / Smoothing vs preserving edges

高斯平滑抑制雜訊，但會模糊細小缺陷；降低平滑尺度會保留細節，也增加噪聲邊緣。Canny 的尺度選擇體現偵測與定位間的取捨。[2] 量測任務應以已知尺寸試片或重複拍攝測試選參數，而不是只挑「看起來乾淨」的結果。

## 十個深度問題 / 10 questions (10Q)

1. 為什麼降低影像尺寸前需要低通濾波？請用 Nyquist 頻率解釋混疊。
2. 對影像作卷積時，核係數總和為零與總和為一分別代表什麼類型的運算？
3. Canny 的非極大值抑制如何讓寬梯度帶變成細邊？[2]
4. 為何相機標定需要多個不同姿態，而不是一張正對相機的棋盤格？
5. 已知相機內參與像素座標，還缺少哪些資訊才能還原公制三維位置？
6. 什麼情況下平面單應性不能用來描述場景中所有點？
7. RANSAC 迭代次數如何受內點比例與最小樣本數影響？若內點率降低，迭代數如何變？
8. 在漏檢會造成設備損壞的檢測任務中，為何不能只報 accuracy？應另報哪些量？
9. 同一物件在訓練與測試影像中若來自同一段影片，會產生何種資料洩漏？
10. 視覺伺服中若目標特徵與期望特徵的像素誤差為 $e=s-s^*$，控制律的符號錯誤會造成什麼可觀察現象？

## 五段深度解析 / 5 deep dives (5DD)

### 1. 取樣與抗混疊 / Sampling and antialiasing

**English.** A pixel is not a mathematical point sample in every sensor; it represents light integrated over a finite area and then quantized. Resizing by decimation discards samples. Frequencies above the new Nyquist limit fold into lower frequencies, creating alias patterns. Apply a low-pass filter before decimation and inspect the result at the target resolution. A Gaussian is convenient, though its frequency response is not an ideal brick-wall filter.

**中文。** 像素不是抽象世界中的點；感光元件會累積一塊面積收到的光，再量化成數值。縮圖若直接丟掉取樣點，高於新 Nyquist 頻率的紋理會折疊成低頻假圖案。先低通再降採樣，並以最終尺寸檢查。高斯濾波容易使用，但不是理想的磚牆式截止濾波器。

### 2. 梯度、邊緣與噪聲 / Gradients, edges, and noise

**English.** The image gradient $\nabla I=(I_x,I_y)$ points toward increasing intensity; its magnitude $\sqrt{I_x^2+I_y^2}$ measures local change. Differentiation amplifies high-frequency noise, so Canny smooths before estimating gradients. Non-maximum suppression thins responses along gradient direction. Hysteresis retains weak pixels only when connected to strong edges. Thresholds therefore encode a noise-versus-missed-edge choice, not a universal constant.

**中文。** 影像梯度 $\nabla I=(I_x,I_y)$ 指向亮度增加方向，大小 $\sqrt{I_x^2+I_y^2}$ 衡量局部變化。微分會放大高頻雜訊，所以 Canny 先平滑再計算梯度。非極大值抑制沿梯度方向細化響應；雙閾值追蹤只保留與強邊緣相連的弱響應。閾值反映雜訊與漏邊的取捨，沒有適用所有影像的固定值。

### 3. 針孔相機與可觀測性 / Pinhole camera and observability

**English.** Perspective projection divides camera-frame coordinates by depth. Thus a 3D point on a camera ray maps to the same pixel for infinitely many depths. Calibration estimates intrinsics and distortion from known geometry seen at varied poses, but it does not make monocular depth observable by itself. A known object size, multiple views, stereo baseline, or another sensor supplies the missing scale or depth constraint. OpenCV documents intrinsic/extrinsic estimation, distortion correction, and reprojection error as separate steps.[3]

**中文。** 透視投影會以深度除相機座標，因此同一條相機射線上的無限多個三維點都落在同一像素。標定用不同姿態下的已知幾何估計內參與畸變，但單眼標定本身不會讓深度可觀測。已知物件尺寸、多視角、立體基線或其他感測器，才能補上尺度或深度約束。OpenCV 將內外參估計、畸變校正及重投影誤差列為相關但不同步驟。[3]

### 4. 以 RANSAC 抵抗錯誤對應 / RANSAC for outlier-resistant fitting

**English.** A least-squares fit can be dominated by a small number of bad matches. RANSAC tests models built from minimal random subsets and scores consensus under a residual threshold. Its probability formula assumes independent sampling and a meaningful minimal solver. Spatially clustered inliers, degenerate configurations, or an unsuitable threshold can still produce a poor model; report the inlier count and inspect residuals.

**中文。** 少量錯誤匹配就可能拉偏最小平方法。RANSAC 從最小隨機子集估模型，再按殘差閾值計算支持度。迭代機率公式假設抽樣獨立且最小解算器有效。內點集中在狹小區域、幾何退化或閾值不合，都可能讓模型失效；因此同時報內點數並檢查殘差。

### 5. 從偵測指標到機械決策 / From detection metrics to engineering decisions

**English.** Precision answers how many positive predictions are correct; recall answers how many actual positives are found. Neither states where errors occur, whether a measured position is accurate in millimetres, or how long inference takes. A production evaluation should include per-class precision/recall, IoU-based detection scores, false-negative review, latency on target hardware, and calibration/measurement error where geometry matters. Choose operating thresholds from the cost of missed defects and unnecessary stops.

**中文。** Precision 回答預測為正的結果中有多少正確；recall 回答真實正例中找回多少。兩者都不說明錯誤位置、公釐量測精度或推論耗時。產線評估應包含各類 precision/recall、以 IoU 衡量的偵測分數、漏檢案例檢查、目標硬體延遲，以及幾何任務的標定／量測誤差。操作閾值應依漏掉缺陷與誤停機的成本選擇。

## 十個解答與實作 / 10 solutions (10SL)

每個範例皆可獨立以 Python 3 執行，僅需 NumPy。安裝：`python3 -m pip install numpy`。每段程式的輸出可直接用於手算交叉檢查。

### 1. 影像形狀與像素座標 / Array shape and pixel coordinates

灰階影像索引為 `image[y, x]`，不是 `image[x, y]`。令影像高 3、寬 4，座標 $(x,y)=(2,1)$ 指向第二列第三欄。

```python
import numpy as np
image = np.arange(12, dtype=np.uint8).reshape(3, 4)
x, y = 2, 1
print(image.shape, int(image[y, x]))  # (3, 4) 6
```

### 2. 量化階距 / Quantization step

若均勻量化器覆蓋 $[0,1]$ 且有 256 個碼值，端點間距約 $1/255=0.00392$。程式示範四捨五入至 8-bit 再還原。

```python
import numpy as np
x = np.array([0.0, 0.5, 1.0])
q = np.rint(255 * x).astype(np.uint8)
print(q.tolist(), (q / 255).tolist())
# [0, 128, 255] [0.0, 0.5019607843137255, 1.0]
```

### 3. 可分離高斯近似 / Separable Gaussian approximation

一維核 $[1,2,1]/4$ 的總和是 1。二維外積核中心權重為 $4/16=0.25$。兩次一維卷積等價於一次外積核卷積。

```python
import numpy as np
k = np.array([1, 2, 1], dtype=float) / 4
kernel = np.outer(k, k)
print(round(kernel.sum(), 6), round(kernel[1, 1], 3))  # 1.0 0.25
```

### 4. Sobel 梯度大小 / Sobel gradient magnitude

對右側比左側亮 10 灰階值的垂直邊，簡化中心差分 $I_x=(I[x+1]-I[x-1])/2$ 得 5 灰階值／pixel。

```python
left, center, right = 20.0, 25.0, 30.0
ix = (right - left) / 2.0
iy = 0.0
print(ix, (ix**2 + iy**2) ** 0.5)  # 5.0 5.0
```

### 5. Otsu 類別內變異數 / Within-class variance

對候選閾值 $t$，計算兩組加權類別內變異數；選較小值。這個小例子列舉所有閾值，不取代含邊界規則的完整 OpenCV Otsu 實作。

```python
import numpy as np
values = np.array([10, 12, 11, 200, 205, 198])
best = None
for t in range(int(values.min()), int(values.max())):
    a, b = values[values <= t], values[values > t]
    if len(a) == 0 or len(b) == 0:
        continue
    score = len(a) * a.var() + len(b) * b.var()
    if best is None or score < best[0]:
        best = (score, t)
print(best)  # (28.0, 12)
```

### 6. 針孔投影 / Pinhole projection

$u=f_xX/Z+c_x$。將 $f_x=800$ pixel、$X=0.1$ m、$Z=1$ m、$c_x=320$ pixel 代入，得到 $u=400$ pixel。

```python
fx, X, Z, cx = 800.0, 0.10, 1.0, 320.0
u = fx * X / Z + cx
print(u)  # 400.0
```

### 7. 平面單應性 / Planar homography

同質座標經 $H$ 映射後要除以第三分量。平移 100 pixel 的矩陣會將 $(20,30)$ 映至 $(120,30)$。

```python
import numpy as np
H = np.array([[1, 0, 100], [0, 1, 0], [0, 0, 1]], dtype=float)
p = H @ np.array([20, 30, 1], dtype=float)
print((p[:2] / p[2]).tolist())  # [120.0, 30.0]
```

### 8. IoU 計算 / Intersection over union

矩形 A 面積 $20\times20=400$；B 面積同為 400。若重疊區為 $10\times20=200$，聯集面積 600，IoU 為 $1/3$。

```python
intersection = 10 * 20
area_a = area_b = 20 * 20
iou = intersection / (area_a + area_b - intersection)
print(round(iou, 3))  # 0.333
```

### 9. Precision 與 recall / Precision and recall

若 TP=8、FP=2、FN=4，precision $=8/10=0.8$，recall $=8/12=0.667$。

```python
tp, fp, fn = 8, 2, 4
precision = tp / (tp + fp)
recall = tp / (tp + fn)
print(round(precision, 3), round(recall, 3))  # 0.8 0.667
```

### 10. RANSAC 迭代數 / RANSAC iteration count

$w=0.5,s=4,p=0.99$ 時，$N=\lceil\log(0.01)/\log(1-0.5^4)\rceil=72$。實際估計須符合抽樣假設並設定合理殘差閾值。[4]

```python
import math
w, sample_size, p = 0.5, 4, 0.99
N = math.ceil(math.log(1 - p) / math.log(1 - w ** sample_size))
print(N)  # 72
```

## 五張專屬圖 / 5 course-specific diagrams (5MR)

### 1. 從像素到工程決策 / Pixels to engineering decision

```mermaid
flowchart LR
    A[光學與感光 / Optics and sensor] --> B[取樣與量化 / Sampling and quantization]
    B --> C[濾波與特徵 / Filtering and features]
    C --> D[幾何或學習模型 / Geometry or learned model]
    D --> E[量測與不確定度 / Measurement and uncertainty]
    E --> F[工程判定 / Engineering decision]
```

### 2. Canny 邊緣流程 / Canny edge pipeline

```mermaid
flowchart TD
    A[輸入灰階影像 / Grayscale image] --> B[高斯平滑 / Gaussian smoothing]
    B --> C[梯度與方向 / Gradient and orientation]
    C --> D[非極大值抑制 / Non-maximum suppression]
    D --> E[雙閾值分類 / Double threshold]
    E --> F[邊緣追蹤與輸出 / Hysteresis and edge map]
```

### 3. 標定資料流 / Calibration data flow

```mermaid
flowchart LR
    A[已知棋盤格尺寸 / Known board geometry] --> C[多視角影像 / Multi-view images]
    C --> D[角點偵測 / Corner detection]
    A --> E[物點與像點配對 / 3D-2D correspondences]
    D --> E
    E --> F[估計 K 與畸變 / Estimate K and distortion]
    F --> G[重投影誤差與驗證 / Reprojection error and validation]
```

### 4. RANSAC 模型估計 / RANSAC estimation loop

```mermaid
stateDiagram-v2
    [*] --> Sample: 抽最小樣本 / Sample subset
    Sample --> Fit: 擬合候選模型 / Fit model
    Fit --> Score: 計算殘差與內點 / Score consensus
    Score --> Sample: 支持度不足且未達迭代數
    Score --> Refit: 支持度足夠 / Sufficient consensus
    Refit --> Validate: 全內點重估並檢查殘差
    Validate --> [*]: 接受 / Accept
```

### 5. 視覺伺服閉環概念 / Visual servo feedback concept

```mermaid
flowchart LR
    A[目標影像特徵 s* / Desired features] --> C[誤差 e = s - s*]
    B[相機量測 s / Measured features] --> C
    C --> D[控制器 / Controller]
    D --> E[機械手臂與相機運動 / Robot and camera motion]
    E --> B
```

## 專題交付物 / Capstone deliverables

選擇一項機械視覺任務，例如零件方向判定、平面尺寸量測或瑕疵辨識。交付資料夾須含：README（設備、拍攝條件與重現步驟）、未洩漏的訓練／驗證／測試切分、可執行程式、至少一個傳統基準與一個適用時的學習模型、指標及失敗案例、相機標定檔與重投影誤差（若作公制量測）、目標硬體推論延遲。報告需說明照明、反光、遮擋、運動模糊等條件如何影響結果。不得只展示最佳單張輸出。

## 自學資源 / Study resources

- [OpenCV Python tutorials: camera calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)：內外參、畸變模型、校正及重投影誤差。[3]
- [Richard Szeliski, Computer Vision: Algorithms and Applications, 2nd edition](https://szeliski.org/Book/)：涵蓋影像形成、特徵、幾何、辨識等主題；作者頁提供教材資訊與個人使用下載方式。[8]
- [Stanford CS231n](https://cs231n.stanford.edu/)：深度學習視覺課程，含分類、定位、偵測與實作作業。[5]
- [Ultralytics documentation](https://docs.ultralytics.com/)：模型任務、預測、訓練與匯出文件；開始前確認安裝版本、權重授權與任務需求。[9]

## References

[1]: https://doi.org/10.1109/JRPROC.1949.232969 "Claude E. Shannon, Communication in the Presence of Noise, 1949"
[2]: https://pubmed.ncbi.nlm.nih.gov/21869365/ "John Canny, A Computational Approach to Edge Detection, 1986"
[3]: https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html "OpenCV Camera Calibration and 3D Reconstruction Tutorial"
[4]: https://doi.org/10.1145/358669.358692 "Martin A. Fischler and Robert C. Bolles, Random Sample Consensus, 1981"
[5]: https://cs231n.stanford.edu/ "Stanford CS231n Deep Learning for Computer Vision"
[6]: https://doi.org/10.1023/B:VISI.0000029664.99615.94 "David G. Lowe, Distinctive Image Features from Scale-Invariant Keypoints, 2004"
[7]: https://doi.org/10.1145/3065386 "Alex Krizhevsky, Ilya Sutskever, and Geoffrey Hinton, ImageNet Classification with Deep Convolutional Neural Networks, 2012"
[8]: https://szeliski.org/Book/ "Richard Szeliski, Computer Vision: Algorithms and Applications, Second Edition"
[9]: https://docs.ultralytics.com/ "Ultralytics Documentation"
