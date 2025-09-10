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
````

## Caso de uso 2

```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg
    participant DB as Banco de Dados

    ADM->>UEg: Selecionar "Modificar Cadastros"
    UEg-->>ADM: Exibe opções de busca

    ADM->>UEg: Buscar registro (CPF ou Número/Nome)
    UEg->>DB: Consultar registro
    alt Registro encontrado
        DB-->>UEg: Retorna dados
        UEg-->>ADM: Exibe formulário preenchido

        ADM->>UEg: Alterar dados e confirmar
        UEg->>DB: Validar alterações
        alt Alterações válidas
            DB-->>UEg: OK
            UEg->>DB: Atualizar registro
            DB-->>UEg: Confirmação
            UEg-->>ADM: Mensagem de sucesso
        else Alterações inválidas
            DB-->>UEg: Erro de validação
            UEg-->>ADM: Exibe mensagem de erro
        end
    else Registro não encontrado
        DB-->>UEg: Nenhum resultado
        UEg-->>ADM: Exibir mensagem "Cadastro não localizado"
    end

```` 
# Caso de Uso 3
```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg
    participant DB as Banco de Dados

    ADM->>UEg: Acessar função de gerenciamento de hardware/UEvs
    UEg-->>ADM: Exibe opções de UEv
    ADM->>UEg: Selecionar "Registrar Nova UEv"
    UEg-->>ADM: Solicita informações de identificação (ex: número de série)
    
    ADM->>UEg: Inserir dados da UEv
    UEg->>DB: Validar dados (ex: duplicidade de número de série)
    alt Dados válidos
        DB-->>UEg: Registro válido
        UEg->>DB: Criar novo registro de UEv e gerar ID
        DB-->>UEg: Confirmação do registro
        UEg-->>ADM: Mensagem de sucesso
    else Dados inválidos ou duplicados
        DB-->>UEg: Erro de validação
        UEg-->>ADM: Exibir mensagem de erro
    end
```` 
