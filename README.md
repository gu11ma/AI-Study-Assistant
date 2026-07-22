# 🤖 AI Study Assistant

Um assistente inteligente desenvolvido com **n8n**, **OpenAI** e **Telegram** que automatiza a criação de resumos de estudo em PDF a partir de materiais armazenados no Google Drive.

O sistema interpreta a solicitação do usuário, localiza automaticamente os arquivos correspondentes, extrai o conteúdo dos PDFs, gera um resumo utilizando Inteligência Artificial, converte o resultado para um documento em PDF e o envia diretamente pelo Telegram.

Este projeto foi desenvolvido como parte do meu portfólio de Engenharia de IA e Automação, com foco em integração de APIs, orquestração de workflows e aplicação prática de modelos de linguagem.

---

## 📌 Informações

**Status:** ✅ Concluído

**Categoria:** Inteligência Artificial • Automação

**Nível:** Intermediário

**Versão:** 1.0

---

## 🛠 Tecnologias Utilizadas

| Categoria | Tecnologia |
|-----------|------------|
| Automação | n8n |
| Inteligência Artificial | OpenAI GPT |
| Mensageria | Telegram Bot API |
| Armazenamento | Google Drive API |
| Processamento | HTML |
| Geração de documentos | HTML to PDF |

---

## 📖 Sobre o Projeto

Durante a rotina de estudos, é comum que materiais como apostilas, apresentações e PDFs estejam distribuídos em diferentes pastas do Google Drive. Encontrar os arquivos corretos, ler todo o conteúdo e produzir um resumo pode consumir bastante tempo.

O **AI Study Assistant** foi desenvolvido para automatizar esse processo utilizando Inteligência Artificial e automação com n8n.

A partir de uma simples mensagem enviada pelo Telegram, o sistema interpreta o pedido do usuário, identifica os materiais correspondentes no Google Drive, realiza o download dos documentos, extrai o texto dos PDFs, gera um resumo estruturado utilizando um modelo da OpenAI e cria automaticamente um PDF pronto para estudo.

Este projeto demonstra como integrar diferentes serviços e APIs para construir um fluxo completo de processamento de documentos com IA, simulando uma solução que poderia ser utilizada em ambientes educacionais.
---

## ✨ Funcionalidades

- ✅ Recebe solicitações pelo Telegram.
- ✅ Interpreta pedidos utilizando Inteligência Artificial.
- ✅ Identifica automaticamente disciplina, avaliação e assunto solicitado.
- ✅ Pesquisa materiais correspondentes no Google Drive.
- ✅ Realiza download dos arquivos encontrados.
- ✅ Extrai texto de documentos PDF.
- ✅ Consolida diferentes materiais em um único contexto.
- ✅ Gera um resumo estruturado utilizando OpenAI.
- ✅ Converte o resumo gerado para HTML.
- ✅ Cria automaticamente um arquivo PDF formatado.
- ✅ Envia o documento final diretamente pelo Telegram.

---

## 🏗 Arquitetura

A arquitetura do **AI Study Assistant** foi projetada utilizando uma abordagem baseada em automação, inteligência artificial e integração de serviços externos.

O sistema é dividido nas seguintes camadas:

- **Interface do Usuário:** interação através do Telegram.
- **Orquestração:** gerenciamento do fluxo utilizando n8n.
- **Processamento de IA:** interpretação das solicitações e geração de conteúdo utilizando OpenAI.
- **Fonte de Dados:** busca dos materiais armazenados no Google Drive.
- **Processamento de Documentos:** extração e organização do conteúdo dos PDFs.
- **Geração de Documentos:** criação automática do resumo final em PDF.

![AI Study Assistant Architecture](images/architecture.png)

---

## 🎯 Problema Resolvido

Antes deste projeto, o processo de preparação para provas exigia:

- Procurar manualmente os arquivos.
- Abrir diversos PDFs.
- Ler todo o conteúdo disponível.
- Criar resumos manualmente.

Com o **AI Study Assistant**, todo esse processo foi automatizado e pode ser iniciado através de uma única mensagem enviada pelo Telegram.

O sistema reduz o tempo gasto em tarefas repetitivas e demonstra uma aplicação prática de Inteligência Artificial para otimização de estudos.

---
---

## 📸 Demonstração

### Workflow no n8n

O workflow completo responsável pela automação do processo:

![Workflow n8n](images/workflow.png)

---

### Exemplo de interação pelo Telegram

O usuário envia uma solicitação de estudo pelo Telegram e recebe automaticamente o material gerado pela Inteligência Artificial.

![Telegram Demo](images/telegram-demo.png)

---

### Resultado Final

Após o processamento, o sistema gera um resumo estruturado em formato PDF.

![Generated PDF](images/generated-pdf.png)

---

## 📂 Estrutura do Projeto

```text
AI-Study-Assistant/
│
├── docs/
│   ├── architecture.md
│   └── workflow.md
│
├── images/
│   ├── architecture.png
│   ├── workflow.png
│   ├── telegram-demo.png
│   └── generated-pdf.png
│
├── prompts/
│   └── request-parser-prompt.md
│
├── examples/
│   └── generated-summary-example.md
│
├── AI-Study-Assistant-Workflow.json
│
├── README.md
│
├── .gitignore
│
├── .env.example
│
└── LICENSE