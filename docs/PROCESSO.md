# Processo REA para aplicativos Android

Metodologia para analisar um APK autorizado e produzir uma especificação própria, verificável e pronta para reimplementação em Kotlin + Jetpack Compose ou React Native.

## Princípio central

O entregável não é código descompilado. O entregável é uma **especificação de comportamento com evidências**.

Cada afirmação relevante recebe um destes selos:

- **Observado** — evidência direta no artefato ou no uso do aplicativo.
- **Inferido** — interpretação provável das evidências.
- **Desconhecido** — não determinado pela análise; deve virar lacuna registrada, nunca chute.

Sempre que possível, ligue a afirmação a uma evidência curta e verificável: nome do componente, permissão do manifesto, tela observada, tabela local, tipo de requisição autorizada ou identificador interno da análise. Não cole trechos grandes de código descompilado na documentação.

## Fase 0 — Autorização e pergunta

Antes de abrir o APK, registre:

- aplicativo, versão e origem do arquivo;
- por que a análise é permitida: autoria própria, licença open source, autorização expressa, estudo/interoperabilidade ou pesquisa de segurança de boa-fé;
- pergunta principal que a análise deve responder;
- stack alvo da recriação: Kotlin + Jetpack Compose, React Native ou as duas;
- o que está fora do escopo.

Se a autorização não estiver clara, pare aqui. Análise sem escopo definido vira coleta infinita de detalhes sem decisão.

## Fase 1 — Inventário do artefato

Registre os dados básicos do arquivo analisado:

- nome do arquivo;
- tamanho;
- hash SHA-256, para identificar exatamente qual build foi analisado;
- data da análise;
- ferramentas e versões utilizadas.

Comandos úteis em ambiente local autorizado:

```bash
sha256sum aplicativo.apk
apkanalyzer manifest application-id aplicativo.apk
apkanalyzer manifest version-name aplicativo.apk
apkanalyzer manifest version-code aplicativo.apk
apkanalyzer manifest min-sdk aplicativo.apk
apkanalyzer manifest target-sdk aplicativo.apk
apkanalyzer manifest permissions aplicativo.apk
```

O APK em si não entra no Git. Ele fica fora do repositório ou em armazenamento privado separado.

## Fase 2 — Triagem estática

Objetivo: entender a forma do aplicativo antes de ler qualquer lógica.

Ferramentas típicas:

- **Android Studio APK Analyzer** — tamanho, arquivos, DEX, recursos e bibliotecas nativas.
- **apkanalyzer / aapt2** — manifesto, permissões, componentes e recursos.
- **JADX** — leitura de classes Java/Kotlin descompiladas de artefato autorizado.
- **apktool** — manifesto e recursos decodificados para inspeção local.
- **Ghidra** — somente quando houver bibliotecas nativas `.so` relevantes e autorização para esse nível de análise.
- **REA** — camada que conecta o agente a essas ferramentas e devolve evidências verificáveis; instalação no Windows em `REA-SETUP.md`, nesta mesma pasta.

Exemplos de uso local:

```bash
jadx -d ./saida-jadx aplicativo.apk
apktool d aplicativo.apk -o ./saida-apktool
```

As pastas de saída são material de trabalho local. Não versione esse conteúdo.

Nesta fase, identifique:

- pacote, versão, `minSdk` e `targetSdk`;
- permissões e justificativa provável de cada uma;
- Activities, Services, BroadcastReceivers e ContentProviders;
- ponto de entrada do app;
- presença de código nativo;
- sinais de framework:
  - **Nativo Android**: classes Kotlin/Java e layouts/Compose próprios.
  - **Flutter**: bibliotecas como `libflutter.so` e assets do Flutter.
  - **React Native**: bundle JavaScript e bibliotecas do React Native/Hermes.
  - **Unity**: bibliotecas e dados do Unity.
  - **Cordova/Capacitor/Ionic**: assets web e ponte nativa.
  - **Xamarin/.NET MAUI**: assemblies e runtime .NET.
- SDKs de terceiros reconhecíveis por pacotes e componentes: analytics, push, pagamento, mapas, autenticação, crash reporting.

Framework detectado por nome de arquivo ou pacote é evidência forte, mas ainda deve ser registrado com o selo adequado.

## Fase 3 — Mapa de estrutura

Organize o que foi encontrado sem tentar ler tudo:

- pacotes principais e responsabilidade provável de cada um;
- camadas percebidas: apresentação, domínio, dados, rede, armazenamento, tarefas em segundo plano;
- componentes exportados e quais recebem intents externas;
- deep links e esquemas de URL, sem valores sensíveis;
- serviços em segundo plano, workers, alarmes e notificações;
- pontos de integração com o sistema: launcher, widgets, acessibilidade, compartilhamento, arquivos.

Separe código do aplicativo de código de biblioteca. Biblioteca conhecida não precisa ser documentada por dentro; registre apenas para que ela é usada.

## Fase 4 — Telas e navegação

Para cada tela relevante, registre:

- nome funcional da tela, criado por você;
- propósito;
- como se chega nela;
- ações disponíveis;
- parâmetros recebidos e enviados, apenas nome e tipo;
- estados: carregando, vazio, erro, offline, sem permissão;
- validações visíveis;
- para onde ela navega;
- comportamento de voltar;
- acessibilidade percebida: tamanhos de toque, contraste, leitura por leitor de tela, quando observável.

Descreva o fluxo com palavras próprias. Capturas de tela só devem ser guardadas se forem do seu aplicativo ou houver permissão, e nunca com dados pessoais.

