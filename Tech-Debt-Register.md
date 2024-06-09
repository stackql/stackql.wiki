This is a staging place for Tech Debt items; these shall be batched into tickets at times.

## Items

| Description | Example | Ticket (if any) | 
| ---- | ---- | ---- |
| Function `ExtractLHSTable` in module `parserutil`   |     |     |
| Same resource, different method inside same query is not supported   |  <pre> select  <br/> </pre> split_part(rings.name, '/', -1) as key_ring_name, <br/> </pre> split_part(keys.name, '/', -1) as key_name <br/> </pre>rom google.cloudkms.key_rings rings  <br/> </pre>nner join google.cloudkms.crypto_keys keys  <br/> </pre>n keys.keyRingsId = split_part(rings.name, '/', -1) and keys.projectsId = 'stackql-demo' <br/> </pre>nner join google.cloudkms.crypto_keys key_detail <br/> </pre>n key_detail.keyRingsId = split_part(rings.name, '/', -1) and key_detail.cryptoKeysId = split_part(keys.name, '/', -1) <br/> </pre>here rings.projectsId = 'stackql-demo' and rings.locationsId = 'global' and keys.locationsId = 'global' and key_detail.locationsId = 'global' and key_detail.projectsId = 'stackql-demo'  <br/> </pre>   |     |
|     |     |     |
|     |     |     |
|     |     |     |
|     |     |     |


