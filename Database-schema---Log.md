## Logs
|  Column   |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| id        | character varying(255)   |           | not null |         | extended |              | 
| date      | character varying(255)   |           | not null |         | extended |              | 
| count     | integer                  |           | not null |         | plain    |              | 
| type      | character varying(255)   |           | not null |         | extended |              | 
| value     | character varying(255)   |           |          |         | extended |              | 

### Indexes
    "Logs_pkey" PRIMARY KEY, btree (id)
