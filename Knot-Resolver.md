[Knot-Resolver](https://www.knot-resolver.cz/) is a powerful DNS resolver that can be run by an ISP, a network administrator, or just on your personal machine.

In your `kresd.conf` add something like:

```lua
-- TOR
local tor_dns = "127.191.0.1@5353" -- Address and port of TOR daemon "DNSPort"
local tor = policy.todnames({'onion', 'exit'})
policy.add(policy.suffix(policy.FLAGS({'NO_CACHE'}), tor))
policy.add(policy.suffix(policy.STUB{tor_dns}, tor))
```