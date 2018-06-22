# Overview

Pandora Boxchain will have the following use cases, each of which will have its own workflow:

1. Creating and updating data structures
    - Creating/registering kernels and datasets
    - Updating kernels and dataset details (price updates only?)
2. Working nodes workflows
    - Cognitive computing workflow
    - Cognitive computation arbitration
3. Reviews and Plagiarism
    - Reviewing kernels and datasets by their users
    - Plagiarism arbitration
4. Governance
    - Registering worker node
    - Protocol changes


## General Idea Behind Use Cases

Each of use cases (show by ellipses) has its own workflow, described in separate issues. Each of workflows can be seen a s game (in terms of games theory), played by actors (human figures on the UML schemes below).

Thus,
- links between actors and use cases shows which players participate in which games
- links between actors shows which of them are subtypes of other actor types

# Actors

- Nodes
    - Worker Node — node performing cognitive computing tasks
    - Validator Node — worker node with sufficient stake validation procedures
    - Arbiter Node — validating node with high reputation
    - Governor Node — arbitrating node with highest reputation
    - Full Node — node with complete copy of blockchain but that does not participate in cognitive work (and cognitive mining)
    - Light Node — node that does not not participate in cognitive work (and cognitive mining) and does not have complete copy of blockchain
- Data Providers
    - Kernel Providers
    - Dataset Providers
- Clients - they create and pay for cognitive work. They can also be simultaneously data providers

![Use Cases Actors](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/pyrrha-techspecs/raw/88ef8bf6fc674f9b12aed00a9f482fa202066d73/use_cases_actors.plantuml)

# Entities

- Data entries, including kernels and datasets
    - Kernels, consisting of model and weights
    - Datasets
- Dataset batches, created by the Clients from dataset for a specific Cognitive Order
- Cognited data - output from cognitive task
- Inputs: kernels and datasets

# Use Cases

## Data Entities

![Use Cases Data Entities](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/pyrrha-techspecs/raw/88ef8bf6fc674f9b12aed00a9f482fa202066d73/use_cases_data_entities.plantuml)

## Cognitive Work

![Use Cases Data Entities](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/pyrrha-techspecs/raw/88ef8bf6fc674f9b12aed00a9f482fa202066d73/use_cases_cognitive_work.plantuml)

## Reviews & Plagiarism

TBD

## Governance

TBD