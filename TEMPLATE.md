# Nome do aplicativo — versão analisada

> Copie este arquivo para `apks/nome-do-app-versao/README.md` e substitua todos os campos entre `< >`.  
> Apague esta instrução na cópia final.

## Controle da análise

- **Aplicativo:** `<nome>`
- **Pacote:** `<com.exemplo.app>`
- **Versão:** `<versionName> (<versionCode>)`
- **Origem do APK:** `<build próprio | release open source | fornecido pelo cliente | outro>`
- **Base de autorização:** `<autoria própria | licença | autorização expressa | estudo/interoperabilidade | pesquisa de segurança>`
- **Hash SHA-256 do artefato:** `<hash>`
- **Data da análise:** `<AAAA-MM-DD>`
- **Analista:** `<nome>`
- **Ferramentas utilizadas:** `<JADX, apktool, APK Analyzer, Ghidra, REA, outras e versões>`
- **Pergunta principal:** `<o que esta análise precisa responder>`
- **Stack alvo:** `<Kotlin + Jetpack Compose | React Native | ambas>`
- **Status:** `<em análise | especificação pronta | em reimplementação | verificado>`

## Resumo executivo

`<Em um parágrafo: o que o app faz, para quem, qual é o fluxo central e qual é a principal conclusão da análise.>`

## 1. Visão geral

- **Nome exibido:** `<nome>`
- **Pacote:** `<pacote>`
- **Versão:** `<versão>`
- **minSdk:** `<valor>`
- **targetSdk:** `<valor>`
- **Tipo de implementação:** `<nativo Kotlin/Java | Flutter | React Native | híbrido | Unity | outro>`
- **Evidência do tipo de implementação:** `<observado/inferido e evidência curta>`
- **Tamanho do APK:** `<valor>`
- **Código nativo:** `<sim/não; arquiteturas e bibliotecas relevantes>`
- **Ponto de entrada:** `<Activity ou mecanismo inicial>`

### Permissões

| Permissão | Finalidade provável | Momento em que é pedida | Selo |
|---|---|---|---|
| `<permissão>` | `<finalidade>` | `<instalação, primeiro uso, ação específica ou desconhecido>` | `<observado/inferido>` |

### Bibliotecas e SDKs identificados

| Biblioteca/SDK | Finalidade no app | Evidência | Selo |
|---|---|---|---|
| `<nome>` | `<analytics, push, pagamento, mapas, rede, banco local, outro>` | `<pacote ou componente>` | `<observado/inferido>` |

## 2. Estrutura do projeto

### Componentes Android

| Tipo | Nome funcional | Responsabilidade | Exportado | Observações |
|---|---|---|---|---|
| Activity | `<nome>` | `<responsabilidade>` | `<sim/não>` | `<deep link, launcher, outro>` |
| Service | `<nome>` | `<responsabilidade>` | `<sim/não>` | `<segundo plano, mídia, sincronização, outro>` |
| BroadcastReceiver | `<nome>` | `<responsabilidade>` | `<sim/não>` | `<eventos recebidos>` |
| ContentProvider | `<nome>` | `<responsabilidade>` | `<sim/não>` | `<dados expostos, sem valores reais>` |

### Pacotes principais

| Pacote ou área | Responsabilidade provável | Selo |
|---|---|---|
| `<pacote>` | `<apresentação, domínio, dados, rede, armazenamento, tarefas>` | `<observado/inferido>` |

### Organização percebida

`<Descreva as camadas e como elas parecem se comunicar. Separe código do app de bibliotecas de terceiros. Não cole código descompilado.>`

## 3. Telas e navegação

### Mapa de navegação

```text
<Tela inicial>
  -> <Tela A>
       -> <Tela B>
  -> <Tela C>
```

### Inventário de telas

| Tela | Propósito | Chega a partir de | Parâmetros recebidos | Ações principais | Estados tratados | Selo |
|---|---|---|---|---|---|---|
| `<nome funcional>` | `<propósito>` | `<origem>` | `<nome: tipo>` | `<ações>` | `<carregando, vazio, erro, offline>` | `<observado/inferido>` |

### Fluxos importantes

#### Fluxo: `<nome>`

1. `<passo>`
2. `<passo>`
3. `<resultado>`

- **Validações:** `<regras visíveis>`
- **Erros possíveis:** `<situações e comportamento esperado>`
- **Critério de aceite:** `<resultado testável>`

## 4. Regras de negócio

### Funcionalidade: `<nome>`

- **Problema que resolve:** `<problema>`
- **Atores:** `<usuário, sistema, administrador, outro>`
- **Pré-condições:** `<condições>`
- **Fluxo principal:** `<descrição com palavras próprias>`
- **Fluxos alternativos:** `<exceções e caminhos secundários>`
- **Regras e limites:** `<valores, prazos, quantidades, permissões>`
- **Resultado esperado:** `<resultado>`
- **Selo:** `<observado/inferido>`
- **Evidência:** `<referência curta>`
- **Critérios de aceite:**
  - `<critério testável 1>`
  - `<critério testável 2>`

Repita esta subseção para cada funcionalidade relevante.

## 5. Integrações externas

> Documente apenas integrações de aplicativo próprio ou análise autorizada. Nunca registre credenciais, tokens ou dados reais. Use placeholders.

### Serviços utilizados

| Serviço | Finalidade | Tipo de autenticação | Selo |
|---|---|---|---|
| `<serviço>` | `<finalidade>` | `<nenhuma, sessão, OAuth, chave de API, outro>` | `<observado/inferido>` |

### Contratos de integração

#### `<nome da operação>`

