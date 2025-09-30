## Caso de Uso 1: Cadastrar Eleitores e Candidatos

```mermaid
sequenceDiagram
    participant ADM as ADM
    participant UEg as Sistema UEg

    activate ADM
    ADM->>+UEg: Seleciona "Gerenciar Cadastros"
    deactivate ADM
    UEg-->>ADM: Exibe opções de cadastro
    deactivate UEg

    activate ADM
    ADM->>+UEg: Escolhe "Cadastrar Eleitor" ou "Cadastrar Candidato"
    deactivate ADM
    UEg-->>ADM: Exibe formulário de cadastro
    deactivate UEg

    activate ADM
    ADM->>+UEg: Preenche dados (CPF/Nome ou Cargo/Nome/Apelido/Número/Foto)
    deactivate ADM
    UEg->>UEg: Valida duplicidade (CPF ou Número)

    alt Dados válidos
        UEg->>UEg: Grava novo cadastro
        UEg-->>ADM: Mensagem de sucesso
    else Dados inválidos ou duplicados
        UEg-->>ADM: Exibe mensagem de erro
    end
    deactivate UEg

````

## Caso de uso 2: Modificar Eleitores e Candidatos

```mermaid
sequenceDiagram
    participant ADM as ADM
    participant UEg as Sistema UEg

    %% Seleção de gerenciamento
    activate ADM
    ADM->>+UEg: Seleciona "Gerenciar Cadastros"
    deactivate ADM
    UEg-->>ADM: Exibe opções de cadastro
    deactivate UEg

    %% Escolha de modificar
    activate ADM
    ADM->>+UEg: Escolhe "Modificar Eleitor" ou "Modificar Candidato"
    deactivate ADM
    UEg-->>ADM: Solicita critério de busca (CPF/Número/Nome)
    deactivate UEg

    %% Informar critério de busca
    activate ADM
    ADM->>+UEg: Informa critério de busca
    deactivate ADM
    activate UEg
    UEg->>UEg: Buscar registro correspondente
    UEg-->>ADM: Resultado da busca
    deactivate UEg

    %% Resultado da busca
    alt Registro encontrado
        activate ADM
        ADM->>+UEg: Alterar dados e salvar modificações
        deactivate ADM
        activate UEg
        UEg->>UEg: Valida e atualiza registro
        UEg-->>ADM: Mensagem de sucesso
        deactivate UEg
    else Registro não encontrado
        activate UEg
        UEg-->>ADM: Exibe mensagem de erro (registro não localizado)
        deactivate UEg
    end


```` 
## Caso de Uso 3: Cadastrar UEv's
```mermaid
sequenceDiagram
    participant ADM as ADM
    participant UEg as Sistema UEg

    %% 1. ADM acessa a função de gerenciamento
    activate ADM
    ADM->>+UEg: Acessar função de gerenciamento de UEv's
    deactivate ADM
    UEg-->>ADM: Exibe interface de gerenciamento
    deactivate UEg

    %% 2. ADM seleciona a opção de registro
    activate ADM
    ADM->>+UEg: Selecionar "Registrar Nova UEv"
    deactivate ADM
    UEg-->>ADM: Solicita informações de identificação
    deactivate UEg

    %% 3. ADM preenche os dados e sistema valida
    activate ADM
    ADM->>+UEg: Preencher dados (e.g., número de série)
    deactivate ADM
    
    UEg->>UEg: Validar unicidade dos dados e criar registro
    
    alt Dados válidos
        UEg-->>ADM: Mensagem de sucesso (UEv registrada)
    else Dados inválidos ou já existentes
        UEg-->>ADM: Exibe mensagem de erro
    end
    
    deactivate UEg
```` 
## Caso de Uso 4: Preparação para Votação
```mermaid
sequenceDiagram
    participant ADM as ADM
    participant UEg as Sistema UEg
    participant UEv as UEv

    title Preparação de Urnas pelo ADM

    %% 1. ADM acessa a tela de preparação
    activate ADM
    ADM->>+UEg: Acessar "Preparação de Urnas"
    deactivate ADM
    UEg-->>ADM: Exibe lista de UEvs cadastradas
    deactivate UEg

    %% 2. ADM seleciona as urnas e listas
    activate ADM
    ADM->>+UEg: Selecionar UEvs e listas de eleitores
    deactivate ADM
    UEg-->>ADM: Confirmação da seleção
    deactivate UEg

    %% 3. ADM comanda a carga de dados
    activate ADM
    ADM->>+UEg: Comandar "Carga de Dados em Lote"
    deactivate ADM
    
    Note over UEg: UEg orquestra o envio para as UEvs selecionadas.
    UEg->>+UEv: Enviar pacotes de dados
    Note over UEv: Recebe dados e configura-se internamente.
    UEv-->>-UEg: Confirmação de recebimento e status
    
    UEg-->>ADM: Mensagem de "Carga de dados concluída"
    deactivate UEg

    %% 4. ADM comanda o início da votação
    activate ADM
    ADM->>+UEg: Comandar "Iniciar Votação"
    deactivate ADM

    Note over UEg: UEg envia o comando de ativação para as UEvs.
    UEg->>+UEv: Enviar comando de ativação
    Note over UEv: Inicia o período de votação.
    UEv-->>-UEg: Confirmação de ativação

    UEg-->>ADM: Mensagem de "Votação iniciada"
    deactivate UEg
