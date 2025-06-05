# Documentação dos Diagramas UML - Editor de Vídeo com IA Acadêmico

Esta documentação detalha os diagramas UML de Negócios e de Atividades planejados para o sistema Editor de Vídeo com IA Acadêmico, em conformidade com os padrões UML 2 e os requisitos funcionais e não funcionais previamente levantados.

## 1. Diagrama de Caso de Uso de Negócios (Visão Geral)

Este diagrama oferece uma perspectiva de alto nível sobre as funcionalidades centrais do sistema e como os principais usuários interagem com ele. O sistema, representado como o limite do diagrama, encapsula todas as funcionalidades do editor de vídeo. Os atores primários identificados são o **Aluno** e o **Professor**, representando os dois perfis de usuário fundamentais no contexto acadêmico para o qual a ferramenta se destina.

O ator **Aluno** interage primariamente com o sistema para **Gerenciar Projetos de Vídeo**, o que engloba a criação de novos projetos, a edição de vídeos existentes utilizando as ferramentas padrão e a exportação do resultado final. Além disso, o Aluno pode **Utilizar Ferramentas de IA**, como a transcrição automática de áudio para legendas ou a sugestão de cortes inteligentes, para aprimorar seus projetos. No contexto das atividades acadêmicas, o Aluno utiliza o sistema para **Gerenciar Atividades Acadêmicas**, especificamente submetendo vídeos para tarefas designadas pelos professores. Por fim, tanto Aluno quanto Professor interagem com o caso de uso **Gerenciar Conta de Usuário** para realizar operações básicas como login, logout e atualização de perfil.

O ator **Professor**, por sua vez, também interage com **Gerenciar Projetos de Vídeo**, mas frequentemente com o propósito de criar material didático. Assim como o Aluno, o Professor pode **Utilizar Ferramentas de IA**. Uma interação crucial e distinta do Professor ocorre no caso de uso **Gerenciar Atividades Acadêmicas**, onde ele cria tarefas, revisa os vídeos submetidos pelos alunos, fornece feedback e atribui avaliações. A interação com **Gerenciar Conta de Usuário** é similar à do Aluno.

Este diagrama estabelece o escopo funcional principal do sistema, destacando as interações chave e o valor que o editor de vídeo com IA proporciona a cada tipo de usuário dentro do ambiente educacional.

