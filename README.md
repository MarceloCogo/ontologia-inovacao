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
- `relatorio/` — relatório final no formato CEUR ([ver no navegador](relatorio/Relatorio_Ontologia_Inovacao.pdf)).
- `apresentacao/` — slides do seminário em PDF ([ver no navegador](apresentacao/Apresentacao_Ontologia_Inovacao.pdf)).
- `diagramas/` — diagramas em Graphviz: fonte `.dot` e saídas `.svg` e `.pdf`. Para regerar: `dot -Tsvg arquivo.dot -o arquivo.svg`.

## Método e fontes

**Método:** SABiO, *Systematic Approach for Building Ontologies* (Falbo, 2014): propósito e escopo, questões de competência, captura e formalização, implementação em OWL (Protégé), testes com o raciocinador HermiT e com consultas SPARQL, e documentação segundo o *ontology-pub-bp*.

**Fontes de domínio**
- Manual de Oslo (OECD/Eurostat, 2018): definição de inovação.
- ISO 56000 e ISO 56002: vocabulário e sistema de gestão da inovação.
- ISO 56007: gestão de oportunidades e ideias.
- ISO 56008: mensuração de operações de inovação.
- Adams, Bessant e Phelps (2006) e Desouza et al. (2009): processo de inovação e mensuração.

**Vocabulários reutilizados:** RDFS e OWL 2, Dublin Core (`dc:`), DCMI Metadata Terms (`dcterms:`) e VANN (`vann:`).

## Referências

- ADAMS, R.; BESSANT, J.; PHELPS, R. Innovation management measurement: a review. *International Journal of Management Reviews*, v. 8, n. 1, p. 21–47, 2006. https://doi.org/10.1111/j.1468-2370.2006.00119.x
- ALMEIDA, J. P. A. *Ontology Publication Best Practices*. GitHub. https://github.com/jpalmeida/ontology-pub-bp
- DESOUZA, K. C. et al. Crafting organizational innovation processes. *Innovation: Management, Policy & Practice*, v. 11, n. 1, p. 6–33, 2009. https://doi.org/10.5172/impp.453.11.1.6
- FALBO, R. A. SABiO: Systematic Approach for Building Ontologies. In: *ONTO.COM/ODISE@FOIS 2014*. CEUR Workshop Proceedings, v. 1301, 2014. https://ceur-ws.org/Vol-1301/ontocomodise2014_2.pdf
- ISO. *ISO 56000:2025; ISO 56002:2019; ISO 56007:2023; ISO 56008:2024* — Innovation management. Genebra: ISO.
- OECD; EUROSTAT. *Oslo Manual 2018: guidelines for collecting, reporting and using data on innovation*. 4. ed. Paris: OECD Publishing; Luxembourg: Eurostat, 2018. https://doi.org/10.1787/9789264304604-en
- W3C. *OWL 2 Web Ontology Language: Document Overview*. 2. ed. W3C Recommendation, 2012. https://www.w3.org/TR/owl2-overview/
- W3C. *SPARQL 1.1 Query Language*. W3C Recommendation, 2013. https://www.w3.org/TR/sparql11-query/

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
