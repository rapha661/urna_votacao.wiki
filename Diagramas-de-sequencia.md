## Caso de Uso 1: Cadastrar Eleitores e Candidatos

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

## Caso de uso 2: Modificar Eleitores e Candidatos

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
## Caso de Uso 3: Cadastrar UEv's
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
## Caso de Uso 4: Preparação para Votação
```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg
    participant DB as Banco de Dados
    participant UEv as Urna Eletrônica de Votação

    ADM->>UEg: Acessar área de "Preparação de Urnas"
    UEg-->>ADM: Exibe opções de UEvs disponíveis

    ADM->>UEg: Selecionar grupo de UEvs (até 100)
    UEg->>DB: Consultar informações das UEvs selecionadas
    DB-->>UEg: Retorna dados das UEvs
    UEg-->>ADM: Confirma seleção das UEvs

    loop Para cada UEv selecionada
        ADM->>UEg: Associar lista de eleitores (CPF)
        UEg->>DB: Validar eleitores e dados
        DB-->>UEg: Confirmação
    end

    ADM->>UEg: Comandar "Carga de Dados em Lote"
    UEg->>UEv: Enviar pacotes de dados individuais para cada urna
    loop Monitoramento
        UEv-->>UEg: Status de carga de cada UEv
    end
    UEg-->>ADM: Confirmação de todas UEvs carregadas

    ADM->>UEg: Comando "Iniciar Votação"
    UEg->>UEv: Ativar votação simultaneamente em todas as UEvs
    UEv-->>UEg: Confirmação de ativação
    UEg-->>ADM: Mensagem "Votação iniciada com sucesso"
````
## Caso de Uso 5: Votar
```mermaid
sequenceDiagram
    actor Eleitor as Eleitor
    participant UEv as Urna Eletrônica de Votação
    participant UEg as Sistema UEg
    participant DB as Banco de Dados

    %% Etapa de identificação do eleitor (inserção do CPF)
    Eleitor->>UEv: Digitar CPF na urna
    UEv-->>Eleitor: Validar CPF na lista local de votantes

    alt Eleitor autorizado
        UEv-->>Eleitor: Exibir dados do eleitor (nome/foto) para confirmação
        Eleitor->>UEv: Confirmar identidade
        UEv-->>Eleitor: Iniciar fluxo de votação

        %% Etapa de votação
        UEv-->>Eleitor: Exibir interface do primeiro cargo
        loop Para cada cargo até finalizar a sessão
            Eleitor->>UEv: Escolher voto (candidato / branco / nulo)
            Eleitor->>UEv: Confirmar voto
            UEv-->>Eleitor: Exibir próximo cargo
            alt Deseja alterar voto
                Eleitor->>UEv: Voltar a cargo anterior e alterar voto
                UEv-->>Eleitor: Atualizar escolha temporária
            end
        end

        UEv-->>Eleitor: Exibir mensagem "FIM" e emitir sinal sonoro
        UEv->>UEg: Enviar resultados da votação
        UEg->>DB: Gravar votos no banco de dados
        UEg-->>UEv: Confirmação de gravação
        UEv->>UEv: Atualizar status do eleitor como "votou" na lista local

    else Eleitor não autorizado
        UEv-->>Eleitor: Exibir mensagem de erro e impedir votação
    end


````

## Caso de Uso 6: Verificar Votos
```mermaid
sequenceDiagram
    actor ADM as ADM
    participant UEg as Sistema UEg
    participant UEv as Urna Eletrônica de Votação
    participant DB as Banco de Dados

    ADM->>UEg: Iniciar apuração
    UEg->>UEv: Solicitar boletim de urna
    loop Para cada UEv
        UEv->>UEg: Enviar resultados (votos por candidato, brancos e nulos)
    end
    UEg->>DB: Gravar/atualizar resultados no banco de dados
    UEg-->>ADM: Consolidar dados e gerar relatórios (geral, por UEv, gráficos, lista de ausentes)
````