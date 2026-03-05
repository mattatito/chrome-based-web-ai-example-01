# Exemplo Web AI

Este projeto demonstra como integrar um modelo de linguagem em uma aplicação web simples, utilizando **JavaScript** e a biblioteca **markdown** para renderizar a saída em HTML.

## 🚀 Funcionalidades

- Botão interativo para rodar o modelo de linguagem.
- Criação de sessão com parâmetros configuráveis (`temperature`, `topK`).
- Prompt inicial em português para orientar o comportamento da IA.
- Streaming de resposta do modelo token por token.
- Conversão automática da saída em HTML usando a biblioteca `markdown`.

## 📂 Estrutura do Código

- **index.html**  
  Contém:
  - Um botão (`Rodar Language Model`) para iniciar a execução.
  - Um elemento `<output>` para exibir a resposta.
  - Inclusão da biblioteca `markdown` via CDN.
  - Script principal que:
    - Obtém parâmetros do modelo.
    - Cria uma sessão com prompts iniciais.
    - Envia uma pergunta fixa: *"quem inventou o javascript?"*.
    - Renderiza a resposta em tempo real.

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura da página.
- **JavaScript (ES6+)**: Lógica de integração com o modelo.
- **Markdown.js**: Conversão de texto em HTML.

## ▶️ Como Executar

1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` em um navegador moderno.
3. Clique no botão **Rodar Language Model**.
4. A resposta será exibida na área de saída.

## 📌 Observações

- O código utiliza a API `LanguageModel`, que deve estar disponível no ambiente de execução.
- A pergunta enviada ao modelo está fixa no script (`quem inventou o javascript?`), mas pode ser alterada para qualquer outra string.
- O streaming de resposta permite acompanhar a geração em tempo real.

## 📖 Exemplo de Uso

Ao rodar o código, a IA responderá à pergunta sobre quem inventou o JavaScript. Mas é possível modificar a pergunta para alterar 

---