- **Finalidade:** `<finalidade>`
- **Método e rota:** `<MÉTODO> <BASE_URL>/<rota>` ou `<não determinado>`
- **Autenticação:** `<tipo, sem valores>`
- **Requisição:** `<campos e tipos, com exemplos sintéticos>`
- **Resposta de sucesso:** `<campos e tipos>`
- **Respostas de erro:** `<códigos/categorias e comportamento>`
- **Retry/offline:** `<comportamento observado ou desconhecido>`
- **Selo:** `<observado/inferido/desconhecido>`

### Push, analytics, pagamento e outros SDKs

`<Descreva a função de cada SDK e os eventos importantes por finalidade, sem dados pessoais e sem chaves.>`

## 6. Modelos de dados

### Entidades

#### `<Entidade>`

| Campo | Tipo | Obrigatório | Regra | Selo |
|---|---|---|---|---|
| `<campo>` | `<tipo>` | `<sim/não>` | `<unicidade, faixa, formato, outro>` | `<observado/inferido>` |

- **Relacionamentos:** `<relação com outras entidades>`
- **Identificador:** `<como é gerado, se determinado>`
- **Exemplo sintético:** `<exemplo inventado, sem dados reais>`

### Armazenamento local

| Mecanismo | O que guarda | Quando é atualizado | Observações |
|---|---|---|---|
| `<DataStore/SharedPreferences>` | `<preferências>` | `<momento>` | `<observações>` |
| `<Room/SQLite/Realm>` | `<entidades>` | `<momento>` | `<versão/migração, se observável>` |
| `<arquivos/cache>` | `<conteúdo>` | `<momento>` | `<limpeza e validade>` |

### Dados sensíveis

`<Quais categorias de dados sensíveis existem e como a nova implementação deve protegê-las. Não registre valores reais.>`

## 7. Recursos de interface

> Descreva por função. Não copie imagens, ícones, fontes ou textos de terceiros. A nova interface deve ter identidade e redação próprias.

- **Estrutura visual geral:** `<grade, navegação, hierarquia>`
- **Papéis de cor:** `<fundo, superfície, texto, ação primária, erro, sucesso>`
- **Tipografia por papel:** `<título, corpo, legenda, botão>`
- **Componentes reutilizáveis:** `<cartões, listas, diálogos, campos, barras>`
- **Ícones por significado:** `<buscar, voltar, configurações, favorito, outro>`
- **Temas:** `<claro, escuro, dinâmico, desconhecido>`
- **Acessibilidade:** `<toque, contraste, fonte ampliada, leitor de tela>`
- **Movimento:** `<transições e animações por função, sem copiar ativos>`

## 8. Plano de recriação

### Decisões de produto da nova implementação

- **O que será mantido como comportamento:** `<funcionalidades>`
- **O que será feito diferente:** `<melhorias e diferenciação>`
- **O que fica fora do MVP:** `<itens adiados>`
- **Identidade própria:** `<nome, visual e textos serão próprios>`

### Kotlin + Jetpack Compose

- **Arquitetura:** `<MVVM/MVI, camadas e responsabilidades>`
- **Navegação:** `<destinos e argumentos>`
- **Estado:** `<estado de tela, estado global, eventos>`
- **Dados locais:** `<Room, DataStore, arquivos>`
- **Rede:** `<cliente, serialização, tratamento de erro, se aplicável>`
- **Tarefas em segundo plano:** `<WorkManager, serviços, notificações>`
- **Testes:** `<unidade, interface, integração, desempenho>`
- **Riscos:** `<pontos difíceis e mitigação>`

### React Native

- **Arquitetura:** `<telas, componentes, hooks, serviços>`
- **Navegação:** `<stack, tabs, drawer, deep links>`
- **Estado:** `<estado local, estado de servidor, cache>`
- **Dados locais:** `<banco local, armazenamento chave-valor, arquivos>`
- **Rede:** `<cliente, serialização, tratamento de erro, se aplicável>`
- **Módulos nativos necessários:** `<somente onde a plataforma exigir>`
- **Testes:** `<unidade, componentes, fluxos, aparelho real>`
- **Riscos:** `<pontos difíceis e mitigação>`

### Mapeamento de telas e serviços

| Especificação | Kotlin + Compose | React Native | Dados necessários | Critério de aceite |
|---|---|---|---|---|
| `<tela ou serviço>` | `<destino/componente>` | `<tela/componente>` | `<dados>` | `<critério>` |

### Ordem sugerida de implementação

1. `<fundação: projeto, navegação, tema próprio>`
2. `<fluxo principal>`
3. `<dados locais>`
4. `<integrações autorizadas>`
5. `<estados de erro, vazio e offline>`
6. `<testes, desempenho e acessibilidade>`
7. `<publicação e monitoramento>`

## Evidências

| ID | Afirmação | Evidência curta | Selo |
|---|---|---|---|
| E-001 | `<afirmação>` | `<componente, permissão, tela, tabela ou observação>` | `<observado/inferido>` |

## Lacunas e desconhecidos

| Lacuna | Por que não foi determinada | Impacto na recriação | Como resolver ou decidir |
|---|---|---|---|
| `<lacuna>` | `<depende do servidor, comportamento dinâmico, código ofuscado/nativo, outro>` | `<impacto>` | `<teste autorizado, decisão de produto, deixar fora do MVP>` |

## Lista de verificação

- [ ] Autorização e origem registradas.
- [ ] Hash do artefato registrado.
- [ ] Observado, inferido e desconhecido separados.
- [ ] Nenhum segredo ou dado pessoal incluído.
- [ ] Nenhum código descompilado ou ativo de terceiro incluído.
- [ ] Regras de negócio escritas com palavras próprias.
- [ ] Lacunas explícitas.
- [ ] Plano Compose e plano React Native preenchidos.
- [ ] Critérios de aceite testáveis.
- [ ] Índice `apks/README.md` atualizado.
