<p align="center">
  <img src="https://raw.githubusercontent.com/lugga1s/voice-dictation-releases/main/assets/banner.png" alt="Aura Scribe Banner" width="100%" style="border-radius: 12px; box-shadow: 0px 8px 30px rgba(139, 92, 246, 0.45);" />
</p>

<h1 align="center">🎙️ Aura Scribe Premium</h1>

<p align="center">
  <strong>O assistente definitivo de ditado por voz para Windows.</strong><br />
  Uma ferramenta de nível comercial que captura sua voz, transcreve com velocidade sub-segundo via inteligência artificial e realiza correção semântica avançada em tempo real diretamente no seu cursor.
</p>

<p align="center">
  <a href="#-instalação-rápida">
    <img src="https://img.shields.io/badge/Vers%C3%A3o-v1.0.0-8b5cf6?style=for-the-badge&logo=github&logoColor=white" alt="Versão" />
  </a>
  <img src="https://img.shields.io/badge/Plataforma-Windows_10%2F11-0078d7?style=for-the-badge&logo=windows&logoColor=white" alt="Plataforma" />
  <img src="https://img.shields.io/badge/Interface-PyQt6_Neon-0ea5e9?style=for-the-badge&logo=qt&logoColor=white" alt="Interface" />
  <img src="https://img.shields.io/badge/Velocidade-Sub--segundo-10b981?style=for-the-badge&logo=speedtest&logoColor=white" alt="Velocidade" />
</p>

---

## ✨ Recursos de Elite

O **Aura Scribe** foi desenhado do zero para oferecer performance de ponta e experiência premium, combinando as APIs mais rápidas do mundo com um design HUD futurista:

* **🌌 HUD flutuante com Glassmorphism:** Uma pílula flutuante sem bordas e translúcida que brilha em roxo neon ao gravar, ciano ao processar com IA e verde ao concluir a digitação.
* **⚡ Transcrição Sub-Segundo (Groq LPU):** Utiliza o modelo Whisper Large V3 processado na infraestrutura ultrarrápida da Groq, transcrevendo termos complexos e gírias em milissegundos.
* **🧠 Polimento Contextual com IA (LLaMA 3):** O texto bruto transcrito é polido instantaneamente. A IA insere pontos, vírgulas, remove hesitações ("ehh", "hã", "né") e ajusta palavras homófonas baseado no contexto.
* **📋 Injeção Inteligente de Clipboard:** O aplicativo salva o seu clipboard atual, realiza a inserção do texto editado via atalho nativo físico `Ctrl+V` instantaneamente e restaura seu clipboard original sem falhar caracteres especiais ou acentos.
* **🛡️ Arquitetura de Segurança Máxima:** O código-fonte do aplicativo é 100% privado e isolado. As atualizações e instaladores são hospedados em um repositório público de releases, garantindo segurança absoluta contra vazamento de propriedade intelectual.

---

## 🎨 Perfis de Ditado Especializados

O Aura Scribe vem configurado com **6 modos de processamento inteligentes** selecionáveis na bandeja do sistema (Tray Icon) ou nas configurações:

| Perfil | Ícone | Finalidade | Descrição do Comportamento |
| :--- | :---: | :--- | :--- |
| **Padrão (Fiel)** | 📑 | Polimento Gramatical | Corrige pontuação, ortografia e gramática mantendo integralmente o tom original do seu ditado. |
| **Técnico (Código)** | 💻 | Programadores / DevOps | Converte termos falados em sintaxe técnica de programação (ex: "camel case nome da variavel" -> `nomeDaVariavel`). |
| **Objetivo (Síntese)**| 🎯 | Comunicação Corporativa | Resume falas prolixas e hesitações em um parágrafo limpo, direto, polido e profissional. |
| **Notas Rápidas** | 📝 | Reuniões e Brainstorms | Organiza as ideias ditadas em uma lista estruturada de tópicos concisos (Bullet Points). |
| **VibeCoder** | 🤖 | Engenharia de Prompt | Converte pensamentos soltos em uma instrução imperativa refinada pronta para assistentes (Cursor, Claude, ChatGPT). |
| **Tradutor (EN)** | 🌐 | Tradução Simultânea | Traduz instantaneamente o seu ditado em português para um inglês extremamente fluído e natural. |

