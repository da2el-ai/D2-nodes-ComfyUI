<img src="../img/title.jpg" style="max-width:100%">



<a href="../en/index.md">English</a> | <a href="../ja/index.md">日本語</a> | <a href="../zh/index.md">繁体中文</a>

- <a href="index.md">Top</a>
- <a href="node.md">Node</a> / <a href="node_image.md">Image Node</a> / <a href="node_text.md">Text Node</a> / <a href="node_xy.md">XYPlot Node</a> / <a href="node_float.md">Float Palet</a>
- <a href="workflow.md">Workflow</a>




# D2 Nodes ComfyUI

**D2 Nodes ComfyUI** 是一個以「稍微方便」、「簡單」、「不失通用性」為主題開發的自定義節點集合。

- 高通用性的 XY Plot
- 根據 Checkpoint 系列自動切換品質標籤的工作流程
- 可自由設定生成數量的 Queue 按鈕
- 其他各種「稍微方便的節點」

## :exclamation: 注意

### 不需要的自定義節點
如果您已安裝以下自定義節點，請將其刪除：

- `ComfyUI-d2-size-selector`
- `ComfyUI-d2-steps`
- `ComfyUI-d2-xyplot-utils`

## :tomato: 節點

- <a href="node.md#d2-ksampler--d2-ksampleradvanced">`D2 KSampler / D2 KSampler(Advanced)`</a>
  - 可以用 STRING 格式輸入輸出提示詞的 KSampler
- <a href="node.md#d2-pipe">`D2 Pipe`</a>
  - 用於修改和獲取 D2 XYPlot Easy、D2 KSampler 和 D2 Send Eagle 所使用的 d2_pipe 的節點

### 載入器

- <a href="node.md#D2-Checkpoint-Loader">`D2 Checkpoint Loader`</a>
  - 輸出模型文件完整路徑的 Checkpoint Loader
- <a href="node.md#D2-Load-Diffusion-Model">`D2 Load Diffusion Model`</a>
  - 輸出模型文件完整路徑的 Load Diffusion Model
- <a href="node.md#D2-Load-Diffusion-Model-Set">`D2 Load Diffusion Model Set`</a>
  - 將 Load Diffusion Model ＋ Load VAE ＋ Load CLIP 整合為一的載入器
- <a href="node.md#D2-Controlnet-Loader">`D2 Controlnet Loader`</a>
  - 連接到 `D2 KSampler` 可建立簡單工作流程的 Controlnet Loader。同時支援 Anima-LLLite
- <a href="node.md#D2-Merge-Cnet">`D2 Merge Cnet`</a>
  - 將多個 `cnet_stack` 整合為一
- <a href="node.md#D2-Load-Lora">`D2 Load Lora`</a>
  - 可通過文本指定的 Lora 加載器


### 尺寸

- <a href="node.md#D2-Get-Image-Size">`D2 Get Image Size`</a>
  - 顯示和獲取圖像尺寸
- <a href="node.md#D2-Size-Slector">`D2 Size Selector`</a>
  - 可從預設選擇圖像尺寸、Empty latent 輸出節點
  - 可從圖像獲取尺寸
- <a href="node.md#D2-Image-Resize">`D2 Image Resize`</a>
  - 可指定到小數點後 3 位的圖像縮放
  - 可選擇四捨五入、無條件捨去、無條件進位
- <a href="node.md#D2-Resize-Calculator">`D2 Resize Calculator`</a>
  - 計算結果必定為 8 的倍數的圖像尺寸計算節點
  - 可選擇四捨五入、無條件捨去、無條件進位

### Refiner
- <a href="node.md#D2-Refiner-Steps">`D2 Refiner Steps`</a>
  - 輸出用於 Refiner 的步數
- <a href="node.md#D2-Refiner-Steps-A1111">`D2 Refiner Steps A1111`</a>
  - 用於 img2img 的 Refiner，可指定 denoise
- <a href="node.md#D2-Refiner-Steps-Tester">`D2 Refiner Steps Tester`</a>
  - 用於確認步數的節點

### Other Node

- <a href="node.md#D2-Model-and-CLIP-Merge-SDXL">`D2 Model and CLIP Merge SDXL`</a>
  - 將 ModelMergeSDXL 和 CLIPMergeSimple 結合的節點
