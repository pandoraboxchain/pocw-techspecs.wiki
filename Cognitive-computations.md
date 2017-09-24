# Main Workflow

1. Client chooses (or creates himself) kernels and datasets from decentralized market via Client App for cognitive work.
2. Client App downloads kernel and dataset data and metadata from IPFS and checks their consistency and  integrity:
    - all necessary data should be provided;
    - file formats should be correct;
    - data dimensions should match kernel input dimension;
    - number of data records should match number provided in metadata;
    - computation complexity should match number provided in metadata.
3. Client App splits dataset into batches according to the Client requirements (speed, price) and uploads them to IPFS
4. Client App creates submission package (_computation request transaction_) with the following info:
    - address of the used kernel;
    - address of the used dataset;
    - addresses of dataset batches;
    - quality control level;
    - speed/performance control configuration;
    - deposit amount in PANs, including payments to kernel and dataset providers, quality control payments, speed/parallelism extra charges and additional costs for prioritization of the work.
5. Computation request transaction is submitted to a smart contract.
6. Smart contract accepts data and validates transaction:
    - checks if kernel and dataset matches in input data dimensions;
    - checks if the payment is sufficient.
7. Smart contract creates subset of valid computing nodes and performs lottery between them.
8. Winning nodes downloads data and models and check their integrity (all files are in a correct format) and consistency (defined data chunk exists and contains specified amount of data records, corresponding to the specified amount of computation resources):
    - all necessary data should be provided;
    - file formats should be correct;
    - data dimensions should match kernel input dimension;
    - number of data records should match number provided in metadata;
    - computation complexity should match number provided in metadata.
9. If the winning nodes accept the request they notify smart contract (with some max. timeout on the response) and must perform computations within expected time computed by smart contract basing on the amount of work submitted and worker node registered performance.
10. If the winning nodes reject the request they notify smart contract with the rejection reason:
    - Busy. This results in penalty in worker reputation or penalty in worker stake if reputation is zero.
    - Invalid, if the data are inconsistent or have broken integrity.
11. If the winning node does not respond within the defined timeout it is penaltied as for "busy" response but with a higher penalty.
12. If some workers did respond with invalid status or were timed out, the lottery the lottery is repeated for some number of times, until the sufficient amount of workers have accepted the job (and if none of them have reported data incorrectness). If after N repeats we haven't found the necessary amount, the client gets full payback and job does not start. Client gets notification "Not enough resource available, please split the job to a smaller number of batches or wait while network become more responsive".
12. For those nodes that rejected computation because of busy status or timeout a new winning worker nodes are defined through the same lottery as in pt. 4.
13. If at least one of the winning nodes rejected work package with "invalid" status an arbitration mechanisms starts and all computations are suspended until arbitration is completed. The aim of arbitration is to determine whether the data are really inconsistent (then all original kernel/dataset validators are penaltied) or the node has lied (then the lying node is penaltied with reputation/stake).
14. If some workers have reported data incorrectness and we were unable to find the sufficient amount of validators after N repeats (with reduced demands for validator reputation each repeat?) the client gets partial payback (without data validation fee) and the job does not start. Client gets notification "There were a reports on data inconsistency, but the network was unable to check. Please re-check you data and submit a new request".
15. If all workers performed well, but we were unable to find the sufficient amount of validators after N repeats, then only part of the validation work is performed. In this case client gets partial payback (for those part that was not validated).

![Cognition Sequence Diagram 1](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/59605b8650a77fb189c8235bfe7166a1f67066f8/sequence_cognition_10.plantuml)

![Cognition Sequence Diagram 2](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/59605b8650a77fb189c8235bfe7166a1f67066f8/sequence_cognition_20.plantuml)

![Cognition Sequence Diagram 3](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/59605b8650a77fb189c8235bfe7166a1f67066f8/sequence_cognition_30.plantuml)

![Cognition Activity Diagram 1](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/59605b8650a77fb189c8235bfe7166a1f67066f8/activity_cognition_10.plantuml)

![Cognition Activity Diagram 2](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/59605b8650a77fb189c8235bfe7166a1f67066f8/activity_cognition_20.plantuml)

![Cognition Activity Diagram 2](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/59605b8650a77fb189c8235bfe7166a1f67066f8/activity_cognition_30.plantuml)

# Additional information

## How worker payout is defined

- Each worker can provide (and lately update) its own minimal price.
- These limits are used to pre-calculate median price
- When client pays deposit the app recommends price based on median pricing from miners
- The less pays client the higher timeout limits for the contract
- The system suggests equal payment to workers for each size of cognitive work (no of computations). Not time based!
- If client pays premium for the speed, then timeout is reduced and workers are additionally pre-selected according to their speed
- If client pays premium for quality, more validators are assigned AND more reputational workers are initially used