# 📽️ Documentação do Diagrama de Classes Simplificado - Editor de Vídeos com IA

## 1. Visão Geral do Diagrama de Classes
O diagrama representa a estrutura estática do sistema, mostrando:
- Classes
- Atributos
- Operações
- Relacionamentos

Classes principais:
- `Usuario`
- `Projeto`
- `Video`
- `EditorVideo`
- `IAProcessor`
- `Exportador`

## 2. Detalhamento das Classes e Atributos

### 2.1. Classe `Usuario`
**Responsabilidade:** Representa o usuário que interage com o editor.

| Atributo | Tipo   | Descrição                     |
|----------|--------|-------------------------------|
| id       | String | Identificador único           |
| nome     | String | Nome completo do usuário      |

**Operações:**
- `criarProjeto()`: Cria um novo projeto.

---

### 2.2. Classe `Projeto`
**Responsabilidade:** Contém todas as informações de um trabalho de edição.

| Atributo | Tipo  | Descrição                      |
|----------|-------|--------------------------------|
| id       | String| Identificador único do projeto |
| nome     | String| Nome do projeto                |
| video    | Video | Vídeo associado ao projeto     |

---

### 2.3. Classe `Video`
**Responsabilidade:** Representa o arquivo de vídeo.

| Atributo    | Tipo   | Descrição                          |
|-------------|--------|------------------------------------|
| id          | String | Identificador único do vídeo       |
| nomeArquivo | String | Nome do arquivo (ex: meu_video.mp4)|

---

### 2.4. Classe `EditorVideo`
**Responsabilidade:** Coordena operações de edição e exportação.

| Atributo       | Tipo    | Descrição                               |
|----------------|---------|-----------------------------------------|
| projetoAtual   | Projeto | Projeto atualmente em edição            |

**Operações:**
- `editar()`
- `aplicarIA()`
- `exportar()`

---

### 2.5. Classe `IAProcessor`
**Responsabilidade:** Realiza tarefas de IA no vídeo.

**Operações:**
- `processarVideo(video: Video)`
- `aplicarFiltrosAutomaticos(video: Video)`
- `analisarQualidade(video: Video)`

---

### 2.6. Classe `Exportador`
**Responsabilidade:** Salva o vídeo editado em formatos finais.

**Operações:**
- `exportar(projeto: Projeto)`

---

## 3. Relacionamentos Entre as Classes

| Classes              | Tipo de Relacionamento | Cardinalidade       | Descrição                                                                 |
|----------------------|------------------------|----------------------|---------------------------------------------------------------------------|
| Usuario → Projeto    | Associação             | 1 → *                | Um usuário pode ter vários projetos                                      |
| Projeto → Video      | Associação             | 1 → 1                | Cada projeto possui um único vídeo                                       |
| EditorVideo → Projeto| Associação             | 1 → 1                | Editor manipula um projeto específico                                    |
| EditorVideo → IAProcessor| Associação         | 1 → 1                | Editor usa IAProcessor para aplicar IA                                   |
| EditorVideo → Exportador| Associação         | 1 → 1                | Editor usa Exportador para salvar vídeos editados                        |
| IAProcessor → Video  | Associação             | 1 → 1                | IAProcessor atua diretamente sobre um vídeo                              |

---

## 4. Referência
- Fowler, M. (2004). _UML Distilled: A Brief Guide to the Standard Object Modeling Language_. [Addison-Wesley Professional](https://martinfowler.com/books/uml.html)

---
