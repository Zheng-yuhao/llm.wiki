# Vertex AI の "Agents"

Vertex AI プラットフォームにいろんなプロダクトに統合されています。正直色々ありすぎて、混乱しています。

本記事は Vertex AI 内の "Agents" と呼ばれているプロダクトまたは似たようなものを整理します。

- Conversational Agents
  - あくまでノー／ローコードツールにすぎない
- Reasoning Engine
  - Langchainなどのフレームワークを利用して、Vertex AIのマネージド環境上にデプロイするマネージド・サービス
  - [Smolagentsも統合できる](https://www.googlecloudcommunity.com/gc/Community-Blogs/From-quot-smol-quot-to-scaled-Deploying-Hugging-Face-s-agent-on/ba-p/871497)
- Vertex AI Search/Agent Builder
  - コンソール上でDatastoreとアプリの構築を行い、バックエンドからAPIの呼び出しが可能なもの
  - 基本Rag扱い

Vertex AI Searchは厳密的に "Agent" 扱いではなくて、あくまで Retriever にすぎない。ただし [LangChain](https://python.langchain.com/docs/integrations/retrievers/google_vertex_ai_search/) と Vertex AI Search の組み合わせ（Rag）で、"Agent" と呼んでもいいでしょう。

一方 Reasoning Engine はマネージド・サービスで、LangChainや[Smolagents](https://www.googlecloudcommunity.com/gc/Community-Blogs/From-quot-smol-quot-to-scaled-Deploying-Hugging-Face-s-agent-on/ba-p/871497)といったLLMフレームワークに統合した "Agent" をGCP環境に上げることができるものです。