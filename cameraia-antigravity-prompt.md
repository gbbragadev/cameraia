# CameraIA MVP v2 — Prompt de Implementação para Antigravity

## 🎯 Visão Geral do Projeto

Criar um sistema SaaS de monitoramento inteligente de câmeras IP que:
1. **App Android** descobre câmeras ONVIF na rede local e configura envio FTP
2. **Servidor** recebe imagens via FTP, analisa com Claude AI, e envia alertas via WhatsApp
3. **WhatsApp** centralizado no número do operador (não do cliente)

---

## 📱 PARTE 1: APP ANDROID (CameraIA Setup)

### Objetivo
App Android nativo em Kotlin para descobrir câmeras ONVIF na rede local, visualizar stream RTSP, e guiar o usuário na configuração de FTP para envio automático de imagens ao servidor.

### Stack Tecnológico

```
Linguagem: Kotlin
Min SDK: 24 (Android 7.0)
Target SDK: 34 (Android 14)
UI: Jetpack Compose + Material 3
Arquitetura: MVVM + Clean Architecture
DI: Hilt
Network: Retrofit + OkHttp
ONVIF: ONVIF-Java (be.teletask.onvif:onvif:1.0.0) via JitPack
RTSP: rtsp-client-android (com.github.alexeyvasilyev:rtsp-client-android)
Persistência: DataStore Preferences
```

### Dependências (build.gradle.kts)

```kotlin
// build.gradle.kts (app)
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.dagger.hilt.android")
    id("org.jetbrains.kotlin.plugin.compose")
    kotlin("kapt")
}

android {
    namespace = "br.com.cameraia"
    compileSdk = 34
    
    defaultConfig {
        applicationId = "br.com.cameraia"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }
    
    buildFeatures {
        compose = true
    }
}

dependencies {
    // Compose
    implementation(platform("androidx.compose:compose-bom:2024.02.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.activity:activity-compose:1.8.2")
    implementation("androidx.navigation:navigation-compose:2.7.7")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    
    // Hilt
    implementation("com.google.dagger:hilt-android:2.50")
    kapt("com.google.dagger:hilt-compiler:2.50")
    implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
    
    // Network
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    
    // ONVIF - via JitPack
    implementation("com.github.RootSoft:ONVIF-Java:1.0.2")
    
    // RTSP Player
    implementation("com.github.alexeyvasilyev:rtsp-client-android:2.2.1")
    
    // DataStore
    implementation("androidx.datastore:datastore-preferences:1.0.0")
    
    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
    
    // Coil (imagens)
    implementation("io.coil-kt:coil-compose:2.5.0")
}
```

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

### Permissões (AndroidManifest.xml)

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
    
    <application
        android:name=".CameraIAApp"
        android:usesCleartextTraffic="true"
        android:networkSecurityConfig="@xml/network_security_config"
        ...>
        
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.CameraIA">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

```xml
<!-- res/xml/network_security_config.xml -->
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
</network-security-config>
```

### Estrutura de Pastas

```
app/src/main/java/br/com/cameraia/
├── CameraIAApp.kt                 # Application class com Hilt
├── MainActivity.kt                # Single Activity
├── di/
│   └── AppModule.kt              # Hilt modules
├── data/
│   ├── api/
│   │   └── CameraIAApi.kt        # Retrofit interface
│   ├── repository/
│   │   ├── AuthRepository.kt
│   │   └── CameraRepository.kt
│   └── model/
│       ├── User.kt
│       ├── Camera.kt
│       └── FtpCredentials.kt
├── domain/
│   ├── usecase/
│   │   ├── DiscoverCamerasUseCase.kt
│   │   ├── TestCameraConnectionUseCase.kt
│   │   └── RegisterCameraUseCase.kt
│   └── model/
│       └── OnvifCamera.kt
├── ui/
│   ├── navigation/
│   │   └── NavGraph.kt
│   ├── theme/
│   │   └── Theme.kt
│   ├── screens/
│   │   ├── auth/
│   │   │   ├── LoginScreen.kt
│   │   │   └── RegisterScreen.kt
│   │   ├── dashboard/
│   │   │   └── DashboardScreen.kt
│   │   ├── discovery/
│   │   │   ├── DiscoveryScreen.kt
│   │   │   └── DiscoveryViewModel.kt
│   │   ├── camera/
│   │   │   ├── CameraConfigScreen.kt
│   │   │   ├── CameraPreviewScreen.kt
│   │   │   └── CameraViewModel.kt
│   │   └── ftp/
│   │       └── FtpInstructionsScreen.kt
│   └── components/
│       ├── CameraCard.kt
│       ├── RtspPlayer.kt
│       └── LoadingIndicator.kt
└── util/
    ├── OnvifDiscovery.kt         # Wrapper para ONVIF discovery
    └── Extensions.kt
```

### Código Chave: ONVIF Discovery

