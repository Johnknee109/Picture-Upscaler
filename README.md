# 相片放大器

使用 Real-ESRGAN 對圖片進行放大或修復。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Johnknee109/Picture-Upscaler/blob/main/book_enhance.ipynb)


## 使用方式

### 1. 設定 GPU 執行環境

開啟 Google Colab 後，請先將執行階段切換至 GPU。

操作方式：

`執行階段` → `變更執行階段類型` → `硬體加速器選擇 GPU`

如下圖所示：

![設定GPU](https://github.com/Johnknee109/Picture-Upscaler/blob/main/Example%20Images/colab%E4%BB%8B%E9%9D%A2.png)

![設定GPU](https://github.com/Johnknee109/Picture-Upscaler/blob/main/Example%20Images/%E8%A8%AD%E5%AE%9A%20GPU%20%E5%9F%B7%E8%A1%8C%E7%92%B0%E5%A2%83.png)

![設定GPU](https://github.com/Johnknee109/Picture-Upscaler/blob/main/Example%20Images/%E9%81%B8GPU%E5%8A%A0%E9%80%9F.png)


---

### 2. 上傳圖片壓縮檔

將需要放大或修復的圖片資料夾壓縮成 `.zip` 檔案。

接著將 zip 檔拖曳至 Colab 左側的檔案區域。

如下圖所示：

![上傳zip](https://github.com/Johnknee109/Picture-Upscaler/blob/main/Example%20Images/%E6%8B%96%E6%9B%B3%E6%AA%94%E6%A1%88%E4%B8%8A%E5%8E%BB.png)


支援格式：

- `.jpg`
- `.jpeg`
- `.png`
- `.webp`
- `.bmp`
- `.tif`
- `.tiff`

程式會自動搜尋 `/content` 目錄下的 `.zip` 檔案，並開始處理。


---

### 3. 執行圖片放大

執行 Notebook 中的程式碼。

程式會自動完成：

1. 解壓縮圖片
2. 使用 Real-ESRGAN 進行圖片放大/修復


---

### 4. 下載結果

程式完成後，到左側檔案區找到 results 資料夾：

裡面會包含處理完成的圖片壓縮檔。

點擊 `.zip` 檔案即可下載處理後的圖片。

如下圖所示：

![下載結果](https://github.com/Johnknee109/Picture-Upscaler/blob/main/Example%20Images/%E9%BB%9Eresult.png)

![下載結果](https://github.com/Johnknee109/Picture-Upscaler/blob/main/Example%20Images/%E4%B8%8B%E8%BC%89%E8%87%AA%E5%B7%B1%E7%9A%84%E6%AA%94%E6%A1%88.png)


---

## 操作示範影片（Demo）

以下影片展示從上傳圖片、執行放大到下載結果的完整操作流程。

[▶ 點此觀看完整操作流程影片](https://github.com/Johnknee109/Picture-Upscaler/blob/main/Example%20Images/%E6%95%B4%E9%AB%94%E6%93%8D%E4%BD%9C%E6%B5%81%E7%A8%8B.mp4)


---

## 致謝（Acknowledgements）

本專案使用了以下開源專案，在此感謝原作者及所有貢獻者：

- **Real-ESRGAN**
  - 作者：Xintao Wang 等人
  - GitHub：https://github.com/xinntao/Real-ESRGAN

