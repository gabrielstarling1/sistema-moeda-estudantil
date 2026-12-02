# Release 3 / Sprint 1 (Lab05S01) — Modelagem GRASP + GoF, Diagramas de Estados e Visão Geral

**Disciplina:** Laboratório de Desenvolvimento de Software — PUC Minas  
**Professora:** Milena Menezes Adão  
**Participantes do grupo:**
* Bernardo Parreiras Prado
* Gabriel Marcondes Starling Rocha
* João Paulo Aguiar Prado
* Rafael Nagem Volpini

---

## 1. Enquadramento da Entrega (`Lab05S01`) e Funcionalidades Selecionadas

O enunciado da Release 3 apresenta seis opções de evolução do **Sistema de Moeda Estudantil** (Seção 2), solicitando que o grupo selecione **3 funcionalidades** com identificação dos problemas de projeto e justificativa de **padrões GoF** (Seções 1 e 2) e que na etapa **`3.1 Lab05S01`** apresente a identificação dos problemas de projeto, definição e justificativa dos **padrões GRASP**, integração com a arquitetura existente, **Diagrama de Estados** de um objeto relevante e **Diagrama de Visão Geral** para as funcionalidades selecionadas.

Para eliminar qualquer ambiguidade entre o recorte da `3.1 Lab05S01` (que menciona 2 funcionalidades e GRASP) e o escopo global da Release 3 (que exige 3 funcionalidades e GoF), esta entrega contempla **todas as 3 funcionalidades selecionadas de forma integral**, documentando **padrões GRASP + padrão GoF + integração arquitetural + Diagrama de Estados + Diagrama de Visão Geral** para cada uma:

| # | Funcionalidade Escolhida | Objeto Central (Estados) | Padrões GRASP Principais | Padrão GoF Associado |
|---|---|---|---|---|
| **1** | **Opção 2.3 — Controle do ciclo de vida dos resgates** | `ResgateVantagem` | *Polymorphism*, *Information Expert*, *Controller*, *High Cohesion*, *Low Coupling*, *Protected Variations*, *Creator* | **State** |
| **2** | **Opção 2.6 — Histórico e reversão de operações** | `RegistroOperacao` | *Pure Fabrication*, *Indirection*, *Controller*, *Information Expert*, *Creator*, *Polymorphism*, *High Cohesion*, *Low Coupling*, *Protected Variations* | **Command** |
| **3** | **Opção 2.2 — Diferentes políticas de concessão de benefícios** | `PoliticaBeneficio` | *Polymorphism*, *Protected Variations*, *Information Expert*, *Controller*, *Creator*, *Indirection*, *High Cohesion*, *Low Coupling* | **Strategy** |

> **Escopo desta Sprint:** A `Lab05S01` é uma sprint de modelagem arquitetural e especificação UML; portanto, **não altera o código Java em produção** nesta etapa. As classes atuais do sistema permanecem intactas e servem como linha de base verificável para a implementação nas próximas sprints da Release 3.

---

## 2. Funcionalidade 1 — Controle do Ciclo de Vida dos Resgates (Opção 2.3)

### 2.1 Problema de Projeto Identificado

Na arquitetura atual (Release 1/2), o resgate de vantagens concentra apenas a criação instantânea do registro e uma validação mínima de cupom:

