ArchEthic network provides smart contracts engine leveraging a brand new concept.

# Overview

ArchEthic smart contracts don't use a compiled language but an interpreted one.
Because it's easy to reason about in term of implementation and making interpretation transparent and clear of what a node is currently running.

The smart contract language aims to be simple to use, for this reason we created a language close to a specification language.
Therefore a custom DSL has been defined leveraging three concepts:
- Conditions: We can define a set rules to determine when a transaction is accepted, based on its origin family, content
- Triggers: We can trigger transactions based on different types of events: time interval, date time, transactions, oracles
- Actions: Finally we can define actions for all the given triggers to create new transaction on the chain of the contract

To be able to provide triggerable contracts, it's up to the node to generate the transaction. 
For this reason any transaction which should support the smart contract engine, should permit node to generate transaction on their behalf.
So thanks to the ArchEthic's network transaction model this is possible though the authorized keys. 
We have to authorize node using the storage nonce public key (known by all the nodes) to be able to decrypt the transaction seed (secret) to force transaction.

However, to avoid any attempts of malicious activities, smart contract must define some condition related to the inheritance of a transaction. Because of it, nodes will no be able to withdraw funds and make any transaction which have not been planed by the created.

By default anything is forbidden, so the contract must specify which part can be updated.

# Language Specification

ArchEthic smart contract is designed by conditions, triggers and actions.

Here an example of a dummy contract which will generate a new transaction every time its receive a new transaction.

```
condition inherit: [
  content: "Hello"
]

actions triggered_by: transaction do
   set_content "Hello"
end
```

We find a inheritance condition to allow the content to be "Hello" and nothing else .
Moreover, any time a transaction towards the contract is validated, the storage nodes of the contract will generate a transaction with a "Hello" in the content section

- Conditions
  - Inherit:
     Fields from the transaction data can be overrided either by a direct value or by an expression which must return a boolean. If the field from the next transaction respect this rule the next transaction will be accepted.

     ```
     condition inherit: [
       content : regex_match?("hello")
     ]
     ```

  - Transaction : 
      Expression which must validate any incoming transaction towards this smart contract.
      
      ```
      condition transaction: [
        content: regex_match?("Hello")
      ]
      ```

- Actions: 
   Triggered actions must be defined by the their event type (ie transaction, date time, oracle, ..) and support a set of functions to be able to generate a next transaction.

   ```
   actions triggered_by: transaction do

   end

   actions triggered by: datetime, at: 153636376 do

   end
   ```
  
   Some trigger can define some additional parameters:
    - datetime trigger require a unix timestamp to determine when a transaction must be initiated.
    - interval trigger require a cron like interval (ie: 0 * 0 0 0 0)