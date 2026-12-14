# Gênio Assistente (`genio-assistant`)

Pacote Python pronto para uso (**distribuído em `.whl` via GitHub Releases**) de um **assistente pessoal animado para Windows** (Avatar PySide6 a 30 fps com lip-sync, voz neural `edge-tts` + fallback offline Windows SAPI5, leitura direta sem LLM, entrada por microfone Whisper com GPU/RAM automático e Q&A sobre documentação `.md`/`.txt`/`.pdf`/`.docx`).

> **Repositório de distribuição:** este repositório contém a documentação, licença, modelo de configuração e os pacotes prontos (`.whl`) na aba **[Releases](https://github.com/Alex-salgado/Avatar-genio/releases)**. Os assets visuais e sonoros vão protegidos dentro do pacote binário cifrado `avatar.gpack` (carregado diretamente na RAM).

---

## 1. Instalação Rápida (sem precisar de Git)

Substitua `v0.3.0` pela tag mais recente disponível em **[Releases](https://github.com/Alex-salgado/Avatar-genio/releases/latest)**.

### Instalação padrão (Avatar PySide6 + Q&A em PDF/DOCX/MD/TXT)
```powershell
pip install "genio-assistant[all] @ https://github.com/Alex-salgado/Avatar-genio/releases/download/v0.3.0/genio_assistant-0.3.0-py3-none-any.whl"
```

### Com Microfone / Whisper local (CPU ou GPU com CUDA já no PATH)
```powershell
pip install "genio-assistant[all,stt] @ https://github.com/Alex-salgado/Avatar-genio/releases/download/v0.3.0/genio_assistant-0.3.0-py3-none-any.whl"
```

### Com Microfone + Aceleração GPU NVIDIA no Windows (inclui DLLs CUDA 12)
```powershell
pip install "genio-assistant[all,stt-cuda] @ https://github.com/Alex-salgado/Avatar-genio/releases/download/v0.3.0/genio_assistant-0.3.0-py3-none-any.whl"
```

### Como atualizar para uma nova versão
```powershell
pip install --upgrade "genio-assistant[all] @ https://github.com/Alex-salgado/Avatar-genio/releases/download/<NOVA_TAG>/genio_assistant-<VERSAO>-py3-none-any.whl"
```

---

## 2. Principais Recursos

- **Avatar animado 30 fps (PySide6):** 8 expressões faciais, 7 visemas fonéticos PT-BR com lip-sync, balão de fala estilo HQ, piscadinha com estrelinha + som *twinkle*, redimensionamento, controle de volume e velocidade (`0.75x`–`1.5x`).
- **Barra de ferramentas recolhível:** inicia recolhida por padrão com ícone vetorial configurável sob a cauda do Gênio — **`lamp`** (Mini-Lâmpada Mágica dourada, padrão) ou **`orb`** (Orbe com estrelinha `✦`).
- **Caixinha rápida (`💬`) com 2 modos + histórico:**
  - **`🤖 Perguntar (IA)`:** consulta documentação ou conteúdo aberto (Ollama local/LAN, Google Gemini ou OpenAI-compatible) com respostas em Markdown + fontes e histórico com botão limpar (`🗑️`).
  - **`🗣️ Apenas Ler` (sem LLM):** narra qualquer texto digitado, colado ou da área de transferência (`📋`) diretamente via TTS.
- **Voz Neural + Fallback Offline:** `edge-tts` (`pt-BR-FranciscaNeural`) com cache LRU por `app_id` e fallback automático offline para **Windows SAPI5**.
- **Microfone / Whisper (`🎙️`):**
  - Clique para começar / clique para parar, com anti-eco automático, cronômetro e medidor de nível de voz em tempo real (`🔴 00:04 ▂▄▆`).
  - Dois modos de envio: **`✏️ Revisar voz`** (preenche a caixa para conferir antes de enviar) e **`⚡ Auto-enviar`** (mãos-livres).
  - Gestão inteligente de memória: `keep_alive` automático (padrão 5 min), descarga manual, política `largest_wins` compartilhada entre apps (`STT Hub`) e **fallback automático GPU → CPU/RAM**.
  - Funciona automaticamente em modo **`in_process`** dentro de executáveis PyInstaller `--onedir` em PCs sem Python, baixando modelos Whisper sob demanda.

---

## 3. Como Integrar em Projetos Python (Guia para Devs e Agentes)

### Modo 1 — Embarcado em PySide6 (Recomendado)

```python
from genio_assistant import AssistantConfig, DocQAEngine
from genio_assistant.ui import AvatarCompanionWindow

# Carrega de YAML próprio do sistema (veja config.example.yaml neste repositório)
cfg = AssistantConfig.from_yaml("genio_config.yaml")
qa = DocQAEngine(cfg)

avatar = AvatarCompanionWindow(config=cfg, qa_engine=qa, parent=main_window)

# 1. Persistir automaticamente preferências de barra recolhida e ícone (lamp/orb) no YAML:
avatar.controls_collapsed_changed.connect(lambda _c: cfg.save_ui_preferences())
avatar.controls_toggle_style_changed.connect(lambda _s: cfg.save_ui_preferences())

# 2. Leitura direta em voz alta (SEM consultar LLM):
avatar.speak("Texto lido diretamente em voz alta.", anchor=main_window)

# 3. Opcional: direcionar transcrição do microfone para uma caixa de texto própria do sistema:
avatar.set_voice_target(minha_caixa_texto, on_auto_send=minha_funcao_enviar)

# 4. Opcional: interceptar comandos de voz locais antes da LLM (retornar True = tratado):
avatar.register_voice_interceptor(lambda txt: tratar_comando_local(txt))

# 5. Exibir avatar (com ou sem saudação) e alternar caixinha de chat:
avatar.show_avatar(anchor=main_window, greet=True)
# avatar.toggle_chat_popup()

# 6. No closeEvent da janela principal, encerrar corretamente:
# avatar.stop_and_hide()
# avatar.close()
```

- **Troca dinâmica de conteúdo (ex.: livros EPUB, documentos abertos):** chame `qa.reload_docs(["caminho/novo_doc.md"])` sempre que o conteúdo ativo mudar.

### Modo 2 — Standalone / Sidecar HTTP (Tkinter, Web, C#, Electron)

> **Importante:** nunca misture o event loop do `PySide6` dentro do mesmo processo do `Tkinter`. Em sistemas Tkinter, prefira migrar a UI para PySide6 ou use o Modo Sidecar abaixo.

Suba o assistente em processo separado (`127.0.0.1:8765` por padrão):
```powershell
python -m genio_assistant --config genio_config.yaml --greet
```

Controle a partir de Python (`GenioClient`) ou qualquer linguagem via HTTP JSON:
```python
from genio_assistant import GenioClient

genio = GenioClient("http://127.0.0.1:8765")
genio.speak("Aviso lido sem LLM!")
resp = genio.ask("Como exportar relatórios?", speak=True)
print(resp["answer_markdown"])
```

| Método | Rota | Corpo JSON | Descrição |
|---|---|---|---|
| `GET` | `/health` | — | Status, modelo LLM e fontes carregadas |
| `POST` | `/speak` | `{"text": "Olá!", "expression": "happy_open"}` | Faz o avatar falar sem LLM |
| `POST` | `/ask` | `{"question": "...", "speak": true}` | Consulta documentação via LLM + narra |
| `POST` | `/state` | `{"state": "celebrate", "message": "..."}` | `thinking`, `celebrate`, `nod`, `confused`, `wink`, `show`, `hide`, `stop` |
| `POST` | `/context` | `{"app_name": "...", "docs_paths": [...]}` | Troca sistema/documentação dinamicamente |

---

## 4. Configuração via YAML (`config.example.yaml`)

Veja o arquivo completo [config.example.yaml](config.example.yaml). Principais opções de UI e STT:

```yaml
ui:
  avatar_height: 390
  enable_chat_popup: true
  enable_mic_button: true
  default_chat_mode: ask        # ask | read
  controls_collapsed: true      # true = inicia recolhida (padrão) | false = aberta
  controls_toggle_style: lamp   # lamp (Mini-Lâmpada dourada) | orb (Orbe Estrelinha ✦)

stt:
  enabled: true
  model: large-v3-turbo         # small (~450 MB, cabe na GPU junto c/ Ollama) | medium | large-v3-turbo | large-v3
  language: pt
  device: auto                  # auto = GPU com fallback automático p/ CPU/RAM
  keep_alive_seconds: 300       # 5 min sem uso -> descarrega da memória (0 = desativado)
  swap_policy: largest_wins     # mantém o maior modelo ativo entre apps
  auto_send: false              # false = revisar antes de enviar | true = envio automático
  execution_mode: auto          # auto = Hub em dev; in_process automático em .exe (--onedir) sem Python
```

---

## 5. Empacotamento em `.exe` (`--onedir` via PyInstaller) sem Python

Para distribuir o **seu sistema** com o Gênio embarcado para qualquer PC Windows sem Python instalado, adicione ao `.spec` do seu aplicativo:

```python
from PyInstaller.utils.hooks import collect_data_files, collect_dynamic_libs

# 1. Obrigatório (coleta o avatar.gpack cifrado + dados do edge-tts; sem PNG/WAV soltos):
datas += collect_data_files("genio_assistant")
datas += collect_data_files("edge_tts")

# 2. Opcional — inclua se quiser microfone / Whisper funcionando sem Python no PC de destino
# (NÃO embute pesos dos modelos! No 1º clique em 🎙️, o app baixa sob demanda para
#  %USERPROFILE%\.cache\huggingface\hub\ e roda automaticamente em modo in_process):
datas += collect_data_files("faster_whisper")
binaries += collect_dynamic_libs("ctranslate2")
binaries += collect_dynamic_libs("onnxruntime")
hiddenimports += [
    "genio_assistant.stt",
    "faster_whisper",
    "ctranslate2",
    "onnxruntime",
    "huggingface_hub",
    "tokenizers",
]
# Opcional para acelerar Whisper na GPU NVIDIA dentro do .exe (+~1.3 GB; sem isso usa CPU/RAM int8):
# binaries += collect_dynamic_libs("nvidia.cublas")
# binaries += collect_dynamic_libs("nvidia.cudnn")
```

Mantenha `genio_config.yaml` e `.env` **ao lado do `.exe`** (fora do binário) para que o usuário possa configurar provedor LLM, chaves e preferências sem recompilar.

---

## 6. Licença e Proteção dos Assets

Consulte o arquivo [LICENSE](LICENSE) na íntegra:
- **Código do pacote:** Licença **MIT** (Copyright © 2026 Alex Salgado).
- **Assets visuais e sonoros (`avatar.gpack`):** **Todos os direitos reservados (*All Rights Reserved*)**. Permitido apenas o uso integrado ao pacote `genio-assistant`; é proibida a extração, redistribuição isolada, uso comercial independente ou treinamento de modelos de IA. Os assets distribuídos são empacotados em formato binário cifrado carregado em RAM e contêm marca d'água forense invisível.
