# Eng. Reverse - Mobile

Base de documentação para estudar aplicativos Android a partir do APK e transformar o que foi aprendido em uma especificação própria, pronta para reimplementação em **Kotlin + Jetpack Compose** ou **React Native**.

> Repositório: `othiagob/eng-reverse-mobile`  
> Este repositório público guarda a metodologia, o processo e os templates. Análises com detalhes internos de arquitetura, integrações ou decisões de produto devem ficar em repositório privado separado, nunca aqui.

## O que é REA neste projeto

REA, aqui, segue o sentido do projeto open source **REA — Reverse Engineer Anything**: usar ferramentas reais de análise (como JADX, apktool, Android Studio APK Analyzer e, para código nativo, Ghidra) para responder perguntas sobre um aplicativo, registrar a evidência de cada afirmação e separar o que foi observado do que é inferência ou ainda é desconhecido.

O fluxo adotado é o de **clean room**:

1. Analisar o artefato autorizado.
2. Escrever uma especificação de comportamento com palavras próprias.
3. Reimplementar a partir da especificação, não a partir de código descompilado copiado.
4. Verificar a nova implementação com critérios de aceite e testes.

Referência do conceito: https://github.com/morluto/rea

## Escopo permitido

Use este repositório apenas para aplicativos:

- de sua autoria;
- open source, respeitando a licença;
- que você tenha autorização expressa para analisar;
- analisados para estudo, interoperabilidade, preservação ou pesquisa de segurança de boa-fé, dentro da lei e dos termos aplicáveis.

Não use este processo para copiar código, telas, textos, imagens, ícones, marca ou outros ativos protegidos de terceiros, nem para burlar login, pagamento, licenciamento ou proteções de um aplicativo.

A documentação deve descrever **comportamento, arquitetura e regras** de forma independente. Código descompilado, Smali e recursos extraídos não são o produto deste repositório e não devem ser versionados aqui.

## Estrutura

```text
eng-reverse-mobile/
├── README.md
├── TEMPLATE.md
├── .gitignore
├── docs/
│   ├── PROCESSO.md
│   ├── REA-SETUP.md
│   └── PROMPT-ANALISE-APK.md
└── apks/
    ├── README.md
    └── nome-do-app-versao/
        └── README.md
```

- `docs/PROCESSO.md` — metodologia REA passo a passo.
- `docs/REA-SETUP.md` — instalação da ferramenta REA no Windows 11, motor JADX e primeiros comandos, incluindo XAPK.
- `docs/PROMPT-ANALISE-APK.md` — prompt reutilizável para pedir a análise a um modelo de IA junto do APK.
- `TEMPLATE.md` — modelo completo da documentação de cada aplicativo.
- `apks/` — uma pasta por aplicativo analisado, cada uma com seu `README.md`.
- `apks/README.md` — índice de todos os aplicativos documentados.

## Como usar

1. Confirme que o aplicativo está dentro do escopo permitido acima.
2. Registre a pergunta principal da análise. Exemplo: “como este launcher organiza busca, gestos e configurações sem ficar lento?”.
3. Crie a pasta do aplicativo em `apks/`, usando o padrão `nome-do-app-versao` em letras minúsculas e hífens. Exemplo: `apks/oraia-launcher-0-1-0/`.
4. Copie o conteúdo de `TEMPLATE.md` para `apks/nome-do-app-versao/README.md`.
5. Analise o APK seguindo `docs/PROCESSO.md`, ou anexe o APK a um modelo de IA usando o prompt de `docs/PROMPT-ANALISE-APK.md`.
6. Preencha a documentação separando sempre:
   - **Observado** — visto diretamente no artefato ou no comportamento do app.
   - **Inferido** — conclusão provável a partir das evidências, ainda não confirmada.
   - **Desconhecido** — não foi possível determinar; fica registrado como lacuna.
7. Antes de considerar a análise pronta, revise a seção de lacunas e a lista de verificação do template.
8. Atualize o índice em `apks/README.md`.
9. Reimplemente em um repositório separado, a partir da especificação, com código, textos e identidade visual próprios.

## Regras de segurança e privacidade

- Nunca versione o arquivo APK/AAB neste repositório.
- Nunca versione código descompilado, Smali, recursos extraídos ou dumps de memória.
- Nunca registre chaves, tokens, senhas, certificados, dados pessoais ou identificadores de usuários.
- Substitua valores sensíveis por placeholders, por exemplo: `<API_KEY>`, `<ACCESS_TOKEN>`, `<BASE_URL>`, `<USER_ID>`.
- Endpoints só devem ser documentados quando o aplicativo for seu ou houver autorização; mesmo assim, sem credenciais e sem dados reais de requisições.
- Se um segredo aparecer durante a análise, não o copie para a documentação. Registre apenas que existe um valor sensível naquele ponto e que ele foi omitido. Se for um segredo seu, providencie a rotação.

## O que cada documentação de app contém

1. Visão geral do pacote, versão, permissões, SDKs e frameworks.
2. Estrutura de componentes e pacotes.
3. Telas, navegação e parâmetros.
4. Regras de negócio descritas de forma independente.
5. Integrações externas e autenticação, sem segredos.
6. Modelos de dados e armazenamento local.
7. Recursos de interface descritos por função, sem copiar ativos.
8. Plano de recriação para Kotlin + Jetpack Compose e para React Native.
9. Evidências, lacunas e critérios de aceite para verificar a reimplementação.

## Definição de pronto

Uma análise está pronta quando:

- a autorização/origem do APK está registrada;
- cada afirmação importante tem evidência ou está marcada como inferida;
- as lacunas estão explícitas, sem chute disfarçado de fato;
- não há segredos, dados pessoais, código copiado ou ativos de terceiros;
- o plano de recriação permite começar a implementação sem abrir o APK de novo;
- o índice em `apks/README.md` foi atualizado.
