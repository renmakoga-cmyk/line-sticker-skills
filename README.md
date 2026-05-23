# line-sticker-skills

写真からLINEスタンプを自動生成・申請するための [Codex](https://chatgpt.com/codex) スキル定義です。

## 含まれるスキル

| スキル | 用途 |
|---|---|
| `line-sticker-generate` | 写真から似顔絵風LINEスタンプ素材（32個の透過PNG、main/tab、ZIP、プレビュー、メタデータ）を生成・検証する |
| `line-sticker-submit` | 完成済みZIPを Codex in Chrome から LINE Creators Market へアップロードし、審査リクエストまで進める |

## インストール

```bash
git clone https://github.com/renmakoga-cmyk/line-sticker-skills.git /tmp/line-sticker-skills
mkdir -p ~/.codex/skills/line-sticker-generate ~/.codex/skills/line-sticker-submit
cp -r /tmp/line-sticker-skills/line-sticker-generate/* ~/.codex/skills/line-sticker-generate/
cp -r /tmp/line-sticker-skills/line-sticker-submit/* ~/.codex/skills/line-sticker-submit/
```

検証スクリプトは Python 3 と Pillow が必要です。

```bash
python3 -m pip install --user Pillow
```

## 使い方

スキル設置後、Codex に写真を渡して次のように依頼します。

- 素材だけ作る場合: 「この写真でLINEスタンプを作ってください。」
- 申請まで進める場合: 「この写真でLINEスタンプを作って、申請まで進めてください。」

詳しい使い方や注意点は、関連記事をご覧ください。

## 注意事項

- このプロジェクトは LINE株式会社、OpenAI、Google、その他のサービス提供元とは **一切提携していません**。各サービスを利用する際は、各社の利用規約に従ってください。
- 生成された画像・ZIP・`metadata.txt`・実行ログには個人写真や個人情報が含まれる可能性があるため、**公開リポジトリにコミットしないでください**。
- 商標や他者の著作物を含む画像を生成しないよう、各スキルの注意書きに従ってください。

## ライセンス

[MIT License](LICENSE)
