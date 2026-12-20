# ModelTeX-spem

O ModelTeX-spem desenha processos de engenharia de software e sistemas em LaTeX/TikZ. A versão 0.4.0 inclui exemplos das cinco vistas de processo do capítulo 15 e comandos para a apresentação com palavras-chave do perfil UML. [SPEM 2.0 da OMG](https://www.omg.org/spec/SPEM/2.0/PDF)

[Guia em português](GUIA-PT.md) · [Manual completo em PDF](docs/manual.pdf) · [Exemplos em PDF](docs/demo.pdf) · [Matriz de cobertura](COBERTURA.md)

## Cobertura

| Parte do SPEM 2.0 | Recursos disponíveis na versão 0.4.0 |
| --- | --- |
| Conteúdo gerenciado e de método, capítulos 11–12 | Definições reutilizáveis de tarefa, papel e produto, categorias, orientações, etapas, qualificações e ferramentas |
| Estrutura de processo, capítulo 9 | Processos, atividades, marcos, enquadramento de decomposição e quatro tipos de sequência de trabalho |
| Processos com métodos, capítulo 13 | Usos de tarefa, papel e produto de trabalho, entradas, saídas, participantes e traços entre usos e definições |
| Elementos comuns, capítulo 8 | Orientações representadas como nós |
| Plug-ins e componentes, capítulo 14 | Bibliotecas, configurações, dependências, relações de variabilidade, componentes e portas de produtos de trabalho |
| Vistas de processo, capítulo 15 | Fluxo de trabalho, detalhe de atividade, dependência entre produtos, equipe e montagem de componentes |
| Plug-in base, capítulo 18 | Tipos de atividade, categoria, orientação e produto de trabalho |
| Perfil UML, anexo A | Nós com palavras-chave, associações, dependências, generalizações e sequência pelo predecessor |

O pacote desenha diagramas para documentação. A matriz de cobertura distingue os desenhos suportados dos requisitos de validação, intercâmbio e execução de um ambiente de modelagem SPEM.

As vistas `spemview` usam o ModelTeX-basic para validar identificadores,
grupos e extremidades antes do desenho. Use `[monochrome]` para impressão.
A API de desenho imediato continua disponível em `spemdiagram`.

## Instalação e exemplo

Coloque [modeltex-spem.sty](modeltex-spem.sty) e [modeltex-base.sty](https://github.com/xexeo/ModelTeX-base/blob/main/modeltex-base.sty) e `modeltex-basic.sty` no projeto ou em sua árvore TeX. A versão de ModelTeX-base usada na verificação foi a **0.6.4**. Os diagramas foram compilados com pdfLaTeX e LuaLaTeX.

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

Licença [LPPL 1.3c ou posterior](LICENSE.md).
