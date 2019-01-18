## AssetScheme
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| assetType       | character varying(255)   |           | not null |         | extended |              | 
| metadata        | character varying(255)   |           | not null |         | extended |              | 
| approver        | character varying(255)   |           |          |         | extended |              | 
| administrator   | character varying(255)   |           |          |         | extended |              | 
| allowedScriptHashes | jsonb                    |           | not null |         | extended |              |
| supply          | numeric(20,0)            |           |          |         | main     |              | 
| networkId       | character varying(255)   |           |          |         | extended |              | 
| shardId         | integer                  |           |          |         | plain    |              | 
### Indexes
    "AssetSchemes_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "AssetSchemes_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
### Referenced by
    TABLE ""AssetImages"" CONSTRAINT "AssetImages_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "AssetSchemes"("transactionHash") ON DELETE CASCADE

## AssetImages
     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
-----------------+--------------------------+-----------+----------+---------+----------+--------------+-------------
 transactionHash | character varying(255)   |           | not null |         | extended |              | 
 assetType       | character varying(255)   |           | not null |         | extended |              | 
 image           | bytea                    |           | not null |         | extended |              | 

### Indexes
    "AssetImages_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "AssetImages_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "AssetSchemes"("transactionHash") ON DELETE CASCADE