---
title: '【Snowflake】AI_COMPLETE でエージェントループを体験してみた'
tags:
  - Snowflake
  - Cortex
  - ClaudeCode
  - 初心者
  - ハーネス
private: true
updated_at: '2026-12-03T07:21:27+09:00'
id: 4105253776d7056c0adf
organization_url_name: null
slide: false
ignorePublish: false
---


## TL;DR
- ローカルのPythonで、エージェントループのハーネスを動かし、ユーザーの質問に回答するまで Snowflake の AI_COMPLETE を繰り返し呼ぶ機構を作った。
- AI_COMPLETEの `response_format` にJSONスキーマを渡すことで、エージェント側で受け取るJSONの形（キーと、入れられる値）を固定できた。
- エージェントがツールを呼ぶか、ユーザーに回答を返すか、の判断もモデルに推論させることができた。


## やった理由
Claude Code の裏側の仕組みを知るために最小構成を作ってみたいと思ったのがきっかけです。Snowflake内のAI_COMPLETEを使ったのは~~アドカレ投稿~~個人の勉強のためで、AnthropicのAPIを使用したほうが構成はシンプルです。また今回は使用できませんでしたが（最後に言及）、Snowflake内のモデルもAI_COMPLETEを介さずにAPIで呼べます。


## 環境

 - Snowflake（Standard エディション・有料アカウント）
 - ローカルPC

## 作ったもの

質問すると、AI が必要に応じて SQL を書き、ハーネスがそれを実行し、答えが出るまで AI_COMPLETE を繰り返し呼ぶ CLI です。「使っているウェアハウスとロールを教えて」と聞いたときのやり取りが次の図です。

