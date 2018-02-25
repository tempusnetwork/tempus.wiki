# Tick mechanism
* The idea is that anyone who publishes a tick candidate, can participate to be the winning tick
* The idea is inspired by how conception works in nature, an egg being fertilized
* This allows to choose a high-fitness tick, which fulfills a certain number of selection criteria

**Selection criteria:**
* Including as many pings as possible from previous ticks
  * This means you cannot exclude other peoples pings, thereby increasing your own uptime while decreasing others
* Excluding pings that have not been seen before - unless that ping accepted by >50% of current collects
  * This is done to have a voting-to-be-accepted mechanism for new peers that have never been seen before

**Selection criteria effects**
1) You include as many peers as possible from previous collects
2) Spamming network with thousand nodes immediately not possible. Each node needs to be accepted first

**Another mechanism to be added is timestamping** 
* Each tick is forged programatically every 30 min
* This allows for collection of any amount of candidate ticks within a set 30 minute time frame
* The set of ticks loop around. So there is a max amount of ticks and the oldest one gets overwritten by newest one 
  * This is to discount the effect of "oldest wins", essentially forcing a renewal of uptime effort say every 3 months
* To make this possible, an un-gameable timestamping mechanism needs to be chosen
  * For example, a variant of choosing the median timestamp of all previous / current collects