# Instalação do REA no Windows 11

Guia para instalar a ferramenta **REA — Reverse Engineer Anything** e usá-la na análise estática de APKs autorizados, integrada ao processo deste repositório.

Fontes oficiais, conferidas em 2026-12-31:

- Projeto: https://github.com/morluto/rea
- Guia de instalação: https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md
- Guia Android: https://github.com/morluto/rea/blob/main/docs/guides/android/android-analysis.md

Baixe o REA somente do repositório oficial, de `rea.tools` ou do pacote npm `rea-agents`. Ferramentas de engenharia reversa são alvo frequente de imitações maliciosas.

## O que o REA faz e o que ele não faz

O REA conecta um agente de código a ferramentas reais de análise e devolve evidências verificáveis. Para Android, ele usa um motor JADX headless fornecido por você.

O REA **não instala** Java, Android SDK, JADX, Apktool, ADB nem emulador. Esses pré-requisitos são responsabilidade de quem analisa.

Use somente em aplicativos próprios, open source conforme a licença, ou com autorização expressa, e para estudo, interoperabilidade, preservação ou pesquisa de segurança de boa-fé.

## Pré-requisitos

- Windows 11 x64. Windows ARM64 está fora do limite atual do provedor Android/JADX.
- Node.js em uma destas linhas, com npm:
  - 22.x, versão 22.23.4 ou mais nova;
  - 24.x, versão 24.22.1 ou mais nova;
  - 26.12.1 ou mais nova.
- JDK completo 17 ou mais novo, incluindo o módulo do compilador. A verificação real em Windows x64 do projeto usa JDK 21.
- Pacote REA 6.2.0 ou mais novo, para ter os controles nativos de Windows compatíveis.
- `jadx-headless-mcp` 0.8.0, baixado e conferido na etapa própria abaixo.

Confira o que já existe no PowerShell:

```powershell
node -v
npm -v
java -version
javac -version
```

Se `java` existir mas `javac` não, provavelmente só há JRE ou um JDK incompleto no `PATH`. Instale um JDK completo e, se necessário, aponte `JAVA_HOME` para ele.

## 1. Instalar e registrar o REA no agente

Rode a instalação a partir de uma pasta confiável, fora do projeto que será analisado:

```powershell
npx rea-agents setup
```

Escolha o agente que você usa, revise o plano de alterações, aprove e reinicie o agente ao final. A instalação faz backup da configuração existente antes de escrever.

Para atualizar depois:

```powershell
npx rea-agents@latest setup
```

Se quiser o comando `rea` disponível direto no terminal, instale o pacote global:

```powershell
npm install --global rea-agents
rea doctor
```

Sem instalação global, os comandos avulsos usam `npx rea-agents` ou `npx rea-agents@latest` no lugar de `rea`.

## 2. Baixar e conferir o motor JADX

O REA Android precisa do JAR `jadx-headless-mcp-0.8.0-all.jar`. Baixe da release indicada pelo projeto e confira o SHA-256 antes de usar:

```powershell
$jar = Join-Path $HOME '.local\share\rea\android\jadx-headless-mcp-0.8.0-all.jar'
New-Item -ItemType Directory -Force (Split-Path $jar) | Out-Null
Invoke-WebRequest -Uri 'https://github.com/1013503897/jadx-headless-mcp/releases/download/v0.8.0/jadx-headless-mcp-0.8.0-all.jar' -OutFile $jar
if ((Get-FileHash -Algorithm SHA256 $jar).Hash.ToLowerInvariant() -ne '4b9a01c23845c123c217840182d2b5f2c26a7ca20dec3d08810b310fc80a2372') { throw 'JADX JAR SHA-256 does not match REA pinned metadata' }
$env:REA_JADX_MCP_JAR = $jar
```

Se o hash não bater, pare e baixe de novo da fonte oficial. Não use JAR com hash divergente.

Para a variável continuar valendo em novos terminais, grave no ambiente do usuário e abra um PowerShell novo:

```powershell
[Environment]::SetEnvironmentVariable('REA_JADX_MCP_JAR', $jar, 'User')
```

