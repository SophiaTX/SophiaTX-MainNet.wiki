# Hello World example
This is just simple example of sending Hello World message proper way in our blockchain with help of our alexandria_deamon
## Creating account
First step is to create second account (recipient of message). For this step you need to have one account already created, if not please use our wallet.
### Generating keys
New account requires new pair of keys, we use 3 different key_pairs in our blockchain, but for this simple example I will same key for all 3 different keys. So to generate key pair you need to execute this command 

``` >>>generate_key_pair```

response:
```
{
  "pub_key": "SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ",
  "wif_priv_key": "5KdvUxpR2NTdQHV91qT9K7g8oHvNz6F6vyhnGDUNUC1KYpaYH9r"
}
```
### Creating account
So now, when the key pair is ready I can create create_account operation
```
create_account registered_account test_account "{}" SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ
```
response:
```
[
  "account_create",{
    "fee": "0.100000 SPHTX",
    "creator": "4PMRaUBMJmL89eWcb1XrpL7DFGhJ",
    "name_seed": "test_account",
    "owner": {
      "weight_threshold": 1,
      "account_auths": [],
      "key_auths": [[
          "SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ",
          1
        ]
      ]
    },
    "active": {
      "weight_threshold": 1,
      "account_auths": [],
      "key_auths": [[
          "SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ",
          1
        ]
      ]
    },
    "memo_key": "SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ",
    "json_metadata": "{}"
  }
]
```
### Signing and broadcasting transaction
Now when operation is ready, we need to create transaction from it, sign it and broadcast to blockchain node. It is possible to use specific function for each of these steps, but there is one function that will do everything for us, but do not use this function on network, because it will expose your private key!
```
>>>send_and_sign_operation operation_from_last_step registered_account_private_key
```
### Checking if account was created
Now we should check if account was successfully created and for that we can use function:
```
>>>get_account test_account
```
response:
```
{
  "id": 3,
  "name": "4PMRaUBMJmL89eWcb1XrpL7DFGhJ",
  "owner": {
    "weight_threshold": 1,
    "account_auths": [],
    "key_auths": [[
        "SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ",
        1
      ]
    ]
  },
  "active": {
    "weight_threshold": 1,
    "account_auths": [],
    "key_auths": [[
        "SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ",
        1
      ]
    ]
  },
  "memo_key": "SPH667jA4gwFxRkSpKFAyWTDbzydRF1JPQrDc4ReqtpeujwvVUDfQ",
  "json_metadata": "",
  "voting_proxy": "11111111111111111111",
  "balance": "0.000000 SPHTX",
  "vesting_shares": "0.000000 VESTS",
  "vesting_withdraw_rate": "0.000000 VESTS",
  "to_withdraw": 0,
  "witness_votes": [],
  "sponsored_accounts": [],
  "sponsoring_account": "11111111111111111111"
}
```
## Creating application
TODO
## Creating custom json operation
TODO

