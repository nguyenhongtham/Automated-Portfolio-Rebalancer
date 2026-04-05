# Automated-Portfolio-Rebalancer
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/access/Ownable.sol";

contract PortfolioRebalancer is Ownable {
    struct Asset {
        address token;
        uint256 targetPercentage;
    }

    Asset[] public assets;

    function addAsset(address token, uint256 percentage) external onlyOwner {
        assets.push(Asset(token, percentage));
    }

    function rebalance() external {
        // Logic to swap assets to match target percentages (integrate with 1inch or Uniswap)
    }
}

