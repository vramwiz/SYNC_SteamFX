# ライセンスと共通基盤の由来

湯気演出（SYNC_SteamFX）: Copyright (c) 2026 VRAMの魔術師

本体のソースコードは GNU General Public License v3.0（GPL-3.0-only）です。[ライセンス全文](LICENSE)

AviUtl2との接続には、VRAMの魔術師が作成したDelphi用SDKを使用しています。

## 継承元

Delphi プロジェクト、Win64 のビルド設定、DLL 登録の骨格、共通 ABI、フィルターテーブル登録処理、配布用フォルダーは SYNC_WeatherFX から継承しました。共通基盤は SYNC_AquaFX、SYNC_ParticleFX、SYNC_Mine、SYNC_PhotoShot、SYNC_Nicomea、Syncroh2 / SYNC_Lyrics に由来し、設定ボタンによる一括反映は Aul2AudioFilter を参照した実装を引き継いでいます。