* [`ResgateVantagem.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/ResgateVantagem.java) estende [`Transacao.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/Transacao.java), possuindo apenas `aluno`, `vantagem` e `cupom`, sem qualquer atributo de estado próprio, data de expiração ou máquina de transição.
* [`Cupom.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/Cupom.java) possui apenas [`StatusCupom`](../../../src/main/java/br/pucminas/moedaestudantil/model/enums/StatusCupom.java) com dois valores (`EMITIDO`, `UTILIZADO`) e um método `utilizar()` com verificação condicional simples (`if (this.status == StatusCupom.UTILIZADO)`).
* [`TransacaoService.java`](../../../src/main/java/br/pucminas/moedaestudantil/service/TransacaoService.java) executa `resgatarVantagem(...)` e `utilizarCupom(...)` de forma linear, sem suportar cancelamento antes da utilização, expiração automática por prazo ou bloqueio polimórfico de transições inválidas (ex.: impedir que um resgate já confirmado retorne a solicitado ou seja cancelado).

**Problema central:** Sem um modelo explícito de estados e transições, a inclusão de novos comportamentos por situação (`Solicitado`, `AguardandoUtilizacao`, `Confirmado`, `Cancelado`, `Expirado`) tende a espalhar cadeias extensas de `if/else` ou `switch` por `TransacaoService`, `ResgateVantagem` e `Cupom`, violando o princípio Aberto/Fechado (OCP), reduzindo a coesão do serviço e elevando o risco de transições inconsistentes (como estornar um resgate já confirmado ou confirmar um cupom expirado).

### 2.2 Responsabilidades Envolvidas

| Participante / Classe | Tipo de Responsabilidade | Descrição Objetiva |
|---|---|---|
| [`TransacaoController`](../../../src/main/java/br/pucminas/moedaestudantil/controller/TransacaoController.java) | **Doing** (*Controller*) | Recebe chamadas REST (`/api/transacoes/resgates`, `/cancelar`, `/cupons/{codigo}/utilizar`), extrai `UsuarioSessao` e exige o perfil autorizado (`ALUNO`, `EMPRESA` ou `ADMINISTRADOR`). |
| `TransacaoService` | **Doing** (Orquestração) | Coordena transação de banco (`@Transactional`), busca agregados em `AlunoRepository`, `VantagemRepository` e `CupomRepository`, e dispara notificações via `EmailService`. |
| `ResgateVantagem` (Contexto) | **Knowing + Doing** | Mantém o estado persistido (`StatusResgate`), referência para `EstadoResgate`, timestamps (`emitidoEm`, `expiraEm`, `confirmadoEm`, `canceladoEm`) e delega eventos (`emitirCupom()`, `confirmarUtilizacao()`, `cancelar()`, `expirar()`). |
| `EstadoResgate` (Interface) e Estados Concretos | **Doing** (*Polymorphism*) | Encapsulam as regras de transição válidas, guardas e ações de entrada/saída específicas de cada estado (`Solicitado`, `AguardandoUtilizacao`, `Confirmado`, `Cancelado`, `Expirado`). |
| `Aluno` | **Knowing + Doing** | Valida e debita saldo em `debitarMoedas(valor)` no resgate e recebe devolução via `receberMoedas(valor)` em cancelamento ou expiração elegível. |
| `Cupom` | **Knowing + Doing** | Mantém `codigo` único (`ME-XXXXXXXX`), `emitidoEm`, `expiraEm` e sincroniza `StatusCupom` (`EMITIDO`, `UTILIZADO`, `CANCELADO`, `EXPIRADO`) com as transições de `ResgateVantagem`. |
| `ExpiracaoResgateScheduler` | **Doing** | Rotina `@Scheduled` (no mesmo padrão de [`SemestreScheduler`](../../../src/main/java/br/pucminas/moedaestudantil/config/SemestreScheduler.java)) que varre resgates em `AGUARDANDO_UTILIZACAO` vencidos e aciona `expirar()`. |
| [`EmailService`](../../../src/main/java/br/pucminas/moedaestudantil/service/EmailService.java) | **Doing** | Envia notificações de emissão ao aluno e parceiro (`enviarCupomAluno`, `enviarConferenciaParceiro`) e futuros avisos de cancelamento/expiração. |

### 2.3 Padrões GRASP e GoF Selecionados e Justificativa Técnica

| Padrão | Categoria | Aplicação no Sistema | Justificativa Técnica |
|---|---|---|---|
| **Information Expert** | GRASP | `ResgateVantagem` e `Cupom` detêm saldo debitado, empresa dona da vantagem, prazo de validade e status atual; `Aluno` detém `saldoMoedas`. | Coloca a validação de dados onde a informação reside, evitando que `TransacaoService` manipule diretamente campos internos para decidir regras de negócio. |
| **Creator** | GRASP | `ResgateVantagem` / `TransacaoService` cria a instância inicial de `Cupom` e vincula o estado inicial `EstadoSolicitado` ao instanciar o resgate. | `ResgateVantagem` agrega diretamente `Cupom` (`@OneToOne`, `cascade = CascadeType.ALL`) e conhece os dados necessários para inicialização consistente. |
| **Controller** | GRASP | [`TransacaoController`](../../../src/main/java/br/pucminas/moedaestudantil/controller/TransacaoController.java) atua como controlador de caso de uso para os eventos de resgate, cancelamento e conferência. | Separa a camada HTTP/JSON e a checagem de sessão (`UsuarioSessao.exigirTipo(...)`) da lógica de ciclo de vida do domínio. |
| **Polymorphism** | GRASP | A interface `EstadoResgate` define os métodos `emitirCupom`, `confirmarUtilizacao`, `cancelar` e `expirar`, implementados por 5 classes concretas. | Elimina condicionais extensos (`if/switch` por status) em `ResgateVantagem` e `TransacaoService`; cada estado implementa apenas o que permite e rejeita o restante. |
| **Protected Variations** | GRASP | `EstadoResgate` e `StatusResgate` isolam o resto da aplicação contra inclusão de novos estados ou alteração de políticas de transição/expiração. | Novas regras de transição ou novos estados intermediários não quebram controllers, DTOs ou repositórios existentes. |
| **High Cohesion & Low Coupling** | GRASP | Cada classe de estado concreto trata exclusivamente do comportamento de um único estado; `TransacaoService` apenas delega ao contexto `ResgateVantagem`. | Reduz o tamanho e a complexidade ciclomática de `TransacaoService`, mantendo acoplamento baixo e testabilidade unitária por estado. |
| **State** | GoF (Comportamental) | `ResgateVantagem` atua como *Context*; `EstadoResgate` como *State*; e `EstadoSolicitado`, `EstadoAguardandoUtilizacao`, `EstadoConfirmado`, `EstadoCancelado`, `EstadoExpirado` como *ConcreteState*. | É o padrão GoF canônico para objetos cujo comportamento muda conforme seu estado interno, garantindo transições explícitas e bloqueio seguro de transições proibidas. |

### 2.4 Integração com a Arquitetura Existente

A solução respeita a arquitetura MVC em camadas já adotada pelo projeto (`controller` → `service` → `model` → `repository`) e preserva integralmente as regras **RN01–RN10**:

1. **Modelo e Persistência (`model/` e `model/enums/`)**:
   * Criar `StatusResgate` (`SOLICITADO`, `AGUARDANDO_UTILIZACAO`, `CONFIRMADO`, `CANCELADO`, `EXPIRADO`) persistido via `@Enumerated(EnumType.STRING)` em `ResgateVantagem` (tabela `resgates_vantagem`, compatível com `spring.jpa.hibernate.ddl-auto=update`).
   * Adicionar em `ResgateVantagem` os campos de auditoria temporal (`dataExpiracao`, `dataConfirmacao`, `dataCancelamento`, `motivoCancelamento`) e o campo `@Transient EstadoResgate estadoAtual`, sincronizado via `@PostLoad` e na troca de estado.
   * Evoluir [`StatusCupom`](../../../src/main/java/br/pucminas/moedaestudantil/model/enums/StatusCupom.java) de `{ EMITIDO, UTILIZADO }` para `{ EMITIDO, UTILIZADO, CANCELADO, EXPIRADO }`.
2. **Pacote de Estados (`model/state/resgate/`)**:
   * `EstadoResgate`: interface com operações do ciclo de vida (`emitirCupom`, `confirmarUtilizacao`, `cancelar`, `expirar`).
   * `EstadoResgateBase`: classe abstrata com comportamento padrão lançando `IllegalStateException` (já mapeada para HTTP `409 Conflict` em [`GlobalExceptionHandler.java`](../../../src/main/java/br/pucminas/moedaestudantil/config/GlobalExceptionHandler.java)), evitando duplicação nos estados terminais.
   * Implementações concretas: `EstadoSolicitado`, `EstadoAguardandoUtilizacao`, `EstadoConfirmado`, `EstadoCancelado` e `EstadoExpirado`.
3. **Serviços, Agendamento e Controladores (`service/`, `config/`, `controller/`)**:
   * `TransacaoService.resgatarVantagem(...)`: debita moedas, cria `ResgateVantagem` em `SOLICITADO`, aciona `resgate.emitirCupom(...)` (que gera o código `ME-XXXXXXXX`, marca `Cupom` como `EMITIDO`, calcula `dataExpiracao` e muda para `AGUARDANDO_UTILIZACAO`) e dispara os e-mails via `EmailService`.
   * `TransacaoService.utilizarCupom(...)`: localiza o cupom, valida propriedade da empresa e delega para `resgate.confirmarUtilizacao(empresaId)`.
   * Novo endpoint `POST /api/transacoes/resgates/{id}/cancelar`: disponível para `ALUNO` (dono do resgate) ou `EMPRESA` (dona da vantagem), executando `resgate.cancelar(...)` com devolução das moedas ao aluno.
   * Novo agendador `ExpiracaoResgateScheduler` em `config/` (seguindo o padrão de [`SemestreScheduler`](../../../src/main/java/br/pucminas/moedaestudantil/config/SemestreScheduler.java)) para transicionar automaticamente resgates vencidos de `AGUARDANDO_UTILIZACAO` para `EXPIRADO`.
   * [`CupomDTO`](../../../src/main/java/br/pucminas/moedaestudantil/dto/CupomDTO.java) e [`TransacaoDTO`](../../../src/main/java/br/pucminas/moedaestudantil/dto/TransacaoDTO.java) passam a expor `statusResgate` e `dataExpiracao` sem quebrar clientes existentes (`vantagens.js`, `extrato.js`, `cupons.js`).

```mermaid
classDiagram
    class Transacao {
        <<abstract>>
        -Long id
        -LocalDateTime dataHora
        -int valor
    }
    class ResgateVantagem {
        -Aluno aluno
        -Vantagem vantagem
        -Cupom cupom
        -StatusResgate status
        -LocalDateTime dataExpiracao
        -EstadoResgate estadoAtual
        +emitirCupom(Cupom, LocalDateTime)
        +confirmarUtilizacao(Long empresaId)
        +cancelar(String motivo)
        +expirar()
    }
    class EstadoResgate {
        <<interface>>
        +emitirCupom(ResgateVantagem, Cupom, LocalDateTime)
        +confirmarUtilizacao(ResgateVantagem, Long empresaId)
        +cancelar(ResgateVantagem, String motivo)
        +expirar(ResgateVantagem)
    }
    class EstadoSolicitado
    class EstadoAguardandoUtilizacao
    class EstadoConfirmado
    class EstadoCancelado
    class EstadoExpirado
    class Cupom {
        -String codigo
        -StatusCupom status
        +utilizar()
        +cancelar()
        +expirar()
    }

    Transacao <|-- ResgateVantagem
    ResgateVantagem "1" o-- "1" Cupom
    ResgateVantagem --> EstadoResgate : delega para
    EstadoResgate <|.. EstadoSolicitado
    EstadoResgate <|.. EstadoAguardandoUtilizacao
    EstadoResgate <|.. EstadoConfirmado
    EstadoResgate <|.. EstadoCancelado
    EstadoResgate <|.. EstadoExpirado
```

### 2.5 Diagrama de Estados — `ResgateVantagem`

* **Arquivo SVG:** [`diagrama-estados-resgate.svg`](diagrama-estados-resgate.svg)
* **Código PlantUML:** [`diagrama-estados-resgate.puml`](diagrama-estados-resgate.puml)

```mermaid
stateDiagram-v2
    [*] --> Solicitado : solicitarResgate(aluno, vantagem) [saldo >= custo e vantagem ativa]

    state Solicitado {
        [*] --> ValidandoEmissao
        note right of ValidandoEmissao
            entry / validarSaldo(aluno, vantagem)
            entry / debitarMoedas(aluno, custo)
            do / gerarCodigoUnico("ME-XXXXXXXX")
        end note
    }

    Solicitado --> AguardandoUtilizacao : emitirCupom() [código único gerado] / Cupom=EMITIDO; definirExpiracao(); enviarEmails()
    Solicitado --> Cancelado : cancelar() [falha na emissão ou cancelamento imediato] / creditarEstornoMoedas(aluno, valor)

    state AguardandoUtilizacao {
        [*] --> AguardandoConferencia
        note right of AguardandoConferencia
            entry / definirDataExpiracao(prazoValidade)
            do / monitorarPrazoViaScheduler()
        end note
    }

    AguardandoUtilizacao --> Confirmado : confirmarUtilizacao(empresaId) [empresa == dona && now() <= dataExpiracao] / Cupom.utilizar()
    AguardandoUtilizacao --> Cancelado : cancelar(solicitante) [antes da confirmação] / Cupom.cancelar(); estornarMoedas()
    AguardandoUtilizacao --> Expirado : expirar() [now() > dataExpiracao] / Cupom.expirar(); estornarMoedas(); notificarExpiracao()

    Confirmado --> [*]
    Cancelado --> [*]
    Expirado --> [*]
```

#### Tabela de Transições Permitidas

| Estado Origem | Evento | Condição de Guarda | Ação / Efeito | Estado Destino |
|---|---|---|---|---|
| `[*] (Inicial)` | `solicitarResgate(aluno, vantagem)` | `aluno.saldoMoedas >= vantagem.custoMoedas` e vantagem disponível | Debita moedas do aluno, cria `ResgateVantagem` com `EstadoSolicitado` | `Solicitado` |
| `Solicitado` | `emitirCupom()` | Código `ME-XXXXXXXX` único gerado sem colisão | Cria `Cupom` (`EMITIDO`), define `dataExpiracao`, envia e-mails ao aluno e ao parceiro | `AguardandoUtilizacao` |
| `Solicitado` | `cancelar(motivo)` | Falha na emissão ou desistência antes da geração do cupom | Registra motivo e devolve moedas debitadas ao aluno | `Cancelado` |
| `AguardandoUtilizacao` | `confirmarUtilizacao(empresaId)` | `empresaId == vantagem.empresaParceira.id` e `now() <= dataExpiracao` | Chama `cupom.utilizar()` (`UTILIZADO`), grava `dataConfirmacao` | `Confirmado` |
| `AguardandoUtilizacao` | `cancelar(motivo)` | Solicitado por aluno dono ou empresa dona antes do uso | Marca `cupom` como `CANCELADO`, devolve moedas ao aluno, notifica envolvidos | `Cancelado` |
| `AguardandoUtilizacao` | `expirar()` | `now() > dataExpiracao` (acionado pelo scheduler ou tentativa tardia) | Marca `cupom` como `EXPIRADO`, aplica política de estorno ao aluno e envia aviso | `Expirado` |

#### Transições Explicitamente Proibidas

* `Confirmado → Solicitado` / `Confirmado → AguardandoUtilizacao` / `Confirmado → Cancelado` / `Confirmado → Expirado`: um resgate já confirmado junto à empresa parceira é imutável; qualquer tentativa dispara `IllegalStateException` (HTTP `409`).
* `Cancelado → AguardandoUtilizacao` / `Cancelado → Confirmado`: resgate cancelado não pode ser reativado nem conferido presencialmente.
* `Expirado → Confirmado` / `Expirado → AguardandoUtilizacao`: cupom expirado não pode ser validado pelo parceiro nem reaberto sem novo resgate.

### 2.6 Diagrama de Visão Geral — Controle do Ciclo de Vida dos Resgates

* **Arquivo SVG:** [`diagrama-visao-geral-resgate.svg`](diagrama-visao-geral-resgate.svg)
* **Código PlantUML:** [`diagrama-visao-geral-resgate.puml`](diagrama-visao-geral-resgate.puml)

```mermaid
flowchart TD
    Inicio([Início]) --> Sol["Aluno: seleciona vantagem e envia POST /api/transacoes/resgates"]
    Sol --> Auth["Sistema: AuthInterceptor valida token e Controller exige perfil ALUNO"]
    Auth --> DecSaldo{"Saldo >= custo e vantagem ativa?"}

    DecSaldo -- Não --> ErrSaldo["Fluxo Alternativo 1: lança IllegalStateException (HTTP 409) sem criar resgate"]
    ErrSaldo --> Fim([Fim])

    DecSaldo -- Sim --> Debita["Sistema: debita saldo, cria ResgateVantagem (Solicitado) e Cupom (EMITIDO)"]
    Debita --> Aguardando["Transiciona para EstadoAguardandoUtilizacao e envia e-mails (Aluno + Parceiro)"]
    Aguardando --> DecEvento{"Evento do Ciclo de Vida"}

    DecEvento -- "Fluxo Principal: Empresa confere cupom" --> Conf["Empresa: POST /api/transacoes/cupons/{codigo}/utilizar"]
    Conf --> DecValido{"Empresa dona e cupom no prazo?"}
    DecValido -- Sim --> Confirmado["EstadoAguardandoUtilizacao -> EstadoConfirmado (Cupom UTILIZADO)"]
    Confirmado --> Fim
    DecValido -- Não --> ErrConf["Fluxo Alternativo 4: Estado rejeita transição (HTTP 400/409)"]
    ErrConf --> Fim

    DecEvento -- "Fluxo Alternativo 2: Cancelamento antes do uso" --> Canc["Aluno/Empresa: POST /api/transacoes/resgates/{id}/cancelar"]
    Canc --> Cancelado["EstadoAguardandoUtilizacao -> EstadoCancelado + estorno ao aluno + notificação"]
    Cancelado --> Fim

    DecEvento -- "Fluxo Alternativo 3: Prazo expirado" --> Sched["ExpiracaoResgateScheduler detecta prazo vencido"]
    Sched --> Expirado["EstadoAguardandoUtilizacao -> EstadoExpirado + estorno ao aluno + e-mail"]
    Expirado --> Fim
```

#### Descrição do Fluxo Principal e Fluxos Alternativos

* **Fluxo Principal (Solicitação → Emissão → Confirmação):** O aluno autenticado solicita o resgate (`POST /api/transacoes/resgates`), o sistema valida saldo e perfil, debita as moedas, cria `ResgateVantagem` em `Solicitado`, gera o cupom `ME-XXXXXXXX`, transiciona para `AguardandoUtilizacao` e envia os dois e-mails (`RN10`). Na troca presencial, a empresa parceira informa o código (`POST /api/transacoes/cupons/{codigo}/utilizar`), o sistema valida propriedade e prazo, e `EstadoAguardandoUtilizacao` efetiva a transição para `Confirmado`.
* **Fluxo Alternativo 1 — Saldo Insuficiente ou Vantagem Inexistente:** `Aluno.debitarMoedas(...)` ou `VantagemRepository` interrompe o processo com `IllegalStateException`/`IllegalArgumentException` (`409`/`400`), sem gerar `ResgateVantagem` nem cupom.
* **Fluxo Alternativo 2 — Cancelamento Antes da Utilização:** Enquanto em `AguardandoUtilizacao`, aluno ou empresa parceira pode cancelar o resgate; o estado passa a `Cancelado`, o cupom é marcado como `CANCELADO` e as moedas são devolvidas ao aluno.
* **Fluxo Alternativo 3 — Expiração Automática por Prazo:** O `ExpiracaoResgateScheduler` detecta resgates vencidos em `AguardandoUtilizacao`, transiciona para `Expirado`, invalida o cupom e executa a política de devolução de moedas e notificação.
* **Fluxo Alternativo 4 — Conferência Inválida / Tardia / Outro Parceiro:** Se a empresa tentar confirmar um cupom de outro parceiro, já utilizado, cancelado ou expirado, a guarda ou o estado concreto bloqueia a transição e retorna erro HTTP apropriado.

---

## 3. Funcionalidade 2 — Histórico e Reversão de Operações (Opção 2.6)

### 3.1 Problema de Projeto Identificado

Na implementação atual, as operações de envio e resgate estão acopladas diretamente aos métodos procedurais de serviço e às entidades de transação:

* [`TransacaoController.java`](../../../src/main/java/br/pucminas/moedaestudantil/controller/TransacaoController.java) invoca diretamente `transacaoService.enviarMoedas(...)` e `transacaoService.resgatarVantagem(...)`, sem nenhum objeto intermediário que represente a operação em si (quem solicitou, payload, estado de processamento, protocolo ou vínculo de reversão).
* [`Transacao.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/Transacao.java) possui apenas duas subclasses concretas (`TransferenciaMoedas` e `ResgateVantagem`) mapeadas com `@Inheritance(strategy = InheritanceType.JOINED)` e `@DiscriminatorColumn(name = "tipo_transacao")`. Não existe representação para operação compensatória/estorno nem histórico de solicitações rejeitadas ou canceladas antes da efetivação.
* Os perfis existentes em [`Usuario.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/Usuario.java) e [`UsuarioSessao.java`](../../../src/main/java/br/pucminas/moedaestudantil/dto/UsuarioSessao.java) são apenas `ALUNO`, `PROFESSOR` e `EMPRESA`; não há papel administrativo ou mecanismo desacoplado de auditoria para aprovar estornos e registrar operações compensatórias sem apagar o histórico financeiro.

**Problema central:** Como executar, auditar, consultar, cancelar (quando ainda não efetivada) e estornar (via operação compensatória imutável) operações de moedas de forma uniforme e independente do solicitante ou executor?

### 3.2 Responsabilidades Envolvidas

| Participante / Classe | Tipo de Responsabilidade | Descrição Objetiva |
|---|---|---|
| `TransacaoController` / `OperacaoController` | **Doing** (*Controller*) | Recebe solicitações de envio, resgate, consulta de histórico (`/api/operacoes`), cancelamento (`/cancelar`) e estorno administrativo (`/estornar`). |
| `GerenciadorOperacoesInvoker` | **Doing** (*Pure Fabrication / Indirection*) | Recebe qualquer `OperacaoMoedaCommand`, cria e persiste o `RegistroOperacao`, controla o ciclo de execução/cancelamento e invoca validação, execução e estorno. |
| `OperacaoMoedaCommand` (Interface) e Comandos Concretos | **Doing** (*Polymorphism*) | Encapsulam a operação de negócio (`EnviarMoedasCommand`, `ResgatarVantagemCommand`, `EstornoOperacaoCommand`) com métodos `validar()`, `executar()` e `criarCompensacao()`. |
| `RegistroOperacao` | **Knowing + Doing** (*Information Expert*) | Armazena protocolo, tipo de operação, solicitante (`solicitanteId`, `perfilSolicitante`), payload JSON, `StatusOperacao`, timestamps, `transacaoOriginalId` e `transacaoCompensatoriaId`. |
| `OperacaoCompensatoria` (`extends Transacao`) | **Knowing** | Subclasse de [`Transacao`](../../../src/main/java/br/pucminas/moedaestudantil/model/Transacao.java) (`@DiscriminatorValue("ESTORNO")`) que registra o lançamento inverso no extrato sem apagar a transação original. |
| `Professor`, `Aluno` e `ResgateVantagem` (Receivers) | **Doing** (*Information Expert*) | Executam as alterações reais de saldo (`enviarMoedas`, `receberMoedas`, `debitarMoedas`) e validação de domínio quando acionados pelos comandos. |
| `UsuarioSessao` / `AuthInterceptor` | **Knowing + Doing** | Autenticam o token Bearer e restringem o estorno administrativo ao novo perfil `ADMINISTRADOR`. |

### 3.3 Padrões GRASP e GoF Selecionados e Justificativa Técnica

| Padrão | Categoria | Aplicação no Sistema | Justificativa Técnica |
|---|---|---|---|
| **Pure Fabrication** | GRASP | `GerenciadorOperacoesInvoker` e `RegistroOperacao` não são entidades naturais do domínio inicial de moedas, mas são criados especificamente para orquestração, fila/registro e trilha de auditoria. | Evita sobrecarregar `Professor`, `Aluno` ou `TransacaoService` com preocupações transversais de log, protocolo, cancelamento e auditoria. |
| **Indirection** | GRASP | `TransacaoController` → `GerenciadorOperacoesInvoker` → `OperacaoMoedaCommand` → Entidades de Domínio. | Desacopla quem solicita a operação (Professor, Aluno ou Administrador) de quem conhece os detalhes de execução e reversão. |
| **Information Expert** | GRASP | `RegistroOperacao` centraliza metadados da operação e histórico de transições; `OperacaoCompensatoria` registra a referência `transacaoOriginal` e o motivo do estorno. | Mantém as regras de elegibilidade de cancelamento (antes da efetivação) e rastreabilidade contábil junto aos dados históricos da própria operação. |
| **Creator** | GRASP | `GerenciadorOperacoesInvoker` cria `RegistroOperacao`; `EstornoOperacaoCommand` cria a entidade `OperacaoCompensatoria` vinculada à transação original. | Quem coordena a execução possui todos os parâmetros, o solicitante autenticado e o resultado da transação para construir o registro auditável. |
| **Polymorphism** | GRASP | Todos os comandos implementam `OperacaoMoedaCommand` (`validar()`, `executar()`, `criarCompensacao()`). | O `Invoker` trata envio de moedas, resgate e estorno de forma uniforme, sem `if/else` por tipo de operação. |
| **Protected Variations** | GRASP | A interface `OperacaoMoedaCommand` e a tabela `registros_operacao` protegem consulta, cancelamento e auditoria contra novos tipos de movimentação (ex.: bônus de campanha). | Adicionar um novo comando no futuro exige apenas criar uma nova implementação sem alterar o mecanismo de histórico ou estorno. |
| **High Cohesion & Low Coupling** | GRASP | Cada comando concreto conhece apenas o seu caso de uso e seus repositórios/receivers específicos. | Classes pequenas, focadas e fáceis de testar isoladamente. |
| **Command** | GoF (Comportamental) | `OperacaoMoedaCommand` (*Command*), `EnviarMoedasCommand` / `ResgatarVantagemCommand` / `EstornoOperacaoCommand` (*ConcreteCommand*), `GerenciadorOperacoesInvoker` (*Invoker*), `Professor`/`Aluno`/`TransacaoService` (*Receivers*). | Reifica operações de negócio como objetos de primeira classe, viabilizando registro prévio, execução padronizada, cancelamento antes da efetivação, histórico consultável e reversão compensatória auditável. |

### 3.4 Integração com a Arquitetura Existente

1. **Hierarquia `Transacao` e Auditoria (`model/`)**:
   * Aproveitar a estratégia `@Inheritance(strategy = InheritanceType.JOINED)` já presente em [`Transacao.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/Transacao.java) para adicionar a subclasse `OperacaoCompensatoria` (`@Table(name = "operacoes_compensatorias")`, `@DiscriminatorValue("ESTORNO")`), contendo `transacaoOriginal` (`@OneToOne` / `@ManyToOne` para `Transacao`), `administradorId`, `motivoEstorno` e `usuarioCreditadoId`/`usuarioDebitadoId`.
   * Criar a entidade `RegistroOperacao` (`@Table(name = "registros_operacao")`) com `protocolo` (UUID/código legível), `tipoOperacao` (`ENVIO_MOEDAS`, `RESGATE_VANTAGEM`, `ESTORNO`), `status` (`StatusOperacao`), `solicitanteId`, `perfilSolicitante`, `payloadResumo`, `motivoStatus`, `criadoEm`, `efetivadoEm`, `transacaoOriginalId` e `transacaoCompensatoriaId`.
