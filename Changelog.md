## 0.12.1

[Fix] Ensure the self repair to catch missing transactions

[Improvement] Use alpine.js to avoid backend calls for the transaction viewer

## 0.12.0

[New Feature] BeaconChain explorer is introduced 

## 0.11.7

[Fix] Resolve performance issue by using ETS to avoid bottleneck during TPM calls

## 0.11.6

[Fix] OracleChain pagination

## 0.11.5

[Improvement] Bring more real time feature to the OracleChain explorer

## 0.11.4

[Fix] Set the right API error code when transaction is not valid 

## 0.11.3

[Fix] Ensure table not existing before to be created

[Fix] Ensure external nodes are picked to download missed transaction (self repair)

[Fix] Use last key to decrypt storage nonce

[Fix] Improve docker-compose support

## 0.11.2

[Fix] Overloading of the genesis environment variable on runtime

[Improvement] Add systemd installation script

[Improvement] Use documentation from https://github.com/archethic-foundation/archethic-docs

[Improvement] Add GetBeaconSummary P2P message

[Fix] Ensure BeaconChain subset process exist before to trigger slot creation

[Improvement] Add Alpine.JS as dependency

[Fix] Ensure smart contract code are working

## 0.11.1

[Improvement] Enhance smart contract parameters for the standard library

[Feature] Add multiple secrets in the transaction data

[Fix] Improve contract validation of time based triggers to use the validation stamp date

[Improvement] Add more support for transaction field in smart contract 

[Fix] Trap failure in the installation script
