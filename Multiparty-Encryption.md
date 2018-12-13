Multiparty encryption operates in a closed group of participants, managed by one admin. Multiparty messaging is implemented as an application on top of SophiaTX's `custom_json_operation`.

# Use cases

## Group creation
Group is created by assigning it a new random name ("group address"), a group key, and individually inviting initial participants to it. The invite is encrypted and readable only to the sender (admin) and recipient (new group member).

## Group update
Group can be updated any time with new name and/or new group key. Whenever new participants are being added or deleted, the group key must be updated. Group name might be optionally updated. Regular updates of the group will prevent external observers to map group activity, i.e. the potential attacker might not even learn of the existence of the group, its lifetime, and/or members. The group updates are updated to the group address and encrypted using the group key, and thus readable only to group members. 

## Group messaging
Any member of the group can send message to the group address. This message is encrypted using the group key.

## Participant list change
Whenever admin adds new group member(s), he updates the group key and sends invite to these new members. Updating the group key prevents new members to be able to read old messages.
Whenever admin removes participants from the group, new group address and group key has to be generated. The new group key is encrypted in the way that only remaining participants can read it.

## Group disband
Admin can discontinue the group by disbanding it. No new messages, updates or messages, can be sent to the group anymore.

## Receiving group messages
Group participants can read the new group messages only if they know the actual group name (group address) and group key. To keep track, the group updates needs to be monitored and group parameters updated accordingly. 

# Message format
There are three basic types of messages: 
* Group invites
* Group updates
* Group message

First two are so called system message. They don't carry the actual communication between participants, just the various group parameters. The last one, group message, is carrying actual information between users.

## Group invite
Group invite is sent from admin to individual user. The format of the JSON payload is as follows:
```
{
  "type" : 0,                       //<aka "system message"
  "operation_data" : {
    "version" : 1,                  //<always 1
    "type" : "add",
    "new_group_name" : "<NEW GROUP NAME>",
    "description" : "<A SHORT DESCRIPTION OF THE PURPOSE OF THE GROUP>",
    "user_list" : ["<OPTIONAL LIST OF OTHER PARTICIPANTS>"],
    "senders_pubkey" : "<ADMIN PUBLIC MEMO KEY>",
    "new_key" : [["<RECIPIENT PUBLIC MEMO KEY>", "<GROUP KEY ENCRYPTED WITH SENDER-RECIPIENT SHARED SECRET>"]]
  }
}
```
NOTE: Public memo keys are stored in the structure for references. In case one of the participants changes her memo key, one can easily find which key was used in construction of the shared secret. 

This payload is then encrypted using sender-recipient shared secret, and packed into a JSON wrapper:
```
{
  "sender": "<ADMIN PUBLIC MEMO KEY>",
  "recipient": "<RECIPIENT PUBLIC MEMO KEY>",
  "data" : "<HEX ENCODED BYTE ARRAY OF THE ENCRYPTED PAYLOAD>"
}
```

## Group update
Group update is sent from admin to the actual group address. 
The format of the JSON payload is as follows:
```
{
  "type" : 0,                       //<aka "system message"
  "operation_data" : {
    "version" : 1,                  //<always 1
    "type" : "update",             
    "new_group_name" : "<NEW GROUP NAME>", //optional parameter, in case group name changes. Can be omitted.
    "description" : "<A SHORT DESCRIPTION OF THE PURPOSE OF THE GROUP>", //optional parameter, in case group description changes. Can be omitted.
    "user_list" : ["<OPTIONAL LIST OF OTHER PARTICIPANTS>"],
    "senders_pubkey" : "<ADMIN PUBLIC MEMO KEY>",
    "new_key" : [["SEE BELOW"]]
  }
}
```

Would the group key change, the new key is encoded either with group key or with shared secrets for each individual group participant. The later must be used in case of deleting participants. 
The first case has then the following format:
```
"new_key" : [["SPH1111111111111111111111111111111114T1Anm", "<ENCRYPTED_GROUP_KEY>"]]
```

The second case will end in a list of encrypted keys:
```
"new_key" : [
    ["<RECIPIENT1 PUBLIC MEMO KEY>", "<GROUP KEY ENCRYPTED WITH SENDER-RECIPIENT1 SHARED SECRET>"],
    ["<RECIPIENT2 PUBLIC MEMO KEY>", "<GROUP KEY ENCRYPTED WITH SENDER-RECIPIENT2 SHARED SECRET>"],
(...)
    ["<RECIPIENT_N PUBLIC MEMO KEY>", "<GROUP KEY ENCRYPTED WITH SENDER-RECIPIENT_N SHARED SECRET>"]
]
```

This payload is then encrypted using group key, and packed into a JSON wrapper:
```
{
  "iv": "<INITIAL VECTOR FOR AES>",
  "data" : "<HEX ENCODED BYTE ARRAY OF THE ENCRYPTED PAYLOAD>"
}
```

## Group message
Group update is sent from a group member to the actual group address. 

```
{
  "type" : 1,
  "message_data" : "<HEX ENCODED COMMUNICATION>"
}
```

This payload is then encrypted using group key, and packed into a JSON wrapper:
```
{
  "iv": "<INITIAL VECTOR FOR AES>",
  "data" : "<HEX ENCODED BYTE ARRAY OF THE ENCRYPTED PAYLOAD>"
}
```

# Encryption

As a base, AES256 is used. 

Group key is of length 256 bites. Initialisation vector of length 256 bites is randomly generated and added as a parameter to the messages where group key encryption is used. 

Shared secret between sender and recipient is derived from sender's private and recipient's public keys or recipient's private and sender's public keys using Elliptic curve integrated encryption scheme (ECIES) over SECP256K1 curve. The resulting 512 bites are split to halfs, one half used as IV and the other as key in AES256 schema.
