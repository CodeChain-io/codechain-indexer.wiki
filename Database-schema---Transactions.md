## Transactions
|      Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|------------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| hash             | character varying(255)   |           | not null |         | extended |              | 
| tracker          | character varying(255)   |           |          |         | extended |              |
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
    TABLE ""UnwrapCCCs"" CONSTRAINT "UnwrapCCCs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE
    TABLE ""WrapCCCs"" CONSTRAINT "WrapCCCs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE


## MintAssets
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| networkId       | character varying(255)   |           | not null |         | extended |              | 
| shardId         | integer                  |           | not null |         | plain    |              | 
| metadata        | character varying(255)   |           | not null |         | extended |              | 
| approver        | character varying(255)   |           |          |         | extended |              | 
| administrator   | character varying(255)   |           |          |         | extended |              | 
| approvals       | jsonb                    |           | not null |         | extended |              | 
| assetName       | character varying(255)   |           |          |         | extended |              | 
### Indexes
    "MintAssets_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "MintAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## TransferAssets
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| networkId       | character varying(255)   |           | not null |         | extended |              | 
| approvals       | jsonb                    |           | not null |         | extended |              | 

### Indexes
    "TransferAssets_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "TransferAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## ComposeAssets
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| networkId       | character varying(255)   |           | not null |         | extended |              | 
| shardId         | integer                  |           | not null |         | plain    |              | 
| metadata        | character varying(255)   |           | not null |         | extended |              | 
| approver        | character varying(255)   |           |          |         | extended |              | 
| administrator   | character varying(255)   |           |          |         | extended |              | 
| approvals       | jsonb                    |           | not null |         | extended |              | 
| assetName       | character varying(255)   |           |          |         | extended |              | 

### Indexes
    "ComposeAssets_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "ComposeAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## DecomposeAssets
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| networkId       | character varying(255)   |           | not null |         | extended |              | 
| approvals       | jsonb                    |           | not null |         | extended |              | 

### Indexes
    "DecomposeAssets_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "DecomposeAssets_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## WrapCCCs
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| shardId         | integer                  |           | not null |         | plain    |              | 
| lockScriptHash  | character varying(255)   |           | not null |         | extended |              | 
| parameters      | jsonb                    |           | not null |         | extended |              | 
| quantity        | numeric(20,0)            |           | not null |         | main     |              | 

### Indexes
    "WrapCCCs_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "WrapCCCs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## UnwrapCCCs
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| quantity        | bigint                   |           | not null |         | plain    |              | 

### Indexes
    "UnwrapCCCs_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "UnwrapCCCs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## Pays
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| receiver        | character varying(255)   |           | not null |         | extended |              | 
| amount          | numeric(20,0)            |           | not null |         | main     |              | 

### Indexes
    "Pays_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "Pays_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## SetRegularKeys
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| key             | character varying(255)   |           | not null |         | extended |              | 

### Indexes
    "SetRegularKeys_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "SetRegularKeys_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## CreateShards
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 

### Indexes:
    "CreateShards_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints:
    "CreateShards_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## SetShardOwnerses
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| shardId         | integer                  |           | not null |         | plain    |              | 
| owners          | jsonb                    |           | not null |         | extended |              | 

### Indexes
    "SetShardOwnerses_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "SetShardOwnerses_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## SetShardUserses
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| shardId         | integer                  |           | not null |         | plain    |              | 
| users           | jsonb                    |           | not null |         | extended |              | 

### Indexes
    "SetShardUserses_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "SetShardUserses_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## Stores
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| content         | character varying(255)   |           | not null |         | extended |              | 
| certifier       | character varying(255)   |           | not null |         | extended |              | 
| signature       | character varying(255)   |           | not null |         | extended |              | 

### Indexes
    "Stores_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "Stores_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## Removes
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| textHash        | character varying(255)   |           | not null |         | extended |              | 
| signature       | character varying(255)   |           | not null |         | extended |              | 

### Indexes
    "Removes_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "Removes_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## Customs
|     Column      |           Type           | Collation | Nullable | Default | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------|----------|--------------|-------------
| transactionHash | character varying(255)   |           | not null |         | extended |              | 
| handlerId       | integer                  |           | not null |         | plain    |              | 
| content         | character varying(255)   |           | not null |         | extended |              | 

### Indexes
    "Customs_pkey" PRIMARY KEY, btree ("transactionHash")