````
## Caso de Uso 5: Votar
```mermaid
sequenceDiagram
    actor Eleitor
    participant UEv as UEv
    participant UEg as UEg

    %% 1. Eleitor se identifica
    activate Eleitor
    Eleitor->>+UEv: Digita o CPF para se identificar
    deactivate Eleitor
    activate UEv
    Note over UEv: Valida o CPF na lista de eleitores local<br/>Verifica se o eleitor está habilitado e ainda não votou.

    %% 2. Eleitor autorizado
    alt Eleitor Autorizado
        UEv-->>+Eleitor: Exibe "Eleitor Habilitado" e libera interface de votação
        deactivate UEv

        %% Loop de votação
        loop Para cada cargo na eleição
            activate UEv
            UEv-->>+Eleitor: Exibe a tela para o cargo atual (ex: Presidente)
            deactivate UEv

            activate Eleitor
            Eleitor->>+UEv: Digita os números do candidato
            deactivate Eleitor

            alt Número corresponde a candidato válido
                activate UEv
                Note over UEv: Busca dados do candidato (nome, foto, partido)
                UEv-->>+Eleitor: Exibe os dados do candidato
                deactivate UEv
            else Número não corresponde a candidato (voto nulo)
                activate UEv
                UEv-->>+Eleitor: Exibe "NÚMERO ERRADO" e opção de confirmar voto nulo
                deactivate UEv
            end

            activate Eleitor
            Eleitor->>+UEv: Avalia os dados e decide
            deactivate Eleitor

            %% Ações opcionais do eleitor
            opt Ações do Eleitor
                activate UEv
                Eleitor->>+UEv: Pressiona [CONFIRMA]
                Note over UEv: Armazena o voto para o cargo atual
                deactivate UEv

                activate UEv
                Eleitor->>+UEv: Pressiona [CORRIGE]
                Note over UEv: Limpa os números digitados
                UEv-->>+Eleitor: Retorna à tela do cargo atual
                deactivate UEv

                activate UEv
                Eleitor->>+UEv: Pressiona [BRANCO] e [CONFIRMA]
                Note over UEv: Armazena o Voto em Branco
                deactivate UEv
            end

            activate UEv
            UEv-->>+Eleitor: Toca som de confirmação e avança
            deactivate UEv
        end

        %% Finalização
        activate UEv
        UEv-->>+Eleitor: Exibe "FIM" e emite sinal sonoro longo
        Note over UEv: Consolida, criptografa e armazena os votos do eleitor
        deactivate UEv

        %% Envio para UEg
        activate UEv
        UEv->>+UEg: Envia os dados da votação
        deactivate UEv

        activate UEg
        UEg->>UEg: Armazena os votos por eleitor
        UEg-->>+UEv: Confirma recebimento
        deactivate UEg
        deactivate UEv

    else Eleitor Não Autorizado
        activate UEv
        UEv-->>+Eleitor: Exibe mensagem de erro (ex: "Eleitor já votou")
        deactivate UEv
    end


````

## Caso de Uso 6: Verificar Votos
```mermaid
sequenceDiagram
    participant ADM as ADM
    participant UEg as Sistema UEg
    participant UEv as UEv

    %% 1. ADM inicia o processo de apuração dos votos
    activate ADM
    ADM->>UEg: Iniciar procedimento de "Apuração"
    activate UEg
    deactivate ADM

    Note over UEg: UEg comanda o encerramento em todas as UEvs.
    UEg->>UEv: Comandar encerramento e transmissão de boletins
    activate UEv
    Note over UEv: Computa resultados e prepara dados do boletim.
    UEv-->>UEg: Enviar boletim de urna (votos totais)
    deactivate UEv
    
    UEg->>UEg: Consolidar dados de todas as UEvs recebidas
    UEg-->>ADM: Mensagem de "Apuração concluída"
    deactivate UEg

    %% 2. ADM solicita os relatórios da apuração
    activate ADM
    ADM->>UEg: Solicitar relatórios
    activate UEg
    deactivate ADM

    UEg-->>ADM: Exibir relatórios e gráficos
    deactivate UEg

````