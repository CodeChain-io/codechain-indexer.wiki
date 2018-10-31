## API

Use GET method for every request

---

## Status

#### /ping

Returns "pong" if the Elasticsearch and CodeChain are stable

- Sample [https://husky.codechain.io/explorer/api/ping](https://husky.codechain.io/explorer/api/ping)

#### /status/codechain

Returns the information about the CodeChain node

- Sample [https://husky.codechain.io/explorer/api/status/codechain](https://husky.codechain.io/explorer/api/status/codechain)

#### /status/sync

Returns the synchronization info about the CodeChain node

- Sample [https://husky.codechain.io/explorer/api/status/sync](https://husky.codechain.io/explorer/api/status/sync)

---

## Block

#### /blockNumber

Returns the best block number

- Sample [https://husky.codechain.io/explorer/api/blockNumber](https://husky.codechain.io/explorer/api/blockNumber)

#### /block/:blockNumber/hash

Returns the blockHash of the best block

- Sample [https://husky.codechain.io/explorer/api/block/1/hash](https://husky.codechain.io/explorer/api/block/1/hash)

#### /block/:id

Returns the block information for the id received as a parameter
"id" can be a block number or the block hash.

- Sample [https://husky.codechain.io/explorer/api/block/0x59a80b94925303eeb0211855c4bdd01e4e8f50846cedf118889766cb66a4ddde](https://husky.codechain.io/explorer/api/block/0x59a80b94925303eeb0211855c4bdd01e4e8f50846cedf118889766cb66a4ddde)

- Sample [https://husky.codechain.io/explorer/api/block/10](https://husky.codechain.io/explorer/api/block/10)

#### /blocks?page=1&itemsPerPage=25

Returns the latest blocks

- params

  |              | Description        | Default |
  | ------------ | ------------------ | ------- |
  | page         | For the pagination | 1       |
  | itemsPerPage | For the pagination | 25      |

- Sample [https://husky.codechain.io/explorer/api/blocks?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/blocks?page=1&itemsPerPage=25)

#### /blocks/totalCount

- Sample [https://husky.codechain.io/explorer/api/blocks/totalCount](https://husky.codechain.io/explorer/api/blocks/totalCount)

---

## Parcel

#### /parcels?page=1&itemsPerPage=25

- Sample [https://husky.codechain.io/explorer/api/parcels?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/parcels?page=1&itemsPerPage=25)

#### /parcels/pending?page=1&itemsPerPage=25

- Sample [https://husky.codechain.io/explorer/api/parcels/pending?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/parcels/pending?page=1&itemsPerPage=25)

#### /Parcels/totalCount

- Sample [https://husky.codechain.io/explorer/api/parcels/totalCount](https://husky.codechain.io/explorer/api/parcels/totalCount)

#### /parcels/pending/totalCount

- Sample [https://husky.codechain.io/explorer/api/parcels/pending/totalCount](https://husky.codechain.io/explorer/api/parcels/pending/totalCount)

#### /parcel/:hash

- Sample [https://husky.codechain.io/explorer/api/parcel/0xdfb11b5c43ca7fea78aa707be669cdb7291d916e6e55b47ae10fd1bd6cdb9e75](https://husky.codechain.io/explorer/api/parcel/0xdfb11b5c43ca7fea78aa707be669cdb7291d916e6e55b47ae10fd1bd6cdb9e75)

#### /parcel/pending/:hash

---

## Transaction

#### /tx/:hash

- Sample [https://husky.codechain.io/explorer/api/tx/0xe620834886652ee825dee541eead427f74606e08dd20ced57b9113982d542c6e](https://husky.codechain.io/explorer/api/tx/0xe620834886652ee825dee541eead427f74606e08dd20ced57b9113982d542c6e)

#### /txs?page=1&itemsPerPage=25

- Sample [https://husky.codechain.io/explorer/api/txs?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/txs?page=1&itemsPerPage=25)

#### /txs/totalCount

- Sample [https://husky.codechain.io/explorer/api/txs/totalCount](https://husky.codechain.io/explorer/api/txs/totalCount)

#### /tx/pending/:hash

---

## Address

#### /addr-platform-account/:address

- Sample [https://husky.codechain.io/explorer/api/addr-platform-account/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc](https://husky.codechain.io/explorer/api/addr-platform-account/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc)

#### /addr-platform-blocks/:address?page=1&itemsPerPage=25

- Sample [https://husky.codechain.io/explorer/api/addr-platform-blocks/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/addr-platform-blocks/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc?page=1&itemsPerPage=25)

#### /addr-platform-blocks/:address/totalCount

- Sample [https://husky.codechain.io/explorer/api/addr-platform-blocks/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc/totalCount](https://husky.codechain.io/explorer/api/addr-platform-blocks/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc/totalCount)

#### /addr-platform-parcels/:address?page=1&itemsPerPage=25

- Sample [https://husky.codechain.io/explorer/api/addr-platform-parcels/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/addr-platform-parcels/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc?page=1&itemsPerPage=25)

#### /addr-platform-parcels/:address/totalCount

- Sample [https://husky.codechain.io/explorer/api/addr-platform-parcels/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc/totalCount](https://husky.codechain.io/explorer/api/addr-platform-parcels/tccqplm67eps3yaryxu7fajdl9q7r3pgn8f0vcguptc/totalCount)

#### /addr-asset-txs/:address?page=1&itemsPerPage=25

- Sample [https://husky.codechain.io/explorer/api/addr-asset-txs/tcaqqq5k2un7jj3mjrmvmuwv8jjytutrue72srckjt9xa8s8aynzuqwt0gzq8xun?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/addr-asset-txs/tcaqqq5k2un7jj3mjrmvmuwv8jjytutrue72srckjt9xa8s8aynzuqwt0gzq8xun?page=1&itemsPerPage=25)

#### /addr-asset-txs/:address/totalCount

- Sample [https://husky.codechain.io/explorer/api/addr-asset-txs/tcaqqq5k2un7jj3mjrmvmuwv8jjytutrue72srckjt9xa8s8aynzuqwt0gzq8xun/totalCount](https://husky.codechain.io/explorer/api/addr-asset-txs/tcaqqq5k2un7jj3mjrmvmuwv8jjytutrue72srckjt9xa8s8aynzuqwt0gzq8xun/totalCount)

---

## Asset

#### /asset-txs/:assetType?page=1&itemsPerPage=25

- Sample [https://husky.codechain.io/explorer/api/asset-txs/0x53000000000005a883066fd7934ccf9f9c92b4c82fa852b0b73b4b1348be3c3a?page=1&itemsPerPage=25](https://husky.codechain.io/explorer/api/asset-txs/0x53000000000005a883066fd7934ccf9f9c92b4c82fa852b0b73b4b1348be3c3a?page=1&itemsPerPage=25)

#### /asset-txs/:assetType/totalCount

- Sample [https://husky.codechain.io/explorer/api/asset-txs/0x53000000000005a883066fd7934ccf9f9c92b4c82fa852b0b73b4b1348be3c3a/totalCount](https://husky.codechain.io/explorer/api/asset-txs/0x53000000000005a883066fd7934ccf9f9c92b4c82fa852b0b73b4b1348be3c3a/totalCount)

#### /search/asset/:assetName

- Sample [https://husky.codechain.io/explorer/api/search/asset/Husky](https://husky.codechain.io/explorer/api/search/asset/Husky)

#### /asset/:assetType

- Sample [https://husky.codechain.io/explorer/api/asset/0x53000000000005a883066fd7934ccf9f9c92b4c82fa852b0b73b4b1348be3c3a](https://husky.codechain.io/explorer/api/asset/0x53000000000005a883066fd7934ccf9f9c92b4c82fa852b0b73b4b1348be3c3a)

#### /aggs-utxo/:address

- Sample [https://husky.codechain.io/explorer/api/utxo/tcaqyqur2tpam5wgcspdey5vdxvxf95xuxh46esn5m6s7](https://husky.codechain.io/explorer/api/utxo/tcaqyqur2tpam5wgcspdey5vdxvxf95xuxh46esn5m6s7)

#### /aggs-utxo/:address/:assetType

- Sample [https://husky.codechain.io/explorer/api/utxo/tcaqyqur2tpam5wgcspdey5vdxvxf95xuxh46esn5m6s7/0x5300000000009165e572a0fb71b994a709b4342bccef4e7c1b9a609c70db99e2](https://husky.codechain.io/explorer/api/utxo/tcaqyqur2tpam5wgcspdey5vdxvxf95xuxh46esn5m6s7/0x5300000000009165e572a0fb71b994a709b4342bccef4e7c1b9a609c70db99e2)

#### /utxo/:address/assetType

- Sample [https://husky.codechain.io/explorer/api/utxo/tcaqyqur2tpam5wgcspdey5vdxvxf95xuxh46esn5m6s7/0x5300000000009165e572a0fb71b994a709b4342bccef4e7c1b9a609c70db99e2](https://husky.codechain.io/explorer/api/utxo/tcaqyqur2tpam5wgcspdey5vdxvxf95xuxh46esn5m6s7/0x5300000000009165e572a0fb71b994a709b4342bccef4e7c1b9a609c70db99e2)

---

## Log

#### /log/blockCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/blockCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/blockCount?date=2017-08-23)

#### /log/parcelCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/parcelCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/parcelCount?date=2017-08-23)

#### /log/txCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/txCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/txCount?date=2017-08-23)

#### /log/bestMiners?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/bestMiners?date=2017-08-23](https://husky.codechain.io/explorer/api/log/bestMiners?date=2017-08-23)

#### /log/paymentCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/paymentCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/paymentCount?date=2017-08-23)

#### /log/changeShardStateCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/changeShardStateCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/changeShardStateCount?date=2017-08-23)

#### /log/setRegularKeyCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/setRegularKeyCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/setRegularKeyCount?date=2017-08-23)

#### /log/mintTxCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/mintTxCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/mintTxCount?date=2017-08-23)

#### /log/transferTxCount?date=2017-08-23

- Sample [https://husky.codechain.io/explorer/api/log/transferTxCount?date=2017-08-23](https://husky.codechain.io/explorer/api/log/transferTxCount?date=2017-08-23)

---

## Account

#### /accounts

- Sample [https://husky.codechain.io/explorer/api/accounts](https://husky.codechain.io/explorer/api/accounts)
