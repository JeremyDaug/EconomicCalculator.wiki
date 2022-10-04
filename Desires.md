Desires are the collected Wants and Needs of a population, group, or other entity with desires they need to satisfy. It is also used to help define what people want and are willing to exchange.

# The Desire

A Desire can seek either a Want or a Product (called needs here), but beyond this, they all work the same. They are arranged by tier, with lower tiers being more valuable than higher tiers. They can be on a single tier, cover a limited range of tiers, or go upwards indefinitely. If they cover a range, they can also have an interval (called a step).

Desires have a target that needs to be satisfied, and this value repeats at every level it steps on. Desires can also store their satisfaction.

# Exchanging Items

As mentioned, Desires organizes items into a series of tiers of value. The way it works is that items of a lower tier are more valuable than items of a higher tier. 

The way this works is that items of one unit are considered to be equal to more than items in higher tiers and less in lower tiers.

Our exchange constant, the exchange ratio from a tier above to a tier below, is currently equal to 0.75.

An example, 1 Widget at Tier X and 1 Gadget at Tier Y is equivalent to 0.75 ^ (X - Y). So a difference of 1 Tier upwards is 0.75, 2 tiers 0.75^2, and so on. 0.75 is an arbitrary value and may be changed later.

This exchange value is measured based on units of the desire, not relative to the total number of units in that tier nor the total satisfaction of the tier. Doing it based on unit creates a much stronger downward pressure on items. A tier with a singular item doesn't have an outsized weight over a lower tier with many items. While making the desire relative to the quantity of that item, or the total satisfaction would make small tiers have much larger weights than they probably should.

Additionally, the exchange value here, is not a specific point of value, but rather a check to see if a person considers it to be valid or not. If a Pop has 1 Widget at Tier 2, and someone else is offering some Gadgets, the minimum exchange value is 0.75 Gadget to 1 Widget, if they can get more they will accept it, if the are offered less, they will not accept it.

# Satisfaction Priority

In Desires there is a strict order by which it reserves and consumes it's desires.

It always consumes/reserves products first, then it does wants. The products are consumed/reserved by tier order, starting with the lowest and working it's way up until either all product desires are satisfied, or it runs out of products that can satisfy it. Those which aren't desired or are left over are moved into Excess Property for later use and consideration.

Once all products have been either claimed or put aside it does Wants. Wants take products which are being consumed or reserved for ownership and tries to use the wants they produce first. Once it runs out of existing sources of the want it will use products from our Excess Property pool. Specifically, it will try to find ownership sources first, then use, then consumption sources. Ownership is the most useful form of satisfaction as it doesn't destroy the item and requires no time. Use is next best as usage requires time, but still doesn't use the product up. Last is Consumption as it takes up both time and consumes the product, destroying at least part of it.

# Total Satisfaction

Total satisfaction is the measure of how pleased an Entity is. This can be devised into 5 methods.
* The Full Satisfaction, which is measured by the highest tier that is totally satisfied.
* The Hard Satisfaction, which is the measure of all tiers which are satisfied, removing those which don't have anything within them.
* The Quantity Satisfied, the total units which is supplied to make them happy.
* The Partial Satisfaction, the amount of satisfaction received above full satisfaction. This is measured as the sum of each tier with satisfaction times our Exchange Constant (0.75).
* The Market-Value Satisfaction, the quantity satisfied, but in monetary terms of the local market.

### Full Satisfaction
Full satisfaction is the easiest to calculate as all of our desires can return their highest level of satisfaction trivially enough which makes it easy to find how high we are. This would allow us to get a quick relative comparison between people and populations to see how well they are doing. That being said however, it can hide how prosperous they actually are or not, as a pop with a thousand items in low tiers would seem less prosperous than a pop with only a few tiers across higher tiers.

### Hard Satisfaction
Hard Satisfaction is less easy as we would have to keep track of any skipped tiers or, if we don't walk through the tiers from the lowest tier to the Full Satisfaction tier, and note any empty tiers. This would help eliminate the effect of dead tiers on measures of prosperity. If for example, one population's desires stepped on every step, while another's stepped on every other, even if they are the exact same, the one which steps every other would be considered more prosperous. Hence using this to mitigate these effects. However, not including this would make those pops happier with less be a literal representation of being content with less.

### Quantity Satisfied
Quantity Satisfied measures how satisfied the population is in raw units of products and wants. This allows for a reasonably accurate measure of material wealth and prosperity even if it's a bit blunt. It simply counts up the satisfaction of each need based on it's unit, then sums them together to create a pure quantitative measure. The flaw with this is that some items which come in small quantities are likely to have an outsized footprint. A pop that desires a single loaf of bread would be considered less prosperous than a pop that had cut that bread into 10 slices of equal actual value.

### Partial Satisfaction
Partial Satisfaction is a measure of how much is being satisfied above our full tier and could act as a tie breaker for who is more prosperous. That being said, it's possible that it will used so rarely as to be meaningless beyond passing interest. It would measure the satisfaction of each level, multiply the level by it's difference from the Tier after the last Full Tier, then sum them. This could also be approximated to within a certain number of tiers, ensuring that we aren't trying to add beyond a certain significant digit. This would be relatively easy to implement and should be relatively quick in most cases, especially if we cap the number of tiers we look at.

### Market-Value Satisfaction
Market-Value Satisfaction would act as a more accurate measure of material wealth as compared to Quantity Satisfied. Instead of taking value on a per-unit basis, it multiplies the items by their Market Value (could be measured by local, remote, and global terms). Assuming the market is relatively undisturbed, it would show a reasonably accurate measure of their wealth in the market. There is one big caution with this, which is that the less free the market, the more interference and intervention in the market by particular actors, the less accurate it will tend to be. For example, a planned economy could distort it by artificially raising or lowering prices on certain goods to distort how prosperous a pop actually is.