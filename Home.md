Welcome to the gemini-bigquery-analysis wiki!

---

## Memo

### Gemini の Unix Time の変換

関数の実行結果を、 JSON の文字列として返すようにしたうえで、 UNIX 時間を返すようにしていた際に、システム指示として以下のような命令を与えたときはうまくいかなかった。

Unix Time -> 日付の変換ができず、 変な時間を回答したりしていたため、ちゃんと文字列形式の日付として返してあげないといけなさそう。

```python
def generative_model():
    return GenerativeModel(
        GEMINI_MODEL_NAME,
        generation_config=GenerationConfig(
            temperature=0,
        ),
        tool_config=ToolConfig(
            ToolConfig.FunctionCallingConfig(
                mode=ToolConfig.FunctionCallingConfig.Mode.AUTO
            ),
        ),
        # 以下のようなシステム指示を与えてみたが、うまくいかなかった
        system_instruction="""
        ## Run Query Rule
        ### About Input
        If you are executing a query to get a date, use date as alias
        Example
            select * from current_date() as date
        ### About Response of function call
        When retrieving a date, the result of executing the function is returned in the following format
        and get first record to response to user.
        {
            "type": "list",
            "items": {
                "type": "object",
                "properties": {
                    "date": {
                        "type": "integer",
                        "description": "Unixtime"
                    }
                }
            },
        }
        """,
        tools=[
            Tool(
                [
                    FunctionDeclaration(
                        name="run_query",
                        description="Get information from data in BigQuery using SQL queries",
                        parameters={
                            "type": "object",
                            "properties": {
                                "query": {
                                    "type": "string",
                                    "description": "SQL query on a single line that will help give quantitative answers to the user's question when run on a BigQuery dataset and table. In the SQL query, always use the fully qualified dataset and table names.",
                                }
                            },
                            "required": [
                                "query",
                            ],
                        },
                    ),
                ]
            )
        ],
    )
```