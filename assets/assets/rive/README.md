# Rive 動畫檔放這裡

把升級特效的 Rive 檔命名為 **`levelup.riv`** 放進這個資料夾即可自動生效。

- 從 https://rive.app → Community 下載免費 `.riv`(搜 celebration / confetti / level up),或用 Rive 編輯器自製。
- 若 `.riv` 有「狀態機(State Machine)」,把名稱填到 `RiveArt` 的 `stateMachine`
  參數(預設會嘗試自動播放 artboard 的第一個動畫)。
- 沒有放檔案時,升級特效會自動 fallback 成內建的「LEVEL UP!」黃框,不會壞。