### Foreign-key constraints
    "Customs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## Inputs
### AssetTransferInputs
|     Column      |           Type           | Collation | Nullable |                      Default                      | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|---------------------------------------------------|----------|--------------|-------------
| id              | bigint                   |           | not null | nextval('"AssetTransferInputs_id_seq"'::regclass) | plain    |              | 
| transactionHash | character varying(255)   |           | not null |                                                   | extended |              | 
| prevOut         | jsonb                    |           | not null |                                                   | extended |              | 
| owner           | character varying(255)   |           |          |                                                   | extended |              | 
| assetType       | character varying(255)   |           | not null |                                                   | extended |              | 
| timelock        | jsonb                    |           |          |                                                   | extended |              | 
| lockScript      | jsonb                    |           | not null |                                                   | extended |              | 
| unlockScript    | jsonb                    |           | not null |                                                   | extended |              | 

#### Indexes
    "AssetTransferInputs_pkey" PRIMARY KEY, btree (id)
#### Foreign-key constraints
    "AssetTransferInputs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

### AssetTransferBurns
|     Column      |           Type           | Collation | Nullable |                     Default                      | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|--------------------------------------------------|----------|--------------|-------------
| id              | bigint                   |           | not null | nextval('"AssetTransferBurns_id_seq"'::regclass) | plain    |              | 
| transactionHash | character varying(255)   |           | not null |                                                  | extended |              | 
| prevOut         | jsonb                    |           | not null |                                                  | extended |              | 
| owner           | character varying(255)   |           |          |                                                  | extended |              | 
| assetType       | character varying(255)   |           | not null |                                                  | extended |              | 
| timelock        | jsonb                    |           |          |                                                  | extended |              | 
| lockScript      | jsonb                    |           | not null |                                                  | extended |              | 
| unlockScript    | jsonb                    |           | not null |                                                  | extended |              | 
#### Indexes
    "AssetTransferBurns_pkey" PRIMARY KEY, btree (id)
#### Foreign-key constraints
    "AssetTransferBurns_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

## Outputs
### AssetMintOutputs
|     Column      |           Type           | Collation | Nullable |                    Default                     | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|------------------------------------------------|----------|--------------|-------------
| id              | bigint                   |           | not null | nextval('"AssetMintOutputs_id_seq"'::regclass) | plain    |              | 
| transactionHash | character varying(255)   |           | not null |                                                | extended |              | 
| lockScriptHash  | character varying(255)   |           | not null |                                                | extended |              | 
| parameters      | jsonb                    |           | not null |                                                | extended |              | 
| amount          | numeric(20,0)            |           | not null |                                                | main     |              | 
| approver        | character varying(255)   |           |          |                                                | extended |              | 
| administrator   | character varying(255)   |           |          |                                                | extended |              | 
| recipient       | character varying(255)   |           | not null |                                                | extended |              | 
| assetType       | character varying(255)   |           | not null |                                                | extended |              | 

#### Indexes
    "AssetMintOutputs_pkey" PRIMARY KEY, btree (id)
#### Foreign-key constraints
    "AssetMintOutputs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE

### AssetTransferOutputs
|     Column      |           Type           | Collation | Nullable |                      Default                       | Storage  | Stats target | Description 
|-----------------|--------------------------|-----------|----------|----------------------------------------------------|----------|--------------|-------------
| id              | bigint                   |           | not null | nextval('"AssetTransferOutputs_id_seq"'::regclass) | plain    |              | 
| transactionHash | character varying(255)   |           | not null |                                                    | extended |              | 
| lockScriptHash  | character varying(255)   |           | not null |                                                    | extended |              | 
| parameters      | jsonb                    |           | not null |                                                    | extended |              | 
| assetType       | character varying(255)   |           | not null |                                                    | extended |              | 
| amount          | numeric(20,0)            |           | not null |                                                    | main     |              | 
| owner           | character varying(255)   |           |          |                                                    | extended |              | 
| createdAt       | timestamp with time zone |           | not null |                                                    | plain    |              | 
| updatedAt       | timestamp with time zone |           | not null |                                                    | plain    |              | 

#### Indexes
    "AssetTransferOutputs_pkey" PRIMARY KEY, btree (id)
#### Foreign-key constraints
    "AssetTransferOutputs_transactionHash_fkey" FOREIGN KEY ("transactionHash") REFERENCES "Transactions"(hash) ON DELETE CASCADE