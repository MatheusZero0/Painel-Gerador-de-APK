<!--
INSTRUÇÕES PARA A IA (leia antes de qualquer coisa)
Este README é a memória do projeto "Painel Gerador de APK" e cobre estes arquivos:
  1. painel_apk.py                  -> painel em Python/Tkinter: instala o ambiente e gera o APK
  2. INSTALAR_E_ABRIR_PAINEL.bat    -> script que prepara o PC pelo cmd e abre o painel
  3. template_android/              -> projeto Android (casca WebView) usado como molde
O usuário envia este arquivo junto com o(s) arquivo(s) que quer alterar.

REGRAS:
1. Trate o CÓDIGO enviado como a fonte da verdade; se o README divergir do código, avise o usuário e corrija o README.
2. Sempre que alterar qualquer um dos arquivos, entregue no FINAL da resposta um README ATUALIZADO e completo, com:
   - nova versão do componente alterado (e no cabeçalho do próprio arquivo de código)
   - nova entrada no topo do Changelog (o que mudou e por quê)
   - ajustes nas seções afetadas (abas do painel, marcadores do template, limites, solução de problemas)
   - atualização do "Mapa do código" se funções foram criadas, renomeadas ou removidas
3. Se mudar um marcador do template (__ALGO__), atualize o template E a função render_template do painel, e a tabela de marcadores.
4. Não apague entradas antigas do Changelog.
5. Mantenha este bloco de instruções intacto no topo.
6. Itens marcados com [PREENCHER] dependem de informação que só o usuário tem. Pergunte antes de inventar.
7. Identidade: autor = Matheus Henrique; marca = Looming Light Games (logo em assets/LoomingLight.png). Mantenha a logo no topo e a seção "Licença e autor". Não escreva "®" (a marca ainda não está registrada); use apenas o nome.
8. O projeto é de USO PESSOAL (não é um serviço na internet). O usuário quer explicações detalhadas passo a passo em cada entrega.
-->

<div align="center">

<img src="assets/LoomingLight.png" alt="Looming Light Games" width="220"/>

**Looming Light Games** · por Matheus Henrique

</div>

# Painel Gerador de APK

<div align="center">

