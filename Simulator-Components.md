# Wants
Currently, [Wants](https://github.com/JeremyDaug/EconomicCalculator/blob/master/EconomicCalculator/Objects/Wants/Want.cs) are very simple, little more than a name and description. Want Names must be Unique. These are used to define non-specific desires. For example, pops desire food. Rather than making a specific food product fill this roll, the pop requests the Want "Food". Products which satisfy this want have it attached or in this specific case, include a Consumption Process which outputs food. Wants can be taken by both Processes and Pops.

## Expansion:
Future wants should also have tags, allowing them to be used conditionally and in more places, such as wants which produce external effects in a market, IE security forces may produce a security want which everyone in a market can benefit from.

# Products
[Products](https://github.com/JeremyDaug/EconomicCalculator/blob/master/EconomicCalculator/Objects/Products/Product.cs) are the items which can be bought, sold, and used. 

They have a primary Name and a secondary Variant Name (Name(VariantName)) which together must be unique. These Variant Products can have different properties, though how far they are allowed to differ programmatically is limited. They also have have a Unit name, A Quality rating 0 being the worst, a Mass and Bulk which is used for storage and transportation, and a Fractional Boolean which defines if it can be sold in sub-unit quantities. Lastly, most products have a tech requirement. This tech requirement should also be attached to at least one process which generates it, though not all do.

## Product Processes
Products also have a list of connected processes. Specifically, it has connections to it's Failure Process, Use Processes, Consumption Processes, and Maintenance Processes. (Currently, if a process does not fit into one of these categories, products do not connect to it).

### Failure Process
Failure Processes 

### Use Processes
### Consumption Processes
### Maintenance Processes

## Product Tags

# Technology and Technology Groups

# Skills and Skill Groups

# Processes

# Jobs

# Firms

# Markets

# Pops

## Species

## Culture

# Territory