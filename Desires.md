Desires are the collected Wants and Needs of a population, group, or other entity with desires they need to satisfy. It is also used to help define what people want and are willing to exchange.

# The Desire

A Desire can seek either a Want or a Product (called needs here), but beyond this, they all work the same. They are arranged by tier, with lower tiers being more valuable than higher tiers. They can be on a single tier, cover a limited range of tiers, or go upwards indefinitely. If they cover a range, they can also have an interval (called a step).

Desires have a target that needs to be satisfied, and this value repeats at every level it steps on. Desires can also store their satisfaction.

# Exchanging Items

As mentioned, Desires organizes items into a series of tiers of value. The way it works is that items of a lower tier are more valuable than items of a higher tier. 

The way this works is that items of one unit are considered to be equal to more than items in higher tiers and less in lower tiers.

Our exchange constant, the exchange ratio from a tier above to a tier below, is currently equal to 0.75.

An example, 1 Widget at Tier X and 1 Gadget at Tier Y is equivalent to 0.75 ^ (X - Y). So a difference of 1 Tier upwards is 0.75, 2 tiers 0.75^2, and so on. 0.75 is an arbitrary value and may be changed later.

This exchange value is measured based on units of the desire, not relative to the total number of units in that tier nor the total satisfaction of the tier. Doing it based on unit creates a much stronger downward pressure on items. A tier with a singular item doesn't have an outsized weight over a lower tier with many items.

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