---

## 🛠️ Arquitetura do Sistema e Segurança

O Aura Scribe opera com isolamento de privilégios e segurança robusta de dados:

```mermaid
graph TD
    App[Aura Scribe App] -->|Lê e Grava| AppData[%APPDATA%\AntigravityVoiceDictation]
    AppData --> Config[config.json - Chaves Locais]
    AppData --> Logs[logs\app.log - Logs Rotativos 1MB]
    App -->|Checa Atualização| GHReleases[GitHub Releases Público]
    App -->|Captura Microfone| SoundDevice[sounddevice - PortAudio]
    App -->|Injeta no Cursor| Clipboard[pyperclip + pynput]
```

> [!IMPORTANT]
> **Privacidade Absoluta das Chaves:** 
> Suas chaves de API (Groq e Gemini) são armazenadas localmente de forma criptografada e segura na pasta `%APPDATA%` do seu Windows. **Nenhuma informação confidencial ou arquivo pessoal é enviado à nuvem.**

---

## 🚀 Instalação Rápida

O Aura Scribe está pronto para uso e é instalado de forma idêntica aos principais softwares modernos do mercado (como Discord e VS Code):

1. **Baixar o Instalador:**
   * Acesse a aba **[Releases](https://github.com/lugga1s/voice-dictation-releases/releases)** do repositório público de distribuição.
   * Baixe a versão mais recente do arquivo `AntigravityDictation_Setup.exe`.
2. **Executar a Instalação:**
   * Dê dois cliques no instalador.
   * A instalação é silenciosa e **não exige privilégios de Administrador** (UAC). Um atalho elegante do **Aura Scribe** será criado automaticamente na sua Área de Trabalho e no Menu Iniciar.
3. **Inserir a Chave da API (Grátis):**
   * Na primeira inicialização, uma tela elegante de configurações escura se abrirá solicitando sua chave do Groq.
   * Obtenha a sua chave gratuita em segundos no [Console do Groq](https://console.groq.com/keys).

---

## 🎮 Como Usar no Dia a Dia

1. Abra o **Aura Scribe** pelo atalho da Área de Trabalho. O ícone do microfone roxo neon aparecerá perto do relógio do Windows.
2. Posicione o cursor do seu teclado onde deseja escrever (Bloco de Notas, WhatsApp, VS Code, Discord, Word, navegador, etc.).
3. Pressione a tecla **`F8`** uma vez. O HUD flutuante neon surgirá brilhando em roxo: **`GRAVANDO ÁUDIO`**.
4. Fale o seu texto de forma natural. Não se preocupe em falar pontuações — a inteligência artificial cuidará disso para você.
5. Pressione **`F8`** novamente ao terminar.
6. O HUD brilhará em ciano (**`POLINDO COM IA...`**) e, em frações de segundo, o texto revisado e pontuado aparecerá digitado exatamente onde estava o seu cursor! O HUD brilhará em verde e sumirá suavemente.

---

## 🔧 Estrutura de Arquivos do Windows

Para fins de suporte e diagnósticos, as pastas do aplicativo no seu Windows são organizadas assim:

* **Diretório do Aplicativo:** `{userlocalappdata}\Programs\AntigravityVoiceDictation`
* **Diretório de Configurações:** `%APPDATA%\AntigravityVoiceDictation`
  * `config.json` — Arquivo contendo suas chaves e perfis de IA locais.
  * `logs\app.log` — Arquivo de log técnico rotativo (máximo 1MB, mantém os 3 logs mais recentes).

---

<p align="center">
  Desenvolvido com carinho e robustez por <strong>Antigravity</strong>. 🎙️🌌
</p>
