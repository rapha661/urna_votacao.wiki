## Caso de Uso 1

```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg
    participant DB as Banco de Dados

    ADM->>UEg: Selecionar "Gerenciar Cadastros"
    UEg-->>ADM: Exibe opções de cadastro

    ADM->>UEg: Escolher "Cadastrar Eleitor" ou "Cadastrar Candidato"
    UEg-->>ADM: Exibe formulário de cadastro

    ADM->>UEg: Preencher dados (CPF/Nome ou Cargo/Nome/Apelido/Número/Foto)
    UEg->>DB: Validar duplicidade (CPF ou Número)
    alt Dados válidos
        DB-->>UEg: Registro válido
        UEg->>DB: Gravar novo cadastro
        DB-->>UEg: Confirmação
        UEg-->>ADM: Mensagem de sucesso
    else Dados inválidos ou duplicados
        DB-->>UEg: Erro de duplicidade
        UEg-->>ADM: Exibe mensagem de erro
    end
