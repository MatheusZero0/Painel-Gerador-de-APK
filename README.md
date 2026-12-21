<!--
INSTRUÇÕES PARA A IA (leia antes de qualquer coisa)
Este README é a memória do projeto "Painel Gerador de APK" e cobre estes arquivos:
  1. painel_apk.py                  -> painel em Python/Tkinter: instala o ambiente e gera o APK
  2. INSTALAR_E_ABRIR_PAINEL.bat    -> script que prepara o PC pelo cmd e abre o painel
  3. GERAR_EXE_PAINEL.bat           -> script que gera o PainelGeradorAPK.exe (executável do painel)
  4. template_android/              -> projeto Android (casca WebView) usado como molde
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
9. VERSIONAMENTO X.Y.Z (seção 19): 1ª casa = melhorias SIGNIFICATIVAS, 2ª = MEDIANAS, 3ª = RAZOÁVEIS. Antes de numerar uma entrega, MEÇA o peso da melhoria com a régua da seção 19 e escreva no Changelog por que ela recebeu aquele peso. Subir uma casa zera as da direita. A versão do projeto também vai no badge do topo e na constante VERSION do painel_apk.py.
-->

<div align="center">

<img src="assets/LoomingLight.png" alt="Looming Light Games" width="220"/>

**Looming Light Games** · por Matheus Henrique

</div>

# Painel Gerador de APK

<div align="center">

