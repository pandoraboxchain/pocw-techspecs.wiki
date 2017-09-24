# Terms and Definitions

* Original Worker Node (OWN): worker that performed cognitive work that was not confirmed by a validator
* Original Validator Node (OVN): validator that was checking Original Worker Node
* Closed Arbitration Arbiter Node (CAAN) and their Collegium, consisting of three of them
* Appealing Nodes (ApN):
    - Initial Appealing Node (IApN)
    - Publicly Appealing Node (PApN)
* Closed Arbitration (CA)
* Closed Arbitration Outcome:
    - Closed Arbitration Verdict (CA:v)
    - Closed Arbitration No Verdict (CA:nv)
* Public Arbitration (PA)
    - by Appeal (PA-A)
    - by Closed Arbitration No Verdict case (PA-N)
* Public Arbitration Outcome:
    - Public Arbitration Verdict (PA:v)
    - Public Arbitration No Verdict (PA:nv)
* Public Arbitration Applicant/Participant Nodes (PAAN):
    - Public Arbitration Quorum Nodes (PAQN), simply Quorum
    - Public Arbitration Excluded Nodes (PAEN)
* Closed Arbitration Stake (CAS)
* Public Arbitration Stake (PAS)
* Additional Appeal Stake (AAS)
* Faulty Node(s) (FN)
* True Node(s) (TN)

# Use Cases

![Cognitive Arbitration Use Cases](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/use_cases_cognitive_arbitration.plantuml)

# Actors

![Cognitive Arbitration Actors](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/use_cases_cognitive_arbitration_actors.plantuml)

# States

![Actors State Diagram](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/state_actors.plantuml)

# Arbitration Stakes

Arbitration Participants (Worker nodes participating Arbitration) found Faulty assign their stakes to a common "fund", that is distributed among True Nodes.

Arbitration Participants:
- Original Worker Node (both rounds)
- Original Validator Node that found Original Worker as Faulty (both rounds)
- 3 Arbiter Nodes (both rounds)
- Public Quorum Arbiter Nodes (public round)
- Public Arbiter Nodes outside Quorum because of timeout (public round)

## Closed Arbitration Stakes

Closed Arbitration Stake (CAS) is formed of:
- Original Worker Node stake (default worker stake)
- Original Validator Node stake (increased worker stake required for becoming Validator)

Public Arbitration Round is not started only if:
- 3 Arbiter Nodes reached Verdict unanimously and Faulty Node does not applied for a Public Arbitration

In this case Stake is distributed as following:
- True Node receives its stake back
- The left amount is assigned to 3 Arbiter Nodes in the same proportion

## Public Arbitration Stakes

Public Arbitration Stake (PAS) is formed of:
- All stakes of the participants of the Closed Arbitration Round (see above) — Part A
- 3 Arbiter Node stakes (ANS, increased worker stake required for becoming Validator) participating in the Closed Arbitration Round - Part B
- Additional stake equal to the difference between Part A (CAS) and Part B (ANS) put by the Faulty Node at the moment of Public Arbitration request
- Public Arbitrating Nodes stakes (PANS)

PAS = CAS + ANS + (ANS - CAS) + PANS = 2 * ANS + PANS