![Painel](https://img.shields.io/badge/Painel-v1.0.0-ff9800?style=for-the-badge)
![Template](https://img.shields.io/badge/Template_Android-v1.0-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/JDK-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8.7-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Platform](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge&logo=windows)

</div>

Conversor **pessoal** de site/jogo web em **APK**, no estilo do web2apk, só que rodando no seu PC: você escolhe a pasta (por exemplo a pasta **`www`** que o RPG Maker MV gera ao exportar para Web), dá um nome e clica em **GERAR APK**. O `.bat` prepara tudo pelo cmd (Python, JDK, Android SDK e Gradle) na primeira vez.

---

## 📑 Sumário

1. [Visão geral: como as peças se conectam](#1--visão-geral-como-as-peças-se-conectam)
2. [Estrutura de pastas](#2--estrutura-de-pastas)
3. [Requisitos](#3--requisitos)
4. [Instalação passo a passo](#4--instalação-passo-a-passo)
5. [Primeiro uso (resumo rápido)](#5--primeiro-uso-resumo-rápido)
6. [O Painel, aba por aba](#6--o-painel-aba-por-aba)
7. [O que acontece quando você clica em GERAR APK](#7--o-que-acontece-quando-você-clica-em-gerar-apk)
8. [O Template Android](#8--o-template-android)
9. [Usando com o RPG Maker MV (e o seu jogo online)](#9--usando-com-o-rpg-maker-mv-e-o-seu-jogo-online)
10. [O `.bat` explicado](#10--o-bat-explicado)
11. [Instalando o APK no celular](#11--instalando-o-apk-no-celular)
12. [Segurança e a chave de assinatura](#12--segurança-e-a-chave-de-assinatura)
13. [Mapa do código](#13--mapa-do-código)
14. [Limitações conhecidas](#14--limitações-conhecidas)
15. [Solução de problemas](#15--solução-de-problemas)
16. [Subindo para o GitHub (`.gitignore`)](#16--subindo-para-o-github-gitignore)
17. [Próximas ideias](#17--próximas-ideias)
18. [Changelog](#18--changelog)
19. [Licença e autor](#19--licença-e-autor)

---

## 1. 🧩 Visão geral: como as peças se conectam

| Arquivo | Papel | Roda onde |
|---------|-------|-----------|
| `INSTALAR_E_ABRIR_PAINEL.bat` | **Preparador.** Confere/instala o Python, instala o Pillow, chama `painel_apk.py --setup` (que instala JDK, Android SDK e Gradle) e abre o painel | cmd do Windows |
| `painel_apk.py` | **Painel.** Janela com 3 abas (Gerar APK, Log, Ambiente). Também tem um modo cmd (`--setup`, `--check`) | Python/Tkinter |
| `template_android/` | **Molde.** Projeto Android mínimo: uma `WebView` em tela cheia que abre os arquivos do seu jogo/site embutidos no APK | Copiado e compilado pelo Gradle |

```
┌──────────────────────────────┐   1ª vez    ┌─────────────────────────────────────┐
│ INSTALAR_E_ABRIR_PAINEL.bat  │────────────►│ painel_apk.py --setup               │
│ (Python + Pillow)            │             │ baixa JDK 17, Android SDK, Gradle   │
└──────────────┬───────────────┘             │ → pasta "ferramentas"               │
               │ abre                        └─────────────────────────────────────┘
               ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│ PAINEL (painel_apk.py)                                                           │
│  pasta do jogo (www) ──► copia template_android ──► troca marcadores __XXX__     │
│                     ──► copia o jogo para assets/www ──► gera ícones (Pillow)    │
│                     ──► cria/usa chave em "chave" ──► gradle assembleRelease     │
│                     ──► copia o APK final para "apks"                            │
└──────────────────────────────────────────────────────────────────────────────────┘
```

**Em uma frase:** o `.bat` deixa o PC pronto, o painel monta um projeto Android com o seu jogo dentro, compila e te entrega o `.apk`.

**Por que não precisa do Android Studio:** o painel baixa só as ferramentas de linha de comando do Android e o Gradle, e compila pelo cmd.

---

## 2. 📁 Estrutura de pastas

```
Site2APK/                       ← mova para um caminho curto e sem espaços/acentos (ex.: C:\Site2APK)
├── INSTALAR_E_ABRIR_PAINEL.bat
├── painel_apk.py
├── README.md
├── assets/LoomingLight.png     ← logo (opcional, só para o README)
├── template_android/           ← molde do projeto Android (não apague)
│   ├── settings.gradle
│   ├── build.gradle
│   ├── gradle.properties
│   └── app/
│       ├── build.gradle
│       └── src/main/
│           ├── AndroidManifest.xml
│           ├── java/app/web2apk/shell/MainActivity.java
│           └── res/values/{strings.xml, styles.xml}  +  values-v28/styles.xml
│
│   ── criado automaticamente ──
├── ferramentas/                ← jdk/, android-sdk/, gradle/, gradle-home/ (cerca de 3 GB depois de compilar)
├── build/projeto/              ← projeto Android montado a cada geração
├── chave/painel.keystore       ← chave de assinatura (FAÇA BACKUP)
├── apks/                       ← APKs gerados
├── painel_apk_config.json      ← suas últimas configurações
├── painel_apk.log              ← histórico do log
└── painel_apk_erro.log         ← erros do próprio painel
```

---

## 3. ✅ Requisitos

| Item | Detalhe | Quem instala |
|------|---------|--------------|
| **Windows 10/11 (64 bits)** | O instalador de ambiente é só para Windows | — |
| **Python 3.10+ com tkinter** | O `.bat` tenta instalar pelo `winget` se não achar | `.bat` (ou você) |
| **Pillow** | Redimensiona o ícone | `.bat` |
| **JDK 17 (Temurin)** | Compila Java e assina o APK | painel (`--setup`) |
| **Android SDK** (plataforma 34, build-tools 34.0.0, platform-tools) | Compila o app Android | painel (`--setup`) |
| **Gradle 8.7** | Orquestra a compilação | painel (`--setup`) |
| **Internet** | Downloads (~600 MB na 1ª vez) + bibliotecas do Gradle na 1ª compilação | — |
| **Espaço em disco** | ~3 GB livres | — |

> Nada disso exige conta, nem permissão de administrador (as ferramentas ficam dentro da pasta `ferramentas`). Só a instalação do Python pelo winget pode pedir permissão.

---

## 4. 🔧 Instalação passo a passo

### Passo 1 — Copiar a pasta para um caminho curto
Coloque a pasta `Site2APK` em algo como `C:\Site2APK`. **Evite espaços e acentos** no caminho (o Gradle e o Android SDK costumam falhar com eles). O painel e o `.bat` avisam se detectarem isso.

### Passo 2 — Dar dois cliques em `INSTALAR_E_ABRIR_PAINEL.bat`
Ele roda 4 etapas (detalhes na [seção 10](#10--o-bat-explicado)):

1. Procura o Python (e tenta instalar via winget se não achar).
2. Confere o tkinter.
3. Instala o Pillow.
4. Roda `painel_apk.py --setup`, que baixa e instala **JDK 17, Android SDK e Gradle** na pasta `ferramentas`.

Na primeira vez leva alguns minutos (downloads). As próximas vezes pulam tudo que já está pronto e abrem o painel em segundos.

### Passo 3 — Painel abre sozinho
Se tudo deu certo, a janela **PAINEL GERADOR DE APK** abre. Na aba **Ambiente** os 4 itens devem estar com ✔ verde.

> Se o Python acabou de ser instalado pelo winget, o `.bat` pede para fechar e abrir de novo (o Windows só enxerga o novo `PATH` em uma janela nova).

---

## 5. 🚀 Primeiro uso (resumo rápido)

1. No RPG Maker MV: **Arquivo → Implantação → Web** (gera a pasta com o jogo; a que importa é a pasta `www`, com o `index.html`).
2. Abra o painel (`INSTALAR_E_ABRIR_PAINEL.bat`).
3. Aba **Gerar APK**: escolha a **Pasta do jogo** (a que tem o `index.html`), digite o **Nome do app**, confira o **ID do pacote**, escolha a **orientação** (jogos de RPG Maker normalmente são horizontais) e, se quiser, um **ícone PNG**.
4. Clique **GERAR APK**. Acompanhe na aba **Log**. A **primeira compilação demora vários minutos** (o Gradle baixa bibliotecas). As seguintes são bem mais rápidas.
5. Ao terminar, abre a pasta `apks` com o arquivo `NomeDoApp-v1.0.0-AAAAMMDD-HHMM.apk`. Mande para o celular e instale.

---

## 6. 🖥️ O Painel, aba por aba

### Aba **Gerar APK**

| Campo | Função |
|-------|--------|
| **Pasta do jogo/site** | Pasta com o `index.html`. Também aceita a pasta que **contém** uma subpasta `www` com o `index.html`. Serve para qualquer site estático, não só RPG Maker |
| **Nome do app** | Nome que aparece embaixo do ícone no celular |
| **ID do pacote** | Identificador único do app (ex.: `com.loominglight.meujogo`): minúsculas, números, `_` e pontos, começando por letra, com pelo menos 2 partes. **Se mudar o ID, o Android trata como outro app** (não atualiza o instalado) |
| **Versão / código** | `Versão` é o texto exibido (ex.: `1.0.0`). `Código` é um número inteiro que **precisa subir** a cada atualização. A caixa "aumentar o código a cada APK gerado" soma 1 sozinha depois de cada sucesso |
| **Orientação** | `Horizontal` (sensorLandscape), `Vertical` (sensorPortrait) ou `Automática` (fullSensor) |
| **Tela cheia** | Esconde barra de status e de navegação (modo imersivo) |
| **Ícone (PNG)** | Opcional. Recortado ao centro em quadrado e reduzido para 5 tamanhos. Vazio = ícone padrão (círculo azul com a inicial do nome) |
| **GERAR APK** | Inicia a geração. Durante o processo vira **CANCELAR** |
| **Abrir pasta dos APKs** | Abre `apks/` |

A barra de progresso é "em movimento" (o Gradle não informa porcentagem). O botão **GERAR APK** fica cinza se o ambiente estiver incompleto.

### Aba **Log**
Tudo que o painel e o Gradle escrevem, com cores: verde (`[OK]`, `BUILD SUCCESSFUL`), azul (`[..]` etapas), amarelo (`[AVISO]`), vermelho (`[ERRO]`, `error:`, `BUILD FAILED`), cinza (`> Task`, downloads). **Rolagem automática** e **Limpar** (não apaga `painel_apk.log`). Guarda as últimas 3000 linhas na tela.

### Aba **Ambiente**
Mostra ✔/✘ para JDK 17, Android SDK, Gradle e Pillow. O botão **INSTALAR / REPARAR AMBIENTE** roda a mesma instalação do `.bat` (pula o que já existe), útil se você apagou algo de `ferramentas`. **Abrir pasta ferramentas** abre a pasta.

### Modo cmd
```bash
python painel_apk.py --setup    # instala/repara JDK, SDK e Gradle (é o que o .bat usa)
python painel_apk.py --check    # mostra OK/FALTA de cada componente (código de saída 0 = tudo pronto)
```

### Fechar o painel
Se houver geração em andamento, pergunta antes e encerra o Gradle. Salva suas últimas configurações em `painel_apk_config.json`.

---

## 7. ⚙️ O que acontece quando você clica em GERAR APK

Função `build_apk`, passo a passo:

| # | Etapa | Detalhe |
|---|-------|---------|
| 1 | **Validação** | Ambiente completo? A pasta tem `index.html`? Nome preenchido? ID válido (`com.empresa.app`)? Versão e código válidos? |
| 2 | **Aviso do multiplayer** | Se achar o plugin `MultiplayerBeta` em `js/plugins.js` com `ServerURL` vazio, `auto` ou `localhost`, avisa no log (veja [seção 9](#9--usando-com-o-rpg-maker-mv-e-o-seu-jogo-online)) |
| 3 | **Montar o projeto** | Copia `template_android` para `build/projeto` e troca os marcadores `__XXX__` (tabela abaixo) |
| 4 | **Copiar o jogo** | Apaga `assets` antigos e copia a pasta do jogo para `app/src/main/assets/www` (ignora `.git`, `__MACOSX`, `Thumbs.db`, `.DS_Store`, `desktop.ini`, `*.bak`). Avisa sobre pastas começando por `_` ou `.` e sobre jogos acima de 1,5 GB |
| 5 | **Ícones** | Gera `mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher.png` (48, 72, 96, 144 e 192 px) com Pillow |
| 6 | **Chave** | Usa `chave/painel.keystore`; se não existir, cria com o `keytool` do JDK |
| 7 | **Compilar** | `gradle --no-daemon assembleRelease` com `JAVA_HOME`, `ANDROID_HOME`, `GRADLE_USER_HOME` apontando para `ferramentas`; a saída vai para o Log |
| 8 | **Entregar** | Copia `app-release.apk` para `apks/<nome>-v<versão>-<data-hora>.apk` |

### Marcadores do template

| Marcador | Substituído por | Onde aparece |
|----------|-----------------|--------------|
| `__APP_ID__` | ID do pacote | `app/build.gradle` (`applicationId`) |
| `__APP_NAME__` | Nome do app (com escape de XML/apóstrofo) | `res/values/strings.xml` |
| `__VERSION_NAME__` | Versão (texto) | `app/build.gradle` |
| `__VERSION_CODE__` | Código da versão (inteiro) | `app/build.gradle` |
| `__ORIENTATION__` | `sensorLandscape` / `sensorPortrait` / `fullSensor` | `AndroidManifest.xml` |
| `__IMMERSIVE__` | `true` / `false` | `MainActivity.java` |

Só são processados arquivos `.gradle`, `.xml`, `.java` e `.properties` do template.

---

## 8. 📱 O Template Android

O app é uma única tela (`MainActivity`) com uma `WebView`:

- **Como o jogo é carregado:** pelo `WebViewAssetLoader` (biblioteca `androidx.webkit`), que serve os arquivos embutidos em `https://appassets.androidplatform.net/assets/www/index.html`. Isso faz o `XMLHttpRequest`/`fetch` do RPG Maker MV (carregar mapas, imagens, `.json`) funcionar sem liberar o antigo acesso a `file://`.
- **Tela cheia:** modo imersivo (se marcado), tela sempre ligada e suporte a "notch" (`shortEdges`).
- **Áudio:** `setMediaPlaybackRequiresUserGesture(false)` para a música poder tocar sem toque prévio. `onPause/onResume` pausam e retomam a WebView ao sair/voltar para o app.
- **Botão voltar do Android:** dispara a tecla **Esc** dentro do jogo (cancelar/abrir menu), em vez de fechar o app.
- **Rede:** permissões `INTERNET` e `ACCESS_NETWORK_STATE`; tráfego `http` liberado e conteúdo misto permitido (para falar com um servidor `http://` ou `https://`).
- **Salvamentos:** o MV na web guarda saves em `localStorage`, que a WebView mantém (`DOM storage` ligado). **Desinstalar o app apaga os saves locais.**
- **Configurações fixas:** `minSdk 24` (Android 7.0+), `targetSdk/compileSdk 34`, AGP 8.3.2, Java 17, `allowBackup=false`, sem minificação.
- **Arquivos de mídia** (`ogg`, `m4a`, `png`, `webm`...) são guardados sem compressão extra no APK (`noCompress`).

---

## 9. 🎮 Usando com o RPG Maker MV (e o seu jogo online)

**Jogo offline (single-player):** exporte para Web, aponte o painel para a pasta `www` e gere. Pronto.

**Jogo online (plugin `MultiplayerBeta`):** dentro do APK o jogo é aberto em `https://appassets.androidplatform.net/...`, **não** no endereço do seu servidor. Por isso o `ServerURL` **`auto` (ou `localhost`) não funciona no APK**. Faça assim:

1. Tenha um endereço **fixo** do servidor (ex.: o Tailscale Funnel do seu Painel do Servidor: `https://seu-pc.xxxx.ts.net`).
2. No RPG Maker, no plugin `MultiplayerBeta`, preencha **URL do servidor** com esse endereço e **exporte para Web de novo**.
   - *Alternativa:* gere o pacote de celular pelo **Painel do Servidor** (aba Celular), que já grava o endereço em `js/plugins.js`, e use a pasta extraída (`RPG-Online`, com o `index.html`) como "Pasta do jogo" aqui.
3. Gere o APK. O painel mostra no Log o `ServerURL` que encontrou e avisa se ele não servir.
4. O PC com o servidor precisa estar ligado e o endereço no ar enquanto alguém joga.

> O aviso de "versão nova do jogo" do plugin só funciona se o `BuildStamp` estiver preenchido (o Painel do Servidor faz isso ao gerar o pacote). Com a exportação normal do RPG Maker ele fica vazio e o aviso nunca aparece.

---

## 10. 🧱 O `.bat` explicado

`INSTALAR_E_ABRIR_PAINEL.bat` (mensagens em ASCII de propósito, para não quebrar no cmd):

| Etapa | O que faz | Se falhar |
|-------|-----------|-----------|
| Antes | Confere se `painel_apk.py` e `template_android\settings.gradle` existem; avisa se o caminho tem espaços | Coloque os arquivos juntos na mesma pasta |
| 1/4 | Procura `python`; se não, `py -3`; se não, tenta `winget install Python.Python.3.12` (e pede para reabrir o `.bat`) | Instale o Python em python.org marcando "Add Python to PATH" e "tcl/tk and IDLE" |
| 2/4 | `python -c "import tkinter"` | Reinstale o Python com "tcl/tk and IDLE" |
| 3/4 | `python -m pip install pillow` | Confira a internet |
| 4/4 | `python painel_apk.py --setup` (JDK, SDK, Gradle) | Leia as mensagens; rode o `.bat` de novo (ele continua de onde parou) |
| Final | Abre o painel com `pythonw` (sem janela preta). Erros do painel vão para `painel_apk_erro.log` | Rode `python painel_apk.py` no cmd para ver o erro |

---

## 11. 📲 Instalando o APK no celular

1. Copie o `.apk` para o celular (cabo, Drive, WhatsApp...).
2. Abra o arquivo no celular. O Android pede para permitir **"Instalar apps desconhecidos"** para o app que você usou para abrir (Arquivos/Chrome): permita.
3. Instale e abra.
4. **Para atualizar** o app depois: gere um APK com o **mesmo ID do pacote**, **a mesma chave** (`chave/painel.keystore`) e **código de versão maior**. Instale por cima (os saves locais são mantidos).

Se o Play Protect avisar que o app não foi verificado, é normal para APKs próprios: escolha "Instalar mesmo assim".

---

## 12. 🔒 Segurança e a chave de assinatura

- A chave `chave/painel.keystore` é criada na primeira geração. A senha é fixa no código (`KS_PASS`) por ser **uso pessoal**; o arquivo não deve ir para a internet.
- ⚠️ **Faça backup da pasta `chave`.** Sem a mesma chave, o Android **não deixa atualizar** um app já instalado (precisa desinstalar, perdendo os saves locais).
- O APK contém **o jogo inteiro sem proteção**: quem receber o `.apk` consegue extrair os arquivos. Não distribua se não quiser isso.
- O painel só baixa ferramentas de endereços oficiais: Adoptium (JDK), `dl.google.com` (Android), `services.gradle.org` (Gradle).
- O app permite tráfego `http` sem criptografia (necessário só se o seu servidor for `http`). Prefira `https`.

---

## 13. 🗺️ Mapa do código

### `painel_apk.py`

| Bloco | Funções / classes principais |
|-------|------------------------------|
| Constantes e caminhos | `APP_DIR`, `TOOLS_DIR`, `JDK_DIR`, `SDK_DIR`, `GRADLE_DIR`, `KEY_DIR`, `APK_DIR`, `WORK_DIR`, `JDK_URL`, `CMDLINE_URL`, `GRADLE_URL`, `SDK_PACKAGES`, `KS_ALIAS`, `KS_PASS`, `ORIENTATIONS`, `DEFAULT_CONFIG` |
| Configuração / erros | `load_config`, `save_config`, `log_error`, `SetupError`, `BuildError` |
| Ambiente | `jdk_ok`, `sdk_ok`, `gradle_ok`, `pillow_ok`, `sdkmanager_path`, `env_status`, `env_ready`, `env_vars`, `path_warning` |
| Execução de comandos | `bat_cmd` (monta o comando de um `.bat` com aspas), `run_stream` (roda e manda a saída ao log) |
| Instalador | `download`, `extract_flat`, `setup_environment` |
| Geração do APK | `resolve_www`, `slugify`, `xml_escape`, `check_multiplayer`, `copy_game`, `make_icons`, `render_template`, `ensure_keystore`, `build_apk` |
| Modo cmd | `cli_main` (`--setup`, `--check`) |
| Interface | `App`: `build_ui`, `build_gen`, `build_log`, `build_env`, `generate`, `run_setup`, `cancel`, `kill_proc`, `refresh_env`, `refresh_buttons`, `add_log`, `poll` |

### `template_android/`

| Arquivo | Conteúdo |
|---------|----------|
| `settings.gradle`, `build.gradle`, `gradle.properties` | Repositórios, plugin Android 8.3.2, AndroidX ligado, memória do Gradle |
| `app/build.gradle` | `applicationId`, versões, assinatura por propriedades (`ksPath`, `ksPass`, `ksAlias`), `noCompress`, dependência `androidx.webkit` |
| `AndroidManifest.xml` | Permissões, tema, orientação, `configChanges` (evita recriar a tela ao girar) |
| `MainActivity.java` | WebView, `WebViewAssetLoader`, modo imersivo, botão voltar = Esc, pausa/retoma |
| `res/values*/` | Nome do app e tema escuro |

---

## 14. ⚠️ Limitações conhecidas

- **v1.0.0 ainda não foi testada em um PC real.** Os links de download e os comandos foram escritos de acordo com a documentação, mas o primeiro uso é o teste de verdade: se algo falhar, copie o Log e envie para ajustar.
- Só **Windows 64 bits**.
- Links de download podem mudar com o tempo (principalmente o `commandlinetools-win-XXXX`). Ficam no topo do `painel_apk.py` (`JDK_URL`, `CMDLINE_URL`, `GRADLE_URL`).
- A primeira compilação exige internet (o Gradle baixa o plugin Android e o `androidx.webkit`).
- O APK sai **assinado só com a chave local** (não serve para publicar na Play Store, que exige AAB e outras regras).
- Vídeos (`.webm`/`.mp4`) dentro do jogo são servidos pelo `AssetsPathHandler` sem suporte a pedaços (Range); vídeos pequenos funcionam, grandes podem engasgar.
- O Android **ignora pastas que começam com `_` ou `.`** dentro dos assets (o painel avisa).
- Não há teclado/controle na tela: o jogo usa o toque como o navegador do celular. Se precisar de D-pad, use o do plugin (`MultiplayerBeta` v1.3 tem).
- Só uma orientação por APK, sem tela de erro de rede personalizada.
- Não gera iOS.

---

## 15. 🛠️ Solução de problemas

**"Python não encontrado" e o `.bat` pede para reabrir**
Normal depois que o winget instala o Python. Feche e abra o `.bat` de novo.

**"tkinter não encontrado"**
Reinstale o Python marcando **"tcl/tk and IDLE"**.

**Falha ao baixar JDK/SDK/Gradle ("Falha ao baixar ...")**
Internet instável, antivírus/proxy bloqueando, ou o link mudou. Rode o `.bat` de novo (ele retoma pelo que falta). Se o link mudou, atualize a constante correspondente no topo do `painel_apk.py`.

**O sdkmanager não instala os pacotes**
Veja o Log. Confirme que o caminho do painel **não tem espaços nem acentos** e que o Java está em `ferramentas\jdk`. Apague a pasta `ferramentas\android-sdk` e use **INSTALAR / REPARAR**.

**Aviso "A pasta do painel tem espaços ou acentos"**
Mova a pasta para `C:\Site2APK` e abra o `.bat` de novo (o ambiente será baixado de novo lá, ou mova também a pasta `ferramentas`).

**O botão GERAR APK está cinza**
Ambiente incompleto (aba **Ambiente**) ou há uma tarefa em andamento.

**"Escolha a pasta do site/jogo..."**
A pasta precisa ter `index.html` (ou uma subpasta `www` com ele). No MV: exporte em **Arquivo → Implantação → Web**.

**"ID do pacote inválido"**
Use `com.loominglight.meujogo`: só minúsculas, números e `_`, partes separadas por ponto, cada parte começando com letra.

**"O Gradle falhou"**
Role o Log até as linhas vermelhas. Causas comuns: sem internet na primeira compilação, pouco espaço em disco, caminho com espaços, falta de memória (feche programas pesados). Apagar `build\projeto` e gerar de novo resolve cache corrompido.

**A compilação parece travada**
A primeira vez demora (baixa muita coisa). Confira se o Log ainda anda; se ficar mais de 20 minutos parado, clique **CANCELAR** e tente de novo.

**O app instala, mas abre tela preta**
Confirme que o `index.html` está na raiz da pasta escolhida e abre no navegador do PC. Veja se o jogo não usa arquivos em pastas começando com `_`.

**O app abre, mas o jogo online não conecta**
`ServerURL` está `auto`/`localhost` (veja [seção 9](#9--usando-com-o-rpg-maker-mv-e-o-seu-jogo-online)), o servidor está desligado ou o endereço fixo não está no ar.

**"App não instalado" ao atualizar**
A chave ou o ID do pacote são diferentes do app instalado, ou o código da versão não é maior. Desinstale o antigo (perde os saves locais) ou gere com a mesma chave/ID.

**Botão voltar do celular não fecha o app**
É de propósito: ele manda Esc para o jogo. Feche pelo botão de apps recentes.

---

## 16. 📤 Subindo para o GitHub (`.gitignore`)

```gitignore
# Ambiente baixado e builds
ferramentas/
build/
apks/

# Chave de assinatura (NUNCA publique)
chave/
*.keystore
*.jks

# Configuração pessoal e logs do painel
painel_apk_config.json
painel_apk.log
painel_apk_erro.log

# Python
__pycache__/
*.spec
dist/
```

---

## 17. 💡 Próximas ideias

- `GERAR_EXE_PAINEL.bat` para transformar o painel em `.exe` (igual ao do Painel do Servidor).
- Campo de **URL** (modo "site vivo": a WebView abre um endereço em vez de arquivos embutidos).
- Botão **D-pad na tela** no template (para jogos sem plugin de controle).
- Instalar o APK direto no celular por USB (`adb` do platform-tools já vem instalado).
- Tela "sem internet" personalizada e ícone adaptativo.

---

## 18. 📋 Changelog

### Painel — v1.0.0 · Template Android — v1.0 · `.bat` — v1.0
- Primeira versão: painel com abas **Gerar APK**, **Log** e **Ambiente**; modo cmd `--setup`/`--check`.
- Instalação automática de **JDK 17**, **Android SDK 34** e **Gradle 8.7** na pasta `ferramentas`, sem administrador.
- Geração do APK com casca WebView (`WebViewAssetLoader`), ícone gerado com Pillow, chave de assinatura automática, botão voltar = Esc, tela cheia opcional, orientação escolhível.
- Aviso sobre `ServerURL` do plugin `MultiplayerBeta` que não funciona dentro do APK.
- `.bat` que confere/instala Python, Pillow e prepara o ambiente antes de abrir o painel.
- Por quê: ter um conversor próprio, sem depender do web2apk, no mesmo estilo dos outros painéis do projeto.
- Pendente: testar em um PC real.

> [PREENCHER — histórico de versões anteriores, se houver]

---

## 19. 📄 Licença e autor

<div align="center">

<img src="assets/LoomingLight.png" alt="Looming Light Games" width="160"/>

</div>

**Autor:** Matheus Henrique
**Desenvolvedora:** Looming Light Games

**© 2026 Matheus Henrique — Looming Light Games. Todos os direitos reservados.**

Projeto de **uso pessoal**. Enquanto nenhuma licença de uso for publicada, **não é permitido copiar, modificar, redistribuir nem usar comercialmente** o código, a documentação, o nome "Looming Light Games" ou o logotipo sem autorização por escrito do autor.

**Contato:** [PREENCHER — e-mail ou perfil para contato (opcional)]

<div align="center">

⚡ **Looming Light Games** — *feito do zero, com paixão por jogos*

</div>