- <a href="node.md#D2-Any-Delivery">`D2 Any Delivery`</a>
  - 用於傳遞多個元素的節點。與 ComfyUI-0246 的 Highway 向下兼容
- <a href="node.md#D2-Preset-Selector">`D2 Preset Selector`</a>
  - 以文字定義多個參數的預設組合，從下拉選單整組輸出
- <a href="node.md#D2-Save-Audio-Eagle">`D2 Save Audio Eagle`</a>
  - 將音頻文件保存到 Eagle


### 文字

- <a href="node_text.md#D2-Regex-Replace">`D2 Regex Replace`</a>
  - 可設定多個條件的文字替換節點
- <a href="node_text.md#D2-Regex-Switcher">`D2 Regex Switcher`</a>
  - 根據輸入文字切換輸出文字的節點
  - 可進行字串連接
- <a href="node_text.md#D2-Multi-Output">`D2 Multi Output`</a>
  - 以列表形式輸出 SEED / STRING / INT / FLOAT
- <a href="node_text.md#D2-List-Converter">`D2 List Converter`</a>
  - 將 LIST / ARRAY 互相轉換，也能轉換為字串
- <a href="node_text.md#D2-Text-Concat">`D2 Text Concat`</a>
  - 可調整輸入數量的文字結合節點
- <a href="node_text.md#D2-Filename-Template">`D2 Filename Template`</a>
  - 生成文件名稱
- <a href="node_text.md#D2-Token-Counter">`D2 Token Counter`</a>
  - 計算提示詞的標記數量
- <a href="node_text.md#D2-Prompt">`D2 Prompt`</a>
  - 具有刪除註解功能和顯示令牌數量的文字節點
- <a href="node_text.md#D2-Prompt-Sanitizer">`D2 Prompt Sanitizer`</a>
  - 整理提示詞字串（將 `_` 轉換為空格、逗號後插入空格）
- <a href="node_text.md#D2-Convert-NAI-Prompt">`D2 Convert NAI Prompt`</a>
  - 在 StableDiffusion 與 NovelAI 之間互相轉換提示詞權重
- <a href="node_text.md#D2-Moss-Item">`D2 Moss Item / D2 Moss Prompt`</a>
  - 從遮罩建立 MOSS-Image 的版面提示詞（JSON）
- <a href="node_text.md#D2-Load-Text">`D2 Load Text`</a>
  - 讀取文字檔案的通用節點
- <a href="node_text.md#D2-Load-CSV">`D2 Load CSV`</a>
  - 讀取 CSV / TSV 檔案，並指定行・列的範圍取出
- <a href="node_text.md#D2-Save-Caption">`D2 Save Caption`</a>
  - 整形標籤並儲存訓練用標註檔案
- <a href="node_text.md#D2-Tag-Report">`D2 Tag Report`</a>
  - 從資料夾內的標註集計標籤出現頻率，並建立排除標籤清單




### 圖像

- <a href="node_image.md#D2-Preview-Image">`D2 Preview Image`</a>
  - 具備圖庫功能的圖像預覽
- <a href="node_image.md#D2-Save-Image">`D2 Save Image`</a>
  - 具備圖庫功能的圖像保存
- <a href="node_image.md#D2-Save-Image-Eagle">`D2 Save Image Eagle`</a>
  - 具有Eagle註冊功能的 `D2 Save Image`
- <a href="node_image.md#D2-Send-File-Eagle">`D2 Send File Eagle`</a>
  - 將指定路徑的文件註冊到Eagle
- <a href="node_image.md#D2-Load-Image">`D2 Load Image`</a>
  - 可從圖像獲取提示詞的 Load Image
  - 支援 `StableDiffusion webui A1111`、`NovelAI` 創建的圖像
  - 附帶打開遮罩編輯器按鈕
- <a href="node_image.md#D2-Load-Folder-Images">`D2 Load Folder Images`</a>
  - 載入資料夾內的所有圖像
- <a href="node_image.md#D2-Folder-Image-Queue">`D2 Folder Image Queue`</a>
  - 依序輸出資料夾內的圖像路徑
  - 自動執行與圖像數量相應的佇列
- <a href="node_image.md#D2-Grid-Image">`D2 Grid Image`</a>
  - 生成網格圖像
- <a href="node_image.md#D2-Image-Stack">`D2 Image Stack`</a>
  - 將多個圖像合併為一個批次
