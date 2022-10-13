Desires are the collected Wants and Needs of a population, group, or other entity with desires they need to satisfy. It is also used to help define what people want and are willing to exchange.

# The Desire

A Desire can seek either a Want or a Product (called needs here), but beyond this, they all work the same. They are arranged by tier, with lower tiers being more valuable than higher tiers. They can be on a single tier, cover a limited range of tiers, or go upwards indefinitely. If they cover a range, they can also have an interval (called a step).

Desires have a target that needs to be satisfied, and this value repeats at every level it steps on. Desires can also store their satisfaction.

# Exchanging Items

As mentioned, Desires organizes items into a series of tiers of value. Items within a tier are considered, unit for unit, equivalent. As such, an item will only be given up for an item of the same tier if it receives more units than it gives up. Items of a lower tier are more valuable than items of a higher tier, as such if offered to exchange an item of a higher tier for an item of a lower tier, the amount desired will be less.

Our exchange constant, the exchange ratio from a tier above to a tier below, is currently equal to 0.9. So, for the exchange to be considered a gain for the person, they must give up 1 unit of the higher tier for no less than 0.9 units of the tier below it. For 2 tiers it's 0.81 units, for 3 it's 0.729 and so on.

An example, 1 Widget at Tier X and 1 Gadget at Tier Y is equivalent to 0.9 ^ (X - Y). So a difference of 1 Tier upwards is 0.9, 2 tiers 0.9^2, and so on. 0.9 is an arbitrary value and may be changed later.

This exchange value is measured based on units of the desire, not relative to the total number of units in that tier nor the total satisfaction of the tier. Doing it based on unit creates a much stronger downward pressure on items. A tier with a singular item doesn't have an outsized weight over a lower tier with many items. While making the Desire relative to the quantity of that item or the total satisfaction would make small tiers have much larger weights than they probably should.

Additionally, the exchange value here is not a specific point of value but rather a check to see if a person considers it to be valid or not. If a Pop has 1 Widget at Tier 2, Desires a Gadget at Tier 1, and someone else is offering some Gadgets, the minimum exchange value is 0.9 Gadget to 1 Widget. If they can get more, they will accept it. If they are offered less, they will not accept it.

# Satisfaction Priority

In Desires, there is a strict order by which it satisfies its desires.

It always does products first. Then it does wants. The products are reserved by tier order, starting with the lowest and working their way up until all product desires are satisfied, or it runs out of products that can satisfy them. Those which aren't desired or are left over are moved into Excess Property for later use and consideration. At this point, all products have been marked, and their satisfaction has been locked in.

Once all products have been claimed or put aside, it does Want Desires. Wants can be satisfied by reserving owned products, removing them from future selection, or using or consuming them. Because Product Desires have been satisfied already, wants can consume those products as well. It will walk up the tiers of wants, reserving and recording what it will do for our purposes later. This is so we can predict and calculate how it could improve its situation via trade and only consume at the end of the day when all trades are complete.

# Total Satisfaction

Total satisfaction is the measure of how pleased an Entity is. This can be devised into five methods.
* The Full Satisfaction, which is measured by the highest tier that is satisfied.
* The Hard Satisfaction, which is the measure of all tiers which are satisfied, removing those which don't have anything within them.
* The Quantity Satisfied, the total units which are supplied to make them happy.
* The Partial Satisfaction, the amount of satisfaction received above satisfaction. This is measured as the sum of each tier with satisfaction times our Exchange Constant (0.9).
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

# Desire for a Product
Desire for a product is based on how much that product can satisfy easily or not. There are multiple ways to calculate this however.

## Prima-Facie Satisfaction
This is the easiest and quickest form of checking. It checks to see if we desire it at all, ignoring whether we actually need it or not. Then it checks for any wants it would help fulfill also. If it does it would give credit based on how many it could satisfy and whether it would need something more to complete that process or not. This would be used for a quick check of desire, and could even be precalculated based on the various things which add desire for the product. Product Desires counting as 1, wants which come from ownership counting as 1, getting more desire if it's used in a process to satisfy a want, and so on.

## Current Satisfaction
Current satisfaction would be a more particular count and would be the more often used value, it would end up looking at it as a desire and trying to apply it to wants. This could make it far more costly in terms of calculation, but some shortcuts would certainly help. When actually done it could be used as a way to modify without completely redoing satisfaction calculations however and should be done.

## Product Cost
This is the opposite of the previous two and focuses on what would change if an item or items were removed. This could hypothetically be combined with Current Satisfaction or Prima-Facie Satisfaction into a singular function or pair of functions, one for addition and one for removal. 