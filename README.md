<div align="center">

<img src="assets/logo.png" alt="Logo do NexusHub AI" width="140">

# NexusHub AI

### Assistente Multi-IA por Voz e Texto para Windows

Um app desktop em **Python + CustomTkinter** que reúne várias IAs em uma só interface, roda **modelos locais com Ollama** e conta com login seguro, limite diário de uso e respostas faladas.

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![CustomTkinter](https://img.shields.io/badge/CustomTkinter-GUI-2B2B2B?style=for-the-badge&logo=python&logoColor=white)](https://customtkinter.tomschimansky.com)
[![Ollama](https://img.shields.io/badge/Ollama-LLM_Local-000000?style=for-the-badge&logo=ollama&logoColor=white)](https://ollama.com)
[![SQL Server](https://img.shields.io/badge/SQL_Server-LocalDB-CC2927?style=for-the-badge)](https://learn.microsoft.com/sql/database-engine/configure-windows/sql-server-express-localdb)
[![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D4?style=for-the-badge)](https://www.microsoft.com/windows)

<img src="assets/tela-login.png" alt="Tela de login do NexusHub AI" width="560">

</div>

---

## 📖 Sobre o projeto

O **NexusHub AI** nasceu da ideia de ter um assistente de IA que não dependa de um único serviço. Ele permite **conversar por texto ou voz**, escolher entre **vários provedores de IA** (gratuitos ou locais) e continuar funcionando mesmo sem internet, usando um modelo rodando na própria máquina via **Ollama**.

Além da parte de IA, o projeto implementa um **sistema de contas completo**, com cadastro, login, sessões e **limite de 10 perguntas por dia** controlado no banco de dados.

> 💡 Internamente, o código ainda usa o nome de trabalho **LocalHub** (arquivos `assistente.py`, `contas.py`, `localhub.db` etc.).

---

## ✨ Funcionalidades

### 🤖 Inteligência Artificial
- **Multi-IA:** Ollama (local), Groq, Google Gemini, OpenRouter, Mistral, NVIDIA NIM, Cohere, SambaNova e Cloudflare Workers AI
- **Fallback automático para o Ollama local** quando um provedor online falha (pode ser desativado)
- **Gerenciador de chaves de API** dentro do próprio app, com link direto para gerar a chave de cada provedor
- Troca de provedor e de modelo em tempo real, com histórico de conversa (últimas trocas enviadas como contexto)
- Exportação da conversa em `.txt`

### 🎙️ Voz
- **Entrada por microfone** (`sounddevice`) com transcrição em português do Brasil
- **Resposta falada** com **Piper** (voz neural offline) e fallback para a voz nativa do Windows (`pyttsx3`)
- Perfil de voz **"JARVIS inspirado"** ou **Natural**
- Botões **Testar voz** e **Ouvir novamente**, que não consomem perguntas

### 🔐 Contas e segurança
- Cadastro e login com banco **SQL Server LocalDB** (via `pyodbc`)
- Senhas armazenadas com **PBKDF2-HMAC-SHA256**, salt aleatório de 16 bytes e **600.000 iterações**
- Sessões com token que fica só na memória (o banco guarda apenas o **hash** do token) e **expiram em 12 horas**
- **Limite de 10 perguntas por dia por conta**, com decisão final **atômica no banco** (resiste a duas janelas abertas ao mesmo tempo)
- O dia é calculado pelo **fuso de Brasília**; sair e entrar ou reiniciar o app não zera a cota
- **Modo convidado** para testar sem criar conta

### 🖥️ Integração com o sistema (diferencial para TI)
O assistente consegue responder sobre a própria máquina executando **comandos de uma lista permitida**, sempre sem `shell` e com limite de tempo e de tamanho da saída:

| Tema | Comando usado |
|------|---------------|
| Sistema e hardware | `systeminfo` |
| Rede / IP | `ipconfig` |
| Processos | `tasklist` |
| Discos | PowerShell (`Get-PSDrive`) |
| Memória RAM | PowerShell (`Win32_OperatingSystem`) |
| Bateria | PowerShell (`Win32_Battery`) |

Por exemplo: *"quanto de RAM está livre?"* faz o app coletar o dado real e enviá-lo à IA como contexto.

### 💻 Modo terminal (CLI)
Além da interface gráfica, o app tem modo terminal com `argparse`:

```powershell
python assistente.py                          # abre a janela com login
python assistente.py --cli --modo texto       # chat no terminal
python assistente.py --provedor groq          # escolhe o provedor
python assistente.py --listar-provedores
python assistente.py --listar-microfones
python assistente.py --perguntar "quanto de RAM está livre?"
```

---

## 🛠️ Tecnologias

| Área | Tecnologias |
|------|-------------|
| Linguagem e interface | Python, CustomTkinter, Tkinter |
| IA | Ollama, APIs compatíveis com OpenAI (Groq, Gemini, OpenRouter, Mistral e outras), `requests` |
| Voz | `sounddevice`, `SpeechRecognition`, Piper TTS, `pyttsx3` |
| Banco de dados | SQL Server LocalDB, `pyodbc`, T-SQL |
| Segurança | PBKDF2-HMAC-SHA256, tokens de sessão com hash, transações com bloqueio |
| Qualidade | Testes automatizados com `unittest` |

---

## 📂 Estrutura do projeto

```
LocalHub/
├── assistente.py        # Aplicação principal (interface, provedores de IA, voz e CLI)
├── contas.py            # Cadastro, login, sessões e limite diário (SQL Server)
├── core.py              # Serviços de voz e IA
├── fluxo.py             # Fluxo único de prompt: autenticação + cota + resposta
├── tela_conta.py        # Tela de conta
├── voz_worker.py        # Síntese de voz em processo separado
├── audio_saida.py       # Saída de áudio
├── banco.sql            # Script para criar o banco e as tabelas
├── instalar_windows.bat # Cria a .venv e instala as dependências
├── iniciar_windows.bat  # Verifica o ambiente e abre o app
├── requirements.txt
├── assets/              # Logo e imagens
├── vozes/               # Modelos de voz Piper (opcional)
├── docs/                # Manual e guia do código explicado
└── tests/               # Testes automatizados
```

---

## ⚙️ Como instalar e executar

### Pré-requisitos
- **Windows 10/11**
- **Python 3.11+** com Python Launcher e **Tcl/Tk** (marque "tcl/tk and IDLE" na instalação)
- **SQL Server LocalDB** e **Microsoft ODBC Driver 17 ou 18 for SQL Server**
- **[Ollama](https://ollama.com)** (recomendado, usado como IA local e como fallback)

### Passo a passo

```powershell
# 1. Clone o repositório
git clone https://github.com/davidealmeidarodiguesnetto-web/NexusHub-AI.git
cd NexusHub-AI

# 2. Instale as dependências (cria a .venv automaticamente)
.\instalar_windows.bat

# 3. Baixe o modelo local do Ollama (uma única vez)
ollama pull llama3.2:latest

# 4. Abra o app
.\iniciar_windows.bat
```

Na primeira abertura, clique em **Cadastrar**, informe nome, e-mail e uma **senha nova** para o app (não use a senha real do seu e-mail) e depois entre com nome e senha. O banco `CadastroDB` e as tabelas são criados automaticamente. Se preferir, execute o `banco.sql` inteiro no SSMS.

> Se usar outra instância do SQL Server, informe-a em **Conexão com SQL Server** na tela de login ou na variável `LOCALHUB_SQL_SERVER`.

### 🔑 Usando IAs online (opcional)
Clique em **Configurar Chaves de API (IAs)** na tela de login ou no menu lateral, escolha o provedor e cole a sua chave. Os links para gerar cada chave estão no próprio app. A chave é salva no arquivo `.env` local e nas variáveis de ambiente do Windows.

> ⚠️ **Nunca envie o arquivo `.env` para o GitHub.** O `.gitignore` do projeto já bloqueia esse arquivo.

---

## 🧪 Testes

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Os testes cobrem senhas, normalização de dados, bloqueio da 11ª pergunta, usuários separados, virada de dia, voz e texto, falhas de serviços e provedores de IA. Um teste adicional usa um **SQL Server real** (disparando tentativas concorrentes para validar o limite) e fica desativado por padrão. Para executá-lo:

```powershell
$env:LOCALHUB_TEST_SQL = '(localdb)\MSSQLLocalDB'
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

---

## ⚠️ Limitações conhecidas

- É um projeto **desktop local**: quem controla o computador ou o SQL pode alterar dados e cotas. Para um serviço público, autenticação, cota e chamadas às IAs deveriam ficar em uma **API de servidor**.
- Não há confirmação do e-mail nem recuperação de senha.
- A transcrição de voz usa o reconhecimento do Google e **precisa de internet**.
- A cota é por banco/instância: instalações em computadores diferentes não compartilham dados, a menos que usem um SQL Server comum.

---

## 🗺️ Próximos passos

- [ ] Criar uma API de servidor para autenticação e cota
- [ ] Adicionar `customtkinter` ao `requirements.txt`
- [ ] Reconhecimento de voz offline
- [ ] Empacotar em um instalador `.exe`
- [ ] Suporte a Linux e macOS

---

## 👨‍💻 Autor

**Davi Netto**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/davi-de-almeida-rodigues-netto-9a9968323/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/davidealmeidarodiguesnetto-web)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:davidealmeidarodiguesnetto@gmail.com)