```kotlin
// util/OnvifDiscovery.kt
package br.com.cameraia.util

import android.content.Context
import android.net.wifi.WifiManager
import be.teletask.onvif.DiscoveryManager
import be.teletask.onvif.listeners.DiscoveryListener
import be.teletask.onvif.models.Device
import be.teletask.onvif.OnvifManager
import be.teletask.onvif.listeners.OnvifResponseListener
import be.teletask.onvif.models.OnvifDevice
import be.teletask.onvif.responses.OnvifResponse
import kotlinx.coroutines.suspendCancellableCoroutine
import kotlin.coroutines.resume

data class DiscoveredCamera(
    val ip: String,
    val name: String?,
    val manufacturer: String?,
    val model: String?,
    val onvifUrl: String
)

class OnvifDiscovery(private val context: Context) {
    
    private var multicastLock: WifiManager.MulticastLock? = null
    
    private fun acquireMulticastLock() {
        val wifi = context.applicationContext
            .getSystemService(Context.WIFI_SERVICE) as WifiManager
        multicastLock = wifi.createMulticastLock("CameraIA_ONVIF")
        multicastLock?.setReferenceCounted(true)
        multicastLock?.acquire()
    }
    
    private fun releaseMulticastLock() {
        multicastLock?.release()
        multicastLock = null
    }
    
    suspend fun discoverCameras(timeoutMs: Long = 10000): List<DiscoveredCamera> = 
        suspendCancellableCoroutine { continuation ->
            acquireMulticastLock()
            
            val discoveredDevices = mutableListOf<DiscoveredCamera>()
            
            val manager = DiscoveryManager()
            manager.setDiscoveryTimeout(timeoutMs.toInt())
            
            manager.discover(object : DiscoveryListener {
                override fun onDiscoveryStarted() {
                    // Discovery iniciado
                }
                
                override fun onDevicesFound(devices: List<Device>) {
                    devices.forEach { device ->
                        discoveredDevices.add(
                            DiscoveredCamera(
                                ip = device.hostName,
                                name = device.hostName,
                                manufacturer = null,
                                model = null,
                                onvifUrl = device.xAddrs?.firstOrNull() ?: ""
                            )
                        )
                    }
                    releaseMulticastLock()
                    continuation.resume(discoveredDevices)
                }
            })
            
            continuation.invokeOnCancellation {
                releaseMulticastLock()
            }
        }
    
    suspend fun getDeviceInfo(
        ip: String, 
        port: Int = 80,
        username: String, 
        password: String
    ): CameraInfo? = suspendCancellableCoroutine { continuation ->
        val onvifManager = OnvifManager()
        val device = OnvifDevice(ip, username, password)
        
        onvifManager.getDeviceInformation(device, object : OnvifResponseListener {
            override fun onResponse(device: OnvifDevice, response: OnvifResponse) {
                // Parse device information
                continuation.resume(
                    CameraInfo(
                        manufacturer = response.parserType.toString(),
                        model = "",
                        firmwareVersion = ""
                    )
                )
            }
            
            override fun onError(device: OnvifDevice, code: Int, message: String) {
                continuation.resume(null)
            }
        })
    }
    
    suspend fun getStreamUrl(
        ip: String,
        port: Int = 80,
        username: String,
        password: String
    ): String? = suspendCancellableCoroutine { continuation ->
        val onvifManager = OnvifManager()
        val device = OnvifDevice(ip, username, password)
        
        onvifManager.getMediaProfiles(device, object : OnvifResponseListener {
            override fun onResponse(device: OnvifDevice, response: OnvifResponse) {
                // Pega o primeiro profile e solicita stream URI
                onvifManager.getMediaStreamURI(device, device.mediaProfiles?.firstOrNull(), 
                    object : OnvifResponseListener {
                        override fun onResponse(d: OnvifDevice, r: OnvifResponse) {
                            continuation.resume(d.streamUri)
                        }
                        override fun onError(d: OnvifDevice, code: Int, msg: String) {
                            continuation.resume(null)
                        }
                    }
                )
            }
            
            override fun onError(device: OnvifDevice, code: Int, message: String) {
                continuation.resume(null)
            }
        })
    }
}

data class CameraInfo(
    val manufacturer: String,
    val model: String,
    val firmwareVersion: String
)
```

### Código Chave: RTSP Player Composable

```kotlin
// ui/components/RtspPlayer.kt
package br.com.cameraia.ui.components

import android.view.SurfaceHolder
import android.view.SurfaceView
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.viewinterop.AndroidView
import com.alexvas.rtsp.widget.RtspSurfaceView

@Composable
fun RtspPlayer(
    rtspUrl: String,
    username: String,
    password: String,
    modifier: Modifier = Modifier,
    onConnected: () -> Unit = {},
    onDisconnected: () -> Unit = {},
    onError: (String) -> Unit = {}
) {
    var rtspView by remember { mutableStateOf<RtspSurfaceView?>(null) }
    
    DisposableEffect(rtspUrl) {
        onDispose {
            rtspView?.stop()
        }
    }
    
    AndroidView(
        modifier = modifier.fillMaxSize(),
        factory = { context ->
            RtspSurfaceView(context).apply {
                rtspView = this
                
                init(
                    uri = rtspUrl,
                    username = username,
                    password = password,
                    userAgent = "CameraIA/1.0"
                )
                
                setStatusListener(object : RtspSurfaceView.RtspStatusListener {
                    override fun onRtspStatusConnecting() {}
                    override fun onRtspStatusConnected() { onConnected() }
                    override fun onRtspStatusDisconnected() { onDisconnected() }
                    override fun onRtspStatusFailed(message: String?) {
                        onError(message ?: "Erro desconhecido")
                    }
                    override fun onRtspStatusFailedUnauthorized() {
                        onError("Credenciais inválidas")
                    }
                    override fun onRtspFirstFrameRendered() {}
                })
                
                start(
                    playVideo = true,
                    playAudio = false
                )
            }
        }
    )
}
```

### Código Chave: API Service

