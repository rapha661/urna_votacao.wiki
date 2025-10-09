```Mermaid
stateDiagram-v2
    direction TB
    [*] --> Autenticado
    Autenticado --> GerenciarCadastros : ADM acessa o sistema
    GerenciarCadastros --> EscolherTipoCadastro : Seleciona "Adicionar Eleitor" ou "Adicionar Candidato"
    EscolherTipoCadastro --> ExibirFormulario : Sistema mostra formulário correspondente
    ExibirFormulario --> PreencherDados : ADM preenche dados
    PreencherDados --> SalvarRegistro : ADM confirma e salva
    SalvarRegistro --> VerificarDuplicidade

    VerificarDuplicidade --> ExibirErro : [Duplicado]
    ExibirErro --> GerenciarCadastros : ADM retorna à tela principal

    VerificarDuplicidade --> ConfirmarCadastro : [Não Duplicado]
    ConfirmarCadastro --> [*]
````