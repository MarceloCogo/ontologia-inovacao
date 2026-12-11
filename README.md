# Ontologia do Processo de Inovação Corporativa

Ontologia operacional em OWL 2 para o processo de inovação corporativa, no recorte do **intraempreendedorismo**. Ela liga programas, campanhas e desafios a ideias, avaliações (com critérios e pareceres), decisões, projetos, soluções, implantações, resultados e medições. O caso fictício **Empresa Aurora** serve de exemplo de instanciação.

| | |
|---|---|
| IRI | `https://purl.org/ontologia-inovacao` |
| Versão | 1.0.0 — `https://purl.org/ontologia-inovacao/1.0.0` |
| Prefixo | `oinov:` → `https://purl.org/ontologia-inovacao#` |
| Licença | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Documentação | [`docs/index.html`](https://marcelocogo.github.io/ontologia-inovacao/) (gerada com pyLODE) |
| Método | SABiO (Falbo, 2014) |

**Como citar:** CÔGO, Marcelo. *Ontologia do Processo de Inovação Corporativa*. Versão 1.0.0. Vitória: UFES, 2026. Disponível em: https://purl.org/ontologia-inovacao.

## Conteúdo

- `docs/ontologia-inovacao.ttl` e `docs/ontologia-inovacao.owl` — a ontologia (Turtle e RDF/XML, mesmo grafo).
- `docs/index.html` — documentação HTML gerada com `pylode docs/ontologia-inovacao.ttl -o docs/index.html`.
- `consultas/` — consultas SPARQL QC01 a QC10 e o resultado da QC10 em CSV.
- `apresentacao/` — slides do seminário em PDF ([ver no navegador](apresentacao/Apresentacao_Ontologia_Inovacao.pdf)) e em PowerPoint.
- `diagramas/` — diagramas em Graphviz: fonte `.dot` e saídas `.svg` e `.pdf`. Para regerar: `dot -Tsvg arquivo.dot -o arquivo.svg`.

## Diagramas

### Classes e relações do processo
![Classes e relações do processo de inovação](diagramas/01_fluxo_classes.svg)

### Pessoas, responsabilidades e axiomas
`Avaliador` e `Parecerista` são classes definidas, e seus membros são inferidos pelo raciocinador. Este diagrama e o anterior cobrem, juntos, as 29 propriedades de objeto.

![Pessoas, papéis e axiomas](diagramas/02_roles_axiomas.svg)

### Caso Aurora: dois percursos de intraempreendedorismo
![Instâncias do caso Aurora](diagramas/03_grafo_caso_aurora.svg)

### Avaliação e pareceres
![Pedidos de parecer: um respondido e outro pendente](diagramas/04_grafo_pareceres.svg)

## Números da versão 1.0.0

20 classes, 29 propriedades de objeto, 17 propriedades de dados, 28 indivíduos e 622 triplas. O HermiT (Protégé) classifica a ontologia como consistente e infere `Avaliador` = {Ana, Bruno} e `Parecerista` = {Carla}.

Trabalho da disciplina Ontologias e Grafos de Conhecimento — UFES, 2026.