```kotlin
// data/api/CameraIAApi.kt
package br.com.cameraia.data.api

import br.com.cameraia.data.model.*
import retrofit2.Response
import retrofit2.http.*

interface CameraIAApi {
    
    // Auth
    @POST("auth/register")
    suspend fun register(@Body request: RegisterRequest): Response<AuthResponse>
    
    @POST("auth/login")
    suspend fun login(@Body request: LoginRequest): Response<AuthResponse>
    
    // Cameras
    @GET("cameras")
    suspend fun getCameras(@Header("Authorization") token: String): Response<List<Camera>>
    
    @POST("cameras")
    suspend fun registerCamera(
        @Header("Authorization") token: String,
        @Body request: RegisterCameraRequest
    ): Response<CameraWithFtp>
    
    @DELETE("cameras/{id}")
    suspend fun deleteCamera(
        @Header("Authorization") token: String,
        @Path("id") cameraId: String
    ): Response<Unit>
    
    @GET("cameras/{id}/events")
    suspend fun getCameraEvents(
        @Header("Authorization") token: String,
        @Path("id") cameraId: String,
        @Query("limit") limit: Int = 20
    ): Response<List<CameraEvent>>
    
    @POST("cameras/{id}/test-snapshot")
    suspend fun testSnapshot(
        @Header("Authorization") token: String,
        @Path("id") cameraId: String
    ): Response<TestSnapshotResponse>
}

// Models
data class RegisterRequest(
    val email: String,
    val password: String,
    val name: String,
    val whatsappNumber: String
)

data class LoginRequest(
    val email: String,
    val password: String
)

data class AuthResponse(
    val token: String,
    val user: User
)

data class User(
    val id: String,
    val email: String,
    val name: String,
    val whatsappNumber: String
)

data class RegisterCameraRequest(
    val name: String,
    val ipAddress: String,
    val onvifPort: Int,
    val rtspUrl: String,
    val username: String,
    val password: String
)

data class CameraWithFtp(
    val camera: Camera,
    val ftpCredentials: FtpCredentials
)

data class Camera(
    val id: String,
    val name: String,
    val ipAddress: String,
    val rtspUrl: String,
    val isActive: Boolean,
    val lastSeen: String?
)

data class FtpCredentials(
    val server: String,
    val port: Int,
    val username: String,
    val password: String,
    val path: String
)

data class CameraEvent(
    val id: String,
    val cameraId: String,
    val imagePath: String,
    val alertLevel: String,
    val summary: String,
    val peopleCount: Int,
    val analyzedAt: String
)

data class TestSnapshotResponse(
    val success: Boolean,
    val analysis: String?,
    val alertLevel: String?
)
```

### Telas Principais

```kotlin
// ui/screens/discovery/DiscoveryScreen.kt
@Composable
fun DiscoveryScreen(
    viewModel: DiscoveryViewModel = hiltViewModel(),
    onCameraSelected: (DiscoveredCamera) -> Unit
) {
    val uiState by viewModel.uiState.collectAsState()
    
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text(
            text = "Descobrir Câmeras",
            style = MaterialTheme.typography.headlineMedium
        )
        
        Spacer(modifier = Modifier.height(16.dp))
        
        Button(
            onClick = { viewModel.startDiscovery() },
            enabled = !uiState.isScanning,
            modifier = Modifier.fillMaxWidth()
        ) {
            if (uiState.isScanning) {
                CircularProgressIndicator(
                    modifier = Modifier.size(20.dp),
                    color = MaterialTheme.colorScheme.onPrimary
                )
                Spacer(modifier = Modifier.width(8.dp))
            }
            Text(if (uiState.isScanning) "Escaneando..." else "Escanear Rede")
        }
        
        Spacer(modifier = Modifier.height(24.dp))
        
        if (uiState.cameras.isEmpty() && !uiState.isScanning) {
            Text(
                text = "Nenhuma câmera encontrada.\nVerifique se você está na mesma rede WiFi das câmeras.",
                textAlign = TextAlign.Center,
                modifier = Modifier.fillMaxWidth()
            )
        }
        
        LazyColumn {
            items(uiState.cameras) { camera ->
                CameraCard(
                    camera = camera,
                    onClick = { onCameraSelected(camera) }
                )
            }
        }
    }
}
```

```kotlin
// ui/screens/ftp/FtpInstructionsScreen.kt
@Composable
fun FtpInstructionsScreen(
    ftpCredentials: FtpCredentials,
    cameraIp: String,
    onOpenWebUI: () -> Unit,
    onComplete: () -> Unit
) {
    val clipboardManager = LocalClipboardManager.current
    val context = LocalContext.current
    
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
            .verticalScroll(rememberScrollState())
    ) {
        Text(
            text = "Configurar FTP na Câmera",
            style = MaterialTheme.typography.headlineMedium
        )
        
        Spacer(modifier = Modifier.height(16.dp))
        
        Card(
            modifier = Modifier.fillMaxWidth()
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text(
                    text = "Credenciais FTP",
                    style = MaterialTheme.typography.titleMedium
                )
                
                Spacer(modifier = Modifier.height(12.dp))
                
                CredentialRow("Servidor", ftpCredentials.server, clipboardManager)
                CredentialRow("Porta", ftpCredentials.port.toString(), clipboardManager)
                CredentialRow("Usuário", ftpCredentials.username, clipboardManager)
                CredentialRow("Senha", ftpCredentials.password, clipboardManager)
                CredentialRow("Pasta", ftpCredentials.path, clipboardManager)
            }
        }
        
        Spacer(modifier = Modifier.height(24.dp))
        
        Text(
            text = "Instruções",
            style = MaterialTheme.typography.titleMedium
        )
        
        Spacer(modifier = Modifier.height(8.dp))
        
        InstructionStep(1, "Acesse a interface web da câmera")
        InstructionStep(2, "Vá em Configurações → Armazenamento → FTP")
        InstructionStep(3, "Ative o envio por FTP")
        InstructionStep(4, "Preencha as credenciais acima")
        InstructionStep(5, "Configure 'Enviar ao detectar movimento'")
        InstructionStep(6, "Salve e teste a conexão")
        
        Spacer(modifier = Modifier.height(24.dp))
        
        OutlinedButton(
            onClick = {
                val intent = Intent(Intent.ACTION_VIEW, Uri.parse("http://$cameraIp"))
                context.startActivity(intent)
            },
            modifier = Modifier.fillMaxWidth()
        ) {
            Icon(Icons.Default.OpenInBrowser, contentDescription = null)
            Spacer(modifier = Modifier.width(8.dp))
            Text("Abrir Interface da Câmera")
        }
        
        Spacer(modifier = Modifier.height(16.dp))
        
        Button(
            onClick = onComplete,
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Concluir Configuração")
        }
    }
}

@Composable
private fun CredentialRow(
    label: String,
    value: String,
    clipboardManager: ClipboardManager
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 4.dp),
        horizontalArrangement = Arrangement.SpaceBetween,
        verticalAlignment = Alignment.CenterVertically
    ) {
        Column(modifier = Modifier.weight(1f)) {
            Text(label, style = MaterialTheme.typography.labelSmall)
            Text(value, style = MaterialTheme.typography.bodyLarge)
        }
        IconButton(onClick = {
            clipboardManager.setText(AnnotatedString(value))
        }) {
            Icon(Icons.Default.ContentCopy, "Copiar")
        }
    }
}
```

