# Database monitoring and troubleshooting

## Monitoring queries



## Monitoring tables

## Monitoring indexes
All the indexes in SIMS database are `btree` indexes except for `sims.user_first_name_last_name` which is a `gin` index. 
The strategy to find bloated indexes is different for `btree` and `gin` indexes. 

### Identifying bloated Btree indexes(Requires extension `pgstattuple`)

```sql
-- Run as superuser
select
	i.schemaname,
	i.relname as table_name,
	i.indexrelname as index_name,
	pg_size_pretty(pg_relation_size(i.indexrelid)) as index_size_pretty,
	stat.avg_leaf_density,
	stat.leaf_fragmentation,
	stat.empty_pages,
	stat.deleted_pages,
	case
		when stat.leaf_fragmentation > 50 then 'REINDEX NOW'
		when stat.leaf_fragmentation > 30 then 'REINDEX SOON'
		when stat.avg_leaf_density < 50 then 'BLOATED'
		else 'HEALTHY' end 
	as index_bloat_status
	from
		pg_stat_user_indexes i
	join 
    pg_class c on
		i.indexrelid = c.oid
	join 
    pg_am am on
		c.relam = am.oid
	cross join lateral
    pgstatindex(i.indexrelid) stat
	where
		am.amname = 'btree'
		and pg_relation_size(i.indexrelid) > 1024 * 1024
		-- Filter only indexes > 1MB
	order by
		stat.leaf_fragmentation desc;
```

### Fixing bloated Btree indexes

```sql
--Run as nonsuperuser
REINDEX INDEX CONCURRENTLY index_name; 

--Optional: If needed to re-index all the indexes in a table
REINDEX TABLE CONCURRENTLY table_name;
```

### Identifying bloated Gin indexes(Requires extension `pgstattuple`)
As we have only one GIN index `sims.user_first_name_last_name`, the steps to identify are very brief here.

```sql
```