# 👼 ChatAnjo - Assistente Virtual Inteligente
**Status do Projeto:** 🛠️ Em Desenvolvimento (MVP - Mínimo Viável Produtível)

## 📌 Sobre o Projeto
O **ChatAnjo** é um assistente virtual focado em suporte empático, desenvolvido para explorar as capacidades de Modelos de Linguagem de Grande Escala (LLMs). O projeto une uma interface web moderna e leve com o poder de processamento do **Google Gemini API**, permitindo interações acolhedoras em tempo real.

Este projeto faz parte da minha trilha de especialização em **IA & Big Data**, onde aplico conceitos de integração de APIs, desenvolvimento Python e experiência do usuário (UX).

---

## 🧠 Lógica de Integração (Python & Generative AI)

O coração do assistente utiliza a biblioteca `streamlit` para a interface e o SDK do `google-generativeai` para a inteligência. Abaixo, apresento o trecho principal da lógica de tratamento de mensagens e conexão com a API:

```python
# Gerenciamento de estado da sessão para manter o histórico visual
if "messages" not in st.session_state:
    st.session_state.messages = []

# Lógica de processamento e resposta do modelo
if prompt := st.chat_input("Como posso te ajudar?"):
    with st.chat_message("assistant"):
        try:
            # Resposta direta utilizando o modelo Gemini 1.5 Flash
            response = model.generate_content(prompt)
            st.markdown(response.text)
        except Exception as e:
            st.error(f"Erro técnico: {e}")
```
## 📸 Demonstração Visual (Objetivo Final)
*Simulação da experiência de suporte emocional e acolhimento que o ChatAnjo entrega ao usuário final.*

![Demonstração do ChatAnjo](ChatAnjo.png)

---

## 🛠️ Stack Tecnológica
* **Linguagem:** Python 3.x
* **Interface Web:** Streamlit
* **Cérebro de IA:** Google Generative AI (Gemini 1.5 Flash)
* **Ambiente:** Gerenciamento de chaves via API Keys.

## 📂 Estrutura do Repositório
```text
├── .streamlit/          # Configurações de tema e layout do Streamlit
├── assets/              # Imagens, logos e ícones do ChatAnjo
├── src/
│   ├── app.py           # Arquivo principal que executa o ChatAnjo
│   └── functions.py     # Lógica de integração com a API do Gemini
├── requirements.txt     # Dependências necessárias (Streamlit, Google AI)
└── README.md            # Documentação do projeto