2. **Pacote de Comandos (`service/command/`)**:
   * `OperacaoMoedaCommand`: interface com `TipoOperacao getTipo()`, `void validar()`, `Transacao executar()`, `OperacaoCompensatoria criarCompensacao(Long adminId, String motivo)`.
   * `EnviarMoedasCommand`: encapsula envio professor → aluno (`RN05`, `RN06`); na compensação, valida se o aluno ainda possui saldo suficiente para devolução ao professor e cria `OperacaoCompensatoria` mantendo `TransferenciaMoedas` intacta.
   * `ResgatarVantagemCommand`: encapsula resgate aluno → vantagem (`RN09`, `RN10`); na compensação, verifica elegibilidade (resgate não consolidado definitivamente ou estorno administrativo excepcional), invalida o cupom e devolve moedas ao aluno.
   * `GerenciadorOperacoesInvoker`: componente Spring `@Service` responsável por registrar (`Registrada`), permitir cancelamento antes da efetivação (`Cancelada`), validar/executar (`Rejeitada` ou `Efetivada`) e processar estornos administrativos (`EstornoSolicitado` → `Estornada` ou retorno a `Efetivada`).
3. **Perfis, Segurança e Endpoints REST (`config/`, `dto/`, `controller/`)**:
   * **Introdução do perfil `ADMINISTRADOR`**: atualmente o sistema contempla `ALUNO`, `PROFESSOR` e `EMPRESA` em `Usuario` e `UsuarioSessao`. Para suportar o requisito *"executar operações administrativas de estorno"*, deve-se adicionar a subclasse/perfil `ADMINISTRADOR` (ou papel administrativo explícito verificado via `sessao.exigirTipo("ADMINISTRADOR")`), mantendo o [`AuthInterceptor`](../../../src/main/java/br/pucminas/moedaestudantil/config/AuthInterceptor.java) como barreira única de autenticação.
   * **Novos endpoints previstos**:
     * `GET /api/operacoes` — consulta histórico filtrado por perfil (usuário vê suas próprias operações; `ADMINISTRADOR` consulta o log global).
     * `POST /api/operacoes/{id}/cancelar` — solicita cancelamento de operação ainda no estado `Registrada` (não efetivada).
     * `POST /api/operacoes/{id}/solicitar-estorno` — registra solicitação de revisão para operação `Efetivada`.
     * `POST /api/operacoes/{id}/estornar` — exclusivo `ADMINISTRADOR`; aprova ou recusa o estorno, gerando `OperacaoCompensatoria` sem excluir a transação original.
   * [`TransacaoDTO`](../../../src/main/java/br/pucminas/moedaestudantil/dto/TransacaoDTO.java) passa a reconhecer `instanceof OperacaoCompensatoria` no extrato (`tipo = "ESTORNO"`), exibindo a referência à transação original estornada.

