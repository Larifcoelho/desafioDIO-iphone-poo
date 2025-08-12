# desafioDIO-iphone-poo
# 📱 Modelagem e Diagramação – Componente iPhone

Projeto desenvolvido para o desafio de **POO – Trilha Java Básico (DIO)**.  
A proposta é criar um modelo UML e implementar, em Java, as funcionalidades do iPhone apresentadas no evento de lançamento de 2007.

---

## 🎯 Objetivo
O iPhone, desde sua primeira versão, uniu em um único dispositivo funções de **reprodutor musical**, **telefone** e **navegador de internet**.  
O desafio é representar essas funcionalidades com **interfaces** e **uma classe que as implemente**, além de documentar o diagrama UML.

---

## 📽 Referência
- **Vídeo**: [Lançamento do iPhone (2007)](https://www.youtube.com/watch?v=9hUIxyE2Ns8)  

---

## 🛠 Funcionalidades

### 🎵 Reprodutor Musical
- `tocar()`
- `pausar()`
- `selecionarMusica(String musica)`

### 📞 Aparelho Telefônico
- `ligar(String numero)`
- `atender()`
- `iniciarCorreioVoz()`

### 🌐 Navegador na Internet
- `exibirPagina(String url)`
- `adicionarNovaAba()`
- `atualizarPagina()`

---

## 📊 Diagrama UML
Representação feita em **Mermaid**, compatível com Markdown e renderizada no GitHub.

```mermaid
classDiagram
    class ReprodutorMusical {
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
    }

    class AparelhoTelefonico {
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
    }

    class NavegadorInternet {
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    class iPhone {
    }

    iPhone --> ReprodutorMusical
    iPhone --> AparelhoTelefonico
    iPhone --> NavegadorInternet
