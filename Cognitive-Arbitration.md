To understand terms, roles and processes used in the workflow one may refer to [Cognitive Arbitration System](Cognitive-arbitration-system)

# First Stage (Closed Arbitration)

1. For each Validator that has not confirmed cognitive work of an Initial Worker such a worker has a right to Appeal for an Closed Arbitrage procedure
2. In case of Appeal (called Initial Appeal) Initial Worker (now becoming Initial Appealing Worker) puts additional stake that would be sufficient to pay for the work of 3 Arbiter Nodes.
3. Upon deposit is made Pandora contract selects 3 random validators with high reputation (called Arbiters).
4. The client who has paid for the task is allowed to veto any of them and randomly select a new one. ??? — Question: may be not a client, but give the right of 2 vetoes to each of the Initial Worker and Initial Validator Nodes?
5. Then, these 3 Arbiters check the results of cognitive work. 
6. If all three validators reach the same result, the arbitration has reached a verdict. The node or the validator of the previous stage that was found to be faulty (Faulty Node) is given the right to proceed to the public arbitration stage (becoming Appealing Node).
7. If the Faulty Node does not response within some timeframe or explicitly rejects public arbitration then it is destroyed and its stake is distributed among all tree Arbiters.
8. If the 3 Arbiters could not agree, then we go to the second (final) round of arbitration.

![Initial Appeal Sequence](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/sequence_initial_appeal.plantuml)

![Closed Arbitration Sequence](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/sequence_closed_arbitration.plantuml)

![Initial Appeal Activity Diagram](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/activity_initial_appeal.plantuml)

# Second Stage (Public Arbitration)

In the second arbitration, which is final, validation is crowdsourced: participation is open to any node in the network who has either high reputation or high stake. Participation there is a great way for high-stake nodes to gain reputation quickly; the main reward here is reputation and not payment. 

1. Pandora contract opens public arbitration round with some time limit. Nodes wishing to participate announce their intention. These nodes must have high stake or reputation.
2. Any last-minute huge influx of nodes will prolong the arbitration for a while, so that the community gets the time to react. 
3. After the time has run, Public Arbitration starts.
4. Each of registered for public arbitration nodes performs computations and report their readiness to ship the verdict + encrypted verdict.
5. After some timeout the round is closed. Those nodes that didn't declared their readiness are excluded from the quorum and penaltied with some stake.
6. All nodes that are in quorum report their keys opening verdict decision. Verdict is reached if 75% of the quorum participants reach the same result.
7. If it is impossible to reach 75% consensus, all quorum participants are penalized by losing a part (not all) of their stake and reputation and the task is returned to the client unsolved (with partial payback).
8. Any faulty participants at all stages are destroyed, losing their stake and reputation, and their stakes are distributed among true participants. 

![Initial Appeal Sequence](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/sequence_public_appeal.plantuml)

![Closed Arbitration Sequence](http://www.plantuml.com/plantuml/proxy?src=https://github.com/pandoraboxchain/techspecs/raw/ef1f542d3c7366533b60f4802ed5f1dfb8d7de65/sequence_public_arbitration.plantuml)