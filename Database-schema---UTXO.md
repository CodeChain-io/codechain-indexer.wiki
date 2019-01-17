## UTXOs
|         Column         |           Type           | Collation | Nullable |               Default               | Storage  | Stats target | Description 
|------------------------|--------------------------|-----------|----------|-------------------------------------|----------|--------------|-------------
| id                     | bigint                   |           | not null | nextval('"UTXOs_id_seq"'::regclass) | plain    |              | 
| address                | character varying(255)   |           | not null |                                     | extended |              | 
| assetType              | character varying(255)   |           | not null |                                     | extended |              | 
| lockScriptHash         | character varying(255)   |           | not null |                                     | extended |              | 
| parameters             | jsonb                    |           | not null |                                     | extended |              | 
| amount                 | numeric(20,0)            |           | not null |                                     | main     |              | 
| transactionHash        | character varying(255)   |           | not null |                                     | extended |              | 
| transactionOutputIndex | integer                  |           | not null |                                     | plain    |              | 
| assetScheme            | jsonb                    |           | not null |                                     | extended |              | 
| usedTransactionHash    | character varying(255)   |           |          |                                     | extended |              | 
| blockNumber            | integer                  |           | not null |                                     | plain    |              | 

### Indexes
    "UTXOs_pkey" PRIMARY KEY, btree (id)
### Foreign-key constraints
    "UTXOs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    "UTXOs_usedTransactionHash_fkey" FOREIGN KEY ("usedTransactionHash") REFERENCES "Transactions"(hash) ON DELETE SET NULL

## UTXOSnapshots
|   Column    |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| snapshotId  | bigint                   |           | not null |         | plain    |              | 
| blockNumber | integer                  |           | not null |         | plain    |              | 
| snapshot    | jsonb                    |           | not null |         | extended |              | 
### Indexes
    "UTXOSnapshots_pkey" PRIMARY KEY, btree ("snapshotId")
### Foreign-key constraints
    "UTXOSnapshots_snapshotId_fkey" FOREIGN KEY ("snapshotId") REFERENCES "SnapshotRequests"(id) ON DELETE CASCADE