![1 問分のやり取り](https://raw.githubusercontent.com/alfortx/qiita-articles/main/public/sequence-v3.png)

この 1 問の裏で、AI_COMPLETE は 2 回呼ばれています。1 回目で AI が run_sql を選び、ハーネスがその SQL を実行しました。2 回目で AI はその結果を読んで answer を選び、ハーネスはループを抜けて返答を返しています。この「選ぶ → 実行する → 結果を渡して呼び直す」の繰り返しが、エージェントループです。

図の文字の色は、その内容を書いたものを表しています。SQL と最後の返答を書いたのは AI ですが、SQL を実行するのも、返答をユーザーに返すのもハーネスです。①② は、次の構成図の ①② と対応しています。

## 構成

![ハーネスの構成図](https://raw.githubusercontent.com/alfortx/qiita-articles/main/public/architecture-v3.png)

ハーネスは PC で動く Python のコードで、今回（ClaudeCodeで）書いた部分です。AI に渡す選択肢を決め、AI が選んだ SQL を実行し、それまでの会話をまとめて AI_COMPLETE を呼びます。

AI は、毎回渡された会話を読んで「SQL を実行する（run_sql）」か「答える（answer）」のどちらかを選び、SQL や返答を書きます。AI 自身は SQL を実行しません。

## ハーネスの考え方と実装の対応

今回の実装で学んだハーネスの考え方と、それをどう実装したかの対応です。

| 考え方 | 実装 | コード |
|---|---|---|
| AI に渡す選択肢はハーネスが決める | `response_format` の JSON スキーマで、`action` を `run_sql` と `answer` に限る | `ACTION_SCHEMA` |
| 選択肢の意味を AI に伝える | system prompt の末尾に、それぞれの使い方を書く | `TOOL_PROMPT` |
| AI は前の呼び出しを覚えていないので、毎回すべてを送り直す | 会話を配列で持ち、呼ぶたびに 1 本の文字列にして渡す | `agent_turn()` |
| AI は SQL を書くだけで、実行するのはハーネス | `action` が `run_sql` なら Python から SQL を実行し、結果を会話に加える | `agent_turn()`・`run_sql()` |
| 答えが出るまで回す | ループで呼び直し、`answer` が返ったら抜ける | `agent_turn()` |
| 止まらないときの安全弁を持つ | 1 ターンで呼ぶ回数を最大 8 回にする | `MAX_STEPS` |

## AI_COMPLETE の使い方

[AI_COMPLETE](https://docs.snowflake.com/en/sql-reference/functions/ai_complete) は、SQL から LLM を呼ぶ関数です。今回は[文字列形式](https://docs.snowflake.com/en/sql-reference/functions/ai_complete-single-string)を使い、次の引数を渡しています。

| 引数 | 今回渡すもの |
|---|---|
| `model` | `'claude-haiku-5-5'` |
| `prompt` | system prompt と、これまでの会話をつなげた文字列 |
| `model_parameters` | `{"max_tokens": 2048}` |
| `response_format` | `{"type": "json", "schema": {…}}` |
| `show_details` | `TRUE`。本文に加えてトークン数（`usage`）も返る |

prompt は1本の長い文字列です。会話をつなげて 1 本の文字列にするのはハーネスの仕事になります。

戻り値は JSON の文字列です。`response_format` にスキーマを渡すと（[構造化出力](https://docs.snowflake.com/en/sql-reference/functions/ai_complete-structured-outputs)）、スキーマに沿った結果が `structured_output[0].raw_message` に、文字列ではなくオブジェクトのまま入ります。

```json
{
  "created": 1796127353,
  "model": "claude-haiku-5-5",
  "structured_output": [
    {
      "raw_message": {
        "action": "run_sql",
        "sql": "SELECT CURRENT_WAREHOUSE() AS warehouse, CURRENT_ROLE() AS role"
      },
      "type": "json"
    }
  ],
  "usage": {
    "completion_tokens": 121,
    "prompt_tokens": 637,
    "total_tokens": 758
  }
}
```

`raw_message` の中身を書いたのは AI です。ハーネスが決めたのは、その形（キーと、入れられる値）です。

## 応答の JSON スキーマ

AI_COMPLETE にはツールの仕組みがありません。そこで、毎回の応答の形を JSON スキーマで決め、AI に「次の行動」を選ばせます。

```python
# 毎回の応答の形。action に入れられる値（選択肢）はハーネスが決める
ACTION_SCHEMA = {
    "type": "object",
    "properties": {
        "action": {"type": "string", "enum": ["run_sql", "answer"]},
        "sql": {"type": "string"},   # run_sql のとき：実行したい SELECT 文
        "text": {"type": "string"},  # answer のとき：ユーザーへの返答
    },
    "required": ["action"],
}

# 選択肢の意味。AI はこれを読んでどちらを選ぶか判断する（system prompt の末尾に足す）
TOOL_PROMPT = """

# 応答の形
毎回、次のどちらかを JSON で返してください。
- run_sql: Snowflake で SELECT 文を 1 つ実行して確かめる。sql に書く。SELECT 以外は実行されない。
  ウェアハウスやロールは CURRENT_WAREHOUSE() や CURRENT_ROLE()、オブジェクトの一覧は INFORMATION_SCHEMA で調べる。
  結果（最大 20 行）は会話の次の行に「ユーザー: run_sql の結果: {JSON}」として届く。ok が false で retryable が true なら、SQL を直して再実行してよい。
- answer: ユーザーに答える。text に書く。"""
```

`enum` で、`action` に入れられる値を `run_sql` と `answer` の 2 つに限っています。選択肢を決めているのはこのスキーマで、それぞれの意味は TOOL_PROMPT の文章で AI に伝えます。必須は `action` だけで、「run_sql なら sql、answer なら text」という対応も文章で伝えています。

TOOL_PROMPT に出てくる ok・retryable は、SQL 実行ツール（`run_sql()`）が結果に付ける項目です。SQL の誤りなら retryable を true にして、AI に書き直しを促します。

## ハーネスの中心のコード

AI_COMPLETE を呼ぶ `complete()` と、ループの本体の `agent_turn()` です。agent_turn には、AI が判断する部分とハーネスがする部分がわかるようにコメントを付けています。

```python
def complete(prompt, schema=None, max_tokens=2048):
    """AI_COMPLETE を 1 回実行して、戻り値の JSON を dict で返す。"""
    response_format = {"type": "json", "schema": schema} if schema else None
    cur = connect().cursor()
    cur.execute(
        """SELECT AI_COMPLETE(
               model => %s,
               prompt => %s,
               model_parameters => PARSE_JSON(%s),
               response_format => PARSE_JSON(%s),
               show_details => TRUE)""",
        (MODEL, prompt, json.dumps({"max_tokens": max_tokens}), json.dumps(response_format, ensure_ascii=False)),
    )
    return json.loads(cur.fetchone()[0])  # 戻り値は JSON の文字列


def agent_turn(messages, system):
    """ユーザーの入力 1 つに答えるまで回す。(返答の文字列, 最後の呼び出しの usage) を返す。"""
    for _ in range(MAX_STEPS):
        # [ハーネス] system prompt と、これまでの会話を 1 本の文字列にして送る。
        #           AI は前の呼び出しを覚えていないので、毎回すべてを送り直す。
        result = complete(to_prompt(system + TOOL_PROMPT, messages), schema=ACTION_SCHEMA)

        # [AI] 履歴を読んで、答えられるなら answer、確かめる必要があれば run_sql を選んだ。
        #      例: {"action": "run_sql", "sql": "SELECT CURRENT_WAREHOUSE()"}
        action = result["structured_output"][0]["raw_message"]

        # [ハーネス] AI の行動を履歴に加える。次の呼び出しで、AI は自分の前の行動として読む。
        messages.append({"role": "assistant", "content": json.dumps(action, ensure_ascii=False)})

        # [ハーネス] 終了条件。AI が answer を選んだら、ループを抜けて返答を返す。
        if action["action"] == "answer":
            return action["text"], result["usage"]

        # [ハーネス] AI は SQL を書いただけで、実行するのはハーネス。
        print(f"  [run_sql] {action['sql']}")
        sql_result = run_sql(action["sql"])

        # [ハーネス] 結果を user メッセージとして積み、ループの先頭でもう一度呼ぶ。
        # AI は次の呼び出しでこの結果を読み、answer にするか、SQL を直して再実行するかを選ぶ。
        messages.append({"role": "user",
                         "content": "run_sql の結果: " + json.dumps(sql_result, ensure_ascii=False, default=str)})

    raise RuntimeError(f"{MAX_STEPS} 回呼んでも終わりませんでした（run_sql が止まらない）")
```

complete() は、SQL を 1 本実行しているだけです。

agent_turn() のループの中で AI が担当しているのは、`action` を選んで中身を書く 1 か所だけです。会話を送る・結果を積む・SQL を実行する・ループを抜けるかを決める、はすべてハーネスのコードです。

## 応答の履歴

図の 2 回の呼び出しで、prompt の「これまでの会話」に何が入っていたかを表にしました。prompt の前半（system prompt と TOOL_PROMPT）は毎回同じなので省いています。

| 会話の行 | 書いたもの | 1 回目 | 2 回目 |
|---|---|:-:|:-:|
| `ユーザー: 使っているウェアハウスとロールを教えて` | 人 | ○ | ○ |
| `アシスタント: {"action": "run_sql", "sql": "SELECT …"}` | AI（1 回目の応答） | | ○ |
| `ユーザー: run_sql の結果: {"ok": true, "rows": [["HARNESS_WH", "HARNESS_ROLE"]], …}` | ハーネス | | ○ |
| prompt_tokens | | 637 | 789 |

3 行目は「ユーザー:」で始まっていますが、書いたのはハーネスです。AI は 1 回目に自分が SQL を選んだことを覚えていないので、ハーネスが会話に積んで送り直しています。prompt_tokens が 152 増えたのは、この 2 行の分です。

<details><summary>2 回目の prompt の末尾（実物）</summary>

```text
# これまでの会話
ユーザー: 使っているウェアハウスとロールを教えて
アシスタント: {"action": "run_sql", "sql": "SELECT CURRENT_WAREHOUSE() AS warehouse, CURRENT_ROLE() AS role"}
ユーザー: run_sql の結果: {"ok": true, "columns": ["WAREHOUSE", "ROLE"], "rows": [["HARNESS_WH", "HARNESS_ROLE"]], "row_count": 1, "truncated": false}

上の会話に続く、アシスタントの次の応答を返してください。
```

</details>

## まとめ

ハーネスを自作してみて「AIは入力を受け取って出力を返すだけ。記憶、プログラム実行、ガードレールはハーネス」という切り分けがクリアになりました。この辺を意識するのがどれくらい実務に効くのか？はこれから実証したいと思います！

:::note info
補足: 最初は、Cortex REST API の Messages API（Anthropic 互換）を Python から直接呼ぶ予定でした。ところが、個人で作ったセルフサービスのアカウントでは 403 で拒否されました。サポートからは、セルフサービスのアカウントは REST API へのアクセスが制限されているとのことでした（このアカウントは個人の検証用です）。なので SQL の AI_COMPLETE でモデルを使っています。会社で契約するアカウントの場合は問題なく使えるはずです。
:::
