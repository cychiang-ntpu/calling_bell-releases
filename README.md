# calling_bell-releases

CRCL-Bell 紅外線非接觸式眼控叫人鈴（Windows 原生版）的**安裝檔發布 repo**。給使用者看的介紹在網站：
**https://cychiang-ntpu.github.io/CRCL-Bell/**（網站在另一個 repo：[cychiang-ntpu/CRCL-Bell](https://github.com/cychiang-ntpu/CRCL-Bell)）

這個 repo 給開發者的說明：

- **只放安裝檔，沒有原始碼。** 原始碼在私有 repo `williamwill1860/calling_bell`。
- **Releases 怎麼來的**：正式版在本機簽章後，用私有 repo 的 `tools/publish_release.ps1 -Stable` 發到這裡（CI 不簽章，所以不發正式版）。私有 repo 推 `v*` tag 時，GitHub Actions 會建置、測試、用 Inno Setup 打包；tag 帶 `-` 的候選版會把**沒有簽章**的安裝檔自動發到這裡（workflow 用一個只能寫這個 repo 的 fine-grained token）。1.1.x 的候選版 tag 不帶 `v`，不會自動發到這裡。發布說明取自私有 repo 的 VERSION.md 該版段落。
- **程式的自動更新就是讀這裡**：啟動 20 秒後與每 24 小時 GET `https://api.github.com/repos/cychiang-ntpu/calling_bell-releases/releases`，取第一個非草稿、有 `.exe` 資產的 release，tag 依 semver 比較（含 `-rc.N` 預發行段）；比目前新就在介面上提示，使用者按「下載並安裝」才下載。**tag 必須是 `v主.次.修[-預發行]`**，否則被當成 0.0.0、永遠不算新。
- **網站不在這裡了**：2026-12-15 起網站搬到 `cychiang-ntpu/CRCL-Bell`。這裡的 `index.html` 與 `manual/*.html` 只剩轉址，讓舊網址 `https://cychiang-ntpu.github.io/calling_bell-releases/` 繼續有效；要改網站請到那個 repo。
- **這個 repo 的名字不能改**：已安裝的程式用這個名字找新版，網站的下載按鈕也讀這裡的 Releases。
- **安裝檔的數位簽章**：v1.0.0 起正式版有簽章（發行者 Chen-Yu Chiang，SSL.com 核發），Smart App Control 不再封鎖；之前的候選版與 CI 自動發的候選版沒有簽章。
- **這裡只有 Windows 的安裝檔**。Raspberry Pi 4 獨立版的安裝包不放在這裡（由團隊直接裝到機器上）。

計畫：「漸凍人協會眼控叫人鈴研發計畫」（國立臺北大學通訊工程學系 SMSPL 實驗室 × 社團法人中華民國運動神經元疾病病友協會，2026）。
聯絡：江振宇 副教授 cychiang@mail.ntpu.edu.tw