Se houver mais de um Java na máquina, fixe o JDK desejado do mesmo jeito:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-21'
[Environment]::SetEnvironmentVariable('JAVA_HOME', $env:JAVA_HOME, 'User')
```

Ajuste o caminho para o JDK realmente instalado. O REA usa `JAVA_HOME\bin\java.exe` quando `JAVA_HOME` está definido; sem ele, procura `java.exe` no `PATH`.

## 3. Conferir a instalação

```powershell
rea doctor
```

ou, sem instalação global:

```powershell
npx rea-agents doctor
```

O `doctor` verifica a instalação e a prontidão dos provedores. Resolva primeiro qualquer item obrigatório que ele apontar; provedor opcional ausente, como Ghidra ou Hopper, não bloqueia a análise Android com JADX.

## 4. Primeira análise de APK

Comece sempre pelo pacote inteiro, antes de abrir classe ou método:

```powershell
rea inspect-android-package 'D:\analises\aplicativo.apk'
```

Depois, avance da pergunta geral para a evidência específica:

```powershell
rea search-android-classes 'D:\analises\aplicativo.apk' MainActivity
rea inspect-android-class 'D:\analises\aplicativo.apk' com.exemplo.MainActivity
rea inspect-android-method 'D:\analises\aplicativo.apk' com.exemplo.MainActivity onCreate
rea trace-android-references 'D:\analises\aplicativo.apk' com.exemplo.MainActivity
```

Se um método tiver sobrecargas, o REA recusa a escolha ambígua. Liste a classe, escolha o índice e repita com `--overload-index`:

```powershell
rea inspect-android-method 'D:\analises\aplicativo.apk' com.exemplo.MainActivity select --overload-index 1
```

Os métodos MCP equivalentes são `inspect_android_package`, `search_android_classes`, `inspect_android_class`, `inspect_android_method` e `trace_android_references`. É por eles que o agente registrado na instalação chama o REA.

Registre na documentação do aplicativo, seguindo `../TEMPLATE.md`:

- a pergunta que cada comando respondeu;
- a evidência retornada, de forma curta;
- o selo **observado**, **inferido** ou **desconhecido**;
- o que a análise não conseguiu determinar.

Não cole código descompilado, segredos ou dados pessoais na documentação.

## 5. E quando o arquivo é XAPK?

XAPK não é um APK único: é um pacote compactado que normalmente contém o APK base, APKs de configuração divididos por arquitetura, densidade de tela ou idioma, e um `manifest.json`.

O REA espera o caminho de um APK. Então, trabalhe sobre uma cópia extraída, fora do repositório:

```powershell
Copy-Item 'D:\analises\aplicativo.xapk' 'D:\analises\aplicativo.zip'
Expand-Archive 'D:\analises\aplicativo.zip' -DestinationPath 'D:\analises\aplicativo-xapk'
Get-ChildItem 'D:\analises\aplicativo-xapk'
```

Analise primeiro o APK base, que costuma concentrar manifesto, código e a maior parte da lógica:

```powershell
rea inspect-android-package 'D:\analises\aplicativo-xapk\base.apk'
```

Os nomes internos variam. Se o APK principal tiver outro nome, use o maior `.apk` que não seja `config.*.apk`. Depois, quando a pergunta envolver recursos, idioma ou bibliotecas nativas de uma arquitetura específica, inspecione também o split correspondente e registre na documentação qual arquivo sustentou cada afirmação.

Não instale XAPK de origem não confiável só para analisar. A análise estática não exige instalar o aplicativo.

## 6. Ferramentas opcionais

- **Apktool 2.7.0 ou mais novo**, para decodificação de recursos e manifesto pelo provedor próprio do REA. Se o lançador não estiver no `PATH`, aponte a variável:

```powershell
$env:REA_APKTOOL_COMMAND = 'C:\tools\apktool.bat'
rea inspect-apktool-client
```

- **ADB**, somente para fluxos com aparelho ou emulador autorizado. Se não estiver no `PATH`:

```powershell
$env:REA_ADB_PATH = 'C:\Android\platform-tools\adb.exe'
```

- **Ghidra**, somente quando a pergunta exigir análise de biblioteca nativa `.so`. Para a maioria das análises de APK, o JADX resolve a parte Java/Kotlin.

## Problemas comuns

- **`rea` não é reconhecido**: use `npx rea-agents` no lugar, ou instale o pacote global e abra um terminal novo.
- **Node recusado**: confira `node -v` contra as linhas suportadas nos pré-requisitos. Versões intermediárias fora dessas linhas não são suportadas.
- **JAR não encontrado ou inválido**: confira se `REA_JADX_MCP_JAR` aponta para o arquivo baixado e se o SHA-256 bate com o valor desta página.
- **Java errado**: confira `java -version` e `javac -version`; se houver vários Javas, fixe `JAVA_HOME` no JDK completo desejado e abra um terminal novo.
- **Método ambíguo**: inspecione a classe e repita o comando com `--overload-index`.
- **Resultado grande demais**: comece por `inspect-android-package`, restrinja a busca de classes ao termo da pergunta e avance por classe e método, em vez de pedir o pacote inteiro de novo.

## Ligação com este repositório

1. Instale o REA por este guia.
2. Siga a metodologia em `PROCESSO.md`.
3. Registre cada aplicativo a partir de `../TEMPLATE.md`, em `apks/nome-do-app-versao/README.md`.
4. Mantenha APK, XAPK, código descompilado e recursos extraídos fora do Git.