![Versão](https://img.shields.io/badge/Projeto-v1.1.0-ff9800?style=for-the-badge)
![Template](https://img.shields.io/badge/Template_Android-v1.0-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/JDK-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8.7-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Platform](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge&logo=windows)

</div>

Conversor **pessoal** de site/jogo web em **APK**, no estilo do web2apk, só que rodando no seu PC: você escolhe a pasta (por exemplo a pasta **`www`** que o RPG Maker MV gera ao exportar para Web), dá um nome e clica em **GERAR APK**. O `.bat` prepara tudo pelo cmd (Python, JDK, Android SDK e Gradle) na primeira vez, e o `GERAR_EXE_PAINEL.bat` cria o **`PainelGeradorAPK.exe`** para abrir o painel com dois cliques depois.

**Versão atual do projeto: 1.1.0** (veja a régua de versões na [seção 19](#19--versionamento-regua-de-peso)).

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
10. [O `INSTALAR_E_ABRIR_PAINEL.bat` explicado](#10--o-instalar_e_abrir_painelbat-explicado)
11. [O executável do painel (`GERAR_EXE_PAINEL.bat`)](#11--o-executável-do-painel-gerar_exe_painelbat)
12. [Instalando o APK no celular](#12--instalando-o-apk-no-celular)
13. [Segurança e a chave de assinatura](#13--segurança-e-a-chave-de-assinatura)
14. [Mapa do código](#14--mapa-do-código)
15. [Limitações conhecidas](#15--limitações-conhecidas)
16. [Solução de problemas](#16--solução-de-problemas)
17. [Subindo para o GitHub (`.gitignore`)](#17--subindo-para-o-github-gitignore)
18. [Próximas ideias (roteiro de versões)](#18--próximas-ideias-roteiro-de-versões)
19. [Versionamento: régua de peso](#19--versionamento-régua-de-peso)
20. [Changelog](#20--changelog)
21. [Licença e autor](#21--licença-e-autor)

---

## 1. 🧩 Visão geral: como as peças se conectam

| Arquivo | Papel | Roda onde |
|---------|-------|-----------|
| `INSTALAR_E_ABRIR_PAINEL.bat` | **Preparador.** Confere/instala o Python, instala o Pillow, chama `painel_apk.py --setup` (que instala JDK, Android SDK e Gradle) e abre o painel | cmd do Windows |
| `painel_apk.py` | **Painel.** Janela com 3 abas (Gerar APK, Log, Ambiente). Também tem um modo cmd (`--setup`, `--check`, `--make-icon`) | Python/Tkinter |
| `GERAR_EXE_PAINEL.bat` | **Gerador do executável.** Instala o PyInstaller e cria o `PainelGeradorAPK.exe` ao lado do painel (opcionalmente cria atalho na Área de Trabalho) | cmd do Windows |
| `PainelGeradorAPK.exe` | **O painel em forma de programa.** Abre com dois cliques, sem precisar do `.bat` nem do Python | Windows |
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
├── GERAR_EXE_PAINEL.bat
├── painel_apk.py
├── PainelGeradorAPK.exe        ← criado pelo GERAR_EXE_PAINEL.bat (é ele que você abre no dia a dia)
├── icone.ico                   ← criado automaticamente (ou coloque o seu); vira o ícone do .exe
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

### Passo 4 — Criar o executável (uma vez só) *(novo na 1.1.0)*
Com o ambiente já preparado, dê dois cliques em **`GERAR_EXE_PAINEL.bat`**. Em 1 a 3 minutos aparece o **`PainelGeradorAPK.exe`** na mesma pasta (e, se você aceitar, um atalho na Área de Trabalho). Daí em diante é só abrir o `.exe`. Detalhes na [seção 11](#11--o-executável-do-painel-gerar_exe_painelbat).

---

## 5. 🚀 Primeiro uso (resumo rápido)

1. No RPG Maker MV: **Arquivo → Implantação → Web** (gera a pasta com o jogo; a que importa é a pasta `www`, com o `index.html`).
2. Abra o painel: **`PainelGeradorAPK.exe`** (depois de gerado, seção 11) ou, na primeira vez, `INSTALAR_E_ABRIR_PAINEL.bat`.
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
python painel_apk.py --make-icon  # cria o icone.ico do painel se ainda não existir (usado pelo GERAR_EXE_PAINEL.bat)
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

## 10. 🧱 O `INSTALAR_E_ABRIR_PAINEL.bat` explicado

Use na **primeira vez** (ou para reparar o ambiente). Depois que existir o `PainelGeradorAPK.exe`, ele não é mais necessário no dia a dia. Mensagens em ASCII de propósito, para não quebrar no cmd):

| Etapa | O que faz | Se falhar |
|-------|-----------|-----------|
| Antes | Confere se `painel_apk.py` e `template_android\settings.gradle` existem; avisa se o caminho tem espaços | Coloque os arquivos juntos na mesma pasta |
| 1/4 | Procura `python`; se não, `py -3`; se não, tenta `winget install Python.Python.3.12` (e pede para reabrir o `.bat`) | Instale o Python em python.org marcando "Add Python to PATH" e "tcl/tk and IDLE" |
| 2/4 | `python -c "import tkinter"` | Reinstale o Python com "tcl/tk and IDLE" |
| 3/4 | `python -m pip install pillow` | Confira a internet |
| 4/4 | `python painel_apk.py --setup` (JDK, SDK, Gradle) | Leia as mensagens; rode o `.bat` de novo (ele continua de onde parou) |
| Final | Abre o painel com `pythonw` (sem janela preta). Erros do painel vão para `painel_apk_erro.log`. Se o `.exe` ainda não existe, mostra a dica de rodar o `GERAR_EXE_PAINEL.bat` | Rode `python painel_apk.py` no cmd para ver o erro |

---

## 11. 🚀 O executável do painel (`GERAR_EXE_PAINEL.bat`)

*(novo na 1.1.0)* Resolve o problema de "como abro o painel de novo?": cria o **`PainelGeradorAPK.exe`**, um programa único que abre o painel com dois cliques, sem janela preta e sem precisar do Python instalado para abrir.

### Como gerar
1. Rode antes o `INSTALAR_E_ABRIR_PAINEL.bat` pelo menos uma vez (precisa do Python e do ambiente).
2. Dê dois cliques em **`GERAR_EXE_PAINEL.bat`**. Etapas:

| Etapa | O que faz | Se falhar |
|-------|-----------|-----------|
| 1/5 | Procura o Python | Rode o `INSTALAR_E_ABRIR_PAINEL.bat` primeiro |
| 2/5 | Confere o tkinter | Reinstale o Python com "tcl/tk and IDLE" |
| 3/5 | Instala **PyInstaller** e **Pillow** (`pip`) | Confira a internet |
| 4/5 | Cria o `icone.ico` (`painel_apk.py --make-icon`) se ele não existir. Para usar um ícone seu, coloque um `icone.ico` na pasta antes | Sem ícone, o `.exe` sai com o ícone padrão (o resto funciona) |
| 5/5 | Fecha um painel aberto, gera o `.exe` com `--onefile --noconsole` e copia para a pasta do projeto | Veja o erro rolando a tela para cima |

3. No fim, o `.bat` pergunta se quer **criar um atalho na Área de Trabalho** e se quer **abrir o painel agora**.

### Como o `.exe` se comporta
- **Pasta de trabalho = pasta do `.exe`.** Ele guarda e procura `ferramentas`, `chave`, `apks`, `build`, `painel_apk_config.json` e os logs ao lado dele. **Por isso o `.exe` precisa ficar na pasta do projeto** (onde já está a pasta `ferramentas`); se mover só o `.exe` para outro lugar, ele começa do zero (e vai pedir para instalar o ambiente de novo na aba Ambiente). Para ter acesso de qualquer lugar, use o **atalho**.
- **Template:** se existir `template_android` ao lado do `.exe`, ele usa essa pasta (dá para editar sem refazer o `.exe`); se não existir, usa a cópia embutida dentro do `.exe`.
- **Sem Python:** o `.exe` leva o Python, o tkinter e o Pillow dentro dele. A aba **Ambiente → INSTALAR / REPARAR** instala o JDK, SDK e Gradle sem precisar do `.bat`.
- **Atualizou o `painel_apk.py`?** O `.exe` **não** se atualiza sozinho: rode o `GERAR_EXE_PAINEL.bat` de novo.
- **Primeira abertura mais lenta:** o formato "um arquivo só" (`--onefile`) se descompacta em uma pasta temporária ao abrir (alguns segundos).
- **Antivírus:** executáveis feitos com PyInstaller às vezes recebem alerta falso do Windows Defender/antivírus. Como é você quem gera, pode liberar a pasta do projeto.
- Arquivos temporários do PyInstaller ficam em `_pyi_build` e `_pyi_dist` durante a geração e são apagados no fim.

---

## 12. 📲 Instalando o APK no celular

1. Copie o `.apk` para o celular (cabo, Drive, WhatsApp...).
2. Abra o arquivo no celular. O Android pede para permitir **"Instalar apps desconhecidos"** para o app que você usou para abrir (Arquivos/Chrome): permita.
3. Instale e abra.
4. **Para atualizar** o app depois: gere um APK com o **mesmo ID do pacote**, **a mesma chave** (`chave/painel.keystore`) e **código de versão maior**. Instale por cima (os saves locais são mantidos).

Se o Play Protect avisar que o app não foi verificado, é normal para APKs próprios: escolha "Instalar mesmo assim".

---

## 13. 🔒 Segurança e a chave de assinatura

- A chave `chave/painel.keystore` é criada na primeira geração. A senha é fixa no código (`KS_PASS`) por ser **uso pessoal**; o arquivo não deve ir para a internet.
- ⚠️ **Faça backup da pasta `chave`.** Sem a mesma chave, o Android **não deixa atualizar** um app já instalado (precisa desinstalar, perdendo os saves locais).
- O APK contém **o jogo inteiro sem proteção**: quem receber o `.apk` consegue extrair os arquivos. Não distribua se não quiser isso.
- O painel só baixa ferramentas de endereços oficiais: Adoptium (JDK), `dl.google.com` (Android), `services.gradle.org` (Gradle).
- O app permite tráfego `http` sem criptografia (necessário só se o seu servidor for `http`). Prefira `https`.

---

## 14. 🗺️ Mapa do código

### `GERAR_EXE_PAINEL.bat`

| Bloco | O que faz |
|-------|-----------|
| 1/5 a 3/5 | Python, tkinter, `pip install pyinstaller pillow` |
| 4/5 | `painel_apk.py --make-icon` → `icone.ico`; monta `ICON_ARGS` (`--icon` + `--add-data`) se o ícone existe |
| 5/5 | `taskkill` do painel aberto → `python -m PyInstaller --onefile --noconsole --name PainelGeradorAPK` com `--workpath/--distpath/--specpath` em `_pyi_*` (para **não apagar** a pasta `build\projeto` do painel) e `--add-data` do `template_android` → copia para a raiz → atalho opcional (PowerShell) → abre opcional |

### `painel_apk.py`

| Bloco | Funções / classes principais |
|-------|------------------------------|
| Constantes e caminhos | `APP_DIR`, `TOOLS_DIR`, `JDK_DIR`, `SDK_DIR`, `GRADLE_DIR`, `KEY_DIR`, `APK_DIR`, `WORK_DIR`, `JDK_URL`, `CMDLINE_URL`, `GRADLE_URL`, `SDK_PACKAGES`, `KS_ALIAS`, `KS_PASS`, `ORIENTATIONS`, `DEFAULT_CONFIG` |
| Configuração / erros | `load_config`, `save_config`, `log_error`, `SetupError`, `BuildError` |
| Ambiente | `jdk_ok`, `sdk_ok`, `gradle_ok`, `pillow_ok`, `sdkmanager_path`, `env_status`, `env_ready`, `env_vars`, `path_warning` |
| Execução de comandos | `bat_cmd` (monta o comando de um `.bat` com aspas), `run_stream` (roda e manda a saída ao log) |
| Instalador | `download`, `extract_flat`, `setup_environment` |
| Geração do APK | `resolve_www`, `slugify`, `xml_escape`, `check_multiplayer`, `copy_game`, `default_icon_image`, `make_default_ico` *(1.1.0)*, `make_icons`, `render_template`, `ensure_keystore`, `build_apk` |
| Modo cmd | `cli_main` (`--setup`, `--check`, `--make-icon`) |
| Executável *(1.1.0)* | `TEMPLATE_DIR` (usa `template_android` ao lado do `.exe`; senão a cópia embutida), `resource()` (`_MEIPASS`), `APP_DIR` (pasta do `.exe` quando "frozen"), ícone da janela (`iconbitmap`) e da barra de tarefas (`SetCurrentProcessExplicitAppUserModelID`) |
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

## 15. ⚠️ Limitações conhecidas

- A **1.0.0 foi testada e funcionou** em PC real (instalação do ambiente, geração e instalação do APK). A **1.1.0 (executável) ainda precisa ser confirmada em PC real.**
- O `PainelGeradorAPK.exe` **não se atualiza sozinho**: depois de mexer no `painel_apk.py`, gere o `.exe` de novo.
- O `.exe` precisa ficar **na pasta do projeto** (ele usa as pastas ao lado dele); para abrir de outro lugar use o atalho.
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

## 16. 🛠️ Solução de problemas

### Executável (1.1.0)

**Não achei o arquivo para abrir o painel de novo**
Rode o `GERAR_EXE_PAINEL.bat` e use o `PainelGeradorAPK.exe` (ou o atalho da Área de Trabalho). Se não quiser gerar o `.exe`, o `INSTALAR_E_ABRIR_PAINEL.bat` também abre o painel sempre.

**"Nao consegui substituir o PainelGeradorAPK.exe"**
O painel está aberto. Feche e rode o `GERAR_EXE_PAINEL.bat` de novo.

**"O PyInstaller falhou"**
Leia o erro acima da mensagem. Causas comuns: antivírus apagando o arquivo gerado (libere a pasta do projeto), pouco espaço em disco, ou Python muito novo sem suporte do PyInstaller (atualize com `python -m pip install --upgrade pyinstaller`).

**O antivírus/Windows Defender bloqueou ou apagou o `.exe`**
É um alerta falso comum em programas feitos com PyInstaller. Libere a pasta do projeto no antivírus e gere de novo.

**O `.exe` abre, mas a aba Ambiente mostra tudo com ✘**
Você abriu um `.exe` que não está na pasta do projeto (ele procura `ferramentas` ao lado dele). Mova o `.exe` para a pasta onde está a pasta `ferramentas`, ou clique em **INSTALAR / REPARAR AMBIENTE** para instalar tudo ao lado dele.

**O `.exe` demora alguns segundos para abrir**
Normal no formato "um arquivo só": ele se descompacta antes de abrir.

**Mudei o painel e o `.exe` continua igual**
O `.exe` é uma cópia. Rode o `GERAR_EXE_PAINEL.bat` de novo.

**O `.exe` não abre e nenhuma janela aparece**
Veja o arquivo `painel_apk_erro.log` ao lado do `.exe`.

### Geral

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

## 17. 📤 Subindo para o GitHub (`.gitignore`)

```gitignore
# Ambiente baixado e builds
ferramentas/
build/
apks/

# Executável gerado e temporários do PyInstaller
PainelGeradorAPK.exe
_pyi_build/
_pyi_dist/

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

## 18. 💡 Próximas ideias (roteiro de versões)

Cada ideia já vem com o peso medido pela [régua da seção 19](#19--versionamento-régua-de-peso) e a versão prevista.

| Ordem | Ideia | Peso | Versão prevista | Por quê |
|:-----:|-------|:----:|:---------------:|---------|
| ✅ | Executável do painel (`GERAR_EXE_PAINEL.bat`) | Mediana | **1.1.0** | Funcionalidade nova completa no fluxo de uso; não muda o APK gerado |
| 2 | **Controle na tela (D-pad flutuante)** no template: botão-balão que abre/fecha um D-pad à esquerda (andar), confirmar e cancelar à direita e um botão **Start/Menu** no meio; o toque no mapa só move o personagem quando o D-pad está fechado | Mediana | **1.2.0** | Funcionalidade nova e visível dentro do APK; mexe no template e no painel (opção liga/desliga), mas não muda a base |
| 3 | Modo "site vivo" (a WebView abre uma URL em vez de arquivos embutidos) | Mediana | 1.3.0 | Novo modo de geração |
| 4 | Instalar o APK direto no celular por USB (`adb`) | Mediana | 1.4.0 | Nova função no painel |
| 5 | Tela "sem internet" personalizada e ícone adaptativo | Razoável | 1.x.1 | Acabamento |
| — | Mudança que quebre o que existe (ex.: novo formato de projeto, AAB para Play Store) | Significativa | 2.0.0 | Muda a base / compatibilidade |

> A ordem e as versões previstas podem mudar: o número final é decidido no fim de cada entrega, pelo que de fato foi alterado.

---

## 19. ⚖️ Versionamento: régua de peso

O projeto usa **X.Y.Z** (três casas). Cada casa mede a **intensidade** da melhoria:

| Casa | Nome | Peso | O que entra aqui |
|:----:|------|------|------------------|
| **X** (1ª) | Significativa | Alto | Muda a **base** do projeto ou o jeito de usá-lo; **quebra compatibilidade** (config, chave, formato de arquivos, forma de carregar o jogo); reescrita de peça central; capacidade totalmente nova que muda para que o projeto serve |
| **Y** (2ª) | Mediana | Médio | **Funcionalidade nova completa** e perceptível (nova aba, novo botão, novo modo, novo script, nova função dentro do APK), sem quebrar nada do que já existia |
| **Z** (3ª) | Razoável | Baixo | **Ajustes**: correção de erro, mensagens, textos, avisos, acabamento visual, pequenas otimizações, melhoria de documentação |

**Como o peso é medido** (4 perguntas, na ordem; vale a primeira resposta "sim"):

1. Quebra algo que já funcionava, ou muda a base do projeto? → **X**
2. Cria uma funcionalidade nova completa que o usuário percebe e usa? → **Y**
3. É só correção, ajuste ou acabamento? → **Z**
4. Mistura de coisas? → vale o **maior peso** presente (e as casas à direita voltam a zero).

**Regras:**
- Subiu uma casa → as casas à direita **zeram** (1.1.4 → 1.2.0 → 2.0.0).
- A versão é **do projeto inteiro** (painel, `.bat` e template andam juntos). O Changelog diz qual peça mudou.
- Toda entrega traz: a versão nova, o **peso medido com a justificativa** e o README atualizado.
- Onde a versão aparece: badge no topo do README, constante `VERSION` do `painel_apk.py` e a entrada do Changelog.

**Histórico de pesos já medidos**

| Versão | Peso | Justificativa |
|:------:|:----:|---------------|
| 1.0.0 | Base | Primeira versão: painel, `.bat` instalador e template Android |
| 1.1.0 | Mediana (Y) | O executável é uma funcionalidade nova completa (novo `.bat`, novo modo de abrir o painel), mas o APK gerado e o fluxo existente continuam iguais |

---

## 20. 📋 Changelog

### v1.1.0 — Executável do painel *(peso: **mediana**)*
**Por que "mediana" (2ª casa):** é uma funcionalidade nova completa e perceptível (novo `.bat`, painel em forma de programa, atalho), mas não altera o APK gerado nem quebra nada do 1.0.0.

- **Novo `GERAR_EXE_PAINEL.bat`:** instala PyInstaller e Pillow, cria o ícone e gera o **`PainelGeradorAPK.exe`** (`--onefile --noconsole`) na pasta do projeto; pergunta se cria atalho na Área de Trabalho e se abre o painel.
- **`painel_apk.py` (V1.1.0):**
  - novo modo `--make-icon` (cria `icone.ico`); funções `default_icon_image` e `make_default_ico` (o ícone padrão do APK e do painel agora vêm da mesma função);
  - `TEMPLATE_DIR` prefere `template_android` ao lado do `.exe` e cai para a cópia embutida;
  - ícone da janela e da barra de tarefas do Windows.
- **`INSTALAR_E_ABRIR_PAINEL.bat`:** passa a sugerir o `GERAR_EXE_PAINEL.bat` quando o `.exe` ainda não existe.
- **Cuidado de projeto:** o PyInstaller trabalha em `_pyi_build`/`_pyi_dist` (e não na pasta `build`), para não apagar o `build\projeto` do painel.
- **README:** nova seção 11 (executável), nova seção 19 (régua de versões), roteiro de versões na seção 18, ajustes em estrutura, mapa do código, limitações, solução de problemas e `.gitignore`.
- Template Android: sem mudanças (v1.0).
- Verificação: sintaxe do Python conferida. **Falta confirmar a geração do `.exe` em PC real.**
- Por quê: depois da primeira execução não havia um arquivo óbvio para reabrir o painel.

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

## 21. 📄 Licença e autor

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
