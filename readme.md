# LangChain RAG

Projeto de estudo e testes de **RAG (Retrieval-Augmented Generation)** utilizando:

- [LangChain](https://www.langchain.com/)
- [ChromaDB](https://www.trychroma.com/)
- [OpenAI GPT](https://platform.openai.com/)

### Funcionalidades

- Carregamento de PDFs com `PyPDFLoader`
- Divisão em chunks com `RecursiveCharacterTextSplitter`
- Geração de embeddings com `OpenAIEmbeddings`
- Consulta de perguntas/respostas com `RetrievalQA`

### Como usar

1. Clone o repositório
2. Crie um ambiente virtual e instale dependências:
   ```bash
   pip install -r requirements.txt
   ```
