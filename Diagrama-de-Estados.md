```mermaid
stateDiagram-v2
   
    direction LR
    [*] --> Desconectado

    Desconectado --> Autenticado: Login válido

    Autenticado --> GerenciandoCadastros: ADM clica em "Gerenciar Eleitores/Candidatos"
    GerenciandoCadastros --> [*]

    Autenticado --> GerenciandoUEvs: ADM clica em "Registrar UEvs"
    GerenciandoUEvs --> [*]

    Autenticado --> PreparandoVotacao: ADM clica em "Preparar Urnas"
    PreparandoVotacao --> [*]

    Autenticado --> VerificandoVotos: ADM clica em "Apuração"
    VerificandoVotos --> [*]

    Autenticado --> Desconectado: Logout
    Desconectado --> [*]
```
```mermaid
stateDiagram-v2
    direction TB
    [*] --> NaoRegistrada

    NaoRegistrada --> Registrada: ADM registra a UEv
    Registrada --> Preparada: UEg carrega dados
    Preparada --> Ativa: UEg inicia votação

    state Votacao {
        [*] --> Votando
        Votando --> Revisando: Eleitor altera voto
        Revisando --> Votando: Retorna e confirma
        Votando --> Finalizada: Último voto confirmado
        Finalizada --> [*]
    }

    Ativa --> Votacao
    Votacao --> Encerrada: UEv exibe "FIM"
    Encerrada --> ResultadosTransmitidos: UEv envia boletim ao UEg
    ResultadosTransmitidos --> [*]
```

## Diagrama UEg
![Diagrama_Estado_UEg](https://github.com/rapha661/urna_votacao/blob/main/Diagramas_e_Fluxogramas/Diagrama_Estado_UEg.png)

