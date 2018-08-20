## create_account_with_keys
This method is used by faucets to create new accounts for other users which must provide their desired keys. The resulting account may not be controllable by this wallet. There is a fee associated with account creation that is paid by the creator. The current account creation fee can be found with the 'info' wallet command.
Example curl command:
```
curl -s --data '{"jsonrpc":"2.0", "method":"create_account_with_keys", "params":["CREATOR", "SEED_FOR_NAME", "{}", SPH78w3H1TUaKCysbF8p2ZQ12Mutrq3NJzr41zMPVQLETyP94cVbX, SPH78w3H1TUaKCysbF8p2ZQ12Mutrq3NJzr41zMPVQLETyP94cVbX, SPH78w3H1TUaKCysbF8p2ZQ12Mutrq3NJzr41zMPVQLETyP94cVbX, true], "id":1}' -X POST CLI_WALLET_URL
```
## get_account
Returns information about the given account
Example curl command:
```
curl -s --data '{"jsonrpc": "2.0", "method": "get_account", "params": ["ACC_NAME"], "id": 1}' -X POST CLI_WALLET_URL
```
Example output:
```json
{
   "id":1,
   "result":[
      {
         "id":3,
         "name":"initminer",
         "owner":{
            "weight_threshold":1,
            "account_auths":[

            ],
            "key_auths":[
               [
                  "SPH7VNqGPfHXVu7try6KqdxG1feVt3SDwgkXZYdw44jkWdrUNDBhY",
                  1
               ]
            ]
         },
         "active":{
            "weight_threshold":1,
            "account_auths":[

            ],
            "key_auths":[
               [
                  "SPH7VNqGPfHXVu7try6KqdxG1feVt3SDwgkXZYdw44jkWdrUNDBhY",
                  1
               ]
            ]
         },
         "memo_key":"SPH7VNqGPfHXVu7try6KqdxG1feVt3SDwgkXZYdw44jkWdrUNDBhY",
         "json_metadata":"",
         "voting_proxy":"",
         "balance":"893.695508 SPHTX",
         "vesting_shares":"7224.158648 VESTS",
         "vesting_withdraw_rate":"0.000000 VESTS",
         "to_withdraw":0,
         "witness_votes":[

         ],
         "sponsored_accounts":[

         ],
         "sponsoring_account":""
      }
   ]
}
```
## get_account_history
Account operations have sequence numbers from 0 to N where N is the most recent operation. This method returns operations in the range [from-limit, from].
Example curl command:
```
curl -s --data '{"jsonrpc": "2.0", "method": "get_account_history", "params": ["ACC_NAME", -1, 3], "id": 1}' -X POST CLI_WALLET_URL
```
Example output:
```json
{
   "id":1,
   "result":[
      [
         55543,
         {
            "trx_id":"0000000000000000000000000000000000000000",
            "block":740839,
            "trx_in_block":0,
            "op_in_trx":0,
            "virtual_op":0,
            "timestamp":"2018-08-20T08:54:00",
            "op":[
               "producer_reward",
               {
                  "producer":"initminer",
                  "vesting_shares":"0.142706 VESTS"
               }
            ],
            "fee_payer":""
         }
      ],
      [
         55544,
         {
            "trx_id":"0000000000000000000000000000000000000000",
            "block":740858,
            "trx_in_block":0,
            "op_in_trx":0,
            "virtual_op":0,
            "timestamp":"2018-08-20T08:54:57",
            "op":[
               "producer_reward",
               {
                  "producer":"initminer",
                  "vesting_shares":"0.142706 VESTS"
               }
            ],
            "fee_payer":""
         }
      ],
      [
         55545,
         {
            "trx_id":"0000000000000000000000000000000000000000",
            "block":740877,
            "trx_in_block":0,
            "op_in_trx":0,
            "virtual_op":0,
            "timestamp":"2018-08-20T08:55:54",
            "op":[
               "producer_reward",
               {
                  "producer":"initminer",
                  "vesting_shares":"0.142706 VESTS"
               }
            ],
            "fee_payer":""
         }
      ],
      [
         55546,
         {
            "trx_id":"0000000000000000000000000000000000000000",
            "block":740887,
            "trx_in_block":0,
            "op_in_trx":0,
            "virtual_op":0,
            "timestamp":"2018-08-20T08:56:24",
            "op":[
               "producer_reward",
               {
                  "producer":"initminer",
                  "vesting_shares":"0.142706 VESTS"
               }
            ],
            "fee_payer":""
         }
      ]
   ]
}
```
## get_block
Returns the information about a block.
Example curl command:
```bash
curl -s --data '{"jsonrpc": "2.0", "method": "get_block", "params": [BLOCK_NUM], "id": 1}' -X POST CLI_WALLET_URL
```
Example output:
```json
{
   "id":1,
   "result":{
      "previous":"000b49a113105af85e1f58cdc7dca4a891ab5af7",
      "timestamp":"2018-08-20T07:59:09",
      "witness":"vNoabZ5MIUb0hQT47Gr3OqK4K/8",
      "transaction_merkle_root":"ba3fcccbdc8c173a183e16970ef094fdf59efead",
      "extensions":[

      ],
      "witness_signature":"2043ab41ac42879b2fe6d9c16111e43518ae20e3b9ff72aa6ed8409954fddd35a3522f7bf8d2178c06fb8e251f090a6248508795624e746fe7e962bb47e970f363",
      "transactions":[
         {
            "ref_block_num":18849,
            "ref_block_prefix":4166651923,
            "expiration":"2018-08-20T07:59:36",
            "operations":[
               [
                  "account_create",
                  {
                     "fee":"0.050000 SPHTX",
                     "creator":"dhWFetBLqL05SgCYj3_vJ4XAHCs",
                     "name_seed":"2YGLSZZYXai4vFV4a786988448asya2WHtw5rC6S",
                     "owner":{
                        "weight_threshold":1,
                        "account_auths":[

                        ],
                        "key_auths":[
                           [
                              "SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
                              1
                           ]
                        ]
                     },
                     "active":{
                        "weight_threshold":1,
                        "account_auths":[

                        ],
                        "key_auths":[
                           [
                              "SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
                              1
                           ]
                        ]
                     },
                     "memo_key":"SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
                     "json_metadata":"{}"
                  }
               ]
            ],
            "extensions":[

            ],
            "signatures":[
               "2030f1f0aeefd75fc3c0f9632d7eeb64b588077ac28da9262897944afb488a717c13a23c87f2af34172057940452d7938679c4fec8dffa62752feccc56caed203d"
            ]
         }
      ],
      "block_id":"000b49a2af6657ad97b1f500463f550c9694a03a",
      "signing_key":"SPH7Gvr82NQ7uiPBXWMFWwfr2kXkXgbgqkow6yMXFcUH4cnaA95GQ",
      "transaction_ids":[
         "c96a3749c5e604f45e471dcbe6d3d2815499d815"
      ]
   }
}
```
## get_ops_in_block
```bash
curl -s --data '{"jsonrpc": "2.0", "method": "get_ops_in_block", "params": [BLOCK_NUM, false], "id": 1}' -X POST CLI_WALLET_URL
```
```json
{
   "id":1,
   "result":[
      {
         "trx_id":"c96a3749c5e604f45e471dcbe6d3d2815499d815",
         "block":739746,
         "trx_in_block":0,
         "op_in_trx":0,
         "virtual_op":0,
         "timestamp":"2018-08-20T07:59:06",
         "op":[
            "account_create",
            {
               "fee":"0.050000 SPHTX",
               "creator":"dhWFetBLqL05SgCYj3_vJ4XAHCs",
               "name_seed":"2YGLSZZYXai4vFV4a786988448asya2WHtw5rC6S",
               "owner":{
                  "weight_threshold":1,
                  "account_auths":[

                  ],
                  "key_auths":[
                     [
                        "SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
                        1
                     ]
                  ]
               },
               "active":{
                  "weight_threshold":1,
                  "account_auths":[

                  ],
                  "key_auths":[
                     [
                        "SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
                        1
                     ]
                  ]
               },
               "memo_key":"SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
               "json_metadata":"{}"
            }
         ],
         "fee_payer":"dhWFetBLqL05SgCYj3_vJ4XAHCs"
      },
      {
         "trx_id":"0000000000000000000000000000000000000000",
         "block":739746,
         "trx_in_block":1,
         "op_in_trx":0,
         "virtual_op":0,
         "timestamp":"2018-08-20T07:59:09",
         "op":[
            "interest",
            {
               "owner":"wenfufeng",
               "interest":"0.079728 SPHTX"
            }
         ],
         "fee_payer":""
      },
      {
         "trx_id":"0000000000000000000000000000000000000000",
         "block":739746,
         "trx_in_block":1,
         "op_in_trx":0,
         "virtual_op":0,
         "timestamp":"2018-08-20T07:59:09",
         "op":[
            "interest",
            {
               "owner":"0xc18871892d9a0d5e49",
               "interest":"0.003814 SPHTX"
            }
         ],
         "fee_payer":""
      },
      {
         "trx_id":"0000000000000000000000000000000000000000",
         "block":739746,
         "trx_in_block":1,
         "op_in_trx":0,
         "virtual_op":0,
         "timestamp":"2018-08-20T07:59:09",
         "op":[
            "interest",
            {
               "owner":"0xbabb53b113890ba53f",
               "interest":"0.023913 SPHTX"
            }
         ],
         "fee_payer":""
      },
      {
         "trx_id":"0000000000000000000000000000000000000000",
         "block":739746,
         "trx_in_block":1,
         "op_in_trx":0,
         "virtual_op":0,
         "timestamp":"2018-08-20T07:59:09",
         "op":[
            "producer_reward",
            {
               "producer":"vNoabZ5MIUb0hQT47Gr3OqK4K_8",
               "vesting_shares":"0.142707 VESTS"
            }
         ],
         "fee_payer":""
      }
   ]
}
```
## get_transaction
```bash
curl -s --data '{"jsonrpc": "2.0", "method": "get_transaction", "params": ["TX_ID"], "id": 1}' -X POST CLI_WALLET_URL 
```
```json
{
   "id":1,
   "result":{
      "ref_block_num":18849,
      "ref_block_prefix":4166651923,
      "expiration":"2018-08-20T07:59:36",
      "operations":[
         [
            "account_create",
            {
               "fee":"0.050000 SPHTX",
               "creator":"dhWFetBLqL05SgCYj3_vJ4XAHCs",
               "name_seed":"2YGLSZZYXai4vFV4a786988448asya2WHtw5rC6S",
               "owner":{
                  "weight_threshold":1,
                  "account_auths":[

                  ],
                  "key_auths":[
                     [
                        "SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
                        1
                     ]
                  ]
               },
               "active":{
                  "weight_threshold":1,
                  "account_auths":[

                  ],
                  "key_auths":[
                     [
                        "SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
                        1
                     ]
                  ]
               },
               "memo_key":"SPH6W2YGLSZZYXai4vFVS6Cr5wtHW2aysa8QYwtwk2xjXis8hz6LQ",
               "json_metadata":"{}"
            }
         ]
      ],
      "extensions":[

      ],
      "signatures":[
         "2030f1f0aeefd75fc3c0f9632d7eeb64b588077ac28da9262897944afb488a717c13a23c87f2af34172057940452d7938679c4fec8dffa62752feccc56caed203d"
      ],
      "transaction_id":"c96a3749c5e604f45e471dcbe6d3d2815499d815",
      "block_num":739746,
      "transaction_num":0
   }
}
```
## transfer
## transfer_to_vesting
## withdraw_vesting