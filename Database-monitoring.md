# Database monitoring and troubleshooting

## Monitoring queries



## Monitoring tables

## Monitoring indexes
All the indexes in SIMS database are `btree` indexes except for `sims.user_first_name_last_name` which is a `gin` index. 
The strategy to find bloated indexes is different for `btree` and `gin` indexes. 

### Identifying bloated Btree indexes(Requires extension `pgstattuple`)

```sql

```