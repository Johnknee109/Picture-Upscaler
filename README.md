# 相片放大器

使用 Real-ESRGAN 對圖片進行放大或修復。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Johnknee109/Picture-Upscaler/blob/main/picture_upscale.ipynb)


## 使用方式

### 1. 設定 GPU 執行環境

開啟 Google Colab 後，請先將執行階段切換至 GPU。

操作方式：

`執行階段` → `變更執行階段類型` → `硬體加速器選擇 GPU`

如下圖所示：

![設定GPU](images/step1.png)


---

### 2. 上傳圖片壓縮檔

將需要放大或修復的圖片壓縮成 `.zip` 檔案。

接著將 zip 檔拖曳至 Colab 左側的檔案區域。

如下圖所示：

![上傳zip](images/step2.png)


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
3. 將處理完成的圖片重新壓縮


---

### 4. 下載結果

程式完成後，到左側檔案區找到：

```
results
```

資料夾。

裡面會包含處理完成的圖片壓縮檔。

如下圖所示：

![下載結果](images/step3.png)


點擊 `.zip` 檔案即可下載處理後的圖片。
