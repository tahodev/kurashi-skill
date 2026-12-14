---
name: bosai-typhoon
description: 気象庁の台風情報JSONで現在発生中の台風の有無と情報を確認する。台風、台風何号、台風接近、進路の質問に対応。APIキー・ログイン不要。地震・津波・気象警報はbosai-alert、天気予報はjma-weather、雨雲はamagumoを使う。
license: MIT
metadata:
  category: disaster
  locale: ja-JP
---

# bosai-typhoon

気象庁の台風情報JSONを読み、現在発生中の台風情報の有無を確認するスキル。気象庁はユーザー登録なしで機械可読な気象・防災データを公開している。APIキー不要。

**実測日: 2026-12-14。現在の台風一覧エンドポイントを再実測。**

## 基本の流れ

```bash
curl -sm 30 -w '\nHTTP %{http_code}\n' https://www.jma.go.jp/bosai/typhoon/data/targetTc.json
```

**応答は配列で確認する:**

- `https://www.jma.go.jp/bosai/typhoon/data/targetTc.json` は発生中の台風一覧。**200で空配列 `[]`** は現在発表中の台風情報がない正常な応答。
- 2026-12-14に `targetTc.json` がHTTP 200・空配列を返すことを実測。旧パス `data/list.json` は同日HTTP 404を返し、現行確認用の入口として使えない。
- 200で台風一覧があれば、一覧に含まれる `tropicalCyclone` 番号を使って `specifications.json` と `forecast.json` を取得し、応答の時刻・位置・進路予報を読む。詳細のフィールドを推測してはならない。
- 5xx・タイムアウト・不正なJSONは取得失敗。1〜2回だけ再試行し、直らなければ失敗と明示する。失敗を「台風なし」と報告してはいけない(「ない」と「取れない」は別の意味)。

## 発生時の詳細データについて

発生中一覧は `targetTc.json` に返るが、2026-12-14の実測時は空で詳細を取得できなかった。台風が一覧に載る時点で、対象番号の `specifications.json` と `forecast.json` の実際の応答を確認してから各フィールドを読む。番号をURLへ入れる方法やフィールド名を推測しない。発生時は、人間向けの確認として気象庁の防災情報ページ(<https://www.jma.go.jp/bosai/map.html>)を併せて案内する。

## エラー・失敗時の対応

共通の取得時チェックリストは [共通レスポンス契約](../docs/response-contract.md) の「取得時の落とし穴チェックリスト」を参照。

- **旧パス `data/list.json` の404**: 現行の台風一覧パスとして使わない。`data/targetTc.json` を確認する。
- **台風一覧の取得失敗を「台風なし」と言わない**: 空配列だけを無発表と判断する。404・5xx・タイムアウト・不正なJSONは取得できなかったと明言し、map.htmlを案内する。
- **curlにはタイムアウトを付ける**(`-sm 30`)。応答がないまま待ち続けない。

## 注意

- 台風情報は命に関わる。接近・影響の判断はこのスキルの結果だけで行わず、気象庁・自治体の公式発表を確認するよう必ず添える。
- 確認時刻を一緒に伝える(「○時○分時点では発生中の台風情報はなかった」)。台風はいつ発生するかわからない。

## English summary

Checks JMA's typhoon JSON feed for currently active typhoon information. No API key or login. The current active-typhoon list is `targetTc.json`: a 200 empty array means no currently issued typhoon information. Verified 2026-12-14 (200, empty); the old `data/list.json` path now returns 404. If the list contains entries, inspect the returned numbered entries and the corresponding actual specification/forecast JSON before relying on any fields. Timeouts, 5xx responses or invalid JSON are retrieval failures, never "no typhoon". Always attach the check time and point to official JMA announcements for safety decisions.
