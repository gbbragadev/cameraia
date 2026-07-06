# CameraIA MVP v2 — Escopo e Análise de Viabilidade

## Nova Arquitetura Proposta

```
┌─────────────────────────────────────────────────────────────────┐
│                     REDE LOCAL DO CLIENTE                        │
│  ┌──────────────┐      ┌──────────────────────────────────────┐ │
│  │  Câmeras IP  │◄────►│  App Android (Setup)                 │ │
│  │  ICSEE/XMeye │      │  • ONVIF Discovery                   │ │
│  │  (ONVIF)     │      │  • Preview RTSP                      │ │
│  └──────┬───────┘      │  • Configuração FTP → Servidor       │ │
│         │              └──────────────────────────────────────┘ │
└─────────┼───────────────────────────────────────────────────────┘
          │
          │ FTP Upload (motion detection)
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                     SEU SERVIDOR (VPS)                           │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │  FTP Server  │───►│  Processor   │───►│  WhatsApp Bot    │   │
│  │  (recebe     │    │  (Claude CLI │    │  (seu número,    │   │
│  │   imagens)   │    │   análise)   │    │   estilo ClawdBot│   │
│  └──────────────┘    └──────────────┘    └────────┬─────────┘   │
│                                                    │             │
│  ┌──────────────┐    ┌──────────────┐              │             │
│  │  PostgreSQL  │    │  API REST    │◄─────────────┘             │
│  │  (clientes,  │◄──►│  (cadastro,  │                            │
│  │   câmeras)   │    │   config)    │                            │
│  └──────────────┘    └──────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
          │
          │ Alertas WhatsApp
          ▼
┌─────────────────────────────────────────────────────────────────┐
│  CLIENTES CADASTRADOS                                            │
│  📱 Recebem alertas e podem perguntar sobre suas câmeras         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Mudança Chave vs MVP v1

| Aspecto | MVP v1 | MVP v2 (Novo) |
|---------|--------|---------------|
| Setup câmeras | Web app + discovery server-side | **App Android nativo** |
| Discovery ONVIF | Problema: precisa estar na rede local | **Resolvido: app está na rede** |
| WhatsApp | Gateway por cliente | **Centralizado no seu servidor** |
| Conexão WhatsApp | Cada cliente escaneia QR | **Você conecta uma vez** |
| Complexidade cliente | Média | **Mínima (só instala app)** |

**Vantagem principal:** O app Android resolve o problema fundamental do ONVIF — ele precisa estar na mesma rede das câmeras para fazer o multicast UDP na porta 3702. Com o app, você tem acesso direto à rede local do cliente.

---

## Análise de Viabilidade Técnica

### ✅ ONVIF Discovery em Android — VIÁVEL

**Bibliotecas disponíveis:**

| Biblioteca | Linguagem | Stars | Status |
|------------|-----------|-------|--------|
| [ONVIF-Java](https://github.com/RootSoft/ONVIF-Java) | Java | 200+ | Ativo, completo |
| [ONVIF-Camera-Kotlin](https://github.com/sproctor/ONVIF-Camera-Kotlin) | Kotlin MPP | 100+ | Ativo, moderno |
| [onvifcamera](https://libraries.io/maven/com.seanproctor:onvifcamera) | Kotlin | - | Maven Central |

**Funcionalidades suportadas:**
- WS-Discovery (UDP 3702, multicast 239.255.255.250)
- GetDeviceInformation
- GetProfiles (media profiles)
- GetStreamUri (RTSP URL)
- GetSnapshotUri
- PTZ control (se suportado pela câmera)

**Código exemplo (Kotlin):**
```kotlin
// Requer MulticastLock no Android
val wifi = getSystemService(Context.WIFI_SERVICE) as WifiManager
val lock = wifi.createMulticastLock("ONVIF")
lock.acquire()