- <a href="node_image.md#D2-Image-Mask-Stack">`D2 Image Mask Stack`</a>
  - 將多個圖像和遮罩合併為一個批次
- <a href="node_image.md#D2-EmptyImage-Alpha">`D2 EmptyImage Alpha`</a>
  - 輸出帶有 α 通道（透明度）的 EmptyImage
- <a href="node_image.md#D2-Mosaic-Filter">`D2 Mosaic Filter`</a>
  - 為圖像添加馬賽克濾鏡效果
- <a href="node_image.md#D2-Cut-By-Mask">`D2 Cut By Mask`</a>
  - 使用遮罩裁剪圖像
- <a href="node_image.md#D2-Paste-By-Mask">`D2 Paste By Mask`</a>
  - 使用遮罩貼上圖像
- <a href="node_image.md#D2-Create-Point">`D2 Create Point`</a>
  - 透過拖曳標記來輸出 XY 座標
- <a href="node_image.md#D2-Create-Masks">`D2 Create Masks`</a>
  - 透過拖曳長方形來輸出多個遮罩
- <a href="node_image.md#D2-Random-Point">`D2 Random Point`</a>
  - 輸出隨機的 XY 座標
- <a href="node_image.md#D2-Random-Mask">`D2 Random Mask`</a>
  - 輸出隨機的長方形遮罩


### XY Plot

- <a href="node_xy.md#D2-XY-Plot-Easy">`D2 XY Plot Easy`</a>
  - 限定於 D2 KSampler 項目的簡化版 XY Plot 節點，提供更簡潔的工作流程
- <a href="node_xy.md#D2-XY-Plot">`D2 XY Plot`</a>
  - 通用的 XY Plot 節點
  - 自動執行所需次數的佇列
- <a href="node_xy.md#D2-XY-Grid-Image">`D2 XY Grid Image`</a>
  - 生成網格圖像的節點
- <a href="node_xy.md#D2-XY-List-Collector">`D2 XY List Collector`</a>
  - 在 XY Plot 的循環執行中累積資料，並在最後以陣列輸出
- <a href="node_xy.md#D2-XY-Prompt-SR">`D2 XY Prompt SR`</a>
  - 搜索替換文字並以列表返回，放在 `D2 XY Plot` 前的類型
- <a href="node_xy.md#D2-XY-Prompt-SR2">`D2 XY Prompt SR2`</a>
  - 搜索替換文字並以列表返回，放在 `D2 XY Plot` 後的類型
- <a href="node_xy.md#D2-XY-Seed">`D2 XY Seed`</a>
  - 輸出 SEED 列表
- <a href="node_xy.md#D2-XY-Seed2">`D2 XY Seed2`</a>
  - 輸出指定數量的SEED列表
- <a href="node_xy.md#D2-XY-Model-List">`D2 XY Model List`</a>
  - 輸出 Checkpoint / Lora 列表
- <a href="node_xy.md#D2-XY-Folder-Images">`D2 XY Folder Images`</a>
  - 輸出資料夾內文件列表（也支援圖片以外的檔案）
- <a href="node_xy.md#D2-XY-Upload-Image">`D2 XY Upload Image`</a>
  - 通過拖放上傳多個圖像
- <a href="node_xy.md#D2-XY-Annotation">`D2 XY Annotation`</a>
  - 創建在 `D2 Grid Image` 顯示的標題文字
- <a href="node_xy.md#D2-XY-String-To-Plot">`D2 XY String To Plot`</a>
  - 將包含換行符的文本轉換為 `D2 XY Plot` 可用的列表格式


### 浮動面板

- <a href="node_float.md#D2-Queue-Button">`D2 Queue Button`</a>
  - 生成指定數量（Batch count）的按鈕
- <a href="node_float.md#Prompt-convert-dialog">`Prompt convert dialog`</a>
  - `NovelAI` 和 `StableDiffusion` 權重互相轉換的對話框
- <a href="node_float.md#D2-Progress-Preview">`D2 Progress Preview`</a>
  - 顯示生成中圖像的面板


## :blossom: 更新日誌

**2026.12.16**

- `D2_SaveAudioEagle`：修正執行時出現 `Required input is missing: audioUI` 而無法儲存，以及儲存格式設定未被套用的問題

**2026.12.09**

