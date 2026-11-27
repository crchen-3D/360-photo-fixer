Lossless JPEG APP1 (XMP/GPano) header inspector & 1-click fixer for Insta360 X5 360° photos on Google Maps (preserves original GPS & quality). | 專為 Insta360 X5 全景照設計的 Google Maps 標頭區段健檢與一鍵無損修復工具（完整保留原始畫質與 GPS）

# Insta360 X5 全景照標頭區段健檢 & 無損修復工具
# Insta360 X5 360° Photo Header Inspector & Lossless Fixer

---

## 🇹🇼 繁體中文說明

### 為什麼 Google Maps 無法辨識 Insta360 X5 的 JPG 全景照？
Google Maps 街景是透過讀取 JPEG 檔案標頭中的 **「獨立 `APP1 (XMP)` 區段」** 及其內部的 `GPano:ProjectionType="equirectangular"` 標籤，來判斷這是否為一張 360° 全景相片。  
然而，Insta360 X5 機身或部分匯出流程產生的 JPG 檔案，其標頭區段結構不符合 Google Maps 的標準定義（缺少獨立的標準 `APP1 (XMP / GPano)` 區段），導致上傳至 Google Maps 時被誤判為「一般 2D 平面照片」。

### 這個程式做了什麼「無損修復」？
本工具直接在您的瀏覽器本地端進行 **二進制（Binary）位元級標頭修補**：
1. **自動區段健檢**：掃描資料夾內所有 JPG 的標頭區段結構（`SOI`、`APP1 EXIF`、`APP1 XMP`、`SOF` 等），並以 **`O`**（合格）與 **`X`**（異常）清楚標示。
2. **無損注入標準 `APP1 (XMP)` 區段**：在保留原有 `EXIF` 與 **原始 GPS 座標** 的前提下，直接在二進制層級插入符合 Google Maps 街景規範的獨立 `APP1 (XMP / GPano)` 區段。
3. **100% 原始畫質、零重壓縮**：完全不經過圖片解碼或 Canvas 重新編碼，壓縮影像資料流（`SOS` 之後）原封不動，秒級完成批次修復且照片不會上傳至任何伺服器。

---

## 🇺🇸 English Description

### Why doesn't Google Maps recognize 360° JPGs from the Insta360 X5?
Google Maps relies on a **standalone `APP1 (XMP)` header segment** containing `GPano:ProjectionType="equirectangular"` to identify a JPG as a 360° panorama.  
JPG files exported directly from the Insta360 X5 often have a non-standard JPEG header structure missing this standalone `APP1 (XMP / GPano)` segment, causing Google Maps to misclassify them as regular flat 2D photos.

### What does this "Lossless Fixer" do?
This browser-based tool performs a **pure binary-level header patch** locally on your device:
1. **Header Structure Inspection**: Scans binary JPEG markers (`SOI`, `APP1 EXIF`, `APP1 XMP`, `SOF`) across your folder and flags each photo as **`O`** (Compliant) or **`X`** (Missing XMP).
2. **Lossless `APP1 (XMP)` Injection**: Injects a standard standalone `APP1 (XMP / GPano)` segment right after the existing `EXIF` block while **preserving your original GPS coordinates** and camera metadata.
3. **100% Original Quality (Zero Re-encoding)**: No image decoding or Canvas re-compression is performed. The compressed image bitstream remains completely untouched, ensuring instant, lossless batch processing with full privacy.
