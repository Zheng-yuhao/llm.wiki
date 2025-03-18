本ページは "Tool Calling" と "Agent" の使い分けについて述べます。

Agent は LLM + Tool の組み合わせで、React思想に則った技法です。

Tool Calling はあくまで一発の意味で、Agent のような繰り返し思考なロジックを持っていません。

どれを使うかは自分の理解だと、今の gemini でも openai でも、Agent と 普通のチャットボット間の境界線は曖昧です。

- Agent を使う場合は別インスタンスでその複雑な処理を実装し、アプリからそのインスタンスを restfule の形でコールしたほうがよさそ。

- 一方、Tools のほうが直感的で、複雑なロジックをLLMに考えさせるのはできないだが、単発の簡単の処理を関数実装時に説明文をきちんとかいておけば、普通に処理してくれるような想像があります。

※[LLM Agents vs Function Calling : まだ見てないが参考まで](https://blog.promptlayer.com/llm-agents-vs-function-calling/#:~:text=Feature%20LLM%20Agents%20Function%20Calling,Direct%20Invocation%20of%20Predefined%20Functions)