val manager = DiscoveryManager()
manager.setDiscoveryTimeout(10000)
manager.discover(object : DiscoveryListener {
    override fun onDevicesFound(devices: List<Device>) {
        devices.forEach { device ->
            Log.d("ONVIF", "Found: ${device.hostName}")
        }
    }
})
```

**Permissões necessárias:**
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### ✅ RTSP Streaming em Android — VIÁVEL

**Bibliotecas disponíveis:**

| Biblioteca | Uso | Latência |
|------------|-----|----------|
| [rtsp-client-android](https://github.com/alexeyvasilyev/rtsp-client-android) | Cliente RTSP low-latency | ~20-100ms |
| ExoPlayer (AndroidX Media3) | Player com suporte RTSP | ~500ms |
| VLC Android SDK | Player universal | ~300ms |

**Funcionalidades:**
- Preview em tempo real da câmera
- Captura de frames (snapshot)
- Suporte H.264/H.265
- TCP transport (mais estável em WiFi)

**Código exemplo:**
```kotlin
// rtsp-client-android
val rtspUrl = "rtsp://admin:password@192.168.1.100:554/stream1"
rtspSurfaceView.init(rtspUrl, object : RtspStatusListener {
    override fun onRtspConnected() { }
    override fun onRtspDisconnected() { }
    override fun onRtspFailedUnauthorized() { }
})
rtspSurfaceView.start(/* playAudio */ false, /* playVideo */ true)
```

### ✅ Upload de Imagens para Servidor — VIÁVEL (trivial)

**Bibliotecas:** Retrofit + OkHttp (padrão de mercado)

```kotlin
interface CameraApiService {
    @Multipart
    @POST("api/cameras/{cameraId}/snapshot")
    suspend fun uploadSnapshot(
        @Path("cameraId") cameraId: String,
        @Part image: MultipartBody.Part,
        @Part("timestamp") timestamp: RequestBody
    ): Response<UploadResponse>
}
```

### ⚠️ Monitoramento Contínuo — VIÁVEL COM RESSALVAS

**Opção A: App faz polling/streaming (NÃO RECOMENDADO)**
- Consome bateria significativamente
- Requer app sempre aberto ou Foreground Service
- Usuários vão reclamar

**Opção B: Câmera envia via FTP direto pro servidor (RECOMENDADO)**
- App apenas configura o FTP na câmera durante setup
- Câmera envia automaticamente ao detectar movimento
- Zero consumo de bateria do celular após setup
- **Problema:** ONVIF não configura FTP em câmeras chinesas

**Opção C: Hybrid — App configura, câmera envia**
- App descobre câmera e pega credenciais
- App mostra instruções pro usuário configurar FTP na web UI da câmera
- Ou: App abre WebView da câmera pra usuário configurar
- Após setup, câmera funciona independente do app

**Recomendação:** Opção C para MVP

### ✅ Servidor Backend — VIÁVEL (já planejado)

Usa a mesma stack do MVP v1:
- FastAPI + PostgreSQL + Redis
- FTP Server (pyftpdlib)
- Claude Code CLI para análise
- WhatsApp: você conecta via QR code uma vez

---

## Escopo do MVP v2 — App Android

### Funcionalidades do App

```
┌─────────────────────────────────────────────────────────────────┐
│  TELA 1: Login/Cadastro                                         │
│  • Email + senha                                                 │
│  • Cadastro cria conta no servidor                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  TELA 2: Dashboard                                              │
│  • Lista de câmeras cadastradas                                 │
│  • Status de cada câmera (online/offline)                       │
│  • Botão "Adicionar Câmera"                                     │
│  • Último evento de cada câmera                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  TELA 3: Discovery (Varredura)                                  │
│  • Botão "Escanear Rede"                                        │
│  • Lista de câmeras encontradas (IP, nome, fabricante)          │
│  • Loading com progresso                                        │
│  • Selecionar câmera para adicionar                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  TELA 4: Configuração da Câmera                                 │
│  • Campos: nome da câmera, usuário, senha ONVIF                 │
│  • Botão "Testar Conexão" (tenta pegar RTSP URL)                │
│  • Preview do stream (confirma que funciona)                    │
│  • Botão "Salvar e Configurar FTP"                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  TELA 5: Configuração FTP (Instruções)                          │
│  • Mostra credenciais FTP geradas pelo servidor:                │
│    - Servidor: cameraia.com.br                                  │
│    - Porta: 8021                                                │
│    - Usuário: u123_c456                                         │
│    - Senha: ********                                            │
│  • Botão "Copiar Credenciais"                                   │
│  • Botão "Abrir Interface da Câmera" (WebView)                  │
│  • Instruções passo a passo com prints                          │
│  • Botão "Concluir Setup"                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  TELA 6: Preview da Câmera (opcional, pós-setup)                │
│  • Stream RTSP em tempo real                                    │
│  • Botão "Capturar Foto"                                        │
│  • Botão "Testar Análise IA" (envia pro servidor)               │
│  • Status do FTP (última imagem recebida)                       │
└─────────────────────────────────────────────────────────────────┘
```

### Funcionalidades do Servidor (Backend)

```
┌─────────────────────────────────────────────────────────────────┐
│  API REST                                                        │
│  • POST /auth/register — cadastro de usuário                    │
│  • POST /auth/login — autenticação JWT                          │
│  • GET /cameras — lista câmeras do usuário                      │
│  • POST /cameras — adiciona câmera (gera credenciais FTP)       │
│  • DELETE /cameras/{id} — remove câmera                         │
│  • GET /cameras/{id}/events — histórico de eventos              │
│  • POST /cameras/{id}/test-snapshot — teste manual              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  FTP Server                                                      │
│  • Recebe uploads das câmeras                                   │
│  • Identifica câmera pelo username (u{user}_c{camera})          │
│  • Dispara processamento assíncrono                             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  Processador de Imagens                                          │
│  • Analisa com Claude Code CLI (seu OAuth Max)                  │
│  • Salva evento no banco                                        │
│  • Envia alerta WhatsApp se relevante                           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  WhatsApp Gateway (SEU NÚMERO)                                   │
│  • Você conecta uma vez via QR code                             │
│  • Recebe mensagens dos clientes cadastrados                    │
│  • Envia alertas e respostas                                    │
│  • Comandos: /status, /agora, /ajuda, perguntas livres          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Stack Tecnológico

