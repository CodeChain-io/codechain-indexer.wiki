## Blocks
|      Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description |
|------------------|--------------------------|-----------|----------|---------|----------|--------------|--------------------|
| hash             | character varying(255)   |           | not null |         | extended |              |
| parentHash       | character varying(255)   |           | not null |         | extended |              |
| timestamp        | integer                  |           | not null |         | plain    |              |
| number           | integer                  |           | not null |         | plain    |              |
| author           | character varying(255)   |           | not null |         | extended |              |
| extraData        | jsonb                    |           | not null |         | extended |              |
| transactionsRoot | character varying(255)   |           | not null |         | extended |              |
| stateRoot        | character varying(255)   |           | not null |         | extended |              |
| invoicesRoot     | character varying(255)   |           | not null |         | extended |              |
| score            | character varying(255)   |           | not null |         | extended |              |
| seal             | jsonb                    |           | not null |         | extended |              |
| miningReward     | numeric(20,0)            |           | not null |         | main     |              |

### Indexes
    "Blocks_pkey" PRIMARY KEY, btree (hash)
    "blocks_number_idx" btree (number)
    "blocks_timestamp_idx" btree ("timestamp")
### Referenced by
    TABLE ""Transactions"" CONSTRAINT "Transactions_blockHash_fkey" FOREIGN KEY ("blockHash") REFERENCES "Blocks"(hash) ON DELETE CASCADE