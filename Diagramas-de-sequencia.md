## Caso de Uso 1: Cadastrar Eleitores e Candidatos

```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg

    ADM->>UEg: Selecionar "Gerenciar Cadastros"
    UEg-->>ADM: Exibe opções de cadastro

    ADM->>UEg: Escolher "Cadastrar Eleitor" ou "Cadastrar Candidato"
    UEg-->>ADM: Exibe formulário de cadastro

    ADM->>UEg: Preencher dados (CPF/Nome ou Cargo/Nome/Apelido/Número/Foto)
    UEg->>UEg: Validar duplicidade (CPF ou Número)
    alt Dados válidos
        UEg->>UEg: Gravar novo cadastro
        UEg-->>ADM: Mensagem de sucesso
    else Dados inválidos ou duplicados
        UEg-->>ADM: Exibe mensagem de erro
    end
````

## Caso de uso 2: Modificar Eleitores e Candidatos

```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg

    ADM->>UEg: Selecionar "Gerenciar Cadastros"
    UEg-->>ADM: Exibe opções de cadastro

    ADM->>UEg: Escolher "Modificar Eleitor" ou "Modificar Candidato"
    UEg-->>ADM: Solicita critério de busca (CPF/Número/Nome)

    ADM->>UEg: Informar critério de busca
    UEg->>UEg: Buscar registro correspondente
    
    alt Registro encontrado
        UEg-->>ADM: Exibe formulário com dados preenchidos
        ADM->>UEg: Alterar dados e salvar modificações
        UEg->>UEg: Validar e atualizar registro
        UEg-->>ADM: Mensagem de sucesso
    else Registro não encontrado
        UEg-->>ADM: Exibe mensagem de erro (registro não localizado)
    end

```` 
## Caso de Uso 3: Cadastrar UEv's
```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg

    ADM->>UEg: Acessar função de gerenciamento de UEv's
    UEg-->>ADM: Exibe interface de gerenciamento

    ADM->>UEg: Selecionar "Registrar Nova UEv"
    UEg-->>ADM: Solicita informações de identificação

    ADM->>UEg: Preencher dados (e.g., número de série)
    UEg->>UEg: Validar unicidade dos dados e criar registro
    alt Dados válidos
        UEg-->>ADM: Mensagem de sucesso (UEv registrada)
    else Dados inválidos ou já existentes
        UEg-->>ADM: Exibe mensagem de erro
    end
```` 
## Caso de Uso 4: Preparação para Votação
```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg
    participant UEv as UEv

    ADM->>UEg: Acessar "Preparação de Urnas"
    UEg-->>ADM: Exibe lista de UEvs cadastradas

    ADM->>UEg: Selecionar UEvs e listas de eleitores
    UEg-->>ADM: Confirmação da seleção

    ADM->>UEg: Comandar "Carga de Dados em Lote"
    UEg->>UEv: Enviar pacotes de dados
    Note over UEv: Recebe dados e configura-se internamente
    UEv-->>UEg: Confirmação de recebimento e status
    UEg-->>ADM: Mensagem de "Carga de dados concluída"

    ADM->>UEg: Comandar "Iniciar Votação"
    UEg->>UEv: Enviar comando de ativação
    Note over UEv: Inicia o período de votação
    UEv-->>UEg: Confirmação de ativação
    UEg-->>ADM: Mensagem de "Votação iniciada"
````
## Caso de Uso 5: Votar
```mermaid
sequenceDiagram
    actor Eleitor as Eleitor
    participant UEv as UEv
    participant UEg as Sistema UEg

    Eleitor->>UEv: Digitar CPF
    UEv->>UEv: Validar CPF
    alt Eleitor Autorizado
        UEv-->>Eleitor: Exibir interface de votação
        Eleitor->>UEv: Votar para cada cargo
        Note over UEv: Armazena votos temporariamente
        Eleitor->>UEv: Finalizar votação
        UEv-->>Eleitor: Exibir "FIM"
        UEv->>UEg: Enviar resultados e status do eleitor
        UEg->>UEg: Gravar voto e atualizar status do eleitor
        UEg-->>UEv: Confirmação de recebimento
    else Eleitor Não Autorizado
        UEv-->>Eleitor: Exibir mensagem de erro
    end


````

## Caso de Uso 6: Verificar Votos
```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg
    participant UEv as UEv

    ADM->>UEg: Iniciar procedimento de "Apuração"
    UEg->>UEv: Comandar encerramento e transmissão de boletins
    Note over UEv: Computa resultados e prepara dados
    UEv-->>UEg: Enviar boletim de urna (votos totais)
    UEg->>UEg: Consolidar dados de todas as UEvs
    UEg-->>ADM: Mensagem de "Apuração concluída"

    ADM->>UEg: Solicitar relatórios
    UEg-->>ADM: Exibir relatórios e gráficos

````