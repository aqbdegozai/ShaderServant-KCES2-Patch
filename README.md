# シェーダーサーバント KCES2対応パッチ（SSP）  
ShaderServant KCES2 Patch v1.1.0

KISS Character Edit System 2（KCES2）で、シェーダーサーバントを利用した材質編集やNPR衣装の作成・使用を可能にする非公式パッチです。  
作成した衣装をCOM3D2.5およびCRC3D3へ連携できます。

## 対応ソフト

- KISS Character Edit System 2（KCES2）
- カスタムオーダーメイド3D2.5（COM3D2.5）
- カスタムロマンスシティ3D3（CRC3D3）

## 主な機能

- NPRシェーダーによる材質編集
- テクスチャの変更・調整
- 光沢、反射、発光、陰影の調整
- NPR衣装MODの作成・出力
- NPR衣装のエディット画面への登録
- COM3D2.5およびCRC3D3への衣装連携
- CRC3D3の場所別衣装管理
- 旧NPR材質の互換処理

## v1.1.0の主な変更点
- 旧NPR肌の影が白くなる問題を修正
- 衣装のめくれ、はだけ等の状態変化への対応を改善

## 必須環境

- Windows版KCES2
- KCES2および連携するゲームにBepInEx 5
- ShaderServantの正規配布ファイル nprshaders

ShaderServant本体は同梱していません。

ShaderServant 配布元（krypto5863氏）  
https://github.com/krypto5863/COM3D2.ShaderServant

## インストール

1. KCES2のフォルダー内に ShaderServantPacks フォルダーを用意し、nprshaders を配置します。
2. SSP-v1.1.0.zip を展開し、Install.cmd を実行します。

CRC3D3との連携を利用する場合は、KCES2とCRC3D3を一緒に更新してください。  
詳しい手順や競合対策は、SSP本体に同梱のREADMEをご覧ください。

## 起動方法

F9キーで材質エディターを呼び出します。

## テスト衣装

動作確認および材質表現の参考として、NPRテスト衣装4着を別途配布します。  
SSP-TestCostumes-v1.1.0.zip をご利用ください。

## 注意事項

- 非公式パッチです。すべてのMODとの互換性を保証するものではありません。
- 公式シェーダーとNPRシェーダーの仕様差により、透過や陰影の表現が異なる場合があります。半透明の衣装では、一部が白く見えることがあります。
- CRC3D3では編集画面での場所別切り替えと個別保存を確認しています。ゲーム進行中の自動着替えは全シーンでの確認が済んでいません。
- 旧版の共通衣装記録は通常枠として扱います。必要に応じて場所別の衣装を再設定してください。
- 各ゲームのアップデートにより動作しなくなる場合があります。