### Navegação

```kotlin
// ui/navigation/NavGraph.kt
@Composable
fun NavGraph(navController: NavHostController) {
    NavHost(navController = navController, startDestination = "login") {
        composable("login") {
            LoginScreen(
                onLoginSuccess = { navController.navigate("dashboard") },
                onRegisterClick = { navController.navigate("register") }
            )
        }
        
        composable("register") {
            RegisterScreen(
                onRegisterSuccess = { navController.navigate("dashboard") },
                onBackClick = { navController.popBackStack() }
            )
        }
        
        composable("dashboard") {
            DashboardScreen(
                onAddCamera = { navController.navigate("discovery") },
                onCameraClick = { cameraId -> 
                    navController.navigate("camera/$cameraId") 
                }
            )
        }
        
        composable("discovery") {
            DiscoveryScreen(
                onCameraSelected = { camera ->
                    navController.navigate("camera-config/${camera.ip}")
                }
            )
        }
        
        composable("camera-config/{ip}") { backStackEntry ->
            val ip = backStackEntry.arguments?.getString("ip") ?: return@composable
            CameraConfigScreen(
                cameraIp = ip,
                onConfigured = { ftpCredentials ->
                    navController.navigate("ftp-instructions/${ftpCredentials.username}")
                }
            )
        }
        
        composable("ftp-instructions/{ftpUsername}") { backStackEntry ->
            // Recupera credenciais do ViewModel ou passa via argumento
            FtpInstructionsScreen(
                ftpCredentials = /* ... */,
                cameraIp = /* ... */,
                onComplete = {
                    navController.navigate("dashboard") {
                        popUpTo("dashboard") { inclusive = true }
                    }
                }
            )
        }
        
        composable("camera/{cameraId}") { backStackEntry ->
            val cameraId = backStackEntry.arguments?.getString("cameraId") ?: return@composable
            CameraPreviewScreen(cameraId = cameraId)
        }
    }
}
```

---

## 🖥️ PARTE 2: SERVIDOR BACKEND

### Objetivo
Backend que recebe imagens via FTP das câmeras, analisa com Claude AI via CLI, armazena eventos, e envia alertas via WhatsApp para os clientes cadastrados.

### Stack Tecnológico

```
Linguagem: Python 3.11+
Framework: FastAPI + Uvicorn
Database: PostgreSQL 15 + SQLAlchemy 2.0 (async)
Cache/Queue: Redis + Celery
FTP: pyftpdlib
AI: Claude Code CLI (OAuth Max plan)
WhatsApp: Baileys (Node.js sidecar)
Containerização: Docker + Docker Compose
```

### Estrutura do Projeto

```
cameraia-server/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── alembic/                     # Migrations
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app
│   ├── config.py                # Settings
│   ├── database.py              # SQLAlchemy setup
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── camera.py
│   │   └── event.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── camera.py
│   │   └── event.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py              # Dependencies (auth, db)
│   │   ├── auth.py
│   │   ├── cameras.py
│   │   └── whatsapp.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── vision.py            # Claude Code CLI wrapper
│   │   ├── ftp_server.py        # FTP com callbacks
│   │   └── whatsapp.py          # WhatsApp client
│   └── workers/
│       ├── __init__.py
│       └── tasks.py             # Celery tasks
├── whatsapp-gateway/            # Node.js Baileys sidecar
│   ├── package.json
│   ├── Dockerfile
│   └── src/
│       └── index.ts
└── data/
    └── ftp/                     # Uploads FTP
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: cameraia
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-cameraia_dev}
      POSTGRES_DB: cameraia
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U cameraia"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

  backend:
    build: .
    ports:
      - "8000:8000"
      - "8021:8021"           # FTP
      - "50000-50100:50000-50100"  # FTP passive
    environment:
      DATABASE_URL: postgresql+asyncpg://cameraia:${POSTGRES_PASSWORD:-cameraia_dev}@postgres:5432/cameraia
      REDIS_URL: redis://redis:6379/0
      JWT_SECRET: ${JWT_SECRET:-your-secret-key}
      FTP_HOST: 0.0.0.0
      FTP_PORT: 8021
      FTP_PASSIVE_PORTS: 50000-50100
      FTP_PUBLIC_HOST: ${FTP_PUBLIC_HOST:-cameraia.seudominio.com.br}
      WHATSAPP_GATEWAY_URL: http://whatsapp:3001
    volumes:
      - ./data/ftp:/data/ftp
      - ftp_uploads:/data/ftp
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

  celery:
    build: .
    command: celery -A app.workers.tasks worker --loglevel=info
    environment:
      DATABASE_URL: postgresql+asyncpg://cameraia:${POSTGRES_PASSWORD:-cameraia_dev}@postgres:5432/cameraia
      REDIS_URL: redis://redis:6379/0
      WHATSAPP_GATEWAY_URL: http://whatsapp:3001
    volumes:
      - ./data/ftp:/data/ftp
      - ftp_uploads:/data/ftp
    depends_on:
      - postgres
      - redis
      - backend

  whatsapp:
    build: ./whatsapp-gateway
    ports:
      - "3001:3001"
    volumes:
      - whatsapp_auth:/app/auth
    environment:
      BACKEND_URL: http://backend:8000

volumes:
  postgres_data:
  ftp_uploads:
  whatsapp_auth:
```

