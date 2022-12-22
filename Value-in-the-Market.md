The market records and updates the values of everything that occurs in the market. These update in a few ways and are related to exchanges.

Each Item in the market has a few values.

- Abstract Market Value (AMV)
- Salability
- Spread
- Volatility
- Value Average

AMV is the current estimated value of the item in the market. It is the 'average' value of the item. However, its unit is not a price. Price is measured in other items. When items AMV is appropriate, trades of items should be near equal in AMV. Exactly equal should be rare due to approximations, rounding errors, and the changing market.

Salability is the measure of how Sellable the item is, IE, how easy it is to offer it and whether it is accepted by another person. An item with high scalability is Money and can be used for purchasing. Items with low Salability have difficulty being offered in exchange for something else. This difficulty can be overcome if the person offers enough items that its AMV overcomes its bad Salability.

Spread is the range of values that exist in the market. It is measured as an error value (+/- x). This is a rough measure of how competitive a product's market is. It is also used to help in budgeting a bit for pops within the market.

Volatility is how consistent, or more accurately, how inconsistent, its price is in the market. The more volatile, the higher the value. This value alters budgeting for the pops within a market and a few other things.

Value Average is the rolling average price of the item in the market and is used to calculate the approximate rate of change and hint at the market's general progression for that product.

## The Signals to the Market

AMV, Salability, and Spread are updated during the market day by a few factors, while Volatility and Value Average are calculated at the end of the day.

Spread is the easiest and checks if the value exchanged for the item per unit was higher or lower than the current highest or lowest values recorded today. That's about it.

AMV, Salability, and Spread have their changes recorded but only applied at the end of the day.

Whenever an exchange is made, there are 2 results possible. The exchange succeeds, or the exchange fails.

If the exchange succeeds, the ratio of items given to items received is valid. The AMV of both will be pushed towards that value, resulting in that ratio being valid. This push scales with the product's Salability, 0% Salability gives it a full push, and 100% Salability reduces it to 1%. As Salable items are more likely to be in exchange and their AMV is considered a 'unit' in the market, it should reduce its rate of change each day without totally freezing it. The AMV value given up is checked to update Spread. Lastly, the item exchanged has a pump for its Salability.

If the exchange fails, the ratio of the two items is invalid. The offered items have their AMV driven down, while the item being sought has its AMV driven up. This push is affected by Salability, like success. The Salability of the item also takes a hit, though this scales inversely with its current Salability. If the item has high Salability, the reduction in Salability is reduced [up to 50% atm]. That's it. The Spread does not record here.