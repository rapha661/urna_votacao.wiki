# Diagrama de Componentes
--------------------------------

```mermaid
graph TB

%% ===== CAMADA DE INTERFACE =====
subgraph UI["🎛 Interface com o Usuário"]
    A1["🧑‍💻 Tela de Login (login.html) <<file>>"]
    A2a["🧾 Cadastro de Eleitores (cadastroEleitor.html) <<file>>"]
    A2b["👔 Cadastro de Candidatos (cadastroCandidato.html) <<file>>"]
    A2c["🖥 Cadastro de UEvs (cadastroUEv.html) <<file>>"]
    A3["⚙️ Tela de Gerenciamento (gerenciamento.html) <<file>>"]
    A4["🗳️ Tela de Votação (votacao.html) <<file>>"]
    A5["📊 Tela de Resultados (relatorios.html) <<file>>"]
end

%% ===== CAMADA DE LÓGICA DE NEGÓCIO =====
subgraph LOGICA["⚙️ Lógica de Negócio"]
    B1["<<component>> ControleLogin"]
    B2a["<<component>> ControleCadastroEleitor"]
    B2b["<<component>> ControleCadastroCandidato"]
    B2c["<<component>> ControleCadastroUEv"]
    B3["<<component>> ControlePreparacao"]
    B4["<<component>> ControleVotacao"]
    B5["<<component>> ControleApuracao"]
end

%% ===== CAMADA DE SISTEMA =====
subgraph SISTEMA["💻 Módulos do Sistema"]
    C1["<<component>> UEg – Sistema de Gerenciamento"]
    C2["<<component>> UEv – Urna Eletrônica"]
end

%% ===== CAMADA DE DADOS =====
subgraph DADOS["💾 Base de Dados"]
    D1["<<dbtable>> Eleitores"]
    D2["<<dbtable>> Candidatos"]
    D3["<<dbtable>> UEvs"]
    D4["<<dbtable>> Votos"]
    D5["<<dbtable>> Resultados"]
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

%% UEg <-> UEv (comunicação direta)
C1 <-->|"Sincronização de Dados e Comandos"| C2

%% UEg -> Banco de Dados
C1 --> D1
C1 --> D2
C1 --> D3
C1 --> D4
C1 --> D5

%% UEv -> Banco local (votos temporários)
C2 --> D4