- `D2_ProgressPreview`：修正儲存在子資料夾的圖片無法在預覽中顯示的問題（PR #16）
- 修正檔名或資料夾名稱包含 `&`、`#`、`+` 或空白時無法開啟圖片的問題
- `D2_QueueButton` / `D2_ProgressPreview` / `Prompt convert dialog`：面板樣式從已不再使用的 `p-panel` 改為 `floating-panel`

**2026.11.17**

- `Prompt convert dialog`：`Prompt convert` 按鈕現在可透過拖放收納到畫面上方的動作列（actionbar）
- `D2_QueueButton` / `Prompt convert dialog`：在動作列收納多個面板時，較晚收納的會排在右邊

**2026.11.04**

- ⚠️ 為了支援 ComfyUI 內建的 `Start Loop` / `End Loop`，變更了許多節點輸入/輸出的名稱、型別與順序。舊的工作流程需要重新連接節點
- 將以單一值輸出陣列的 `LIST` 變更為 ComfyUI 內建的 Array 型別 `ARRAY`
- 將逐一輸出元素的 `BATCH` 更名為 `LIST`
- 輸出順序統一為 `x / y_items` → `LIST` → `ARRAY`
  - `D2_MultiOutput` / `D2_XYModelList` / `D2_XYPromptSR` / `D2_XYSeed` / `D2_XYSeed2` / `D2_XYStringToPlot` / `D2_XYFolderImages` / `D2_XYUploadImage` / `D2_XYListCollector`
- 將 `x / y_list`、`x_list`、`y_list` 更名為 `x / y_items`、`x_items`、`y_items`
  - `D2_XYPlot` / `D2_XYPlotEasy` / `D2_XYPlotEasyMini` 等
- `D2_ListConverter`: 新增將 LIST / ARRAY 互相轉換、也能轉換為字串的節點
- `D2_ListToString` / `D2_XYListToPlot`: 變更為不建議使用。今後請改用 `D2_ListConverter`
- `D2_SaveImage` / `D2_SaveImageEagle` / `D2_PreviewImage`: 新增將輸入圖像原樣輸出的 `images` 輸出。`filenames` 變更為 `ARRAY`，並移至 `images` 之後
- `D2_SaveAudioEagle`: 新增將輸入音頻原樣輸出的 `audios` 輸出，以及保存路徑的 `filenames` 輸出
- `D2_SendFileEagle`: 新增將輸入路徑原樣輸出的 `file_path` 輸出
- `D2_XYFolderImages`: 在文件中註明也能處理圖片以外的檔案

**2026.10.31**

- `D2_ConvertNaiPrompt`：新增在 StableDiffusion 與 NovelAI 之間互相轉換提示詞權重的節點
- `Prompt convert dialog`：新增刪除負權重標籤的 `Remove negative`。將格式名稱改為 `number` / `brace`
- `Prompt convert dialog`：修正數值格式中忘記加上結尾 `::` 與負權重無法正確轉換的問題。SD → NAI 時改為在結尾 `::` 前加入空格

**2026.10.27**

- `D2_KSampler`：在說明文件中新增關於 `positive_cond` / `negative_cond` 輸出與 `d2_pipe` 中 CONDITIONING 的注意事項

**2026.10.19**

- `D2_MossItem` / `D2_MossPrompt`: 新增從遮罩建立 MOSS-Image 版面提示詞（JSON）的節點
- `D2_PromptSanitizer`: 新增 `comment_type`，可與 `D2 Prompt` 相同方式刪除註解

**2026.09.22**

- `D2_RandomPoint`: 新增輸出隨機 XY 座標的節點
- `D2_RandomMask`: 新增輸出隨機長方形遮罩的節點

**2026.09.20**

- `D2_CreateMasks`: 新增可在畫布上拖曳長方形以輸出多個遮罩的節點

**2026.09.15**

- `D2_TagReport`: 新增 `exclude_tags`，可指定標籤字典並將其中的標籤排除於集計之外。報告中只會留下字典裡沒有的標籤，藉此找出漏打逗號或空格等誤輸入的提示詞

**2026.09.09**

- `D2_MergeCnet`: 新增將多個 `cnet_stack` 整合為一的節點

**2026.08.26**

- `D2_CreatePoint`: 新增透過拖曳標記來輸出 XY 座標的節點

**2026.07.27**

