# Como Usar / How to Use

Esta página mostra como usar o Code Solver para capturar código da tela, analisar com IA e receber soluções automáticas sem precisar pausar sua apresentação ou gravação.

This page shows how to use Code Solver to capture code from the screen, analyze it with AI, and get instant solutions without interrupting your presentation or recording.

---

## 🧭 Visão Geral / Overview

O **Code Solver** é um aplicativo desktop que utiliza captura de tela com OCR (reconhecimento óptico de caracteres) e inteligência artificial (Google Gemini) para identificar e resolver automaticamente problemas de programação enquanto esconde o conteúdo para que não seja capturado por softwares de captura de tela.

**Code Solver** is a desktop application that uses screen capture with OCR (optical character recognition) and artificial intelligence (Google Gemini) to automatically identify and solve programming problems while hiding the content so it cannot be captured by screen capture software.

> Ideal para lives, aulas e sessões de codificação ao vivo.  
> Ideal for live coding sessions, classes, and streaming.

---

## 🛠️ Instalação / Installation

### Windows

**Português**

1. Baixe e execute o instalador (`CodeSolver-Setup.exe`)  
2. Siga as instruções na tela  
3. Abra o aplicativo normalmente pelo menu iniciar ou tela inicial

**English**

1. Download and run the installer (`CodeSolver-Setup.exe`)  
2. Follow the on-screen instructions  
3. Launch the app from the Start Menu or desktop

> ⚠️ Requisitos / Requirements:
> - Windows 10 ou 11  
> - Chave da API do Google Gemini

---

## 🔐 Primeira Execução / First Run

**Português**

Ao abrir o aplicativo pela primeira vez:

- Será solicitada sua **chave de API do Google Gemini**
- Você pode gera-la clicando no link da janela, é grátis!
- Insira e salve. O arquivo será criado em:  
  `%APPDATA%/Code Solver/gemini_api_key.txt`

**English**

On first run:

- You’ll be prompted for your **Google Gemini API key**
- - You can generate it by clicking on the link in the window, it's free!
- Enter and save it. The key is stored at:  
  `%APPDATA%/Code Solver/gemini_api_key.txt`

Obtenha a chave aqui / Get your key here:  
👉 https://makersuite.google.com/app/apikey

---

## ⚡ Atalhos Globais / Global Shortcuts

| Função / Function            | Atalho / Shortcut        |
|-----------------------------|--------------------------|
| Capturar tela / Capture     | `Ctrl + Shift + P` ou/or `Ctrl + Alt + P`       |
| Mostrar ou ocultar solução / Show or hide solution     | `Alt + S`                |
| Mostrar ou ocultar janela principal / Show or hide main window       | `Alt + P`                |
| Processar captura / Process input  | `Ctrl + Enter`           |
| Sair do app / Exit app             | `Ctrl + Shift + Q`       |

> Esses atalhos funcionam mesmo com o app minimizado.  
> These shortcuts work even when the app is minimized.

---

## 📸 Captura de Código / Capturing Code

**Português**

1. Pressione `Ctrl + Shift + P` ou `Ctrl + Alt + P` para capturar a tela
2. Uma tela será mostrada para indicar o status e a quantidade de capturas prontas
3. A imagem será processada com OCR (Tesseract.js)
4. Precione `Ctrl + Enter` quando tiver capturado todo o conteúdo necessário.
4. O texto detectado será enviado para o Gemini
5. A resposta aparecerá automaticamente

**English**

1. Press `Ctrl + Shift + P` or `Ctrl + Alt + P` to capture the screen
2. A screen will be displayed to indicate the status and number of captures ready
3. The image will be processed with OCR (Tesseract.js)
4. Press `Ctrl + Enter` when you have captured all the necessary content.
4. The detected text will be sent to Gemini
5. The response will appear automatically

---

## 🤖 Visualizando Soluções / Viewing Solutions

**Português**

- A janela flutuante exibirá a solução gerada automaticamente
- Use `Alt + S` para mostrar/ocultar
- Visualizar a solução e explicação enquanto softwares de captura não conseguiram vê-la.

**English**

- The floating window will display the automatically generated solution
- Use `Alt + S` to show/hide
- View the solution and explanation while capture software cannot see it.

---

## 🎯 Suporte a Múltiplas Capturas / Multi-Capture Support

**Português**

- Você pode capturar várias telas em sequência  
- Cada captura será processada individualmente  

**English**

- You can take multiple captures in a row  
- Each capture is processed individually  

---

## 🔒 Proteção de Conteúdo / Content Protection

- As janelas com código e solução, chave da API e processamento possuem proteção contra captura de tela  
- Sua chave de API é armazenada localmente de forma segura

- Solution and code windows are protected from screen capture  
- Windows with code and solution, API key and processing have protection against screenshots

---

## 📩 Dúvidas ou Problemas? / Questions or Issues?

Abra um [issue no GitHub](https://github.com/your-username/code-solver/issues)  
Open an [issue on GitHub](https://github.com/your-username/code-solver/issues)

---

> 💡 Quer contribuir? Veja [Contribua com a Wiki / Contribute to the Wiki](./Contribua-com-a-Wiki---Contribute-to-the-Wiki)
