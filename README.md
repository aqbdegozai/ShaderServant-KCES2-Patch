# ShaderServant KCES2対応パッチ（SSP）

KCES2 で衣装の材質を調整し、COM3D2.5・CRC3D3 と公式連携できます。

[![最新版](https://img.shields.io/github/v/release/aqbdegozai/ShaderServant-KCES2-Patch.svg?label=Latest)](https://github.com/aqbdegozai/ShaderServant-KCES2-Patch/releases/latest) [![累計DL](https://img.shields.io/github/downloads/aqbdegozai/ShaderServant-KCES2-Patch/total.svg?label=%E7%B4%AF%E8%A8%88DL&color=007ec6)](https://github.com/aqbdegozai/ShaderServant-KCES2-Patch/releases)

**必要な環境・ファイル**　Windows 版 KCES2 と各導入先の BepInEx 5、[ShaderServant](https://github.com/krypto5863/COM3D2.ShaderServant) の正規配布ファイル `nprshaders`（別途必要）

[![最新版をダウンロード](https://img.shields.io/badge/最新版をダウンロード-238636?style=for-the-badge)](https://github.com/aqbdegozai/ShaderServant-KCES2-Patch/releases/latest)　[更新履歴](https://github.com/aqbdegozai/ShaderServant-KCES2-Patch/releases)

## 導入方法

配布ページの **Assets** から `SSP-v…zip` をダウンロードしてください。

1. ゲームを終了します。Sybaris に `COM3D2.NPRShader.Plugin` がある場合は、その DLL をゲームフォルダー外に退避してください。
2. KCES2 フォルダーに `ShaderServantPacks/nprshaders` を配置します。インストーラーが配置を確認します。
3. ダウンロードした ZIP を展開し、`Install.cmd` を実行します。連携するゲームを選択します。両方を選択でき、未選択なら KCES2 単体で導入します。

## 操作方法

| 環境 | 開き方・操作 |
|---|---|
| KCES2 | F9 または「材質編集」 |
| COM3D2.5 | F9 または公式ショートカットバーの SSP アイコン |
| CRC3D3 | F9 → モデル選択 → 衣装を選択。マップ上で材質をプレビューできます。 |

- COM3D2.5 の公式連携は「NEW EDIT MODE」から KCES2 に進み、衣装を着用・調整して公式の「完了」で戻ります。
- CRC3D3 ではゲームから KCES2 を開き、対象キャラの材質を調整して公式の「完了」で戻ります。
- COM3D2.5 の配置モデルは「配置モデル・背景」→「モデル選択」から選び、必要に応じて「対象を更新」を押します。
- 項目横の R で画像や数値を戻せます。シェーダー選択の「デフォルト」で元の材質に戻します。

## 設定と保存先

COM3D2.5 は `BepInEx/config/local.com3d25.shaderservantbridge.cfg` をゲーム終了後に編集します。`[UI]` の初期値は `Hotkey = F9`、`RequireControl = false`、`RequireAlt = false` です。

`[Compatibility]` の `LocalNprMaterials` は旧 NPR 材質の自動適用、`GuardLegacyNprTextures` は旧 NPR の読み込みエラー回避です。各設定は `false` で停止します。

KCES2 は `BepInEx/config/local.kces2.materialeditor.cfg` の `[Window]` に位置と倍率を保存します。

| 内容 | ゲームフォルダーからの相対パス |
|---|---|
| 材質・環境設定 | `SS_MOD/SS_etc` |
| 衣装 MOD・配置アイテム MOD（2.5） | `SS_MOD` |
| TEX ライブラリー | `SS_MOD/SS_TEX` |
| 導入時のバックアップ | `SS_MOD/SS_etc/SSP_Backups` |

[ShaderServant](https://github.com/krypto5863/COM3D2.ShaderServant) 制作 krypto5863 氏

---

[aqbdegozai のプラグイン一覧](https://github.com/aqbdegozai/COM3D2_5_StudioAssist/blob/main/PLUGINS.md)
