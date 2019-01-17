## Accounts
|  Column   |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| address   | character varying(255)   |           | not null |         | extended |              | 
| balance   | numeric(20,0)            |           | not null |         | main     |              | 
| seq       | integer                  |           | not null |         | plain    |              | 
### Indexes
    "AssetSchemes_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "AssetSchemes_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
### Referenced by
    TABLE ""AssetImages"" CONSTRAINT "AssetImages_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "AssetSchemes"("transactionHash") ON DELETE CASCADE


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


## Transactions
|      Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|------------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| hash             | character varying(255)   |           | not null |         | extended |              | 
| blockNumber      | integer                  |           |          |         | plain    |              | 
| blockHash        | character varying(255)   |           |          |         | extended |              | 
| transactionIndex | integer                  |           |          |         | plain    |              | 
| type             | character varying(255)   |           | not null |         | extended |              | 
| seq              | numeric(20,0)            |           | not null |         | main     |              | 
| fee              | character varying(255)   |           | not null |         | extended |              | 
| networkId        | character varying(255)   |           | not null |         | extended |              | 
| sig              | character varying(255)   |           | not null |         | extended |              | 
| signer           | character varying(255)   |           | not null |         | extended |              | 
| invoice          | boolean                  |           |          |         | plain    |              | 
| errorType        | character varying(255)   |           |          |         | extended |              | 
| timestamp        | integer                  |           |          |         | plain    |              | 
| isPending        | boolean                  |           | not null |         | plain    |              | 
| pendingTimestamp | integer                  |           |          |         | plain    |              | 
### Indexes
    "Transactions_pkey" PRIMARY KEY, btree (hash)
### Foreign-key constraints
    "Transactions_blockHash_fkey" FOREIGN KEY ("blockHash") REFERENCES "Blocks"(hash) ON DELETE CASCADE
### Referenced by
    TABLE ""AssetDecomposeInputs"" CONSTRAINT "AssetDecomposeInputs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""AssetMintOutputs"" CONSTRAINT "AssetMintOutputs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""AssetSchemes"" CONSTRAINT "AssetSchemes_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""AssetTransferBurns"" CONSTRAINT "AssetTransferBurns_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""AssetTransferInputs"" CONSTRAINT "AssetTransferInputs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""AssetTransferOutputs"" CONSTRAINT "AssetTransferOutputs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""ComposeAssets"" CONSTRAINT "ComposeAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""CreateShards"" CONSTRAINT "CreateShards_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""Customs"" CONSTRAINT "Customs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""DecomposeAssets"" CONSTRAINT "DecomposeAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""MintAssets"" CONSTRAINT "MintAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""Pays"" CONSTRAINT "Pays_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""Removes"" CONSTRAINT "Removes_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""SetRegularKeys"" CONSTRAINT "SetRegularKeys_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""SetShardOwnerses"" CONSTRAINT "SetShardOwnerses_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""SetShardUserses"" CONSTRAINT "SetShardUserses_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""Stores"" CONSTRAINT "Stores_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""TransferAssets"" CONSTRAINT "TransferAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""UTXOs"" CONSTRAINT "UTXOs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""UTXOs"" CONSTRAINT "UTXOs_usedTransactionHash_fkey" FOREIGN KEY ("usedTransactionHash") REFERENCES "Transactions"(hash) ON DELETE SET NULL


## AssetScheme
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| assetType       | character varying(255)   |           | not null |         | extended |              | 
| metadata        | character varying(255)   |           | not null |         | extended |              | 
| approver        | character varying(255)   |           |          |         | extended |              | 
| administrator   | character varying(255)   |           |          |         | extended |              | 
| amount          | numeric(20,0)            |           |          |         | main     |              | 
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