### Requirements

```txt
# requirements.txt
fastapi==0.109.2
uvicorn[standard]==0.27.1
sqlalchemy[asyncio]==2.0.25
asyncpg==0.29.0
alembic==1.13.1
pydantic==2.6.1
pydantic-settings==2.1.0
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.9
celery[redis]==5.3.6
redis==5.0.1
pyftpdlib==1.5.9
httpx==0.26.0
pillow==10.2.0
python-onvif-zeep==0.2.12
```

### Código: Config

```python
# app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # Database
    database_url: str = "postgresql+asyncpg://cameraia:cameraia_dev@localhost:5432/cameraia"
    
    # Redis
    redis_url: str = "redis://localhost:6379/0"
    
    # JWT
    jwt_secret: str = "your-secret-key"
    jwt_algorithm: str = "HS256"
    jwt_expiration_hours: int = 24 * 7  # 1 week
    
    # FTP
    ftp_host: str = "0.0.0.0"
    ftp_port: int = 8021
    ftp_passive_ports: str = "50000-50100"
    ftp_public_host: str = "cameraia.seudominio.com.br"
    ftp_data_dir: str = "/data/ftp"
    
    # WhatsApp
    whatsapp_gateway_url: str = "http://localhost:3001"
    
    # Claude
    claude_model: str = "claude-sonnet-4-5-20250929"
    
    class Config:
        env_file = ".env"

settings = Settings()
```

### Código: Models

```python
# app/models/user.py
from sqlalchemy import Column, String, Boolean, DateTime
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from app.database import Base
import uuid

class User(Base):
    __tablename__ = "users"
    
    id = Column(String, primary_key=True, default=lambda: str(uuid.uuid4()))
    email = Column(String, unique=True, index=True, nullable=False)
    hashed_password = Column(String, nullable=False)
    name = Column(String, nullable=False)
    whatsapp_number = Column(String, nullable=False)
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    
    cameras = relationship("Camera", back_populates="user", cascade="all, delete-orphan")
```

```python
# app/models/camera.py
from sqlalchemy import Column, String, Integer, Boolean, DateTime, ForeignKey
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from app.database import Base
import uuid
import secrets

class Camera(Base):
    __tablename__ = "cameras"
    
    id = Column(String, primary_key=True, default=lambda: str(uuid.uuid4()))
    user_id = Column(String, ForeignKey("users.id"), nullable=False)
    name = Column(String, nullable=False)
    ip_address = Column(String, nullable=False)
    onvif_port = Column(Integer, default=80)
    rtsp_url = Column(String)
    
    # FTP credentials (auto-generated)
    ftp_username = Column(String, unique=True, nullable=False)
    ftp_password = Column(String, nullable=False)
    
    is_active = Column(Boolean, default=True)
    last_seen = Column(DateTime(timezone=True))
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    
    user = relationship("User", back_populates="cameras")
    events = relationship("Event", back_populates="camera", cascade="all, delete-orphan")
    
    @staticmethod
    def generate_ftp_credentials(user_id: str, camera_id: str):
        username = f"u{user_id[:8]}_c{camera_id[:8]}"
        password = secrets.token_urlsafe(16)
        return username, password
```

```python
# app/models/event.py
from sqlalchemy import Column, String, Integer, DateTime, ForeignKey, JSON
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from app.database import Base
import uuid

class Event(Base):
    __tablename__ = "events"
    
    id = Column(String, primary_key=True, default=lambda: str(uuid.uuid4()))
    camera_id = Column(String, ForeignKey("cameras.id"), nullable=False)
    
    image_path = Column(String, nullable=False)
    alert_level = Column(String, default="none")  # none, low, medium, high
    summary = Column(String)
    detections = Column(JSON, default=list)
    people_count = Column(Integer, default=0)
    
    analyzed_at = Column(DateTime(timezone=True), server_default=func.now())
    notified = Column(Boolean, default=False)
    
    camera = relationship("Camera", back_populates="events")
```

### Código: Claude Vision Service

```python
# app/services/vision.py
import subprocess
import json
import os
from typing import Optional
from app.config import settings

class ClaudeVision:
    """
    Wrapper para Claude Code CLI com OAuth (plano Max).
    Zero custo por token - usa autenticação OAuth do claude.ai
    """
    
    def __init__(self, model: str = None):
        self.model = model or settings.claude_model
    
    async def analyze_image(self, image_path: str) -> dict:
        """
        Analisa imagem de câmera de segurança.
        Retorna: {detections, alert_level, summary, people_count}
        """
        
        prompt = f"""Analise esta imagem de câmera de segurança.

Responda APENAS com JSON válido no formato:
{{
    "detections": ["lista de objetos/pessoas/veículos detectados"],
    "alert_level": "none|low|medium|high",
    "summary": "descrição breve em português do que está acontecendo",
    "people_count": 0
}}

Critérios de alert_level:
- none: cena normal, sem atividade relevante
- low: movimento detectado, pessoa conhecida/esperada
- medium: pessoa desconhecida, veículo estranho, atividade incomum
- high: possível invasão, comportamento suspeito, emergência

Imagem: {image_path}"""

        try:
            # Remove ANTHROPIC_API_KEY para forçar uso de OAuth
            env = {k: v for k, v in os.environ.items() if k != "ANTHROPIC_API_KEY"}
            
            result = subprocess.run(
                ["claude", "--print", "--model", self.model, prompt],
                capture_output=True,
                text=True,
                timeout=60,
                cwd=os.path.dirname(image_path),
                env=env
            )
            
            if result.returncode != 0:
                raise Exception(f"Claude CLI error: {result.stderr}")
            
            # Parse JSON da resposta
            response_text = result.stdout.strip()
            
            # Tenta extrair JSON se vier com texto extra
            if "```json" in response_text:
                response_text = response_text.split("```json")[1].split("```")[0]
            elif "{" in response_text:
                start = response_text.index("{")
                end = response_text.rindex("}") + 1
                response_text = response_text[start:end]
            
            return json.loads(response_text)
            
        except subprocess.TimeoutExpired:
            return {
                "detections": [],
                "alert_level": "none",
                "summary": "Timeout na análise",
                "people_count": 0,
                "error": "timeout"
            }
        except Exception as e:
            return {
                "detections": [],
                "alert_level": "none", 
                "summary": f"Erro na análise: {str(e)}",
                "people_count": 0,
                "error": str(e)
            }
    
    async def answer_question(self, image_path: str, question: str) -> str:
        """
        Responde pergunta sobre imagem específica.
        Usado quando cliente pergunta algo via WhatsApp.
        """
        
        prompt = f"""Você é um assistente de monitoramento de câmeras de segurança.
        
O usuário está perguntando sobre esta imagem de sua câmera: {image_path}

Pergunta do usuário: {question}

Responda de forma clara e objetiva em português brasileiro.
Se não conseguir ver algo específico na imagem, diga isso.
Mantenha a resposta concisa (máximo 2-3 frases)."""

        try:
            env = {k: v for k, v in os.environ.items() if k != "ANTHROPIC_API_KEY"}
            
            result = subprocess.run(
                ["claude", "--print", "--model", self.model, prompt],
                capture_output=True,
                text=True,
                timeout=60,
                cwd=os.path.dirname(image_path),
                env=env
            )
            
            if result.returncode != 0:
                return "Desculpe, não consegui analisar a imagem no momento."
            
            return result.stdout.strip()
            
        except Exception as e:
            return f"Erro ao processar: {str(e)}"


