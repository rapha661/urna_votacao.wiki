# Caso de Uso 1 - Cadastrar Eleitores e Candidatos

```mermaid
stateDiagram
  direction TB
  state VerificarDuplicidade <<choice>>
  [*] --> Autenticado
  Autenticado --> GerenciarCadastros:ADM acessa o sistema
  GerenciarCadastros --> EscolherTipoCadastro:Seleciona "Adicionar Eleitor" ou "Adicionar Candidato"
  EscolherTipoCadastro --> ExibirFormulario:Sistema mostra formulário
  ExibirFormulario --> PreencherDados:ADM preenche dados
  PreencherDados --> VerificarDuplicidade:Verifica se registro já existe
  VerificarDuplicidade --> ExibirErro:Duplicado
  ExibirErro --> GerenciarCadastros:Retorna à tela principal
  VerificarDuplicidade --> SalvarRegistro:Não duplicado
  SalvarRegistro --> ConfirmarCadastro:Sistema confirma o cadastro
  ConfirmarCadastro --> [*]
````
# Caso de Uso 2 - Modificar Eleitores e Candidatos

```mermaid
stateDiagram
  direction TB
  state VerificarResultado <<choice>>
  [*] --> Autenticado
  Autenticado --> BuscarCadastro:ADM busca eleitor/candidato
  BuscarCadastro --> VerificarResultado:Verifica se registro foi encontrado
  VerificarResultado --> ExibirErro:Não encontrado
  ExibirErro --> BuscarCadastro
  VerificarResultado --> EditarCadastro:Encontrado
  EditarCadastro --> ExibirFormulario:Sistema mostra dados preenchidos
  ExibirFormulario --> AlterarDados:ADM altera informações
  AlterarDados --> SalvarAlteracoes:ADM salva modificações
  SalvarAlteracoes --> ConfirmarAtualizacao:Sistema confirma atualização
  ConfirmarAtualizacao --> [*]
````

# Caso de Uso 3 - Cadastrar UEv's

```mermaid
stateDiagram
  direction TB
  state ValidarDados <<choice>>
  [*] --> Autenticado
  Autenticado --> GerenciarUEv:ADM acessa função de gerenciamento
  GerenciarUEv --> RegistrarUEv:Seleciona "Registrar Nova UEv"
  RegistrarUEv --> InserirDados:Sistema solicita número de série
  InserirDados --> ValidarDados:Sistema valida informações
  ValidarDados --> ErroValidacao:[Dados inválidos]
  ErroValidacao --> InserirDados
  ValidarDados --> CriarRegistro:[Dados válidos]
  CriarRegistro --> ConfirmarCadastro:Sistema gera ID e confirma registro
  ConfirmarCadastro --> [*]
````

# Caso de Uso 4 - Preparação para Votação

```mermaid
stateDiagram
  direction TB
  state VerificarStatus <<choice>>
  [*] --> Autenticado
  Autenticado --> AcessarPreparacao:ADM acessa "Preparação de Urnas"
  AcessarPreparacao --> SelecionarUEvs:Seleciona até 100 UEvs
  SelecionarUEvs --> AssociarEleitores:Associa lista de eleitores a cada UEv
  AssociarEleitores --> ComandarCarga:ADM executa "Carga de Dados em Lote"
  ComandarCarga --> TransferirPacotes:UEvs recebem pacotes de dados
  TransferirPacotes --> VerificarStatus:Sistema monitora status de carga
  VerificarStatus --> FalhaCarga:[Falha em alguma UEv]
  FalhaCarga --> TransferirPacotes
  VerificarStatus --> IniciarVotacao:[Todas carregadas]
  IniciarVotacao --> ConfirmarInicio:Sistema ativa votação simultânea
  ConfirmarInicio --> [*]
````

# Caso de Uso 5 - Votar

```mermaid
stateDiagram
  direction TB
  state VerificarAutorizacao <<choice>>
  state ProximoCargo <<choice>>
  [*] --> IniciarVotacao
  IniciarVotacao --> DigitarCPF:Eleitor insere CPF
  DigitarCPF --> VerificarAutorizacao:Sistema verifica CPF
  VerificarAutorizacao --> ExibirErro:Não autorizado
  ExibirErro --> [*]
  VerificarAutorizacao --> ExibirIdentidade:Autorizado
  ExibirIdentidade --> ConfirmarIdentidade:Eleitor confirma
  ConfirmarIdentidade --> ExibirCargo:UEv mostra cargo
  ExibirCargo --> EscolherOpcao:Eleitor escolhe voto
  EscolherOpcao --> ConfirmarVoto:Confirma escolha
  ConfirmarVoto --> ProximoCargo:Há próximo cargo?
  ProximoCargo --> ExibirCargo:Sim
  ProximoCargo --> ExibirFim:Não
  ExibirFim --> EmitirSom:UEv mostra “FIM” e emite som
  EmitirSom --> EnviarResultados:UEv envia votos à UEg
  EnviarResultados --> AtualizarStatus:Marca eleitor como "votou"
  AtualizarStatus --> [*]
````

# Caso de Uso 6 - Verificar Votos

```mermaid
stateDiagram
  direction TB
  state VerificarConsolidados <<choice>>
  [*] --> Autenticado
  Autenticado --> IniciarApuracao:ADM inicia apuração
  IniciarApuracao --> EncerrarUEvs:Sistema encerra urnas e solicita boletins
  EncerrarUEvs --> ReceberResultados:UEvs enviam resultados
  ReceberResultados --> ConsolidarDados:UEg compila resultados
  ConsolidarDados --> VerificarConsolidados:Todos os dados recebidos?
  VerificarConsolidados --> GerarRelatorios:Sim
  VerificarConsolidados --> AguardarResultados:Não
  AguardarResultados --> ReceberResultados
  GerarRelatorios --> FinalizarProcesso:ADM gera relatórios e gráficos
  FinalizarProcesso --> [*]










