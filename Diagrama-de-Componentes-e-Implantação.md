# Diagrama de Componentes
--------------------------------

![Imagem_Diagrama_componentes](https://github.com/rapha661/urna_votacao/blob/main/Diagramas_e_Fluxogramas/DiagramaDeComponentes.png)

# Diagrama de Implantação
```mermaid
graph TD
    %% ======== CAMADA FÍSICA ========
    subgraph CLIENTES["💻   Camada de Clientes (Usuários e Administradores)  "]
        %% MUDANÇA: Adicionado nó "spacer" sem direction
        SPACER_C[" "] 
        ADM["👨‍💼 Estação do Administrador<br><<device>>"]
        ELEITOR["🧑‍🗳️ Eleitor / Terminal de Votação<br><<device>>"]
    end

    subgraph SERVIDOR["🖥️ Servidor Central (UEg)"]
        APP["⚙️ Aplicação de Gerenciamento UEg<br><<executable>>"]
        LOGIC["🧠 Módulos de Lógica de Negócio<br><<library>>"]
        DB["🗄️ Banco de Dados Central<br><<database>>"]
    end

    subgraph REDE["🌐 Rede Segura de Comunicação"]
        VPN["🔒 Canal de Comunicação Segura<br>(HTTPS / VPN / SSL)"]
    end

    subgraph URNA["🪫 Urna Eletrônica"]
        UEv1["🧾 UEv<br><<device>>"]
        
        subgraph COMPONENTES_UEv["⚙️ Componentes Internos da UEv"]
            VOTMOD["🧩 Módulo de Votação<br><<executable>>"]
            VALMOD["🔐 Módulo de Validação de Eleitor<br><<library>>"]
            SENDMOD["📡 Módulo de Envio de Resultados<br><<executable>>"]
            LOCALDB["💽 Banco Local da UEv<br><<database>>"]
        end
    end

    %% ======== RELAÇÕES ========
    ADM -->|Gerencia cadastros, prepara votação, apura resultados| APP
    ELEITOR -->|Interage diretamente com| UEv1

    APP -->|Envia dados de configuração / listas| VPN
    VPN -->|Canal criptografado| UEv1
    UEv1 -->|📨 Envia votos e boletins apurados| APP

    UEv1 -->|Recebe listas de eleitores / candidatos| VOTMOD
    UEv1 --> VALMOD
    UEv1 --> SENDMOD
    UEv1 --> LOCALDB

    APP --> DB
    LOGIC --> APP

    %% MUDANÇA: Adicionados links invisíveis para controlar o layout interno do subgraph CLIENTES
    %% Isso força ADM e ELEITOR para "baixo" do spacer, colocando-os lado a lado.
    SPACER_C ~~~ ADM
    SPACER_C ~~~ ELEITOR


    %% ======== ESTILOS ========
    %% Cores customizadas removidas para usar o padrão do Mermaid.

    %% MUDANÇA: Definição da classe "invisible" (mantida para o layout)
    classDef invisible fill:transparent,stroke:transparent,color:transparent
    %% MUDANÇA: Aplica a classe "invisible" ao nosso spacer
    SPACER_C:::invisible
``