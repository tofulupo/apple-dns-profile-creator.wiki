# Domain rules

The **Domains** row under **Behavior & rules** has two fields that both take a
list of domains. They are opposites rather than duplicates, and neither blocks
anything: the domains they leave out go to the network's own DNS.

| Field                          | Effect                                                                |
| ------------------------------ | --------------------------------------------------------------------- |
| **Skip encrypted DNS for**     | A deny list. Encrypted DNS is used everywhere _except_ these domains. |
| **Use encrypted DNS only for** | An allow list. Encrypted DNS is used _only_ for these domains.        |

Leaving both empty - **the default** - sends every query through the encrypted
resolver, which is usually what you want.

> [!NOTE]
> "Use encrypted DNS only for" is for split DNS, where an internal resolver
> should answer for one zone and the network's own resolver for everything else.
> A single leading `*` is allowed, so `*.example.com` and `example.com` both
> match `mail.example.com`.

Under the hood they are different mechanisms: exclusions become `OnDemandRules`
that switch the resolver off, while the limit becomes `SupplementalMatchDomains`
inside `DNSSettings`. Setting both is legal but rarely useful.