- `D2_XYListCollector`: 新增在 XY Plot 的循環執行中累積資料、並在最後以陣列輸出的節點
- Text 系節點（`D2_RegexSwitcher` / `D2_Prompt` / `D2_LoadCSV` 等）: 將節點選單的分類從 `D2` 變更為 `D2/Text`

**2026.07.25**

- `D2_LoadCSV`：新增讀取 CSV / TSV 檔案並指定行・列範圍取出的節點
- `D2_SaveCaption`：修正排除標籤的比較，將括號的跳脫（`\(` `\)` `\[` `\]`）與素括號視為相同
- `D2_SaveCaption`：新增從輸出標籤移除括號跳脫的 `remove_escape`
- `D2_SaveCaption`：將 `replace_underscore` 改為 `word_separator`（`underscore` / `space` / `none`），可將單字分隔統一為空格或底線任一方

**2026.07.24**

- `D2_TextConcat`：新增可調整輸入數量的文字結合節點
- `D2_ListToString` / `D2_RegexSwitcher` / `D2_TagReport`：統一分隔字元（separator）的選項表記（`Comma + Space` / `Comma` / `Line break` / `Semicolon` / `Space` / `None`）。舊工作流程中儲存的值仍可正常運作
- `D2_PromptSanitizer`：新增換行轉換（`newline_mode`）、重複標籤刪除（`remove_duplicate_tags`）、結尾逗號刪除（`strip_trailing_comma`）

**2026.07.19**

- `D2_LoadText` / `D2_SaveCaption` / `D2_TagReport`：新增編輯訓練用標註的節點
- `D2_FolderImageQueue` / `D2_LoadFolderImages` / `D2_XYFolderImages`：新增 `include_subfolders`，可同時處理子資料夾內的圖像（也可在 `folder` 中直接寫入 `**`）
- `D2_FolderImageQueue` / `D2_LoadFolderImages` / `D2_XYFolderImages`：`extension` 可以 `*.png, *.jpg, *.webp` 這樣以逗號分隔指定多個副檔名

**2026.07.01**

- `D2_XYGridImage`：新增以文字輸出生成參數列表的 `memo` 輸出（用於連接 `D2 Save Image Eagle` 的 `memo_text`）
- `D2_CheckpointLoader` / `D2_LoadDiffusionModel` / `D2_LoadDiffusionModelSet`：輸入新增 `d2_pipe`（例如與 `D2_XYPlotEasy` 併用時，可將 `model` 等合流到接收到的 pipe 中）

**2026.06.27**

- `D2_LoadDiffusionModelSet`：新增節點（整合 Load Diffusion Model ＋ Load VAE ＋ Load CLIP）
- `D2_TD2Pipe`：擴充為可保存 `model` / `clip` / `vae` / `positive_cond` / `negative_cond`
- `D2_KSampler` / `D2_KSamplerAdvanced`：將 `model` / `clip` / `vae` 改為 optional，只需單一 `d2_pipe` 連線即可連接
- `D2_CheckpointLoader` / `D2_LoadDiffusionModel` / `D2_LoadDiffusionModelSet`：輸出新增 `d2_pipe`
- `D2_Pipe`：新增 `model` / `clip` / `vae` / `positive_cond` / `negative_cond` 的輸入/輸出支援

**2026.06.26**

- `D2_XYPlotEasy` / `D2_XYPlotEasyMini`：新增選擇 Diffusion 模型的 `unet_name` 輸入，以及選擇使用 `ckpt_name` 或 `unet_name` 的 `ckpt_type`。輸出也新增 `ckpt_type`。
- `D2_ImageResize`：修正將 `use_tiled_vae` 設為 `True` 並使用 3D VAE（如 qwen_image_vae）時發生錯誤的問題

**2026.06.18**

- `D2_QueueButton`：可通過拖放收納至畫面上方的動作列（actionbar）
- `D2_QueueButton`：修正變更 Batch count 時會反映前一個值的問題

**2026.06.15**

- `D2_CutByMask`：新增 `round_to`，可將裁剪矩形向上取整到 8px 等單位
- `D2_EmptyImageAlpha`：新增 `output_alpha`，可不附加 α 通道而以 RGB 輸出

**2026.06.10**

- `D2_PromptSanitizer`：新增 `remove_extra_comma`，用於整理多餘的逗號

**2026.06.08**

- `D2_PromptSanitizer`：新增

**2026.06.03**

- `D2_ControlnetLoader` / `D2_KSampler`：支援 MASK 輸入

