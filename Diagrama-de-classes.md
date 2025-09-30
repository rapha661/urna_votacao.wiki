# 📊 Diagrama de Classes - Sistema de Votação

```mermaid
classDiagram
direction LR


    class ADM {
      email: string
      senha: string
      cadastrarEleitor()
      cadastrarCandidato()
      modificarCandidato()
      modificarEleitor()
      cadastrarUEvs()
      alocarEleitores()
      verificarVotos()
    }

    class UEg {
      Lista de Uev's: int
      totalizarVotos()
      disponibilizarListas()
      apresentarResultado()
      enviarDadosParaUEvs()
      iniciarVotacao()
    }
    
    class UEv {
      localizacao: string
      listaEleitores: Eleitor[]
      listaCandidatos: Candidatos[]
      confirmarInscricao()
      selecionarCandidato()
      confirmarVoto()
      corrigirVoto()
      votarEmBranco()
      votarNulo()
      enviarVotos()
    }


    ADM "1..*" -- "1..*" UEg : gerencia
    UEg "1..*" -- "1..*" UEv : gerencia

