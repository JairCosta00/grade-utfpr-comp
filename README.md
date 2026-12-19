# Grade Curricular Interativa — Engenharia da Computação

![HTML5](https://img.shields.io/badge/HTML5-Estrutura-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Estilos-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=222)
![UTFPR](https://img.shields.io/badge/UTFPR-Matriz%2032-005A9C)

Aplicação web interativa para acompanhar a progressão curricular do curso de **Engenharia da Computação da Universidade Tecnológica Federal do Paraná (UTFPR) — Câmpus Apucarana, Matriz 32**. O projeto apresenta as disciplinas em um fluxograma de pré-requisitos e permite registrar quais foram concluídas ou estão em andamento, visualizar matérias liberadas e acompanhar o progresso da graduação.

> **62 disciplinas** · **10 períodos** · **48 disciplinas conectadas por pré-requisitos** · **14 disciplinas independentes**

**Navegação:** [Funcionalidades](#funcionalidades) · [Regras de negócio](#regras-de-negócio) · [Arquitetura](#arquitetura) · [Persistência](#persistência-de-dados) · [Execução](#como-executar) · [Manutenção](#manutenção-da-matriz)

## Sobre o projeto

A grade curricular é representada visualmente por cartões de disciplinas organizados em níveis. As ligações entre os cartões indicam os pré-requisitos e permitem compreender quais matérias precisam ser cursadas antes de outras.

O estudante pode informar o período atual, marcar disciplinas como concluídas ou cursando e filtrar a visualização conforme a situação de cada matéria. Essas informações são salvas automaticamente no armazenamento local do navegador.

O conjunto de disciplinas está organizado nas seguintes áreas:

| Área | Quantidade |
| --- | ---: |
| Geral | 13 |
| Matemática | 10 |
| Elétrica e eletrônica | 18 |
| Sistemas | 8 |
| Computação e software | 11 |
| TCC | 2 |
| **Total** | **62** |

## Funcionalidades

- Visualização das disciplinas em um fluxograma com conexões entre pré-requisitos.
- Seleção de uma disciplina para consultar seus pré-requisitos e as matérias que ela libera.
- Destaque visual das disciplinas anteriores e posteriores à matéria selecionada.
- Exibição da quantidade de disciplinas que podem ser liberadas ao concluir cada matéria.
- Registro dos estados **Pendente**, **Cursando** e **Concluída**.
- Alteração rápida do estado por duplo clique: concluir ou reabrir uma disciplina.
- Seleção do período atual, do 1º ao 10º, com opção de desativar a regra de período.
- Cálculo automático das situações **Concluída**, **Cursando**, **Liberada**, **Próximo período** e **Bloqueada**.
- Filtros por situação, incluindo a opção para visualizar todas as disciplinas ainda não concluídas.
- Barra de progresso com a quantidade e a porcentagem de disciplinas concluídas.
- Salvamento automático do período e das situações no navegador, sem necessidade de cadastro ou servidor.
- Interface adaptável, com rolagem horizontal para visualizar o fluxograma em telas menores.

## Regras de negócio

### Situação das disciplinas

A situação exibida é determinada pelo registro manual do estudante e pela verificação dos pré-requisitos e do período atual.

| Situação | Regra |
| --- | --- |
| **Concluída** | Disciplina marcada manualmente como concluída. |
| **Cursando** | Disciplina marcada manualmente como em andamento. |
| **Liberada** | Todos os pré-requisitos estão concluídos e a regra de período permite cursá-la. |
| **Próximo período** | Os pré-requisitos estão concluídos ou sendo cursados, e a disciplina poderá ser liberada no período seguinte. |
| **Bloqueada** | Ainda há pré-requisitos pendentes ou a regra de período não permite cursá-la. |

Ao selecionar **Pendente**, o registro manual é removido. A situação volta a ser calculada automaticamente com base nos pré-requisitos e no período informado.

### Regra de período

O código implementa a regra de que, estando no período **P**, o estudante pode cursar disciplinas previstas até **P + 2**. Assim, para uma disciplina prevista no período X, o período mínimo calculado é:

\[
P_{\text{mínimo}} = \max(1, X - 2)
\]

Há também requisitos mínimos explícitos cadastrados para três disciplinas:

| Disciplina | Período previsto | Período mínimo explícito |
| --- | ---: | ---: |
| Oficina de Integração 1 | 5º | 5º |
| Oficina de Integração 2 | 8º | 8º |
| Estágio Curricular Obrigatório | 7º | 7º |

Nesses casos, o cálculo considera o maior valor entre o limite da regra `P + 2` e o período mínimo explícito. O requisito é tratado como período mínimo, não como exigência de estar exclusivamente naquele período.

Quando a opção de período está em **— (sem trava)**, a regra de período não é aplicada; a liberação depende apenas dos pré-requisitos cadastrados.

### Fluxo de atualização de uma disciplina

```mermaid
flowchart TD
    A[Selecionar disciplina] --> B{Estado manual registrado?}
    B -->|Concluída| C[Exibir Concluída]
    B -->|Cursando| D[Exibir Cursando]
    B -->|Não| E{Pré-requisitos concluídos?}
    E -->|Sim| F{Período atual permite cursar?}
    F -->|Sim| G[Exibir Liberada]
    F -->|Não| I{Pré-requisitos concluídos ou cursando?}
    E -->|Não| I
    I -->|Sim| J{Permitida no período seguinte?}
    J -->|Sim| K[Exibir Próximo período]
    J -->|Não| H[Exibir Bloqueada]
    I -->|Não| H
```

### Verificação de pré-requisitos

Cada disciplina possui um identificador, nome, área, período previsto e uma lista de pré-requisitos. A aplicação utiliza essas relações para:

- determinar quais disciplinas estão liberadas;
- identificar as matérias que dependem da disciplina selecionada;
- destacar a cadeia de pré-requisitos e as disciplinas subsequentes;
- calcular quantas matérias podem ser desbloqueadas ao concluir uma disciplina.

## Arquitetura

O projeto é implementado em um único arquivo HTML, sem framework ou processo de compilação. A interface é construída por meio de um componente Web personalizado chamado `GradeUtfprCard`.

| Componente | Responsabilidade |
| --- | --- |
| `COURSES` | Armazena os dados das 62 disciplinas, incluindo códigos, áreas, períodos e pré-requisitos. |
| `COURSE_MAP` | Permite localizar rapidamente uma disciplina pelo seu código. |
| `CHILDREN` | Mantém a relação inversa dos pré-requisitos, identificando quais disciplinas são liberadas por cada matéria. |
| `getAncestors()` | Obtém a cadeia de pré-requisitos de uma disciplina. |
| `getDescendants()` | Obtém as disciplinas que dependem direta ou indiretamente de uma matéria. |
| `getDepth()` e `COLS` | Calculam os níveis e organizam as disciplinas no fluxograma. |
| `GradeUtfprCard` | Controla a interface, os filtros, os estados, os detalhes e a atualização visual. |
| `localStorage` | Persiste o progresso e o período atual no navegador. |
| SVG | Desenha as conexões e setas entre as disciplinas. |

### Organização do fluxograma

As disciplinas que possuem pré-requisitos ou liberam outras matérias são organizadas em colunas conforme a profundidade da cadeia de dependências. As disciplinas sem pré-requisitos e sem disciplinas dependentes são exibidas separadamente na seção **Independentes**.

```mermaid
flowchart LR
    A[Dados das disciplinas\nCOURSES] --> B[Mapa de disciplinas\nCOURSE_MAP]
    A --> C[Dependências\nCHILDREN]
    B --> D[Análise de pré-requisitos]
    C --> D
    D --> E[Organização por níveis]
    E --> F[Cartões de disciplinas]
    F --> G[Conexões SVG]
    H[Estado do estudante] --> I[localStorage]
    I --> H
    H --> J[Atualização dos cartões e progresso]
    D --> J
```

### Interface e interação

O componente utiliza **Shadow DOM** para encapsular sua estrutura e seus estilos. As conexões do fluxograma são desenhadas em SVG e recalculadas quando o tamanho do conteúdo muda, com auxílio de `ResizeObserver`.

Ao clicar em uma disciplina, é aberto um painel de detalhes com seu código, período, situação, pré-requisitos e matérias liberadas. As disciplinas relacionadas podem ser selecionadas diretamente pelo painel. A tecla `Esc` fecha os detalhes.

## Persistência de dados

O progresso é salvo no `localStorage` do navegador com a chave:

```text
grade_utfpr_card_v1
```

O estado utiliza duas máscaras em hexadecimal, uma para disciplinas concluídas e outra para disciplinas em andamento, além do período atual:

```text
v1:<concluidas_hex>|<cursando_hex>|<periodo_atual>
```

Cada posição das máscaras corresponde à posição da disciplina na lista `COURSES`. Essa representação mantém o estado compacto, mas exige cuidado ao atualizar a matriz.

**Atenção:** não altere a ordem das disciplinas que já existem em `COURSES`. Para adicionar matérias, inclua os novos registros somente no final da lista. Reordenar ou remover itens pode fazer com que os estados salvos sejam associados às disciplinas erradas.

Os dados ficam armazenados somente no navegador e no perfil em que a aplicação foi utilizada. Eles não são sincronizados entre dispositivos e podem ser perdidos caso os dados locais do site sejam apagados.

## Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** layout, cores, cartões e adaptação da interface.
- **JavaScript (Vanilla):** regras de negócio, cálculos e interações.
- **Web Components:** criação do elemento personalizado `grade-utfpr-card`.
- **Shadow DOM:** isolamento da estrutura e dos estilos do componente.
- **SVG:** desenho das conexões entre as disciplinas.
- **LocalStorage:** armazenamento local do progresso acadêmico.
- **ResizeObserver:** atualização das conexões quando o tamanho do fluxograma é alterado.

## Como executar

### Pré-requisitos

- Navegador atualizado, como Google Chrome, Microsoft Edge ou Mozilla Firefox.
- Não é necessário instalar Node.js, dependências ou ferramentas de compilação.

### Execução direta

1. Baixe ou clone o repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo em um navegador atualizado.
4. Selecione o período atual e comece a registrar as disciplinas.

### Execução por servidor local (opcional)

Na pasta em que está o `index.html`, execute:

```bash
python -m http.server 8000
```

Em seguida, acesse no navegador:

```text
http://localhost:8000
```

O servidor local é opcional e serve apenas os arquivos estáticos. A aplicação não possui backend nem precisa de conexão com banco de dados.

## Manutenção da matriz

Os dados curriculares são definidos diretamente no array `COURSES`, no início do arquivo `index.html`. Cada registro segue a estrutura:

```javascript
{
  id: 'CODIGO',
  name: 'Nome da disciplina',
  area: 'area',
  prereqs: ['CODIGO_DO_PRE_REQUISITO'],
  period: 1
}
```

O campo `minPeriod` é opcional e representa um período mínimo explícito:

```javascript
{
  id: 'CODIGO',
  name: 'Nome da disciplina',
  area: 'area',
  prereqs: [],
  period: 5,
  minPeriod: 5
}
```

Ao atualizar a matriz, confira os códigos dos pré-requisitos e mantenha a ordem dos registros existentes. Novas disciplinas devem ser adicionadas ao final do array para preservar a compatibilidade com os dados já salvos.

> **Observação:** as disciplinas e regras de período correspondem aos dados cadastrados no código. A aplicação é uma ferramenta pessoal de acompanhamento e não substitui o sistema acadêmico ou a confirmação das regras vigentes junto à UTFPR.

---

**Projeto:** Grade Curricular Interativa — Engenharia da Computação, UTFPR — Câmpus Apucarana, Matriz 32.
