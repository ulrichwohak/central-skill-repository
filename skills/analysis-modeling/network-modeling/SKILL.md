---
name: network-modeling
description: General network data and graph modeling workflow. Use when constructing, validating, analyzing, modeling, or reporting networks, graphs, edge lists, node tables, bipartite graphs, multilayer networks, temporal networks, adjacency/incidence/Laplacian matrices, centrality measures, communities, diffusion processes, link prediction, graph embeddings, or sparse graph-based statistical models.
---

# Network Modeling

## Core Principle

Treat a network as a measurement design before treating it as a model object. Define what nodes and
edges mean, validate that the constructed graph matches that definition, and keep interpretation
within what the data-generating process can support.

## Scope The Network

Start by writing a short graph specification:

- Research question or operational decision the network should answer.
- Node type or types, including the unit of observation and identifier source.
- Edge meaning: relation, event, co-occurrence, flow, similarity, dependency, or inferred tie.
- Direction, weight, timestamp, duration, sign, and confidence score if applicable.
- Whether multiple edges, self-loops, isolates, missing nodes, or dangling edges are allowed.
- Whether the graph is simple, directed, weighted, bipartite, multilayer, hypergraph-like, or temporal.
- Boundary rule: which nodes and edges are in scope, and what is intentionally excluded.

If the node or edge definition is ambiguous, resolve that before computing metrics.

## Represent Data Explicitly

Prefer separate, documented tables:

- Node table: stable node id, node type, labels, attributes, source, and validity dates.
- Edge table: source id, target id, edge type, weight, timestamp, source, and provenance fields.
- Optional metadata: extraction date, filters, version, schema, and known limitations.

Preserve raw identifiers and create explicit maps for internal integer indices. Save matrix row and
column ordering with every adjacency, incidence, Laplacian, transition, or precision matrix.

## Validate Construction

Before analysis, check:

- Node and edge counts before and after every filter.
- Duplicate nodes, duplicate edges, missing ids, orphan edges, and unexpected self-loops.
- Attribute missingness and whether missingness is structurally meaningful.
- Degree distributions by node type and edge type.
- Connected components, isolates, and giant-component share.
- Directional balance, reciprocity, and symmetry when relevant.
- Weight ranges, timestamp ranges, and impossible dates or negative durations.
- Sensitivity to entity resolution, edge thresholds, temporal windows, and boundary rules.

For temporal networks, prevent look-ahead leakage: construct each snapshot using only information
available at or before that time.

## Choose The Graph Form

Use the graph form that preserves the information needed for the question:

- Use bipartite graphs when ties are mediated by two different entity types.
- Use projections only when projection artifacts are acceptable; report the projection rule.
- Use multilayer graphs when edge types should remain distinct.
- Use temporal graphs when order, duration, churn, or diffusion timing matters.
- Use weighted graphs when tie intensity is substantively meaningful and measured consistently.
- Use directed graphs when sender/receiver, origin/destination, cause/order, or dependency matters.

Avoid collapsing graph structure for convenience unless the lost information is irrelevant to the
claim.

## Select Analysis Methods

Match methods to claims:

- Descriptive structure: density, degree, paths, components, clustering, assortativity, reciprocity.
- Node or edge position: centrality, brokerage, constraint, k-core, role discovery.
- Group structure: connected components, communities, blocks, clusters, cores and peripheries.
- Flow or diffusion: reachability, cascades, random walks, contagion models, transition matrices.
- Prediction: link prediction, node classification, graph embeddings, graph neural models.
- Statistical modeling: ERGM, stochastic block models, latent space models, panel network models,
  GMRF or Laplacian-regularized models.

Do not report a metric as importance, influence, hierarchy, similarity, or causality unless the edge
definition and identification strategy justify that interpretation.

## Build Matrix Objects Carefully

Define matrix semantics before estimation:

- Adjacency matrix: edge direction, weights, diagonal convention, and node ordering.
- Incidence matrix: edge-node orientation and edge ordering.
- Degree matrix: weighted or unweighted degree definition.
- Laplacian: combinatorial, normalized, signed, directed, or regularized variant.
- Transition matrix: row- or column-stochastic convention.
- Precision or covariance matrix: statistical assumptions and positive-definiteness requirements.

For sparse graphs, use sparse matrix formats and avoid dense conversions except on tiny validation
fixtures.

## Interpret Conservatively

State what each result is:

- A description of observed structure.
- A prediction under a fitted model.
- A latent score under stated assumptions.
- A simulation result under specified dynamics.
- A causal estimate only when a credible identification strategy is present.

Use known-case checks where possible. Treat motifs, communities, bridges, hubs, and outliers as
prompts for investigation, not conclusions by themselves.

## Reproducibility Checklist

Record with each graph artifact:

- Input data versions and extraction commands.
- Filtering and entity-resolution rules.
- Graph schema and matrix conventions.
- Software versions and random seeds.
- Parameters, thresholds, and temporal windows.
- Validation diagnostics.
- Known limitations and interpretation boundaries.
