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
        iniciarPreparacaoUrnas()
        comandarCargaDados()
        comandarInicioVotacao()
        iniciarApuracao()
        solicitarRelatorios()
    }

    class UEg {
        listaUEvs: UEv[]
        gerenciarCadastros()
        buscarCadastro(criterio)
        prepararUrnas()
        iniciarVotacaoGeral()
        iniciarApuracao()
        receberBoletim(boletim)
        consolidarResultados()
        gerarRelatorioApuracao()
        receberConfirmacaoUEv(status)
        receberVotosDeUEv(dados)
    }
    
    class UEv {
        localizacao: string
        listaEleitores: Eleitor[]
        listaCandidatos: Candidato[]
        receberCargaDeDados(dados)
        iniciarVotacao()
        validarEleitor(cpf)
        receberDigitos(digitos)
        votarCandidato()
        confirmarVoto()
        corrigirVoto()
        votarEmBranco()
        encerrarVotacao()
        transmitirBoletim()
        enviarConfirmacao(status)
    }

 ADM "1..*" -- "1" UEg : gerencia
    UEg "1" -- "1..*" UEv : gerencia
   
