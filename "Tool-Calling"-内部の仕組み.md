# "Tool Calling"時の挙動

![image](https://github.com/user-attachments/assets/dd5a6ec3-6b9b-4b88-95d4-b5374e1c8fb4)

Tool Calling はあくまで LLM の外側で実行するもので、LLM 自分自身は Tool や Functions に使用を行いません。

図式の通り、LLM はどのツールの使用を判断した上、そのリストとLLMでユーザーの質問に合わせた引数を生成してくれます。

アプリケーション内部で一次回答したレスポンス内容をアプリ内で手動で実行するように LLM はどのツールを呼び出しているか判断する必要があります。

※[Tool/function calling | Langchain](https://python.langchain.com/v0.1/docs/modules/model_io/chat/function_calling/)

サンプルソースコードは[こちら]()