# 🤖 Sexta-Feira AI — Assistente Virtual Autônoma para Windows




A **Sexta-Feira** é uma assistente pessoal de Inteligência Artificial desenvolvida para Windows que controla o computador por comandos de voz naturais. Construída em Python e empacotada como um **executável portátil (`.exe`)**, ela não exige instalação de Python ou bibliotecas adicionais para rodar em qualquer PC.

---

## ✨ O que ela faz na prática

* **🎙️ Ativação por Voz com Pré-Buffer:** Escuta contínua com detecção dinâmica de silêncio e buffer de áudio inteligente (não corta o início da palavra de ativação `"Sexta-Feira"` e filtra ruídos de fundo).
* **👁️ Visão Computacional de Tela e Janelas:** Captura o monitor em tempo real (`mss` + `Pillow`) e identifica todas as janelas abertas via API nativa do Windows (`ctypes`) antes de agir.
* **🎨 Interface HUD Flutuante (PyQt6):** Ícone de robô transparente, arrastável e sempre no topo da tela, com animações e cores que mudam conforme o estado:
  * **Azul/Ciano:** Em espera (aguardando comando).
  * **Verde Esmeralda:** Ouvindo você falar.
  * **Roxo (com anel giratório):** Processando raciocínio e ferramentas na IA.
  * **Azul Vibrante:** Respondendo com voz neural (`edge-tts`).
* **🎵 Spotify Automático:** Abre o Spotify Desktop, busca músicas ou artistas via protocolo nativo e localiza visualmente o botão verde de *Play* (`#1ED760`) na tela para iniciar a reprodução sozinha.
* **💬 Automação de WhatsApp:** Busca contatos pelo nome ou número com DDD, cola a mensagem e envia.
* **🎥 Gravação de Tela com OBS Studio:** Abre o OBS e inicia (`--startrecording`) ou para gravações por comando de voz.
* **🌐 Navegação Web & Sistema:** Faz buscas no Google/YouTube, abre sites, controla volume/mídia, cria pastas/arquivos, cola textos onde o cursor estiver e executa comandos no PowerShell automaticamente.
* **⚙️ Painel de Configurações Integrado:** Ao clicar no robô flutuante, permite trocar a voz neural, ajustar a velocidade da fala, calibrar a sensibilidade do microfone, acionar a escuta manual e ativar a inicialização automática junto com o Windows.

---

## 🧠 Tecnologias e Arquitetura Utilizadas

O projeto foi desenvolvido unindo visão computacional, síntese de voz neural e *Function Calling* da API do Google Gemini:

* **Cérebro & Visão:** `google-genai` (`gemini-3.5-flash-lite`) com 11 ferramentas nativas registradas.
* **Interface Gráfica:** `PyQt6` (renderização vetorial a 60 FPS com transparência e comunicação *thread-safe*).
* **Áudio & Voz:** `sounddevice` + `numpy` (captura de microfone físico), `SpeechRecognition` (transcrição) e `edge-tts` + `winmm` (voz neural brasileira sem dependências pesadas).
* **Automação Windows:** `pyautogui`, `pyperclip`, `mss`, `ctypes` e `subprocess`.
* **Empacotamento:** `PyInstaller` (`--onedir --windowed`), gerando o executável independente com todas as dependências embutidas.

---

## 📥 Como Baixar e Instalar no Seu PC (Sem precisar de Python)

Como o projeto já está compilado em executável, basta seguir estes passos:

1. **Baixe o arquivo `.zip`:**
   * Faça o download do arquivo compactado (`SextaFeira.zip`) disponível aqui no repositório (ou na aba **Releases**).
2. **Extraia a pasta:**
   * Clique com o botão direito sobre o arquivo `.zip` > **Extrair Tudo...**
   * Mova a pasta extraída **`SextaFeira`** para um local fixo no seu computador (por exemplo: `C:\SextaFeira` ou dentro de `Documentos`).
   * ⚠️ **Importante:** Não retire o arquivo `SextaFeira.exe` de dentro da pasta sem a subpasta `_internal` junto, pois é nela que ficam os arquivos de interface e áudio.
3. **Configure sua Chave da API do Gemini:**
   * Crie uma chave gratuita no [Google AI Studio](https://google.com).
   * Abra o PowerShell no Windows e cadastre a chave nas variáveis de ambiente:
     ```powershell
     setx GEMINI_API_KEY "COLE_SUA_CHAVE_AQUI"
     ```
4. **Execute a Sexta-Feira:**
   * Baixe o ZIP clicando em [SextaFeira.exe](https://github.com/DevDede3/Sexta-feira/releases/download/v1.0.0/Sexta.Feira.zip), extraia-o e dê dois cliques no arquivo `SextaFeira.exe` dentro da pasta.
   * *(Caso o Windows SmartScreen exiba um aviso por ser um app independente, clique em **Mais informações** > **Executar assim mesmo**).*
5. **Ative o Início Automático com o Windows (Opcional):**
   * Clique sobre o ícone do robô flutuante na tela para abrir o painel de configurações e marque a opção **"Iniciar junto com o Windows"**.

---

## 🗣️ Exemplos de Comandos de Voz

* *"Sexta-feira, toca Henrique e Juliano no Spotify"*
* *"Sexta-feira, manda um oi para o João no WhatsApp"*
* *"Sexta-feira, abre o OBS e começa a gravar"*
* *"Sexta-feira, pesquisa no YouTube como criar API em Python"*
* *"Sexta-feira, aumenta o volume"* / *"pula essa música"*
* *"Sexta-feira, minimiza tudo"* / *"fecha essa janela"*
* *"Sexta-feira, cria uma pasta chamada Projetos na área de trabalho"*

---

## 👨‍💻 Autor

Desenvolvido por **André Ricardo** — [@DevDede3](https://github.com)
