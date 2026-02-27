# FL-IsaacSim

Isaac SimとFederated Learningを組み合わせた、複数のJetBotロボットによる人物検出シミュレーションプロジェクトです。

## 概要

このプロジェクトは、Isaac Sim環境内で複数のJetBotが歩行者を検出しながら移動し、各ロボットのカメラ画像を収集するシミュレーションを実行します。収集したデータは連合学習（Federated Learning）に利用されます。

## 必要な環境

- NVIDIA Isaac Sim
- Python 3.x
- 必要なPythonパッケージ: `numpy`, `PIL`, `cv2`, `omni.usd`など

## ディレクトリ構成

```
FL-IsaacSim/
└── isaac-sim/
    └── isaac-fed.py         # メインシミュレーションスクリプト
    ├── people_walking.txt   # 各人物の歩行設定
    └── people.yaml          # People Simulationの設定ファイル
```

## セットアップ手順

### 1. NavMeshの追加

シーン内の人物がナビゲーションできるようにNavMeshを設定します。

1. Mesh Planeを作成
2. 作成したMesh PlaneにNavMeshVolumeを追加

### 2. 設定ファイルの編集

#### `people.yaml` の編集

```yaml
asset_path: <対象シーンを含むUSDファイルのパス>
```

`asset_path`に使用するシーンのUSDファイルパスを指定します。

#### `isaac-fed.py` の編集

以下のパラメータを環境に合わせて設定します：

```python
# 画像保存先ディレクトリ（各JetBotの撮影画像が保存されます）
BASE_SAVE_DIR = "/path/to/robot_images"

# 動画保存先ディレクトリ（上空・横からの撮影動画が保存されます）
VIDEO_SAVE_DIR = "/path/to/videos"
```

### 3. シミュレーションの実行

1. Isaac Simを起動
2. Script Editorを開く（Window > Script Editor）
3. Script Editorに`isaac-fed.py`の内容を貼り付ける
4. 実行ボタンをクリック（シーンの再生も自動で開始されます）

## ファイル説明

### `isaac-fed.py`

メインのシミュレーションスクリプト。以下の機能を含みます：

- 複数のJetBotロボットの生成と制御
- 各ロボットのカメラからの画像キャプチャ
- 上空カメラと横カメラからの動画撮影
- 人物検出用のバウンディングボックス生成

### `people_walking.txt`

シーン内の各人物の歩行方向を定義します。

### `people.yaml`

People Simulationの設定ファイル。シーンのパスや人物のパラメータを指定します。

## 出力データ

### 画像データ

`BASE_SAVE_DIR/robot_XX/` に各ロボットのカメラ画像が保存されます：
- RGB画像
- バウンディングボックス情報（JSON形式）

### 動画データ

`VIDEO_SAVE_DIR/` に以下の動画が保存されます：
- 上空カメラからの俯瞰映像
- 横カメラからの側面映像