# Singleton
claude_vision = ClaudeVision()
```

### Código: FTP Server

```python
# app/services/ftp_server.py
import os
import asyncio
from pyftpdlib.authorizers import DummyAuthorizer
from pyftpdlib.handlers import FTPHandler
from pyftpdlib.servers import FTPServer
from sqlalchemy import select
from app.config import settings
from app.database import async_session
from app.models.camera import Camera
import redis
import json
import logging

logger = logging.getLogger(__name__)

class CameraFTPHandler(FTPHandler):
    """Handler FTP customizado que notifica quando arquivo é recebido."""
    
    def on_file_received(self, file):
        """Chamado quando upload completa."""
        logger.info(f"File received: {file} from {self.username}")
        
        # Publica evento no Redis para worker processar
        try:
            r = redis.from_url(settings.redis_url)
            r.publish("ftp_uploads", json.dumps({
                "username": self.username,
                "filepath": file,
                "remote_ip": self.remote_ip
            }))
        except Exception as e:
            logger.error(f"Error publishing to Redis: {e}")
        
        super().on_file_received(file)


class CameraFTPServer:
    """Servidor FTP para receber imagens das câmeras."""
    
    def __init__(self):
        self.authorizer = DummyAuthorizer()
        self.server = None
    
    async def load_credentials(self):
        """Carrega credenciais FTP do banco de dados."""
        async with async_session() as session:
            result = await session.execute(
                select(Camera).where(Camera.is_active == True)
            )
            cameras = result.scalars().all()
            
            for camera in cameras:
                user_dir = os.path.join(settings.ftp_data_dir, camera.ftp_username)
                os.makedirs(user_dir, exist_ok=True)
                
                try:
                    self.authorizer.add_user(
                        camera.ftp_username,
                        camera.ftp_password,
                        user_dir,
                        perm="elradfmw"  # full permissions
                    )
                    logger.info(f"FTP user added: {camera.ftp_username}")
                except Exception as e:
                    logger.warning(f"User already exists or error: {e}")
    
    def add_user(self, username: str, password: str):
        """Adiciona usuário FTP dinamicamente."""
        user_dir = os.path.join(settings.ftp_data_dir, username)
        os.makedirs(user_dir, exist_ok=True)
        
        try:
            self.authorizer.add_user(username, password, user_dir, perm="elradfmw")
        except Exception:
            # Usuário já existe, atualiza senha
            self.authorizer.remove_user(username)
            self.authorizer.add_user(username, password, user_dir, perm="elradfmw")
    
    def remove_user(self, username: str):
        """Remove usuário FTP."""
        try:
            self.authorizer.remove_user(username)
        except Exception:
            pass
    
    def start(self):
        """Inicia servidor FTP."""
        handler = CameraFTPHandler
        handler.authorizer = self.authorizer
        handler.passive_ports = range(
            int(settings.ftp_passive_ports.split("-")[0]),
            int(settings.ftp_passive_ports.split("-")[1]) + 1
        )
        
        # Para acesso externo
        handler.masquerade_address = settings.ftp_public_host
        
        self.server = FTPServer(
            (settings.ftp_host, settings.ftp_port),
            handler
        )
        
        logger.info(f"Starting FTP server on {settings.ftp_host}:{settings.ftp_port}")
        self.server.serve_forever()


# Singleton
ftp_server = CameraFTPServer()
```

### Código: Celery Worker

```python
# app/workers/tasks.py
from celery import Celery
from sqlalchemy import select
from sqlalchemy.orm import Session
from app.config import settings
from app.database import sync_engine
from app.models.camera import Camera
from app.models.event import Event
from app.services.vision import claude_vision
import httpx
import json
import logging
import redis
import asyncio

logger = logging.getLogger(__name__)

celery_app = Celery(
    "cameraia",
    broker=settings.redis_url,
    backend=settings.redis_url
)

celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="America/Sao_Paulo",
    enable_utc=True,
)


