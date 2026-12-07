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
