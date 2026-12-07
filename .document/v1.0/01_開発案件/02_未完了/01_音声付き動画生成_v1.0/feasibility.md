# 独立技術試験（非製品コード）

目的: 無料標準ランナー上のVOICEVOX音声生成と、元動画を再エンコードせず合成できることを検証する。製品コード生成・完成判定とは別管理。

- 原本: oni_office_comedy.mp4、30.000秒、540x960、15fps、H.264/AAC。公開Gitへの登録なし。
- 字幕領域のフレーム差分検出: 0, 3, 8, 12, 16, 20, 24, 27秒。
- ローカルFFmpeg予備試験: 合成入力は600Hz試験音（日本語ではない）。原音と混合して30.000秒のH.264/AACを生成できた。映像ストリームSHA-256一致。実音声の合成は未確認。
- Actions: .github/workflows/voicevox-feasibility.yml、commit 55563165840d7e9b13a256c9c39c4c9286e2ab3d、Run 47805224135。試験起動確認、結果は記録時点で未確定。製品コードではない独立検証ワークフロー。
- エンジン: ghcr.io/voicevox/voicevox_engine:cpu-0.26.2、amd64 digest固定。
- 試験選択: 上司=玄野武宏、鬼社員=ずんだもん。公式の使用条件・クレジットを確認。素材の再配布時にはクレジット要件も継承する。
  - https://github.com/VOICEVOX/voicevox_vvm/blob/main/TERMS.txt
  - https://virvoxproject.wixsite.com/official/voicevox%E3%81%AE%E5%88%A9%E7%94%A8%E8%A6%8F%E7%B4%84
  - https://www.zunko.jp/con_ongen_kiyaku.html
- 成功条件: 異なる声の7件のWAV生成、区間内の尺、速度・音程設定、30秒のdialogue.wav、クレジットと測定記録。試験合格後も実動画への合成と聴取は別途確認。
- リスク: Actions Artifactからチャットへの音声転送が未実証。原本を公開リポジトリへ登録しない方針を維持。

## 実施結果（2026-12-07）
- Run 47805224135: 全ステップ成功。Artifact 16052248680（保持3日）、ZIPをチャット実行環境へ取得成功。
- speaker ID: 玄野武宏11、ずんだもん3。全7発話の尺検査に合格。実測秒: 1.898667、2.506667、1.845333、1.344000、1.696000、1.856000、0.906667。すべて指定区間内。音声トラック30.000秒、PCM 24kHz。
- ローカルFFmpegで既存映像に原音0.28倍、会話1.15倍を混合。完成試作品 oni_office_comedy_voiced.mp4、30.000秒、540x960、15fps、H.264/AAC（48kHz）、589422 bytes。映像ストリームSHA-256が原本と一致（f61330eedfa40e922243c3ccdacb11f8f1de8b7cad2ef41072cf1ac394eb6c17）。デコード検査成功。成果物SHA-256: 22770a0a0756d21e741fc0dd15f57dafe979c2242bb94ec82280c957e02c6c84。動画はチャットで提供、public Gitへ未登録。
- T01〜T04、T05の形式・映像保全、音声区間の機械検査: 技術試験合格。主観的な発話品質・動画の人による試聴、異常系、製品実装・正式工程確認は未完了。試験結果を製品の最終合格としない。
- クレジット: VOICEVOX:玄野武宏(CV:ガロ) / VOICEVOX:ずんだもん。動画メタデータにも記録。
