# LeRobot Episode Scoring Toolkit（フォーク元を日本語版）

<p align="center">
    <img src="https://raw.githubusercontent.com/sammyatman/score_lerobot_episodes/refs/heads/main/LeRobotEpisodeScoringToolkit.png" height="350" alt="LeRobotEpisodeScoringToolkit" />
</p>
<p align="center">
    <em>LeRobot のエピソードを定量的にスコアリングするための軽量ツールキット。</em>
</p>

<p align="center">
    <a href="https://github.com/RoboticsData/score_lerobot_episodes/blob/main/LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-blue.svg"></a>
    <a href="https://github.com/RoboticsData/score_lerobot_episodes"><img alt="Python 3.8+" src="https://img.shields.io/badge/python-3.8+-blue.svg"></a>
    <a href="https://github.com/RoboticsData/score_lerobot_episodes/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/RoboticsData/score_lerobot_episodes"></a>
</p>

> **Note**  
> このリポジトリの機能は **Robotdata Studio** に統合されています。  
> - データ収集プラットフォームで約 20% 品質向上  
> - 既存の LeRobot データセットとシームレス統合  
> - 高度な多様性スコアリングとデータサニタイズ機能  
>  
> https://studio.robotdata.com

# LeRobot Episode Scoring Toolkit

ロボットデモエピソードを複数の品質軸から評価・フィルタリングするツールキットです。  
古典的 CV 指標（ブラー・露光・滑らかさなど）と、任意の Gemini ベース VLM 判定を組み合わせ、エピソードを **0〜1 のスコア**で評価します。

---

## ✨ 特徴

| 指標 | 関数名 | 内容 |
|------|--------|-------|
| 視覚的明瞭さ | `score_visual_clarity` | ブラー、露光、暗所判定 |
| 滑らかさ | `score_smoothness` | 関節角度の2次導関数 |
| 経路効率 | `score_path_efficiency` | 直線距離 vs 実経路 |
| 衝突 / スパイク | `score_collision` | 急加速スパイク |
| 関節安定性（最後2秒） | `score_joint_stability` | 最終姿勢の静止度 |
| グリッパ一貫性 | `score_gripper_consistency` | 閉じる vs 把持 |
| アクチュエータ飽和 | `score_actuator_saturation` | 指令と実動作の差 |
| タスク成功 (VLM) | `score_task_success` | Gemini による成功判定 |
| 実行時間ペナルティ | `score_runtime` | エピソード長の外れ値判定 |

---

## ⚙️ インストール

### 1. リポジトリ取得
```bash
git clone https://github.com/RoboticsData/score_lerobot_episodes.git
cd score_lerobot_episodes
```

### 2. 依存関係インストール
```bash
pip install -e .
```

uv版:
```bash
pip install uv
uv pip install -e .
```

### 3. Gemini API キー設定（任意）
```bash
export GOOGLE_API_KEY="your-api-key"
```

---

## 🚀 クイックスタート

```bash
python score_dataset.py   --repo_id lerobot/aloha_static_pro_pencil   --output ./output/lerobot/aloha_static_pro_pencil   --threshold 0.5
```

---

## 📖 使用方法

### 主な引数

- `--repo_id`: HuggingFace リポ ID（必須）
- `--root`: ローカルデータセットパス
- `--output`: フィルタ済み出力先
- `--threshold`: 0〜1 のスコア閾値
- `--vision_type`: `opencv` / `vlm_gemini`（デフォルトは `opencv`。Gemini は不要）
- `--train-baseline`: フィルタ前データで学習
- `--train-filtered`: フィルタ後データで学習
- `--plot`: 分布表示

---

## 📁 出力形式

### JSON例
```json
{
  "episode_id": 0,
  "camera_type": "camera_0",
  "aggregate_score": 0.752,
  "per_attribute_scores": {
    "visual_clarity": 0.85,
    "smoothness": 0.78
  }
}
```

---

## 📂 リポジトリ構造

```
score_lerobot_episodes/
├── src/
│   └── score_lerobot_episodes/
│       ├── data.py
│       ├── vlm.py
│       ├── evaluation.py
│       ├── corrupt.py
│       └── scores/
├── score_dataset.py
├── train.py
├── ui.py
├── pyproject.toml
├── requirements.txt
├── README.md
├── results/
├── output/
└── checkpoints/
```

---

## 🤖 学習と評価

### フィルタなし
```bash
python score_dataset.py   --repo_id username/dataset   --train-baseline True
```

### フィルタ後
```bash
python score_dataset.py   --repo_id username/dataset   --output ./filtered   --threshold 0.6   --train-filtered True
```

---

## 🔧 トラブルシューティング

- Gemini を使わないなら `--vision_type opencv` を指定
- `google.generativeai` がない → `--vision_type vlm_gemini` を使う場合のみ `pip install -r requirements.txt`
- Gemini レート制限 → `opencv` に切替
- 全除外された → `--threshold` を下げる
- OOM → `batch_size` を減らす

---

## 🤝 コントリビュート
1. Fork  
2. ブランチ作成  
3. コミット  
4. プッシュ  
5. PR

---

## 📄 ライセンス
Apache 2.0

---

## プライベートな使い方

```bash
python score_dataset.py --repo_id lerobot/aist_bimanip_dataset  --root /data2/aloha_real/PostTrainingPickPlaceCache/ --output /data2/aloha_real/PostTrainingPickPlaceCache_LerobotEpisodeSocring/ --threshold 0.5 --vision_type opencv
```

--repo_id は HuggingFace 上のリポジトリ ID ですが、ローカルデータセットを直接指定することもできます。
