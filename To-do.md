## High prio

- [ ] Fix the chain: Limit to X months or whatever, relay chain to new peers, smart update when offline for 10 hrs etc 
- [ ] Write out complete blockception protocol together with timestamp
- [ ] Why would anyone forward others pings? Only incentivized to forward own pings (to get highest uptime)

## Medium prio
- [ ] Check several nodes use same pubkey (for ex by setting config gen_rand_addr = False and run multiple)
- [ ] Malicious intent on ?addr and ?redistributions in URL query
- [ ] Figure out proper consensus mechanism, including reference to previous hash (and potential collisions)
- [ ] Need to add rogue client which tries to attack the network in as many ways as possible
- [ ] What if rogue peer sends fake port? Can do a mirror ddos?
- [ ] testing! 

## Rest

- [ ] Make more secure way of retrieving private key
- [ ] Fix repeated redundant rehashing done for retrieving hash list with hash()
- [ ] Smarter rehashing (C or C++) + mining + similarity score validation
- [ ] Smarter genesis hash/structure
- [ ] Sanitize input/better schema validation
- [ ] Dns seed
- [ ] Remove fullpeers

## Done

- [X] Fix all too broad excepts..
- [X] Re-adapt mutual_add to use signatures or pubkey validation

## Disregarded