# Criteria
## Incentives
* Incentive to prove one has a functioning node every X minutes 
* Incentive to include/share other's uptime proofs 
* Incentive to create winning block
* Incentive to reuse your mining address, ideally over several nodes, over creating many addresses
  * This makes for public accountability
* Incentive for continuous service toward the network (eg. by cutting off the past, looping around) 
## Safety against attacks
* Including as many pings from previous block as possible
* 50% voted-to-be-new-peer mechanism
* Network takeover / 51% attack not possible by spinning up botnet
* Fairness of pings: if you were up at time X and can prove it, you must be included
## Consensus 
* Clear way for entire network to accept winning block
* Clear consensus mechanism in case of simultaneous/conflicting block solutions 
* Data-structure with clear and consistent global overview of every participating node's uptime 
## Scalability 
* Batching for scalability
* 1 node? 10 nodes? 10k nodes? 10 million nodes? 