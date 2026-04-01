# バラバライルカ（旧カイル君プロジェクト）

VTuberマスコット「カイル君」として企画されたイルカキャラクタープロジェクト。
Claudeによる3Dモデル生成を試みたが、ポリゴンがバラバラになる結果に。
その「壊れた」造形が逆に面白いため、**バラバライルカ**として保存・公開する。

## ファイル構成

### キャラクターデザイン
- `blYmwksb.png` — キャラシート（表情差分: HAPPY / SURPRISED / SMUG / WORRIED）
- `d5WFeckE.png` — キャラシート（三面図 + 小道具デザイン）

### 3Dモデル（Claude生成 — VRM/Blender）
- `kairu_vt_prototype.vrm` — プロトタイプVRMモデル（636KB・ローポリ）
- `kairu_vt_refined.vrm` — リファインVRMモデル（4.2MB）
- `kairu_vt_prototype.blend` — Blenderソース（プロトタイプ）
- `kairu_vt_refined.blend` — Blenderソース（リファイン版）

### 3Dモデル（イルカ単体 — GLB）
- `イルカの3dモデル.glb` — イルカ3Dモデル（32MB）
- `dolphin+3d+model.glb` — 同上・英名版（34MB）
- `dolphin+3d+modelのコピー.glb` — 上記のコピー

### ビューア
- `viewer.html` — Three.js製の3Dビューア（全モデル切替可能）

## ビューアの使い方

```bash
cd カイル君プロジェクト
python3 -m http.server 8765
# ブラウザで http://localhost:8765/viewer.html を開く
```

- マウスドラッグ: 回転
- スクロール: ズーム
- ドロップダウン: モデル切替

## 経緯

1. VTuberマスコットとしてイルカキャラ「カイル君」をデザイン
2. Claudeに3Dモデル（VRM）生成を依頼
3. ポリゴンがバラバラに崩壊した独特の造形が生まれる
4. VTuberとしては使えなかったが、この「壊れ方」が面白いのでサンドボックスとして保存