@celery_app.task(bind=True, max_retries=3)
def process_ftp_upload(self, username: str, filepath: str):
    """
    Processa imagem recebida via FTP:
    1. Identifica câmera pelo username
    2. Analisa com Claude
    3. Salva evento
    4. Envia alerta se necessário
    """
    
    try:
        with Session(sync_engine) as session:
            # Busca câmera
            camera = session.execute(
                select(Camera).where(Camera.ftp_username == username)
            ).scalar_one_or_none()
            
            if not camera:
                logger.error(f"Camera not found for FTP user: {username}")
                return
            
            # Atualiza last_seen
            camera.last_seen = func.now()
            session.commit()
            
            # Analisa imagem
            loop = asyncio.new_event_loop()
            asyncio.set_event_loop(loop)
            analysis = loop.run_until_complete(
                claude_vision.analyze_image(filepath)
            )
            loop.close()
            
            # Salva evento
            event = Event(
                camera_id=camera.id,
                image_path=filepath,
                alert_level=analysis.get("alert_level", "none"),
                summary=analysis.get("summary", ""),
                detections=analysis.get("detections", []),
                people_count=analysis.get("people_count", 0)
            )
            session.add(event)
            session.commit()
            
            logger.info(f"Event created: {event.id} - {event.alert_level}")
            
            # Envia alerta se medium ou high
            if event.alert_level in ["medium", "high"]:
                send_whatsapp_alert.delay(
                    user_id=camera.user_id,
                    event_id=event.id,
                    camera_name=camera.name,
                    summary=event.summary,
                    alert_level=event.alert_level,
                    image_path=filepath
                )
    
    except Exception as e:
        logger.exception(f"Error processing FTP upload: {e}")
        raise self.retry(exc=e, countdown=60)


@celery_app.task
def send_whatsapp_alert(
    user_id: str,
    event_id: str,
    camera_name: str,
    summary: str,
    alert_level: str,
    image_path: str
):
    """Envia alerta via WhatsApp."""
    
    try:
        with Session(sync_engine) as session:
            from app.models.user import User
            user = session.get(User, user_id)
            
            if not user:
                logger.error(f"User not found: {user_id}")
                return
            
            # Monta mensagem
            emoji = "🟡" if alert_level == "medium" else "🔴"
            message = f"""{emoji} *Alerta CameraIA*

📷 Câmera: {camera_name}
⚠️ Nível: {alert_level.upper()}

{summary}

_Responda com uma pergunta para saber mais._"""
            
            # Envia para gateway WhatsApp
            with httpx.Client() as client:
                response = client.post(
                    f"{settings.whatsapp_gateway_url}/send",
                    json={
                        "to": user.whatsapp_number,
                        "message": message,
                        "image_path": image_path
                    },
                    timeout=30
                )
                response.raise_for_status()
            
            # Marca como notificado
            from app.models.event import Event
            event = session.get(Event, event_id)
            if event:
                event.notified = True
                session.commit()
            
            logger.info(f"WhatsApp alert sent to {user.whatsapp_number}")
    
    except Exception as e:
        logger.exception(f"Error sending WhatsApp alert: {e}")


# Listener Redis para FTP uploads
def ftp_upload_listener():
    """Escuta uploads FTP e dispara processamento."""
    r = redis.from_url(settings.redis_url)
    pubsub = r.pubsub()
    pubsub.subscribe("ftp_uploads")
    
    logger.info("FTP upload listener started")
    
    for message in pubsub.listen():
        if message["type"] == "message":
            try:
                data = json.loads(message["data"])
                process_ftp_upload.delay(
                    username=data["username"],
                    filepath=data["filepath"]
                )
            except Exception as e:
                logger.exception(f"Error processing FTP message: {e}")
```

### Código: API Endpoints

```python
# app/api/cameras.py
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from app.database import get_db
from app.api.deps import get_current_user
from app.models.user import User
from app.models.camera import Camera
from app.schemas.camera import (
    CameraCreate, CameraResponse, CameraWithFtpResponse
)
from app.services.ftp_server import ftp_server
from app.config import settings

router = APIRouter(prefix="/cameras", tags=["cameras"])