### App Android

| Componente | Tecnologia | Justificativa |
|------------|------------|---------------|
| Linguagem | **Kotlin** | Padrão Android moderno |
| UI | **Jetpack Compose** | UI declarativa, rápido desenvolvimento |
| Arquitetura | **MVVM + Clean Architecture** | Testável, manutenível |
| DI | **Hilt** | Padrão Google |
| Network | **Retrofit + OkHttp** | Padrão de mercado |
| ONVIF | **ONVIF-Java** ou **onvifcamera** | Maduras, bem documentadas |
| RTSP | **rtsp-client-android** | Low-latency, leve |
| Persistência local | **DataStore** | Configurações simples |
| Min SDK | **API 24** (Android 7.0) | 95%+ dos dispositivos |

### Servidor (mesmo do MVP v1)

| Componente | Tecnologia |
|------------|------------|
| API | FastAPI (Python) |
| FTP | pyftpdlib |
| Database | PostgreSQL |
| Queue | Redis + Celery |
| AI | Claude Code CLI (OAuth Max) |
| WhatsApp | Baileys (Node.js) |

---

## Fluxo Completo do Usuário

```
1. INSTALAÇÃO
   Cliente instala app da Play Store (ou APK direto)
   
2. CADASTRO
   Cliente cria conta no app (email + senha + WhatsApp)
   → Servidor cria registro, associa WhatsApp
   
3. DISCOVERY
   Cliente abre app conectado na mesma rede das câmeras
   → App faz varredura ONVIF
   → Lista câmeras encontradas

4. CONFIGURAÇÃO DA CÂMERA
   Cliente seleciona câmera, informa usuário/senha ONVIF
   → App testa conexão, mostra preview
   → App registra câmera no servidor (recebe credenciais FTP)

5. CONFIGURAÇÃO FTP
   App mostra credenciais FTP
   → Cliente acessa web UI da câmera (via WebView ou navegador)
   → Cliente configura FTP com as credenciais
   → Cliente configura "upload on motion detection"

6. OPERAÇÃO
   Câmera detecta movimento → envia foto via FTP
   → Servidor recebe → Claude analisa
   → Se relevante → WhatsApp alerta cliente
   → Cliente pode perguntar a qualquer momento

7. INTERAÇÃO WHATSAPP
   Cliente: "O que tá acontecendo na câmera?"
   → Seu bot: captura snapshot via RTSP (ou última imagem FTP)
   → Claude analisa → responde no WhatsApp
```