## Fase 5 — Regras de negócio como especificação

Transforme funcionalidades em regras independentes da implementação original. Para cada funcionalidade, escreva:

- problema que ela resolve;
- atores envolvidos;
- pré-condições;
- fluxo principal;
- fluxos alternativos;
- regras e limites;
- mensagens de erro por função, reescritas com suas palavras;
- resultado esperado;
- critérios de aceite testáveis.

Exemplo de critério de aceite: “ao buscar um termo sem resultados, a tela mostra estado vazio e mantém o termo digitado para edição”. Isso pode ser testado na reimplementação sem copiar a tela original.

## Fase 6 — Dados e armazenamento local

Identifique, no nível necessário para recriar o comportamento:

- entidades e campos;
- tipos e obrigatoriedade;
- relacionamentos;
- identificadores e regras de unicidade;
- armazenamento local: SharedPreferences/DataStore, SQLite, Room, Realm ou arquivos;
- cache e prazo de validade percebido;
- dados que sobrevivem ao fechamento do app;
- migrações ou versionamento de banco, quando observáveis;
- dados sensíveis e como devem ser protegidos na nova implementação.

Não registre dados reais de usuários. Use exemplos sintéticos.

## Fase 7 — Integrações externas

Somente para aplicativo próprio ou análise autorizada, documente:

- serviços externos utilizados;
- finalidade de cada integração;
- formato geral de requisição e resposta, com placeholders;
- método de autenticação por tipo, sem credenciais;
- tratamento de erro, retry e offline;
- SDKs de analytics, push, pagamento, mapas e crash reporting;
- eventos importantes, descritos por função e sem dados pessoais.

Placeholders obrigatórios:

```text
<BASE_URL>
<API_KEY>
<ACCESS_TOKEN>
<REFRESH_TOKEN>
<USER_ID>
<DEVICE_ID>
```

Lógica do servidor, credenciais e comportamento que só aparece em produção normalmente não podem ser determinados por análise estática. Registre como lacuna.

## Fase 8 — Recursos de interface

Documente a interface por função, não por cópia de ativo:

- hierarquia visual de cada tela;
- papéis de cor: fundo, superfície, texto principal, texto secundário, ação primária, erro, sucesso;
- tipografia por papel: título, corpo, legenda, botão;
- espaçamentos e grade percebidos;
- componentes reutilizáveis: cartões, listas, diálogos, barras, campos;
- ícones por significado, para serem redesenhados ou substituídos por biblioteca licenciada;
- temas claro/escuro e comportamento com fonte ampliada.

Textos da interface devem ser reescritos. O objetivo é reproduzir a função comunicativa, não a redação original de terceiros.

## Fase 9 — Auditoria de lacunas

Antes de fechar a análise, liste explicitamente:

- o que a análise estática não conseguiu determinar;
- comportamento dinâmico não testado;
- regras que dependem do servidor;
- trechos ofuscados ou nativos não interpretados;
- hipóteses que precisam de teste no aplicativo em execução;
- decisões que o produto novo precisa tomar por conta própria.

Uma lacuna bem registrada vale mais do que uma certeza inventada.

## Fase 10 — Plano de recriação

Monte o plano nas duas stacks, mesmo que só uma seja escolhida depois. Isso força a especificação a ficar independente da tecnologia original.

### Kotlin + Jetpack Compose

Sugestão de base:

- arquitetura MVVM ou MVI leve, com estado de tela explícito;
- navegação declarativa entre destinos;
- camada de dados com repositórios;
- Room para dados relacionais locais e DataStore para preferências;
- cliente HTTP tipado, quando houver backend próprio/autorizado;
- injeção de dependência proporcional ao tamanho do app;
- testes de unidade das regras, testes de interface dos fluxos críticos e teste em aparelho fraco quando desempenho for requisito.

### React Native

Sugestão de base:

- navegação por stack/tabs conforme o mapa de telas;
- estado local e estado de servidor separados;
- camada de serviços para rede e armazenamento;
- banco local ou armazenamento chave-valor conforme o modelo de dados;
- módulos nativos apenas onde a plataforma exigir;
- testes de regras, testes de componentes/fluxos e validação em Android real.

Para cada tela e serviço, faça o mapeamento: tela especificada → destino Compose → tela React Native → dados necessários → critério de aceite.

## Fase 11 — Verificação da reimplementação

A recriação é julgada pela especificação:

- mesmos fluxos principais funcionando;
- mesmos estados de erro, vazio e offline tratados;
- regras e limites respeitados;
- desempenho medido no aparelho alvo;
- acessibilidade básica conferida;
- nenhum ativo, texto ou código copiado de terceiros;
- lacunas antigas resolvidas por decisão própria ou ainda registradas.

Se a verificação falhar, volte à evidência e corrija a especificação. Não “ajuste no chute”.

## Lista de verificação final

- [ ] Autorização e origem do APK registradas.
- [ ] Hash do artefato registrado.
- [ ] Pergunta principal respondida.
- [ ] Observado, inferido e desconhecido separados.
- [ ] Nenhum segredo ou dado pessoal na documentação.
- [ ] Nenhum código descompilado ou ativo extraído versionado.
- [ ] Telas, regras, dados e integrações documentados no nível necessário.
- [ ] Lacunas explícitas.
- [ ] Plano Compose e plano React Native mapeados.
- [ ] Critérios de aceite testáveis.
- [ ] Índice `apks/README.md` atualizado.
