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