```mermaid
classDiagram
    class Transacao {
        <<abstract>>
        -Long id
        -LocalDateTime dataHora
        -int valor
    }
    class TransferenciaMoedas
    class ResgateVantagem
    class OperacaoCompensatoria {
        -Transacao transacaoOriginal
        -Long administradorId
        -String motivoEstorno
    }
    class RegistroOperacao {
        -Long id
        -String protocolo
        -TipoOperacao tipoOperacao
        -StatusOperacao status
        -Long solicitanteId
        -Long transacaoOriginalId
        -Long transacaoCompensatoriaId
    }
    class OperacaoMoedaCommand {
        <<interface>>
        +validar()
        +executar() Transacao
        +criarCompensacao(Long adminId, String motivo) OperacaoCompensatoria
    }
    class EnviarMoedasCommand
    class ResgatarVantagemCommand
    class GerenciadorOperacoesInvoker {
        +registrar(OperacaoMoedaCommand, UsuarioSessao) RegistroOperacao
        +executar(Long registroId) RegistroOperacao
        +cancelarAntesEfetivacao(Long registroId, UsuarioSessao) RegistroOperacao
        +estornarAdministrativamente(Long registroId, Long adminId, String motivo) RegistroOperacao
    }

    Transacao <|-- TransferenciaMoedas
    Transacao <|-- ResgateVantagem
    Transacao <|-- OperacaoCompensatoria
    OperacaoCompensatoria --> Transacao : referencia original
    GerenciadorOperacoesInvoker --> OperacaoMoedaCommand : invoca
    GerenciadorOperacoesInvoker --> RegistroOperacao : persiste e atualiza
    OperacaoMoedaCommand <|.. EnviarMoedasCommand
    OperacaoMoedaCommand <|.. ResgatarVantagemCommand
```