---

## Estimativa de Esforço

### App Android

| Tarefa | Complexidade | Tempo Estimado |
|--------|--------------|----------------|
| Setup projeto (Compose, Hilt, Retrofit) | Baixa | 1 dia |
| Telas de Auth (Login/Cadastro) | Baixa | 1 dia |
| Integração ONVIF Discovery | Média | 2-3 dias |
| Tela de Discovery + lista câmeras | Média | 1-2 dias |
| Configuração câmera + teste conexão | Média | 2 dias |
| Preview RTSP | Média | 1-2 dias |
| Tela instruções FTP + WebView | Baixa | 1 dia |
| Dashboard + lista câmeras | Baixa | 1 dia |
| Testes e polish | Média | 2-3 dias |
| **Total App** | | **12-16 dias** |

### Servidor (reaproveita MVP v1)

| Tarefa | Complexidade | Tempo Estimado |
|--------|--------------|----------------|
| API endpoints (auth, cameras) | Baixa | 2 dias |
| FTP Server com callbacks | Média | 2 dias |
| Processador Claude CLI | Baixa | 1 dia |
| WhatsApp Gateway | Média | 2 dias |
| Integração completa | Média | 2 dias |
| **Total Servidor** | | **9 dias** |

### Total MVP v2: **~3-4 semanas** de desenvolvimento focado

---

## Riscos e Mitigações

| Risco | Impacto | Probabilidade | Mitigação |
|-------|---------|---------------|-----------|
| Câmeras não suportam ONVIF | Alto | Médio | Adicionar discovery manual (IP direto) |
| FTP não funciona em algumas câmeras | Alto | Baixo | Alternativa: polling RTSP do servidor |
| WhatsApp bane número | Alto | Médio | Ter número reserva, migrar pra Business API |
| Latência no processamento | Médio | Baixo | Queue com prioridades, rate limiting |
| Usuário não consegue configurar FTP | Médio | Alto | Tutorial em vídeo, suporte via WhatsApp |

---

## MVP Scope Limits

### ✅ Incluído no MVP

- App Android funcional
- Discovery ONVIF
- Preview de câmera
- Cadastro de até 3 câmeras por usuário
- Configuração FTP guiada
- Alertas WhatsApp
- Comandos básicos (/status, /agora, /ajuda)
- Perguntas livres sobre a câmera

### ❌ Fora do MVP

- iOS (futuro)
- Múltiplas câmeras por alerta
- Gravação contínua
- Playback de histórico
- Notificações push no app
- Pagamento/assinatura
- Detecção de rostos conhecidos
- Integração com assistentes (Alexa, Google)

---

## Próximos Passos

1. **Validar setup local** — testar ONVIF discovery na sua câmera ICSEE com uma app de teste
2. **Prototipar app** — criar projeto Android básico com discovery funcionando
3. **Testar FTP** — confirmar que sua câmera envia via FTP quando detecta movimento
4. **Servidor** — adaptar backend do MVP v1 para nova arquitetura
5. **Integração** — conectar app ↔ servidor ↔ WhatsApp
6. **Beta fechado** — testar com 5-10 usuários conhecidos

---

## Comando para Testar Viabilidade Imediata

Antes de começar o desenvolvimento, teste se sua câmera ICSEE suporta ONVIF:

```bash
# No Linux, instala o ONVIF Device Manager
sudo apt install python3-pip
pip3 install onvif-zeep wsdiscovery

# Script Python para discovery
python3 << 'EOF'
from wsdiscovery.discovery import ThreadedWSDiscovery as WSDiscovery
from wsdiscovery import QName

wsd = WSDiscovery()
wsd.start()
services = wsd.searchServices(timeout=10)
for service in services:
    print(f"Found: {service.getXAddrs()}")
wsd.stop()
EOF
```

Se sua câmera aparecer, ONVIF está habilitado. Se não, você precisa habilitar nas configurações da câmera (app ICSEE → Configurações → ONVIF → Ativar).
