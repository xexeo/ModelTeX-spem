# ModelTeX-spem

O ModelTeX-spem desenha processos de engenharia de software e sistemas em LaTeX/TikZ. A versão 0.2.0 usa conceitos do [SPEM 2.0 da OMG](https://www.omg.org/spec/SPEM/2.0/PDF).

[Manual em PDF](docs/manual.pdf) · [Exemplo em PDF](docs/demo.pdf) · [Código do exemplo](examples/demo.tex)

## Cobertura

| Parte do SPEM 2.0 | Cobertura da versão 0.2.0 |
| --- | --- |
| Conteúdo de método, capítulo 12 | Definições reutilizáveis de tarefa, papel e produto de trabalho |
| Estrutura de processo, capítulo 9 | Processos, atividades, marcos, enquadramento de decomposição e quatro tipos de sequência de trabalho |
| Processos com métodos, capítulo 13 | Usos de tarefa, papel e produto de trabalho, entradas, saídas, participantes e traços entre usos e definições |
| Elementos comuns, capítulo 8 | Orientações representadas como nós |
| Vistas de processo, capítulo 15 | Exemplos de equipe, responsabilidades e dependência entre produtos de trabalho |
| Plug-in base, capítulo 18 | Fase e iteração como tipos de atividade |

Os diagramas são representações para documentação. A execução do processo, a validação do metamodelo, a importação de XMI e a cobertura completa do perfil UML ficam fora desta versão.

## Instalação e exemplo

Coloque [modeltex-spem.sty](modeltex-spem.sty) e [modeltex-base.sty](https://github.com/xexeo/ModelTeX-base/blob/main/modeltex-base.sty) no projeto ou em sua árvore TeX. A versão de ModelTeX-base usada na verificação foi a **0.4.1**. Os diagramas foram compilados com pdfLaTeX e LuaLaTeX.

Carregue o pacote no preâmbulo com \usepackage{modeltex-spem}. Este trecho mostra um papel que realiza uma tarefa e um produto que sai dela.

    \begin{spemdiagram}
      \SPEMTaskUse{review}{Revisar o código}
      \SPEMRoleUse[above=10mm of review]{role}{Revisor}
      \SPEMWorkProductUse[right=14mm of review]{record}{Parecer}
      \SPEMPerforms[label pos=e]{role.s}{review.n}
      \SPEMOutput{review.e}{record.w}
    \end{spemdiagram}

O [exemplo completo](examples/review-body.tex) também mostra a entrada e o marco. O manual descreve os comandos, estilos TikZ e opções de roteamento. A seta de sequência segue a ordem de leitura do fluxo, do predecessor ao sucessor.

## Build

Execute os comandos na raiz do repositório, com a dependência ModelTeX-base disponível. A fonte do pacote é [modeltex-spem.dtx](modeltex-spem.dtx). O manual usa fvextra para quebrar linhas longas de código.

    latex modeltex-spem.ins
    pdflatex -jobname=demo-pdftex examples/demo.tex
    lualatex -jobname=demo-luatex examples/demo.tex
    lualatex modeltex-spem.dtx
    lualatex modeltex-spem.dtx

## Próximos incrementos do SPEM

1. Acrescentar etapas, tipos de orientação e categorias do conteúdo de método.
2. Ampliar a representação de processos com fases, iterações, equipes e responsabilidade por produtos de trabalho.
3. Verificar a notação do perfil UML da OMG em exemplos separados, incluindo o sentido das dependências.

Licença [LPPL 1.3c ou posterior](LICENSE.md).
