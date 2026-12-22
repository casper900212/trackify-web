# 戰鬥音訊資產

放入以下 7 個 mp3（見 `docs/superpowers/specs/2026-07-08-battle-audio-design.md`）：

| 檔名 | 用途 |
|---|---|
| `battle_bgm.mp3` | 戰鬥 BGM（無縫循環 30–90s） |
| `atk_slash.mp3` | 角色斬擊（前 4 連擊，<0.6s） |
| `atk_breath.mp3` | 收尾龍吐息（第 5 下，~1s） |
| `boss_goblin.mp3` | 哥布林攻擊 |
| `boss_troll.mp3` | 巨魔攻擊 |
| `boss_dragon.mp3` | 黑龍攻擊（月度×2 節點） |
| `victory.mp3` | 戰鬥勝利（1–2s） |

缺檔時 App 不會崩潰（`AudioService` 對載入失敗容錯），只是沒有聲音。
