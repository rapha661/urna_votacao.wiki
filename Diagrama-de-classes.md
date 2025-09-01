# 📊 Diagrama de Classes - Sistema de Votação

```mermaid
classDiagram
direction LR
    class Eleitor {
      cpf: string
      nome: string
      foto: IMG
      confirmarInscricao()
      selecionarCandidato()
      confirmarVoto()
      corrigirVoto()
      votarEmBranco()
      votarNulo()
    }

    class Candidato {
      -cargo: string
      -nome: string
      -apelido: string
      -numero: int
      -foto: IMG
    }

    class ADM {
      -email: string
      -senha: string
      cadastrarEleitor()
      cadastrarCandidato()
      modificarCandidato()
      modificarEleitor()
      cadastrarUEvs()
      alocarEleitores()
      verificarVotos()
    }

    class UEg {
      totalizarVotos()
      disponibilizarListas()
      apresentarResultado()
      enviarDadosParaUEvs()
      iniciarVotacao()
    }
    
    class UEv {
      -localizacao: string
      -listaEleitores: Eleitor[]
      +receberVoto()
      +enviarVotos()
    }

    Eleitor "1..*" -- "0..*" Candidato : votaEm
    ADM "1..*" -- "1..*" UEg : gerencia
    ADM "1..*" -- "0..*" Eleitor : gerencia
    ADM "1..*" -- "0..*" Candidato : gerencia
    UEg "1..*" -- "1..*" UEv : gerencia
    UEv "1"-- "1..*" Eleitor : contém
