# 🤖 ChatPDF com LangChain e Streamlit

Este projeto implementa um **chatbot interativo para conversar com documentos PDF**, utilizando:

- [Streamlit](https://streamlit.io) para a interface web  
- [LangChain](https://www.langchain.com/) para gerenciamento da cadeia de conversas  
- [OpenAI](https://platform.openai.com/) como modelo de linguagem  
- [FAISS](https://github.com/facebookresearch/faiss) para armazenamento vetorial  

---

## 🚀 Funcionalidades
- Upload de arquivos PDF diretamente na interface web  
- Indexação automática dos documentos em um **vector store FAISS**  
- Conversa interativa com os PDFs enviados  
- Memória de contexto (mantém o histórico da conversa)  
- Atualização de documentos sem precisar reiniciar a aplicação  

---

## 📂 Estrutura do Projeto

projeto-Chatboot/
│── app.py # Interface principal com Streamlit
│── backend.py # Lógica de processamento e criação da chain
│── requirements.txt # Dependências do projeto
│── files/ # Pasta onde os PDFs enviados são salvos
│── .venv/ # Ambiente virtual (não versionado no Git)

yaml
Copiar código

---

## ⚙️ Pré-requisitos

- Python 3.9+  
- Chave de API da OpenAI (salva em `.env`)  

Crie um arquivo **.env** na raiz do projeto com:  

OPENAI_API_KEY=your_api_key_here

yaml
Copiar código

---

## 📦 Instalação

Clone o repositório e crie um ambiente virtual:  

```bash
git clone https://github.com/seu-usuario/projeto-chatpdf.git
cd projeto-chatpdf

python -m venv .venv
.\.venv\Scripts\activate   # Windows
source .venv/bin/activate  # Linux/Mac
Instale as dependências:

bash
Copiar código
pip install -r requirements.txt
▶️ Como rodar
Inicie o servidor Streamlit:

bash
Copiar código
streamlit run app.py
A aplicação abrirá automaticamente em:

arduino
Copiar código
http://localhost:8501
🛠️ Principais Tecnologias
Streamlit → Interface web simples e interativa

LangChain → Criação da pipeline de conversação

OpenAI GPT → Modelo de linguagem

FAISS → Busca vetorial eficiente

dotenv → Gerenciamento de variáveis de ambiente

📚 Fluxo de Funcionamento
Usuário faz upload de PDFs

O backend lê os documentos com PyPDFLoader

O texto é dividido em chunks com RecursiveCharacterTextSplitter

Criação de embeddings com OpenAIEmbeddings

Indexação no FAISS

O usuário envia perguntas via chat

O modelo ChatOpenAI busca no vector store e responde, mantendo o histórico na ConversationBufferMemory