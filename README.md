# NFT-Marketplace-Full-List-Buy-Cancel-Update-Price-
NFT Marketplace Full (List / Buy / Cancel / Update Price)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/IERC721.sol";

contract FullMarketplace {
    struct Listing {
        address seller;
        uint256 price;
    }

    mapping(address => mapping(uint256 => Listing)) public listings;

    function list(address nft, uint256 id, uint256 price) public {
        IERC721(nft).transferFrom(msg.sender, address(this), id);
        listings[nft][id] = Listing(msg.sender, price);
    }

    function cancel(address nft, uint256 id) public {
        Listing memory l = listings[nft][id];
        require(l.seller == msg.sender, "Not seller");

        IERC721(nft).transferFrom(address(this), msg.sender, id);
        delete listings[nft][id];
    }

    function update(address nft, uint256 id, uint256 price) public {
        require(listings[nft][id].seller == msg.sender, "Not seller");
        listings[nft][id].price = price;
    }

    function buy(address nft, uint256 id) public payable {
        Listing memory l = listings[nft][id];
        require(msg.value == l.price, "Wrong price");

        payable(l.seller).transfer(msg.value);
        IERC721(nft).transferFrom(address(this), msg.sender, id);
        delete listings[nft][id];
    }
}
