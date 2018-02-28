## High prio

- [ ] Fix chain: Limit length, relay to new/stale peers, genesis hash, consensus mechanism
- [ ] Write out complete ticking and timestamp protocol - can we remove scoring mech?
- [ ] Why would anyone forward others pings? Only incentivized to forward own pings

## Medium prio
- [ ] Check several nodes use same pubkey (set config gen_rand_addr = False and run multiple)
- [ ] Malicious intent on ?addr and ?redistributions in URL query
- [ ] What if rogue peer sends fake port? Can do a ddos reflection attack?
- [ ] Rogue client
- [ ] Unit tests

## Rest

- [ ] Make more secure way of retrieving private key
- [ ] Fix repeated redundant rehashing done for retrieving hash list with hash()
- [ ] Smarter hashing (C or C++) + mining + similarity score validation
- [ ] Sanitize input/better schema validation
- [ ] Dns seed
- [ ] Remove fullpeers

## Done

- [X] Fix all too broad excepts..
- [X] Re-adapt mutual_add to use signatures or pubkey validation

## Disregarded