### 3.5 Diagrama de Estados — `RegistroOperacao`

* **Arquivo SVG:** [`diagrama-estados-operacao.svg`](diagrama-estados-operacao.svg)
* **Código PlantUML:** [`diagrama-estados-operacao.puml`](diagrama-estados-operacao.puml)

```mermaid
stateDiagram-v2
    [*] --> Registrada : registrar(Command) [usuário autenticado]

    Registrada --> Rejeitada : validar() [saldo insuficiente / dados inválidos / regra violada] / registrarMotivoRejeicao()
    Registrada --> Cancelada : solicitarCancelamento(solicitante) [operação não efetivada && autor] / encerrarSemEfeitoFinanceiro()
    Registrada --> Efetivada : executar() [pré-condições válidas] / command.executar(); vincularTransacaoOriginal()

    Efetivada --> EstornoSolicitado : solicitarEstorno(motivo) [elegível à revisão] / registrarJustificativa()
    EstornoSolicitado --> Efetivada : recusarEstorno(adminId, motivo) [regra impede reversão] / registrarRecusa()
    EstornoSolicitado --> Estornada : aprovarEstorno(adminId) [perfil == ADMINISTRADOR && saldo destinatário permite] / criarOperacaoCompensatoria(); ajustarSaldos()

    Rejeitada --> [*]
    Cancelada --> [*]
    Estornada --> [*]
```

#### Tabela de Transições Permitidas

| Estado Origem | Evento | Condição de Guarda | Ação / Efeito | Estado Destino |
|---|---|---|---|---|
| `[*] (Inicial)` | `registrar(command, sessao)` | Usuário autenticado via `AuthInterceptor` | Gera protocolo único, grava payload e autor em `RegistroOperacao` | `Registrada` |
| `Registrada` | `validar()` | Saldo insuficiente, motivo vazio ou entidade inexistente | Grava motivo da falha no registro sem alterar saldos | `Rejeitada` |
| `Registrada` | `solicitarCancelamento(sessao)` | `sessao.id() == solicitanteId` e operação ainda não efetivada | Marca como cancelada sem gerar lançamento em `transacoes` | `Cancelada` |
| `Registrada` | `executar()` | `command.validar()` aprovado | Executa `command.executar()`, persiste `Transacao` original e grava timestamp | `Efetivada` |
| `Efetivada` | `solicitarEstorno(motivo)` | Operação elegível à revisão administrativa e motivo informado | Registra pedido de estorno e notifica auditoria administrativa | `EstornoSolicitado` |
| `EstornoSolicitado` | `aprovarEstorno(adminId)` | Perfil `ADMINISTRADOR` e saldo do receptor cobre reversão | Cria `OperacaoCompensatoria` apontando para `transacaoOriginalId`, ajusta saldos e preserva original | `Estornada` |
| `EstornoSolicitado` | `recusarEstorno(adminId, motivo)` | Regras impedem reversão (ex.: moedas já gastas pelo aluno) | Registra justificativa da recusa e restaura status consolidado | `Efetivada` |

#### Transições Explicitamente Proibidas

* `Efetivada → Cancelada`: após movimentar saldos e gerar `Transacao`, não cabe cancelamento simples — apenas solicitação e execução administrativa de estorno compensatório.
* `Estornada → Efetivada` / `Estornada → Estornada`: uma operação estornada é terminal; não é permitido estornar duas vezes a mesma transação.
* `Rejeitada → Efetivada` / `Cancelada → Efetivada`: falhas ou operações canceladas antes da execução exigem um novo comando e novo `RegistroOperacao`.
* **Exclusão física (`DELETE`) da transação original:** proibida em qualquer estado para manter a integridade do histórico financeiro.

### 3.6 Diagrama de Visão Geral — Histórico e Reversão de Operações

* **Arquivo SVG:** [`diagrama-visao-geral-operacao.svg`](diagrama-visao-geral-operacao.svg)
* **Código PlantUML:** [`diagrama-visao-geral-operacao.puml`](diagrama-visao-geral-operacao.puml)

