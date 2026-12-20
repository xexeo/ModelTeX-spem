# Guia de ModelTeX-SPEM

O SPEM organiza métodos de engenharia para que uma equipe consiga reaproveitar a definição do trabalho em processos diferentes. Comece pelo que pode ser reusado. Declare uma tarefa, um papel e os produtos de trabalho que os relacionam. Depois modele seus usos em uma atividade concreta. A definição de revisão pode ser a mesma em duas iterações, mesmo que os revisores e os artefatos sejam diferentes.

## Como montar o modelo

1. **Defina o método.** Escreva o propósito da tarefa, suas etapas e as qualificações necessárias. Use `SPEMElement` para etapas, guias, listas de verificação e categorias, além das definições com comandos próprios.
2. **Monte o processo.** Coloque os usos em atividades. Mostre o que entra, o que sai e quem executa o trabalho. Use a vista de equipe para agrupar papéis e documentar quem responde por cada produto.
3. **Mostre dependências.** Use `SPEMSequence` para a ordem do trabalho ou `SPEMProfileSequence` para a dependência do sucessor para o predecessor. Os dois comandos recebem o predecessor primeiro. Use `SPEMWorkProductDependsOn` para explicitar uma dependência entre produtos.
4. **Mostre a fronteira entre componentes.** Desenhe os componentes e coloque portas nas bordas com `SPEMWorkProductPort`. Associe cada porta ao produto de trabalho compatível. Use `SPEMConnectPorts` para a conexão.

## Instalação

Coloque `modeltex-spem.sty` e os arquivos `modeltex-base.sty` e `modeltex-basic.sty` no projeto e carregue `\usepackage{modeltex-spem}` no preâmbulo. Rode o exemplo a partir da raiz. A versão usada do núcleo é 0.6.4.

```sh
pdflatex -jobname=demo-pdftex examples/demo.tex
lualatex -jobname=demo-luatex examples/demo.tex
```

## Cinco vistas com código editável

| Vista | Pergunta que responde | Fonte |
| --- | --- | --- |
| Fluxo de trabalho | Que caminho o processo segue quando a revisão é aceita ou pede alterações? | [workflow-body.tex](examples/workflow-body.tex) |
| Detalhe de atividade | Qual papel revê a alteração, o que recebe e o que produz? | [review-body.tex](examples/review-body.tex) |
| Dependência entre produtos | De que produto depende o registro de liberação? | [dependency-body.tex](examples/dependency-body.tex) |
| Perfil de equipe | Quais papéis pertencem à equipe e quem responde pelo registro? | [team-body.tex](examples/team-body.tex) |
| Componentes de processo | Por quais portas o material de revisão passa de um componente para outro? | [component-body.tex](examples/component-body.tex) |

[Todos os desenhos em PDF](docs/demo.pdf) · [Manual de comandos](docs/manual.pdf)

## Notação de perfil

`SPEMProfileElement` usa uma palavra-chave entre guillemets. `SPEMRelation` recebe o nome da relação, a origem e o destino. O argumento final opcional recebe um texto de qualificação ou uma propriedade. Veja [o exemplo de perfil](examples/profile-body.tex) e as [classes e relações disponíveis](COBERTURA.md).

## Referências

- O capítulo 6 introduz o método. Os capítulos 8–14 definem os elementos. O capítulo 15 reúne as cinco vistas, e o anexo A lista os estereótipos. [OMG SPEM 2.0, formal/08-04-01](https://www.omg.org/spec/SPEM/2.0/PDF)
- A página oficial reúne os metamodelos CMOF e o perfil do plug-in base. [Arquivos normativos SPEM 2.0](https://www.omg.org/spec/SPEM/2.0/)
