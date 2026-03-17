# インストール

```powershell
# 仮想環境作成
uv venv .yolo-venv

# アクティベート
.yolo-venv\Scripts\activate

# ライブラリインストール
uv pip install -r .\requirements.txt

# 実行 (※WEBカメラをつないでおく)
python .\yolo11_detection.py
```

