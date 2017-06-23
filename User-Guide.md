# User Guide
Welcome to the Advanced Market user guide. Here we will describe several of the main features, what they mean, and how to use them.

## Asset
The basis of all commerce and currencies is the _asset_. An asset, at its simplest, is a thing that can be traded. An asset can represent goods, services, debt, or even just exist on its own.

### Creating assets
In order to create an asset, you first need to create a _blueprint_. A blueprint is a template for creating an asset. [Read more about blueprints.](#blueprint)

### Types of assets
There are several different types of assets with different functionalities:
* Non-redeemable asset
* Secured Redeemable asset
* Instantly redeemable asset
* Automatically redeemed asset

### Redeeming assets
Redeeming an asset means decoupling the thing the asset represents from its representation in the market asset. Every redeemable asset should always represent a thing, and when that thing stops existing, the asset should be redeemed. 

#### Non-redeemable asset
This is just like it sounds: an asset that cannot be redeemed for a thing. This asset may just exist on its own and not represent anything.
#### Secured redeemable asset
This is an **asset that represents something that is in physical possession of the player that controls its blueprint**. In order to redeem this asset and receive the thing, the redeem request must be sent to the player in control of the thing and the thing must be delivered. Once delivered, the player that controls the asset blueprint will mark the redeem request as fulfilled and the asset will be redeemed. 

For example, Steve creates an asset to represent a diamond he owns. Steve sells John this asset. When John redeems the asset, Steve will give John the physical diamond in-game. The asset was redeemed because the thing it represents (a diamond in Steve's possession) no longer exists. Even though the physical item still exists, the asset represented not just the diamond, but the diamond in Steve's possession. When the diamond is no longer in Steve's possession, its corresponding asset representation is redeemed. This is a secured redeemable asset because it requires the blueprint owner to deliver the thing the asset represents.

#### Instantly redeemable asset
This is an **asset that represents something that is in the physical possession of the player that owns the asset**. The thing this represents is an something that does not require the player in possession of the blueprint to deliver. You can choose to redeem this asset at any time and do so instantly. This asset should be redeemed when its owner is no longer in possession (when this happens not due to transfer of ownership).

For example, Steve is in possession of a house on the server and he wants to represent this house on the market so that he can sell it. Steve will create a single asset that represents his house and will then list this asset for sale on the market. The buyer of the house will instantly be able to be in possession of the house after purchasing, so the appropriate type for this asset is _instantly redeemable_. Once the buyer purchases the asset, the asset is instantly in the buyer's possession.
#### Automatically redeemed asset
This is an instantly redeemable asset that is automatically redeemed when purchased. Any instantly redeemable asset can be sold as an automatically redeemed asset.

## Blueprint
A blueprint is a template for creating an asset. You can create as many or as few assets as you want with a blueprint. All assets created by the same blueprint are fungible.

## Currency
Currency represents an asset and allows partial ownership of assets. When a currency is created, a blueprint must be specified for that currency to represent. The currency will also have an asset conversion ratio, which is the quantity of that currency that can be exchanged for a single asset of the type specified by the currency's blueprint.

### Creating currency
Currency represents an asset, so you must first have an asset from the blueprint of the currency you want. You can then find in the store an automatically created trade that accepts an asset in exchange for giving you currency. If you are the blueprint owner, you can "print" more currency by creating more assets from the blueprint and then converting those assets into currency.

### Redeeming currency
When the currency is created, it will also create a trade that accepts currency in exchange for giving you an asset.