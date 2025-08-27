# Sample Hardhat Project

This project demonstrates a basic Hardhat use case. It comes with a sample contract, a test for that contract, and a Hardhat Ignition module that deploys that contract.

Try running some of the following tasks:

```shell
npx hardhat help
npx hardhat test
REPORT_GAS=true npx hardhat test
npx hardhat node
npx hardhat ignition deploy ./ignition/modules/Lock.js
```


import {EIP712} from "@openzeppelin/contracts/utils/cryptography/EIP712.sol";
import {ECDSA} from "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";
import {Ownable} from "@openzeppelin/contracts/access/Ownable.sol";
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";

Deployer/Signer Address: 0x601357454659eB35059aB3A20385560CC9a457D2
Claimer Address: 0x6ca483C3ed094B88c0FF79E25f055d92c65b80af
MyToken deployed to: 0x526ca233E1AF5a3ACFaD65ab808e6e0B065f7818
TokenSender deployed to: 0xa58f320b7D3140895996D394A0c737CCA283Fb5c
Minting tokens to the TokenSender contract...
Minted 1000 MTK to TokenSender contract.
Generated Signature: 0x61f223dd41f1873ed454f474785fd5fb8dbb10a903dbc1853847bafc7e2954ef3211b6cfc9d3519ff71fbad4fd51ccf7a3c255fd740a6ffd26919846849c23011c

Attempting to claim tokens for: 0x6ca483C3ed094B88c0FF79E25f055d92c65b80af
✅ Tokens claimed successfully!

Deployer/Signer Address: 0x601357454659eB35059aB3A20385560CC9a457D2
Claimer Address: 0x6ca483C3ed094B88c0FF79E25f055d92c65b80af
MyToken deployed to: 0x0320De9ACe465c7C9d888EEFE30b8B4448829B07
TokenSender deployed to: 0x8239Ae016B6B09C38F0C099F70877FA07a839894
Minting tokens to the TokenSender contract...
Minted 1000 MTK to TokenSender contract.
Generated Signature: 0x61f223dd41f1873ed454f474785fd5fb8dbb10a903dbc1853847bafc7e2954ef3211b6cfc9d3519ff71fbad4fd51ccf7a3c255fd740a6ffd26919846849c23011c