```mermaid
flowchart TD
    Inicio([Início]) --> Sol["Solicitante (Prof./Aluno): inicia envio ou resgate"]
    Sol --> Inv["Controller instancia Command e GerenciadorOperacoesInvoker registra (Registrada)"]
    Inv --> DecCanc{"Cancelada antes da efetivação?"}

    DecCanc -- Sim --> Canc["Fluxo Alternativo 1: Invoker marca Cancelada sem impacto nos saldos"]
    Canc --> Fim([Fim])

    DecCanc -- Não --> Val["Command: executa command.validar()"]
    Val --> DecVal{"Validação aprovada?"}

    DecVal -- Não --> Rej["Fluxo Alternativo 2: Invoker marca Rejeitada com motivo e retorna 400/409"]
    Rej --> Fim

    DecVal -- Sim --> Exec["Fluxo Principal: command.executar() altera saldos, salva Transacao e marca Efetivada"]
    Exec --> DecHist{"Ação sobre o histórico?"}

    DecHist -- "Consultar histórico" --> Cons["Fluxo Alternativo 3: GET /api/operacoes retorna histórico e compensações"]
    Cons --> Fim

    DecHist -- "Estorno administrativo" --> Admin["Administrador: POST /api/operacoes/{id}/estornar (EstornoOperacaoCommand)"]
    Admin --> DecEst{"Regras e saldo permitem compensação?"}
    DecEst -- Não --> RecEst["Fluxo Alternativo 4: Estorno recusado (409); RegistroOperacao volta a Efetivada"]
    RecEst --> Fim
    DecEst -- Sim --> Comp["Cria OperacaoCompensatoria ligada à original, ajusta saldos e marca Estornada"]
    Comp --> Fim
```

#### Descrição do Fluxo Principal e Fluxos Alternativos

* **Fluxo Principal (Registro → Validação → Efetivação):** O controlador instancia o `OperacaoMoedaCommand` adequado (`EnviarMoedasCommand` ou `ResgatarVantagemCommand`) e entrega ao `GerenciadorOperacoesInvoker`. O invoker persiste `RegistroOperacao` em `Registrada`, valida as pré-condições no domínio, executa a movimentação de moedas, persiste a `Transacao` original e atualiza o registro para `Efetivada`.
* **Fluxo Alternativo 1 — Cancelamento Antes da Efetivação:** Quando uma operação agendada/enfileirada ou em confirmação prévia ainda está em `Registrada`, o próprio solicitante pode cancelá-la via `POST /api/operacoes/{id}/cancelar`, encerrando o ciclo em `Cancelada` sem qualquer efeito financeiro.
* **Fluxo Alternativo 2 — Rejeição por Regra de Negócio:** Se `command.validar()` falhar (saldo insuficiente, aluno/vantagem inexistente, motivo em branco), o `Invoker` registra o erro em `Rejeitada`, preservando a evidência da tentativa no histórico.
* **Fluxo Alternativo 3 — Consulta de Histórico Auditável:** Usuários autenticados consultam suas operações e administradores consultam o histórico completo (`GET /api/operacoes`), visualizando status, protocolo e eventual vínculo entre transação original e compensatória.
* **Fluxo Alternativo 4 — Estorno Administrativo (Aprovado vs. Recusado):** Diante de solicitação de estorno sobre uma operação `Efetivada`, apenas um usuário com perfil `ADMINISTRADOR` pode decidir. Se o receptor ainda possuir saldo e a regra permitir, cria-se uma `OperacaoCompensatoria` apontando para `transacaoOriginalId`, os saldos são ajustados no sentido inverso e o registro vai para `Estornada`; caso contrário, o estorno é recusado e o registro retorna a `Efetivada`.

---

## 4. Funcionalidade 3 — Diferentes Políticas de Concessão de Benefícios (Opção 2.2)

### 4.1 Problema de Projeto Identificado

Na arquitetura atual, o valor de resgate de qualquer vantagem é rígido e estático:

* [`Vantagem.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/Vantagem.java) armazena apenas um inteiro fixo `custoMoedas`, sem suporte a regras variáveis de desconto percentual, desconto fixo em moedas, benefício progressivo por moedas acumuladas ou benefício especial por meta de pontuação/moedas recebidas.
* [`VantagemController.java`](../../../src/main/java/br/pucminas/moedaestudantil/controller/VantagemController.java) e [`VantagemService.java`](../../../src/main/java/br/pucminas/moedaestudantil/service/VantagemService.java) tratam exclusivamente dos dados básicos da vantagem (`nome`, `descricao`, `foto`, `custoMoedas`).
* [`TransacaoService.java`](../../../src/main/java/br/pucminas/moedaestudantil/service/TransacaoService.java) (linhas 92–94) debita diretamente `aluno.debitarMoedas(vantagem.getCustoMoedas())` e instancia `new ResgateVantagem(aluno, vantagem)` assumindo que o custo final é sempre igual ao custo base cadastrado.

**Problema central:** Como permitir que empresas parceiras configurem diferentes políticas de cálculo de benefícios (percentual, fixo em moedas, progressivo por acúmulo e especial por meta) e que novas políticas sejam adicionadas futuramente **sem modificar `TransacaoService` nem espalhar estruturas condicionais (`if/switch`)** pelo cálculo e aplicação dos descontos?

### 4.2 Responsabilidades Envolvidas

| Participante / Classe | Tipo de Responsabilidade | Descrição Objetiva |
|---|---|---|
| `PoliticaBeneficioController` / [`VantagemController`](../../../src/main/java/br/pucminas/moedaestudantil/controller/VantagemController.java) | **Doing** (*Controller*) | Recebe criação/ativação/suspensão/encerramento de políticas (`EMPRESA`) e simulação de custo final para o aluno (`ALUNO`). |
| `PoliticaBeneficio` | **Knowing + Doing** (*Information Expert*) | Armazena `tipoPolitica`, parâmetros configurados (`percentualDesconto`, `descontoFixoMoedas`, `moedasMinimasMeta`, `tetoDesconto`), vigência (`dataInicio`, `dataFim`), `status` e vínculo com a `EmpresaParceira`/`Vantagem`. |
| `CalculadoraBeneficioService` | **Doing** (*Indirection / Pure Fabrication*) | Seleciona a estratégia registrada no mapa Spring por `TipoPoliticaBeneficio` (ou `PoliticaPadraoStrategy` quando não houver política `Ativa`) e retorna o `ResultadoCalculoBeneficio`. |
| `PoliticaBeneficioStrategy` (Interface) e Estratégias Concretas | **Doing** (*Polymorphism*) | Implementam a regra própria de elegibilidade e cálculo (`DescontoPercentualStrategy`, `DescontoFixoMoedasStrategy`, `BeneficioProgressivoStrategy`, `BeneficioEspecialPontuacaoStrategy` e `PoliticaPadraoStrategy`). |
| [`Aluno`](../../../src/main/java/br/pucminas/moedaestudantil/model/Aluno.java) | **Knowing + Doing** | Fornece saldo atual e histórico de moedas recebidas (`recebimentos`) usados nas políticas progressivas/especiais, e executa `debitarMoedas(custoFinal)`. |
| `TransacaoService` | **Doing** (Orquestração) | Consulta `CalculadoraBeneficioService` antes de debitar moedas no resgate e registra o valor efetivamente cobrado e o benefício concedido em `ResgateVantagem`. |

### 4.3 Padrões GRASP e GoF Selecionados e Justificativa Técnica

| Padrão | Categoria | Aplicação no Sistema | Justificativa Técnica |
|---|---|---|---|
| **Polymorphism** | GRASP | `PoliticaBeneficioStrategy` declara `tipoSuportado()`, `isElegivel(aluno, politica)` e `calcular(aluno, vantagem, politica)`, com uma classe concreta por política. | Elimina `if/switch` sobre tipos de benefício dentro de `TransacaoService` e `ResgateVantagem`. |
| **Protected Variations** | GRASP | A interface `PoliticaBeneficioStrategy` isola o fluxo de resgate e de simulação contra mudanças nos algoritmos de cálculo ou criação de novas modalidades pela empresa. | Novas políticas são introduzidas como novas classes anotadas com `@Component`, sem alterar código cliente existente (princípio OCP). |
| **Information Expert** | GRASP | `PoliticaBeneficio` guarda parâmetros, vigência e estado; `Aluno` guarda saldo e `recebimentos`; cada estratégia conhece sua fórmula de cálculo. | Mantém cada regra junto aos dados necessários para avaliá-la, evitando lógica anêmica nos controllers. |
| **Indirection** | GRASP | `CalculadoraBeneficioService` intermedeia `TransacaoService` e as implementações de `PoliticaBeneficioStrategy`, indexadas em `Map<TipoPoliticaBeneficio, PoliticaBeneficioStrategy>` via injeção de dependências do Spring. | Desacopla totalmente a camada de transação da escolha dinâmica da estratégia ativa. |
| **Controller** | GRASP | `PoliticaBeneficioController` trata ações de ciclo de vida das políticas; `VantagemController` expõe simulação (`/api/vantagens/{id}/simular-beneficio`). | Preserva separação entre HTTP/validação de perfil e regras de negócio. |
| **Creator** | GRASP | `PoliticaBeneficioService` cria `PoliticaBeneficio` validando limites; `CalculadoraBeneficioService` cria o DTO/objeto de valor `ResultadoCalculoBeneficio`. | Quem valida parâmetros e executa o cálculo possui todos os dados para instanciar o resultado com consistência. |
| **High Cohesion & Low Coupling** | GRASP | Cada estratégia possui uma única responsabilidade matemática e regra de elegibilidade. | Facilita testes unitários independentes para cada regra de desconto/bônus sem precisar subir todo o fluxo de cupom/e-mail. |
| **Strategy** | GoF (Comportamental) | `CalculadoraBeneficioService` (*Context*), `PoliticaBeneficioStrategy` (*Strategy*) e `DescontoPercentualStrategy`, `DescontoFixoMoedasStrategy`, `BeneficioProgressivoStrategy`, `BeneficioEspecialPontuacaoStrategy`, `PoliticaPadraoStrategy` (*ConcreteStrategy*). | Permite intercambiar algoritmos de concessão de benefícios em tempo de execução conforme a vantagem e a empresa parceira, atendendo diretamente ao desafio da Opção 2.2. |

### 4.4 Integração com a Arquitetura Existente

1. **Modelo e Persistência (`model/` e `model/enums/`)**:
   * Criar `TipoPoliticaBeneficio` (`PADRAO`, `DESCONTO_PERCENTUAL`, `DESCONTO_FIXO_MOEDAS`, `BENEFICIO_PROGRESSIVO`, `BENEFICIO_ESPECIAL_META`) e `StatusPoliticaBeneficio` (`RASCUNHO`, `ATIVA`, `SUSPENSA`, `ENCERRADA`).
   * Criar a entidade `PoliticaBeneficio` (`@Table(name = "politicas_beneficio")`) vinculada a `EmpresaParceira`, com nome, descrição, `tipoPolitica`, `status`, parâmetros numéricos (`percentualDesconto`, `descontoFixoMoedas`, `faixaMoedasProgressivo`, `metaMoedasRecebidas`, `tetoDescontoMoedas`) e período (`dataInicio`, `dataFim`).
   * Adicionar em [`Vantagem.java`](../../../src/main/java/br/pucminas/moedaestudantil/model/Vantagem.java) relacionamento `@ManyToOne` opcional `politicaBeneficio` (quando `null` ou quando a política não estiver `ATIVA`, aplica-se `PoliticaPadraoStrategy` mantendo `100%` de retrocompatibilidade com a `RN08` e `RN09`).
   * Registrar em `ResgateVantagem` os campos de rastreabilidade (`custoOriginalMoedas`, `descontoAplicadoMoedas`, `politicaAplicadaResumo`) para preservar o histórico mesmo se a política for alterada ou encerrada no futuro.
2. **Pacote de Estratégias (`service/strategy/`)**:
   * `PoliticaBeneficioStrategy`: interface com `TipoPoliticaBeneficio getTipo()`, `boolean isElegivel(Aluno aluno, PoliticaBeneficio politica)` e `ResultadoCalculoBeneficio calcular(Aluno aluno, Vantagem vantagem, PoliticaBeneficio politica)`.
   * `DescontoPercentualStrategy`: reduz `custoMoedas` pelo percentual configurado, respeitando piso mínimo (`>= 1` moeda) e teto do sistema.
   * `DescontoFixoMoedasStrategy`: subtrai `descontoFixoMoedas` do custo base da vantagem (limitado ao teto configurado).
   * `BeneficioProgressivoStrategy`: calcula faixa de desconto proporcional ao total de moedas acumuladas pelo aluno.
   * `BeneficioEspecialPontuacaoStrategy`: concede condição diferenciada quando o aluno atinge a meta de moedas recebidas (`Aluno.getRecebimentos()`).
   * `PoliticaPadraoStrategy`: implementação *Null Object / Fallback* que retorna o custo integral sem desconto.
   * `CalculadoraBeneficioService`: recebe `List<PoliticaBeneficioStrategy>` no construtor (injeção automática do Spring), indexa em `EnumMap<TipoPoliticaBeneficio, PoliticaBeneficioStrategy>` e resolve sem `if/switch`.
3. **Controladores e Fluxo de Resgate (`controller/` e `service/`)**:
   * Novos endpoints em `PoliticaBeneficioController` (`/api/politicas-beneficio`, restritos a `EMPRESA` dona): `POST` (criar em `Rascunho`), `POST /{id}/ativar`, `POST /{id}/suspender`, `POST /{id}/reativar`, `POST /{id}/encerrar`, `GET`.
   * Novo endpoint em `VantagemController`: `GET /api/vantagens/{id}/simular-beneficio` (perfil `ALUNO`), permitindo visualizar o custo original, o desconto obtido e o custo final antes de confirmar o resgate.
   * Em `TransacaoService.resgatarVantagem(...)`, o débito passa a usar `resultado.custoFinalMoedas()` em vez de `vantagem.getCustoMoedas()` diretamente.

```mermaid
classDiagram
    class Vantagem {
        -Long id
        -String nome
        -int custoMoedas
        -PoliticaBeneficio politicaBeneficio
    }
    class PoliticaBeneficio {
        -Long id
        -TipoPoliticaBeneficio tipoPolitica
        -StatusPoliticaBeneficio status
        -Double percentualDesconto
        -Integer descontoFixoMoedas
        -Integer metaMoedasRecebidas
        -LocalDateTime dataInicio
        -LocalDateTime dataFim
        +ativar()
        +suspender(String motivo)
        +reativar()
        +encerrar()
    }
    class CalculadoraBeneficioService {
        -Map~TipoPoliticaBeneficio, PoliticaBeneficioStrategy~ estrategias
        +calcular(Aluno, Vantagem) ResultadoCalculoBeneficio
    }
    class PoliticaBeneficioStrategy {
        <<interface>>
        +getTipo() TipoPoliticaBeneficio
        +isElegivel(Aluno, PoliticaBeneficio) boolean
        +calcular(Aluno, Vantagem, PoliticaBeneficio) ResultadoCalculoBeneficio
    }
    class PoliticaPadraoStrategy
    class DescontoPercentualStrategy
    class DescontoFixoMoedasStrategy
    class BeneficioProgressivoStrategy
    class BeneficioEspecialPontuacaoStrategy

    Vantagem --> PoliticaBeneficio : opcional
    CalculadoraBeneficioService --> PoliticaBeneficioStrategy : seleciona via Map
    PoliticaBeneficioStrategy <|.. PoliticaPadraoStrategy
    PoliticaBeneficioStrategy <|.. DescontoPercentualStrategy
    PoliticaBeneficioStrategy <|.. DescontoFixoMoedasStrategy
    PoliticaBeneficioStrategy <|.. BeneficioProgressivoStrategy
    PoliticaBeneficioStrategy <|.. BeneficioEspecialPontuacaoStrategy
```

### 4.5 Diagrama de Estados — `PoliticaBeneficio`

* **Arquivo SVG:** [`diagrama-estados-politica-beneficio.svg`](diagrama-estados-politica-beneficio.svg)
* **Código PlantUML:** [`diagrama-estados-politica-beneficio.puml`](diagrama-estados-politica-beneficio.puml)

```mermaid
stateDiagram-v2
    [*] --> Rascunho : criarPolitica(empresa, tipo, parametros) [perfil == EMPRESA && parametrosValidos]

    Rascunho --> Ativa : ativar(empresaId) [dona && limitesPermitidos && vigenciaValida] / publicarPolitica()
    Rascunho --> Encerrada : descartar(empresaId) [empresa == dona] / arquivarRascunho()

    Ativa --> Suspensa : suspender(empresaId, motivo) [empresa == dona] / pausarAplicacaoEmResgates()
    Suspensa --> Ativa : reativar(empresaId) [dona && vigenciaValida] / retomarAplicacaoStrategy()

    Ativa --> Encerrada : encerrar() ou expirarVigencia() [dona || now() > dataFim] / reverterParaPadrao()
    Suspensa --> Encerrada : encerrar() ou expirarVigencia() [dona || now() > dataFim] / preservarHistorico()

    Encerrada --> [*]
```

#### Tabela de Transições Permitidas

| Estado Origem | Evento | Condição de Guarda | Ação / Efeito | Estado Destino |
|---|---|---|---|---|
| `[*] (Inicial)` | `criarPolitica(empresa, tipo, params)` | Perfil `EMPRESA` e parâmetros válidos | Cria `PoliticaBeneficio` em edição com tipo e regras configuradas | `Rascunho` |
| `Rascunho` | `ativar(empresaId)` | `empresaId == dona`, limites permitidos e `dataFim > now()` | Publica política e a torna elegível para o `CalculadoraBeneficioService` | `Ativa` |
| `Rascunho` | `descartar(empresaId)` | `empresaId == dona` | Arquiva rascunho sem aplicá-lo a nenhum resgate | `Encerrada` |
| `Ativa` | `suspender(empresaId, motivo)` | `empresaId == dona` e motivo informado | Pausa aplicação em novos resgates; sistema volta a usar `PoliticaPadraoStrategy` | `Suspensa` |
| `Suspensa` | `reativar(empresaId)` | `empresaId == dona` e `now() <= dataFim` | Retoma aplicação automática da estratégia nas simulações e resgates | `Ativa` |
| `Ativa` / `Suspensa` | `encerrar(empresaId)` / `expirarVigencia()` | `empresaId == dona` ou `now() > dataFim` | Congela parâmetros históricos e desvincula uso futuro | `Encerrada` |

#### Transições Explicitamente Proibidas

* `Encerrada → Ativa` / `Encerrada → Suspensa` / `Encerrada → Rascunho`: política encerrada é terminal para preservar auditoria de resgates anteriores.
* Aplicação direta de política em `Rascunho` ou `Suspensa` no resgate: o cálculo deve recorrer automaticamente à `PoliticaPadraoStrategy`.
* Ativação com parâmetros fora dos limites definidos (ex.: desconto maior que o custo ou percentual `<= 0` / `> 100%`): bloqueada antes da transição para `Ativa`.

### 4.6 Diagrama de Visão Geral — Políticas de Concessão de Benefícios

* **Arquivo SVG:** [`diagrama-visao-geral-politica-beneficio.svg`](diagrama-visao-geral-politica-beneficio.svg)
* **Código PlantUML:** [`diagrama-visao-geral-politica-beneficio.puml`](diagrama-visao-geral-politica-beneficio.puml)

```mermaid
flowchart TD
    Inicio([Início]) --> Emp["Empresa: configura e envia POST /api/politicas-beneficio"]
    Emp --> ValConf{"Parâmetros e limites válidos?"}
    ValConf -- Não --> ErrConf["Fluxo Alternativo 1: HTTP 400/422 (política não ativada)"]
    ErrConf --> Fim([Fim])
    ValConf -- Sim --> SalvaPol["Sistema: persiste PoliticaBeneficio (Ativa) e associa à Vantagem"]

    SalvaPol --> Aluno["Aluno: simula (/simular-beneficio) ou solicita resgate (/resgates)"]
    Aluno --> TemPol{"Há política Ativa vigente?"}
    TemPol -- Não --> Padrao["Fluxo Alternativo 2: usa PoliticaPadraoStrategy (custo integral)"]
    TemPol -- Sim --> Sel["CalculadoraBeneficioService seleciona Strategy no Map por Tipo"]
    Sel --> Eleg{"Aluno atende critérios da política?"}
    Eleg -- Não --> Inel["Fluxo Alternativo 3: aplica custo integral com justificativa"]
    Eleg -- Sim --> Calc["Fluxo Principal: strategy.calcular(...) calcula desconto/bônus e custo final"]

    Padrao --> Saldo
    Inel --> Saldo
    Calc --> Saldo{"Aluno possui saldo >= custo final?"}
    Saldo -- Não --> ErrSaldo["Fluxo Alternativo 4: IllegalStateException (HTTP 409)"]
    ErrSaldo --> Fim
    Saldo -- Sim --> Debita["Debita custo final do Aluno e registra memória do benefício no ResgateVantagem"]
    Debita --> Fim
```

#### Descrição do Fluxo Principal e Fluxos Alternativos

* **Fluxo Principal (Configuração → Seleção Dinâmica → Concessão):** A empresa parceira cadastra e ativa uma `PoliticaBeneficio` escolhendo uma das modalidades suportadas (percentual, fixo, progressivo ou especial por meta). Quando o aluno simula ou solicita o resgate de uma vantagem, `CalculadoraBeneficioService` localiza a `PoliticaBeneficioStrategy` correspondente no mapa injetado pelo Spring, confirma a elegibilidade do aluno, calcula o custo final reduzido e prossegue para o débito em moedas e registro no `ResgateVantagem`.
* **Fluxo Alternativo 1 — Parâmetros ou Limites Inválidos:** Na tentativa de cadastrar ou ativar política com percentual inválido, desconto negativo ou acima do teto permitido, o sistema rejeita com HTTP `400`/`422` antes de ativá-la.
* **Fluxo Alternativo 2 — Vantagem sem Política Ativa:** Quando a vantagem não possui política associada ou a política está em `Rascunho`, `Suspensa` ou `Encerrada`, aplica-se `PoliticaPadraoStrategy` com o valor integral de `custoMoedas`.
* **Fluxo Alternativo 3 — Aluno Não Elegível aos Critérios:** Em políticas condicionais (ex.: progressiva ou por meta de moedas recebidas), se o aluno ainda não atingiu o critério mínimo, `isElegivel(...)` retorna `false` e o custo integral é mantido com mensagem explicativa na simulação.
* **Fluxo Alternativo 4 — Saldo Insuficiente para o Custo Final:** Mesmo após eventual redução pelo benefício, se `aluno.saldoMoedas < custoFinalMoedas`, o resgate é recusado com HTTP `409` sem alteração de saldo.

---

## 5. Integração Arquitetural das Três Funcionalidades na Release 3

As três funcionalidades selecionadas foram modeladas para operar de forma **ortogonal e complementar** dentro do mesmo núcleo de transações do sistema:

| Etapa do Fluxo | Funcionalidade Responsável | Padrão GoF | Responsabilidade na Execução |
|---|---|---|---|
| **1. Cálculo do Benefício** | **Opção 2.2** — Políticas de Benefícios | **Strategy** | `CalculadoraBeneficioService` calcula o custo final em moedas e os benefícios adicionais aplicáveis ao aluno. |
| **2. Auditoria e Execução** | **Opção 2.6** — Histórico e Reversão | **Command** | `GerenciadorOperacoesInvoker` registra `RegistroOperacao` (`Registrada`), executa `ResgatarVantagemCommand` (`Efetivada`) e permite cancelamento prévio ou estorno compensatório (`OperacaoCompensatoria`). |
| **3. Ciclo de Vida do Cupom/Resgate** | **Opção 2.3** — Ciclo de Vida dos Resgates | **State** | `ResgateVantagem` evolui por `EstadoSolicitado` → `EstadoAguardandoUtilizacao` → `EstadoConfirmado` / `EstadoCancelado` / `EstadoExpirado`, bloqueando transições inválidas. |

```mermaid
flowchart LR
    Req["Requisição do Aluno / Professor"] --> Cmd["Op. 2.6: GoF Command\n(Invoker + RegistroOperacao)"]
    Cmd --> Strat["Op. 2.2: GoF Strategy\n(CalculadoraBeneficioService)"]
    Strat --> State["Op. 2.3: GoF State\n(ResgateVantagem + EstadoResgate)"]
    State --> Hist["Extrato e Auditoria Imutável\n(Transacao + OperacaoCompensatoria)"]
```