@router.get("", response_model=list[CameraResponse])
async def list_cameras(
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    result = await db.execute(
        select(Camera).where(Camera.user_id == current_user.id)
    )
    return result.scalars().all()


@router.post("", response_model=CameraWithFtpResponse)
async def create_camera(
    camera_data: CameraCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    # Gera credenciais FTP
    import uuid
    camera_id = str(uuid.uuid4())
    ftp_username, ftp_password = Camera.generate_ftp_credentials(
        current_user.id, camera_id
    )
    
    camera = Camera(
        id=camera_id,
        user_id=current_user.id,
        name=camera_data.name,
        ip_address=camera_data.ip_address,
        onvif_port=camera_data.onvif_port,
        rtsp_url=camera_data.rtsp_url,
        ftp_username=ftp_username,
        ftp_password=ftp_password
    )
    
    db.add(camera)
    await db.commit()
    await db.refresh(camera)
    
    # Adiciona usuário ao FTP server
    ftp_server.add_user(ftp_username, ftp_password)
    
    return {
        "camera": camera,
        "ftp_credentials": {
            "server": settings.ftp_public_host,
            "port": settings.ftp_port,
            "username": ftp_username,
            "password": ftp_password,
            "path": "/"
        }
    }


@router.delete("/{camera_id}")
async def delete_camera(
    camera_id: str,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    result = await db.execute(
        select(Camera).where(
            Camera.id == camera_id,
            Camera.user_id == current_user.id
        )
    )
    camera = result.scalar_one_or_none()
    
    if not camera:
        raise HTTPException(status_code=404, detail="Camera not found")
    
    # Remove do FTP server
    ftp_server.remove_user(camera.ftp_username)
    
    await db.delete(camera)
    await db.commit()
    
    return {"status": "deleted"}
```

### Código: WhatsApp Gateway (Node.js)

```typescript
// whatsapp-gateway/src/index.ts
import makeWASocket, {
    DisconnectReason,
    useMultiFileAuthState,
    WASocket
} from '@whiskeysockets/baileys';
import express from 'express';
import { Boom } from '@hapi/boom';
import * as fs from 'fs';
import * as qrcode from 'qrcode-terminal';
import axios from 'axios';

const app = express();
app.use(express.json());

let sock: WASocket | null = null;

const BACKEND_URL = process.env.BACKEND_URL || 'http://localhost:8000';

async function connectWhatsApp() {
    const { state, saveCreds } = await useMultiFileAuthState('./auth');
    
    sock = makeWASocket({
        auth: state,
        printQRInTerminal: true
    });
    
    sock.ev.on('creds.update', saveCreds);
    
    sock.ev.on('connection.update', (update) => {
        const { connection, lastDisconnect, qr } = update;
        
        if (qr) {
            console.log('QR Code received, scan with WhatsApp:');
            qrcode.generate(qr, { small: true });
        }
        
        if (connection === 'close') {
            const shouldReconnect = (lastDisconnect?.error as Boom)?.output?.statusCode !== DisconnectReason.loggedOut;
            console.log('Connection closed, reconnecting:', shouldReconnect);
            if (shouldReconnect) {
                connectWhatsApp();
            }
        } else if (connection === 'open') {
            console.log('WhatsApp connected!');
        }
    });
    
    // Processa mensagens recebidas
    sock.ev.on('messages.upsert', async ({ messages }) => {
        for (const msg of messages) {
            if (!msg.key.fromMe && msg.message) {
                const from = msg.key.remoteJid!;
                const text = msg.message.conversation || 
                             msg.message.extendedTextMessage?.text || '';
                
                console.log(`Message from ${from}: ${text}`);
                
                // Envia para backend processar
                try {
                    const response = await axios.post(
                        `${BACKEND_URL}/api/whatsapp/incoming`,
                        { from, text },
                        { timeout: 30000 }
                    );
                    
                    const { reply, image_path } = response.data;
                    
                    if (image_path) {
                        await sock!.sendMessage(from, {
                            image: { url: image_path },
                            caption: reply
                        });
                    } else if (reply) {
                        await sock!.sendMessage(from, { text: reply });
                    }
                } catch (error) {
                    console.error('Error processing message:', error);
                    await sock!.sendMessage(from, {
                        text: 'Desculpe, ocorreu um erro. Tente novamente.'
                    });
                }
            }
        }
    });
}

// API endpoints
app.post('/send', async (req, res) => {
    try {
        const { to, message, image_path } = req.body;
        
        if (!sock) {
            return res.status(503).json({ error: 'WhatsApp not connected' });
        }
        
        const jid = to.includes('@') ? to : `${to}@s.whatsapp.net`;
        
        if (image_path && fs.existsSync(image_path)) {
            await sock.sendMessage(jid, {
                image: { url: image_path },
                caption: message
            });
        } else {
            await sock.sendMessage(jid, { text: message });
        }
        
        res.json({ success: true });
    } catch (error) {
        console.error('Error sending message:', error);
        res.status(500).json({ error: 'Failed to send message' });
    }
});

app.get('/status', (req, res) => {
    res.json({
        connected: sock !== null,
        // Add more status info
    });
});

app.get('/qr', async (req, res) => {
    // Return QR code as image if needed
    res.json({ message: 'Check terminal for QR code' });
});

// Start server
const PORT = process.env.PORT || 3001;
app.listen(PORT, () => {
    console.log(`WhatsApp gateway running on port ${PORT}`);
    connectWhatsApp();
});
```

---

## ✅ Checklist de Verificação

### App Android
- [ ] Discovery ONVIF encontra câmera na rede
- [ ] Preview RTSP mostra stream da câmera
- [ ] Registro de câmera retorna credenciais FTP
- [ ] Tela de instruções FTP é clara e copiável

### Servidor Backend
- [ ] FTP server aceita conexões com credenciais geradas
- [ ] Upload FTP dispara processamento Celery
- [ ] Claude CLI analisa imagem corretamente
- [ ] Evento é salvo no banco
- [ ] Alerta WhatsApp é enviado para alertas medium/high

### WhatsApp Gateway
- [ ] QR code é exibido para pareamento
- [ ] Mensagens recebidas são processadas
- [ ] Comandos (agora, status, ajuda) funcionam
- [ ] Perguntas livres são respondidas com contexto da última imagem

### Integração End-to-End
- [ ] Cliente se cadastra no app
- [ ] App descobre câmera e registra no servidor
- [ ] Cliente configura FTP na câmera
- [ ] Câmera envia imagem ao detectar movimento
- [ ] Servidor analisa e envia alerta WhatsApp
- [ ] Cliente responde e recebe análise detalhada

---

## 📚 Bibliotecas de Referência

### ONVIF
- **Android/Kotlin:** https://github.com/RootSoft/ONVIF-Java (521 stars, completo)
- **Android/Kotlin MPP:** https://github.com/sproctor/ONVIF-Camera-Kotlin
- **Python:** https://github.com/FalkTannhaeuser/python-onvif-zeep (fork Python 3)
- **Python (original):** https://github.com/quatanium/python-onvif
- **Go:** https://github.com/eyetowers/gonvif (CLI + library)

### RTSP
- **Android:** https://github.com/alexeyvasilyev/rtsp-client-android (low-latency)

### WhatsApp
- **Baileys:** https://github.com/WhiskeySockets/Baileys (Node.js, unofficial API)

---

## 🚀 Ordem de Implementação Sugerida

1. **Backend básico** - FastAPI + PostgreSQL + modelos
2. **FTP Server** - pyftpdlib com callbacks Redis
3. **Claude Vision** - wrapper CLI testado
4. **WhatsApp Gateway** - Baileys funcionando
5. **Workers Celery** - pipeline FTP → Claude → WhatsApp
6. **App Android: Auth** - login/cadastro
7. **App Android: Discovery** - ONVIF funcionando
8. **App Android: Camera Config** - preview RTSP
9. **App Android: FTP Instructions** - tela de credenciais
10. **Integração completa** - teste end-to-end