**2026.05.29**

- `D2_PresetSelector`: 新增
- `D2_PresetSelector`：新增 `preset_name` 輸入（可從外部切換預設），並為 `preset_text` 加入範例預設值
- `D2_ControlnetLoader` / `D2_KSampler`：支援 kohya-ss 的 Anima-LLLite。新增 `controlnet_type` 輸入（需要 [ComfyUI-Anima-LLLite](https://github.com/kohya-ss/ComfyUI-Anima-LLLite)）

**2026.04.13**

- `D2_SaveAudioEagle`: 新增

**2026.03.09**

- `D2_XY_ModelList`: 新增支援取得 "diffusion_models" 清單

**2026.03.03**

- `D2 KSampler` / `D2 KSampler Advanced`: 修復了當 d2_pipe 內容為空時反映 KSampler 值的問題

**2026.0２.13**

- `D2 Prompt`: 更改為切換開關，可以停用令牌計數
- `D2 Load Diffusion Model`: 新增節點

**2026.01.16**

- `D2 XYPlot Easy Mini`: 修復了載入並執行 `D2 XYPlot Easy` 工作流時有時會出現錯誤的問題

**2025.10.25**

- `D2_FilenameTemplate`: 新增檔案名稱無效字元正規化選項

**2025.10.13**

- `Prompt Convert`: 複製提示詞後自動關閉對話框

**2025.10.09**

- `D2_SaveImage` / `D2_SaveImageEagle`: 變更為 JPEG / WEBP 格式不儲存工作流程。因為當工作流程或提示變長時,會超過 Exif 容量限制而無法儲存。

**2025.09.22**

- `D2_KSampler`: 修改為當在 positive、negative 參數中指定提示詞時，覆蓋 d2_pipe 內的 positive、negative 設定

**2025.09.14**

- `D2_SaveImage` / `D2_SaveImageEagle`: 在元數據中添加 A1111 風格的生成參數
- `D2_SaveImageEagle`: 當連接 d2_pipe 時自動創建 A1111 風格的備忘錄
- `D2_LoadImage`: 新增支援輸出使用 "Save Image With Prompt" 和 "Save Image w/Metadata" 保存的提示詞

**2025.08.20**

- `D2_FilenameTemplate` / `D2_FilenameTemplate2`: 支援從陣列、字典和物件中獲取值
- `D2_FilenameTemplate` / `D2_FilenameTemplate2`: 新增預設功能
- `D2_KSampler` / `D2_KSamplerAdvanced`: 將 width / height 註冊到 d2_pipe

**2025.08.10**

- `D2 Any Delivery`: 新增節點

**2025.08.09**

- `D2_KSampler`: 新增對 Qwen-Image latent 的支援

**2025.08.07**

- `D2_SaveImageEagle` / `D2_SendFileEagle`: 新增功能

**2025.08.06**

- `D2_FilenameTemplate` / `D2_FilenameTemplate2`: 新增增減輸入項目功能。新增seed
- 更新了多個範例工作流程

**2025.08.05**

- `D2_SaveImage`: 新增對 WEBP、動畫WEBP 和 JPEG 格式的支援

**2025.07.19**

- `D2_CheckpointList` / `D2_LoraList`: 已刪除
- `D2_ImageResize`: 新增旋轉功能。也支援遮罩

**2025.06.22**

- `D2_SaveImage`: 新增功能

**2025.06.19**

- `D2_PromptConvert`: 支援NovelAI4的新權重方式

<details>
<summary><strong>2025.05.02</strong></summary>

- `D2_ProgressPreview`: 新增功能。
- `D2_XYUploadImage`: 新增加。

</details>


<details>
<summary><strong>2025.04.30</strong></summary>

- `D2_FolderImageQueue` `D2_FolderImages` `D2_LoadFolderImages`: 添加排序功能

</details>


<details>
<summary><strong>2025.04.28</strong></summary>

- `D2_FolderImageQueue`: 將起始編號從 `1` 更改為 `0`

</details>


<details>
<summary><strong>2025.04.24</strong></summary>

- `D2_FilenameTemplate2`：新增功能。支援多行的 `D2_FilenameTemplate` 版本
- `D2 EmptyImage Alpha` 顏色指定改為 red green blue。同時新增顏色樣本

</details>


<details>
<summary><strong>2025.04.22</strong></summary>

- `D2_CutByMask`: 新增了 `square_thumb` 模式，可使用最大尺寸的正方形進行裁剪
- `D2_XYFolderImages` / `D2_LoadFolderImages`: 修改為每次更新圖像列表。新增顯示圖像數量
- `D2_LoadImage`: 修復了在A1111中創建的PNG圖像提示無法輸出的錯誤

</details>


<details>
<summary><strong>2025.04.18</strong></summary>

- `D2_KSamplerAdvanced`: 添加了參數 `weight_interpretation` 和 `token_normalization` 用於調整提示詞權重
  - 使用需要安裝 [Advanced CLIP Text Encode](https://github.com/BlenderNeko/ComfyUI_ADV_CLIP_emb/)。

</details>


<details>
<summary><strong>2025.04.16</strong></summary>

- `D2_Prompt`：添加LoRA插入按鈕
- `D2_KSampler` / `D2_KSamplerAdvanced`：支援A1111方式的LoRA載入提示詞。在KSampler內部進行LoRA載入
- `D2_LoadLora`：輸出的 `prompt` 更改為不刪除A1111方式的LoRA載入提示詞。傳統的輸出已重新命名為 `formatted_prompt`

</details>


<details>
<summary><strong>2025.04.14</strong></summary>

- `D2 Cut By Mask`: 新增功能
- `D2 Paste By Mask`: 新增功能
- `D2 XY Model List`: 支援升頻模型
- `D2 KSampler Advanced`: 輸出增加 d2_pipe

</details>


<details>
<summary><strong>2025.04.09</strong></summary>

- `D2_LoadImage`: 新增檔案名稱和檔案路徑的輸出
- `D2_FilenameTemplate`: 為`format`新增工具提示（滑鼠懸停時顯示）

</details>


<details>
<summary><strong>2025.04.06</strong></summary>

- `D2 Image Mask Stack`: 新增功能
- `D2 Mosaic Filter`: 新增功能

</details>


<details>
<summary><strong>2025.04.02</strong></summary>

- `D2 Prompt`：新增功能
- `D2 Delete Comment`：整合至`D2 Prompt`

</details>


<details>
<summary><strong>2025.03.31</strong></summary>

- `D2 Token Counter`: 新增功能

</details>


<details>
<summary><strong>2025.03.25</strong></summary>

- 新增註釋快捷鍵（ctrl + /）
- `D2 XYPlot Easy Mini`: 新增了 `D2 XYPlot Easy` 的輸出插槽受限版本

</details>


<details>
<summary><strong>2025.03.23</strong></summary>

- `D2 Delete Comment`: 新增功能
- `D2 Load Lora`: 新增使用A1111格式的選項
- `D2 Model List`: 新增以A1111格式獲取列表的選項

</details>


<details>
<summary><strong>2025.02.27</strong></summary>

- `D2 Load Lora`: 新增
- `D2 Multi Output`: 新增 x_list/ylist 輸出

</details>


<details>
<summary><strong>2025.02.23</strong></summary>

- `D2 Model and CLIP Merge SDXL`: 新增 checkpoint 合併節點

</details>


<details>
<summary><strong>2025.01.20</strong></summary>

- `D2 XY Seed2`: 新增節點
- `D2 XY Plot / D2 XY Plot Easy`: 新增可指定XY繪圖起始位置的功能
- `D2 XY Plot / D2 XY Plot Easy`: 新增XY繪圖預估剩餘時間顯示
- `D2 Regex Replace`: 新增可在替換字串中使用空白的功能

</details>


<details>
<summary><strong>2024.12.28</strong></summary>

- `D2 Pipe`: 新增節點
- `D2_KSampler / D2_XYPlotEasy`：將 xy_pipe 名稱更改為 d2_pipe

</details>


<details>
<summary><strong>2024.12.18</strong></summary>

- `D2 Filename Template`: 新增節點
- `D2 Grid Image`: 新增了可以通過圖片數量來指定網格圖像輸出觸發的功能

</details>


<details>
<summary><strong>2024.12.16</strong></summary>

- `D2 XY String To Plot`: 新增節點
- `D2 XY Grid Image`: 支援標籤中的換行符
- `D2 XY Grid Image`: 新增標籤輸出開關選項
- `D2 XY Prompt SR`: 支援包含換行符的文本
- `D2 XY Plot Easy`: 修改為在指定 seed 為 `-1` 時，在 `x/y_annotation` 中記錄隨機值

</details>


<details>
<summary><strong>2024.12.14</strong></summary>

- `D2 KSampler`：新增 `xy_pipe` 以連接 `D2 XY Plot Easy`
- `D2 Grid Image`：新增 `grid_pipe` 以連接 `D2 XY Plot` 和 `D2 XY Plot Easy`
- `D2 XY Plot Easy`：新增功能
- `D2 XY Model List`：新增檔案名稱和日期排序功能。新增支援 Sampler 和 Scheduler 列表獲取

</details>


<details>
<summary><strong>2024.12.05</strong></summary>

- 為 `D2 KSampler` / `D2 KSampler` 新增了 Conditioning 輸出

</details>


<details>
<summary><strong>2024.11.27</strong></summary>

- 新增 `D2 Preview Image`

</details>


<details>
<summary><strong>2024.11.23</strong></summary>

- 新增 `D2 Model List`

</details>


<details>
<summary><strong>2024.11.21</strong></summary>

- `D2 Checkpoint Loader`: 新增 Vpred（v_prediction）相關設定
- `D2 Image Resize`: 修改為可輸出 Latent

</details>


<details>
<summary><strong>2024.11.20</strong></summary>

- `D2 Image Resize`: 追加放大模型支援（如 SwinIR_4x）

</details>


<details>
<summary><strong>2024.11.18</strong></summary>

- 一次添加了許多功能
- 新增 `D2 Controlnet Loader`、`D2 Get Image Size`、`D2 Grid Image`、`D2 Image Stack`、`D2 List To String`、`D2 Load Folder Images`
- 新增 XY Plot 相關功能
- 新增 `D2 XY Annotation`、`D2 XY Checkpoint List`、`D2 XY Folder Images`、`D2 Grid Image`、`D2 XY List To Plot`、`D2 XY Lora List`、`D2 XY Plot`、`D2 XY Prompt SR`、`D2 XY Prompt SR2`、`D2 XY Seed`
- 現有節點也有修改，詳情請參考提交歷史記錄

</details>


<details>
<summary><strong>2024.11.02</strong></summary>

- `D2 Regex Switcher`: 新增輸入文字確認用文字區域的顯示/隱藏切換

</details>


<details>
<summary><strong>2024.10.28</strong></summary>

- 新增 `Prompt convert`: 用於 `NovelAI` 和 `StableDiffusion` 提示詞互相轉換的對話框
- `D2 Folder Image Queue`: 修復圖像生成數量不一致的問題

</details>


<details>
<summary><strong>2024.10.26</strong></summary>

- 新增 `D2 EmptyImage Alpha`
- 新增 `D2 Image Resize`
- 新增 `D2 Resize Calculator`

</details>


<details>
<summary><strong>2024.10.24</strong></summary>

- 新增 `D2 Regex Replace`
- 新增 `D2 Folder Image Queue`
- `D2 Load Image`: 新增圖像路徑輸入
- `D2 KSampler(Advanced)`: Input 新增 Positive / Negative Conditioning
</details>


<details>
  <summary><strong>2024.10.19</strong></summary>

- 新增 `D2 Queue Button`

</details>

<details>
  <summary><strong>2024.10.18</strong></summary>

- `D2 Size Selector`: 新增從圖像獲取尺寸的功能
- `D2 Size Selector`: 新增可選擇「四捨五入」和「捨去」的調整方式

</details>

<details>
<summary><strong>2024.10.14</strong></summary>

- `D2 Load Image`: 修復處理無 Exif 數據圖像（如從剪貼板貼上）時的錯誤

</details>

<details>
  <summary><strong>2024.10.11</strong></summary>

- `D2 Regex Switcher`: 新增在連接字串時可指定分隔符

</details>

<details>
  <summary><strong>2024.10.10</strong></summary>

- `D2 Load Image`: 新增 "Open Mask Editor" 按鈕

</details>

<details>
  <summary><strong>2024.10.08</strong></summary>
  
  - `D2 Load Image`: 新增功能

</details>

<details>
  <summary><strong>2024.10.03</strong></summary>

- `D2 Regex Switcher`: 修復匹配搜索但未處理的問題

</details>

<details>
  <summary><strong>2024.10.02</strong></summary>

- 整合現有節點創建

</details>
