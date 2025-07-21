> Diagrama de Classes - Editor de vídeos implementado com IA


![imagem diagrama](https://github.com/Marcoossz/video-editor-ia/blob/main/diagrama_classes_mermaid_s.png)

> 

```mermaid
classDiagram
    class Usuario {
        +id: String
        +nome: String
        +criarProjeto(): Projeto
    }

    class Projeto {
        +id: String
        +nome: String
        +video: Video
    }

    class Video {
        +id: String
        +nomeArquivo: String
    }

    class EditorVideo {
        +projetoAtual: Projeto
        +editar(): void
        +aplicarIA(): void
        +exportar(): void
    }

    class IAProcessor {
        +processarVideo(video: Video): void
        +aplicarFiltrosAutomaticos(video: Video): void
        +analisarQualidade(video: Video): void
    }

    class Exportador {
        +exportar(projeto: Projeto): void
    }

    Usuario "1" -- "*" Projeto : cria
    Projeto "1" -- "1" Video : contém
    EditorVideo "1" -- "1" Projeto : edita
    EditorVideo "1" -- "1" IAProcessor : usa
    EditorVideo "1" -- "1" Exportador : usa
    IAProcessor "1" -- "1" Video : processa
```

