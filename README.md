# Explainable Facial Image Forgery Detection with DINOv3 | 基于 DINOv3 的可解释人脸图像伪造检测

[English](#english) · [简体中文](#简体中文) · [繁體中文](#繁體中文)

## English

This project is a team research project on detecting manipulated facial images and identifying regions that may have been altered. It studies how image-level predictions and spatial evidence behave when forgery methods differ from those seen in training.

### Method

| Component | Role |
| --- | --- |
| DINOv3 ViT-S/16 and LoRA | Encode the image and adapt the backbone for forgery detection. |
| Classification heads | Score image authenticity and predict a manipulation family. |
| Localization branch | Estimate the presence of forgery evidence and predict a soft mask for suspicious regions. |
| Evidence fusion | Compare a classifier-only calibration with variants that add presence and spatial evidence. |

### Evaluation

The study uses ForgeryNet. Development data guides model selection and fusion fitting. A confirmation set with seen forgery methods provides the primary evaluation, and a held-out set of methods from the same dataset provides a secondary test. Detection uses AUROC, while localization is evaluated separately against masks and compared with an empty-mask baseline.

Some training and evaluation images share source videos, and earlier development used results from the unseen-method test. These constraints limit conclusions about generalization. A highlighted region is a model estimate whose reliability can vary by forgery method.

### Web prototype

A React/Vite frontend and FastAPI backend implement image upload, a real/fake decision, a model score, and a conditional region overlay. The explanation uses templates populated from prediction outputs. The application handoff targets an earlier model recipe than the final study. Live inference was unverified for this package.

### Source Code Availability

This portfolio draft documents the team project's approach. The complete implementation, trained weights, restricted materials, and experimental values are withheld. Public release permission is unconfirmed.

## 简体中文

這是一项团队研究，目标是检测经篡改的人脸图像，并定位可能被修改的区域。研究比较了图像级预测与空间证据在训练阶段未见的伪造方法上的表现。

### 研究方法

| 组件 | 用途 |
| --- | --- |
| DINOv3 ViT-S/16 与 LoRA | 编码图像，并针对伪造检测适配骨干网络。 |
| 分类头 | 计算图像真伪分数，并预测篡改类别。 |
| 定位分支 | 估计是否存在伪造证据，并预测可疑区域的软掩码。 |
| 证据融合 | 比较仅校准分类分数的基线，以及加入伪造存在分数与空间证据的模型变体。 |

### 评估设计

研究采用 ForgeryNet。开发集用于模型选择和融合拟合。包含已见伪造方法的确认集用于主要评估，同一数据集中留出的未见方法用于次要测试。检测采用 AUROC，定位则单独与标注掩码比较，并以空掩码作为基线。

部分训练图像与评估图像来自相同的源视频，早期开发也曾使用未见方法测试结果。这些条件限制了对泛化能力的判断。高亮区域是模型估计，其可靠性可能因伪造方法而异。

### 网页原型

React/Vite 前端与 FastAPI 后端实现图像上传、真伪判定、模型分数及按条件显示的区域叠图。文字解释由预测结果填入模板生成。应用交接采用的模型配置早于最终研究版本。本包未验证实时推理。

### 源代码公开说明

这份作品集草稿介绍团队项目的研究方法。完整实现、训练后权重、受限资料及具体实验数值均暂不公开。公开发布权限尚未确认。

## 繁體中文

這個項目是一項團隊研究，目標是偵測經竄改的人臉影像，並定位可能被修改的區域。研究比較了影像層級預測與空間證據在訓練階段未見的偽造方法上的表現。

### 研究方法

| 元件 | 用途 |
| --- | --- |
| DINOv3 ViT-S/16 與 LoRA | 編碼影像，並針對偽造偵測調整骨幹網路。 |
| 分類頭 | 計算影像真偽分數，並預測竄改類別。 |
| 定位分支 | 估計是否存在偽造證據，並預測可疑區域的軟遮罩。 |
| 證據融合 | 比較僅校準分類分數的基準，以及加入偽造存在分數與空間證據的模型變體。 |

### 評估設計

研究採用 ForgeryNet。開發集用於模型選擇與融合擬合。包含已見偽造方法的確認集用於主要評估，同一資料集中保留的未見方法用於次要測試。偵測採用 AUROC，定位則單獨與標註遮罩比較，並以空遮罩作為基準。

部分訓練影像與評估影像來自相同的來源影片，早期開發也曾使用未見方法測試結果。這些條件限制了對泛化能力的判斷。高亮區域是模型估計，其可靠性可能因偽造方法而異。

### 網頁原型

React/Vite 前端與 FastAPI 後端實作影像上傳、真偽判定、模型分數及依條件顯示的區域疊圖。文字解釋由預測結果填入範本產生。應用程式交接採用的模型組態早於最終研究版本。本套件未驗證即時推論。

### 原始碼公開說明

這份作品集草稿介紹團隊專案的研究方法。完整實作、訓練後權重、受限資料及具體實驗數值均暫不公開。公開發布權限尚未確認。
