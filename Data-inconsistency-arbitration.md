# Main Workflow

1. If an incorrect status is reported by >50% of worker nodes, the job and payment returned to the client (except data check deposit part)
2. Else, for each batch where worker node reported incorrect data a new lottery is performed, for N times.
3. If all N times workers respond with data incorrect status, goto pt 1
4. If some worker accepts the job, the job is performed and workers that declined the data are fined from their stake/reputation

# Algorithm Selection

On (Use Case Diagrams)[Use-cases] we have an important case of verification of kernel/dataset files consistency and integrity. For instance, Kernel or Dataset Providers are able (intentionally or unintentionally) to upload broken files or provide wrong meta-information (like an incorrect number of records in the dataset). To check the data correctness some amount of work has to be done: all files must be downloaded, put into memory and checked. These files are not used until actual Cognitive Work is performed, so without pre-check misinformation would be revealed only at the stage of Contracted Cognitive Computing.

There are several possible ways to mitigate this issue:
1. Add some initial data verification. This verification will require some Arbitration as well and renders either into a procedure with trusted parties required or complicated multi-stage algorithm adding too much to the development and generic system complexity.
2. Put responsibility for data checks on the Client, who pays for Cognitive Work and incentivised to check the correctness of all of the data.
3. Perform verification right at the Cognitive Computing stage, expecting that Worker Nodes will report data inconsistency or, if not, it would be revealed during the verification stage.

We have selected No.3  

# Game theory model

![Game Data Verification At Cognitive Stage](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/pandoraboxchain/techspecs/master/game_data_validation_at_cognitive_stage.plantuml)