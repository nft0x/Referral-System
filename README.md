# Referral-System
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract ReferralSystem {
    mapping(address => address) public referrer;
    mapping(address => uint256) public referralCount;

    function register(address _referrer) public {
        require(referrer[msg.sender] == address(0), "Already registered");
        referrer[msg.sender] = _referrer;
        if (_referrer != address(0)) {
            referralCount[_referrer]++;
        }
    }

    function getReferrer(address user) public view returns (address) {
        return referrer[user];
    }
}
