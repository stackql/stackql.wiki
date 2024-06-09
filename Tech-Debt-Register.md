This is a staging place for Tech Debt items; these shall be batched into tickets at times.

## Items

| Description | Example | Ticket (if any) | 
| ---- | ---- | ---- |
| Function `ExtractLHSTable` in module `parserutil`   |     |     |
| Same resource, different method inside same query is not supported   |  `select listing.Identifier as vpc_id, json_extract(detail.Properties, '$.CidrBlock') as vpc_cidr_block, json_extract(detail.Properties, '$.Tags') as vpc_tags from  aws.cloud_control.resources listing inner join aws.cloud_control.resources detail on detail.data__Identifier = listing.Identifier where listing.data__TypeName = 'AWS::EC2::VPC' and listing.region = 'ap-southeast-1' and detail.region = 'ap-southeast-1' and detail.data__TypeName = 'AWS::EC2::VPC' order by vpc_id desc;`   |     |
| 3 table dataflows not supported   |  <pre> select  <br/> split_part(rings.name, '/', -1) as key_ring_name, <br/>  split_part(keys.name, '/', -1) as key_name <br/> from google.cloudkms.key_rings rings  <br/> inner join google.cloudkms.crypto_keys keys  <br/> on keys.keyRingsId = split_part(rings.name, '/', -1) and keys.projectsId = 'stackql-demo' <br/> inner join google.cloudkms.crypto_keys key_detail <br/> on key_detail.keyRingsId = split_part(rings.name, '/', -1) and key_detail.cryptoKeysId = split_part(keys.name, '/', -1) <br/> where rings.projectsId = 'stackql-demo' and rings.locationsId = 'global' and keys.locationsId = 'global' and key_detail.locationsId = 'global' and key_detail.projectsId = 'stackql-demo'  <br/> ; </pre>   |     |
|     |     |     |
|     |     |     |
|     |     |     |
|     |     |     |


