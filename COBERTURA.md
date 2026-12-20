# Cobertura do SPEM 2.0 no ModelTeX-spem

A versão 0.4.0 implementa notações para documentar processos de engenharia. As cláusulas abaixo referem-se à edição formal do SPEM 2.0. [Especificação OMG formal/08-04-01](https://www.omg.org/spec/SPEM/2.0/PDF)

| Cláusula | Representação e como conferir |
| --- | --- |
| Capítulos 8 e 9, elementos comuns e estrutura de processo | `\SPEMElement` aceita classes como `Guidance`, `Activity` e `Milestone`. `\SPEMBreakdown` enquadra as atividades. `\SPEMSequence` desenha a sequência do fluxo e `\SPEMProfileSequence` representa os quatro tipos de dependência pelo predecessor. [Exemplo de fluxo](examples/workflow-body.tex) |
| Capítulo 10, comportamento | `ExternalReference` pode ser representado como nó. A execução e a ligação formal entre modelos comportamentais e parâmetros ficam a cargo da ferramenta de modelagem. |
| Capítulos 11 e 12, conteúdo | `\SPEMElement` mostra categorias, orientações, métricas, etapas, qualificações e ferramentas. As definições de tarefa, papel e produto têm comandos próprios. [Exemplo de conteúdo](examples/method-body.tex) |
| Capítulo 13, processos com métodos | Há comandos próprios para uso de tarefa, papel e produto. `\SPEMRelation` desenha vínculos como `ParameterInOut`, `Performer`, `ResponsibilityAssignment` e `MethodContentTrace`. [Exemplo de uso](examples/review-body.tex) |
| Capítulo 14, plug-ins, variabilidade e componentes | Há nós para bibliotecas, plug-ins e configurações de método, além de relações gráficas de dependência e variabilidade. Componentes e seus usos podem ser ligados por portas de produtos de trabalho. [Exemplo de componentes](examples/component-body.tex) |
| Capítulo 15, vistas | O [PDF de demonstração](docs/demo.pdf) inclui fluxo, detalhe de atividade, dependência entre produtos, perfil de equipe e montagem de componentes. |
| Capítulo 18, plug-in base | O registro aceita tipos de atividade, categoria, orientação e produto de trabalho. Inclui as relações de produto `Composition`, `Aggregation` e `ImpactedBy`. Consulte a seção *Method content and the base plug-in* do [manual](docs/manual.pdf). |
| Anexo A, perfil UML | `\SPEMProfileElement` desenha nós com a palavra-chave do estereótipo. `\SPEMRelation` oferece conectores rotulados por tipo e etiqueta opcional, e `\SPEMProfileSequence` explicita `linkKind`. [Exemplo de perfil](examples/profile-body.tex) |

## Nomes aceitos pelos comandos genéricos

### Elementos para `SPEMElement` e `SPEMProfileElement`

`Activity`, `Artifact`, `BreakdownElement`, `Category`, `Checklist`, `CompositeRole`,
`Concept`, `ContentDescription`, `Deliverable`, `DeliveryProcess`, `DescribableElement`,
`Discipline`, `Domain`, `Estimate`, `EstimatingMetric`, `EstimationConsiderations`,
`Example`, `ExtensibleElement`, `ExternalReference`, `Guidance`, `Guideline`, `Iteration`,
`MethodConfiguration`, `MethodContentElement`, `MethodContentPackage`, `MethodContentUse`,
`MethodLibrary`, `MethodPlugin`, `Metric`, `Milestone`, `Outcome`, `Phase`, `PlannedElement`,
`PlanningData`, `Practice`, `Process`, `ProcessComponent`, `ProcessComponentUse`,
`ProcessElement`, `ProcessPackage`, `ProcessPattern`, `ProcessPlanningTemplate`,
`Qualification`, `Report`, `ReusableAsset`, `Roadmap`, `RoleDefinition`, `RoleSet`,
`RoleUse`, `Section`, `Step`, `SupportingMaterial`, `TaskDefinition`, `TaskUse`,
`TeamProfile`, `Template`, `TermDefinition`, `ToolCategory`, `ToolDefinition`, `ToolMentor`,
`VariabilityElement`, `Whitepaper`, `WorkBreakdownElement`, `WorkDefinition`,
`WorkProductDefinition`, `WorkProductUse`.

### Relações para `SPEMRelation`

`ActivityExtension`, `AggregatedRole`, `Aggregation`, `BaseConfiguration`, `BasePlugin`,
`Composition`, `ImpactedBy`, `LocalContribution`, `LocalReplacement`, `MethodContentTrace`,
`NestedBreakdownElement`, `OptionalityMandatory`, `OptionalityOptional`, `PackageSelection`,
`ParameterIn`, `ParameterInOut`, `ParameterOut`, `Performer`, `RequiredResults`,
`ResponsibilityAssignment`, `Suppressed`, `VariabilityContributes`, `VariabilityExtends`,
`VariabilityExtendsReplaces`, `VariabilityReplaces`, `WorkProductRelationship`.

## Como verificar

O [guia em português](GUIA-PT.md) orienta a escolha de uma vista e reúne os exemplos. O [README](README.md) indica a dependência e os comandos para extrair o pacote com DocStrip e compilar o manual e as figuras.

## Limites de conformidade

A conformidade formal da seção 2 inclui requisitos de metamodelo e de intercâmbio. A representação de um elemento por palavra-chave comprova apenas a disponibilidade do desenho. O pacote não valida extremidades, multiplicidades ou restrições do metamodelo, não resolve configurações, variabilidade ou comportamento e não importa nem exporta o XMI normativo. A matriz registra suporte gráfico e não certifica o ponto de conformidade *SPEM Complete*.
