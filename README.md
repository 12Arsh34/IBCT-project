# Data Locker

A browser based dApp for creating, viewing, editing, and deleting text records in a Solidity contract on Ethereum Sepolia. MetaMask signs write transactions; reads are made through the connected wallet provider. There is no application server or database.

> **Privacy:** record titles and contents are public blockchain data. Do not store passwords, private keys, personal information, or anything confidential. The Keccak-256 content hash is a fingerprint, not encryption.

## Requirements

- A modern browser with the MetaMask extension installed.
- Sepolia enabled in MetaMask and Sepolia ETH for transaction gas.
- A deployed `DataLockerCRUD.sol` contract that implements the ABI in `index.html`.
- A local static web server. Opening the HTML as a `file://` URL can cause provider or browser API issues.

## Setup

1. Deploy `DataLockerCRUD.sol` to Ethereum Sepolia using Remix, Hardhat, or Foundry. Save the deployed address and verify that the contract exposes `getMyRecordIds`, `getRecord`, `recordExists`, `createRecord`, `updateRecord`, and `deleteRecord`, plus the record events declared in the page ABI.
2. Open `index.html` and replace `CONTRACT_ADDRESS` with the deployed CRUD contract address. The configured address must be checksummed or otherwise valid and must contain contract bytecode on Sepolia.
3. Serve the project folder locally. For example, with Python installed:

   ```bash
   python -m http.server 8000
   ```

4. Visit [http://localhost:8000](http://localhost:8000), unlock MetaMask, and click **Connect wallet**. Approve the connection and switch to Sepolia when prompted.
5. Create a record and approve the transaction in MetaMask. Wait for the Sepolia confirmation; then records can be searched, viewed, edited, deleted, or exported as JSON.

The page loads Ethers.js 6.13.4 from jsDelivr and uses a public Sepolia RPC only when MetaMask needs to add the network. An internet connection is needed for these resources.

## MetaMask and network behavior

- Connection is initiated by the user and checked against the contract before records load.
- The app requests Sepolia (`0xaa36a7`) and offers to add it if MetaMask does not know that network.
- Every create, edit, and delete requires a MetaMask signature and Sepolia ETH for gas.
- Account or network changes clear the active app connection. Click **Connect wallet** again to load records for the selected account on Sepolia.
- Refresh reads current contract state. Deleted records may remain visible in transaction history and block explorers.

## Contract interface

The front end expects these functions (as represented by its ABI):

```solidity
createRecord(string title, string content) returns (uint256 id)
updateRecord(uint256 id, string title, string content)
deleteRecord(uint256 id)
getMyRecordIds() view returns (uint256[])
getRecord(uint256 id) view returns (string title, string content, address owner, uint256 createdAt, uint256 updatedAt)
recordExists(uint256 id) view returns (bool)
```

It also expects `RecordCreated(uint256 indexed id, address indexed owner)`, `RecordUpdated(uint256 indexed id, address indexed owner)`, and `RecordDeleted(uint256 indexed id, address indexed owner)` events. A deployment with a different ABI or older storage-only contract will not work with this UI.

## Features

- MetaMask connection, Sepolia switching, and account/network change handling.
- On-chain CRUD with transaction confirmation and read-after-write verification.
- Record search by title, content, or ID.
- Live Keccak-256 content fingerprint and one-click copy.
- JSON export of the currently loaded wallet records, including network and contract metadata.

## Project files

- `index.html` — complete single-page app, styling, contract ABI, and wallet logic.
- `README.md` — setup and usage instructions.

## Troubleshooting

- **MetaMask not detected:** install or enable the extension, then reload the page.
- **No bytecode at address:** confirm the address belongs to the deployed CRUD contract on Sepolia and update `CONTRACT_ADDRESS`.
- **Contract call reverted / ABI mismatch:** check the deployed contract interface against the functions and events above. The legacy `storeData`/`retrieveData` contract is not compatible.
- **Insufficient funds:** fund the connected account with Sepolia ETH from a Sepolia faucet.
- **Transaction rejected or pending:** rejection cancels the operation; for a pending transaction, inspect MetaMask and wait for confirmation before retrying.
- **Network/account changed:** reconnect from the page after selecting the intended account and Sepolia network.
- **Ethers.js failed to load:** check the internet connection or jsDelivr availability.
