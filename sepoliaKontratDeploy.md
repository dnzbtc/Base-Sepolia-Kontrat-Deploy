#contract/myToken.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyToken is ERC20 {
    constructor() ERC20("BaseToken", "BTK") {
        _mint(msg.sender, 1000000 * 10 ** decimals());
    }
}
#scripts/deploy.js
const hre = require("hardhat");

async function main() {
  const Token = await hre.ethers.getContractFactory("MyToken");
  const token = await Token.deploy();

  await token.waitForDeployment();

  console.log("Contract deployed to:", await token.getAddress());
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});

#DEPLOY KOMUTU
npx hardhat run scripts/deploy.js --network baseSepolia
