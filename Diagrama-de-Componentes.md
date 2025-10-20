# Diagrama de Componentes
--------------------------------

```mermaid
graph LR

%% ===== CAMADA DE INTERFACE =====
subgraph "🎛 Interface com o Usuário"
    direction TB
    A1["🧑‍💻 Tela de Login<br/>(login.html)"]
    A2a["🧾 Cadastro de Eleitores<br/>(cadastroEleitor.html)"]
    A2b["👔 Cadastro de Candidatos<br/>(cadastroCandidato.html)"]
    A2c["🖥 Cadastro de UEvs<br/>(cadastroUEv.html)"]
    A3["⚙️ Tela de Gerenciamento<br/>(gerenciamento.html)"]
    A4["🗳️ Tela de Votação<br/>(votacao.html)"]
    A5["📊 Tela de Resultados<br/>(relatorios.html)"]
end

%% ===== CAMADA DE LÓGICA DE NEGÓCIO =====
subgraph "⚙️ Lógica de Negócio"
    direction TB
    B1["ControleLogin"]
    B2a["ControleCadastroEleitor"]
    B2b["ControleCadastroCandidato"]
    B2c["ControleCadastroUEv"]
    B3["ControlePreparacao"]
    B4["ControleVotacao"]
    B5["ControleApuracao"]
end

%% ===== CAMADA DE SISTEMA =====
subgraph "💻 Módulos do Sistema"
    direction LR
    C1["UEg – Sistema de Gerenciamento"]
    C2["UEv – Urna Eletrônica"]
end

%% ===== CAMADA DE DADOS =====
subgraph "💾 Base de Dados"
    direction TB
    D1["Eleitores"]
    D2["Candidatos"]
    D3["UEvs"]
    D4["Votos"]
    D5["Resultados"]
end

%% ===== RELAÇÕES ENTRE COMPONENTES =====

%% Interface -> Lógica
A1 --> B1
A2a --> B2a
A2b --> B2b
A2c --> B2c
A3 --> B3
A4 --> B4
A5 --> B5

%% Lógica -> Sistema
B1 --> C1
B2a --> C1
B2b --> C1
B2c --> C1
B3 --> C1
B4 --> C2
B5 --> C1

%% UEv <-> UEg (sem sobreposição)
C1 -->|"Comandos de preparação e início"| C2
C2 -.->|"Envia votos e status"| C1

%% UEg -> Banco de Dados
C1 --> D1
C1 --> D2
C1 --> D3
C1 --> D4
C1 --> D5

%% Posicionamento visual (Base de Dados à direita)
C2 -.-> D1