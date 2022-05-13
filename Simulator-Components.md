# Wants
Currently, [Wants](https://github.com/JeremyDaug/EconomicCalculator/blob/master/EconomicCalculator/Objects/Wants/Want.cs) are very simple, little more than a name and description. Want Names must be Unique. These are used to define non-specific desires. For example, pops desire food. Rather than making a specific food product fill this roll, the pop requests the Want "Food". Products which satisfy this want have it attached or in this specific case, include a Consumption Process which outputs food. Wants can be taken by both Processes and Pops.

### Expansion
Future wants should also have tags, allowing them to be used conditionally and in more places, such as wants which produce external effects in a market, IE security forces may produce a security want which everyone in a market can benefit from.

# Products
[Products](https://github.com/JeremyDaug/EconomicCalculator/blob/master/EconomicCalculator/Objects/Products/Product.cs) are the items which can be bought, sold, and used. 

They have a primary Name and a secondary Variant Name (Name(VariantName)) which together must be unique. These Variant Products can have different properties, though how far they are allowed to differ programmatically is limited. They also have have a Unit name, A Quality rating 0 being the worst, a Mass and Bulk which is used for storage and transportation, and a Fractional Boolean which defines if it can be sold in sub-unit quantities. Lastly, most products have a tech requirement. This tech requirement should also be attached to at least one process which generates it, though not all do.

## Product Processes
Products also have a list of connected processes. Specifically, it has connections to it's Failure Process, Use Processes, Consumption Processes, and Maintenance Processes. (Currently, if a process does not fit into one of these categories, products do not connect to it).

### Failure Process
Failure Processes are processes that are called when a product is degrading. If the process is null, then it either degrades into nothing, or it does not degrade (which is decided by tag). The process must be a Chance process. The chance of the product being returned vs the product not being returned can be calculated into the Mean Time To Failure of the product, which is used for replacement calculations.

### Use Processes
Use processes are the ways in which a product can be used. These processes should include the product as a Capital to the process as using something does not destroy or consume it. Products can have multiple Use Processes.

### Consumption Processes
Consumption is the way in which the product can be consumed. Consuming a product destroys it in return for some beneficial output. This Consumption Process should only have one input, the product, and no capital. The product should not be in the Output of the Process, but it is allowed.

### Maintenance Processes
Maintenance processes are ways in which a product may be maintained. These processes should take the product as an input and have at least one chance output with the Product back. These processes are used to either reduce or negate the chance of losing the product.

## Product Tags
Product Tags mark special properties of a product. Some have parameters attached to them. You con view a full list and explanation [here](https://github.com/JeremyDaug/EconomicCalculator/wiki/Product-Tags).

# Technologies and Technology Families
Technologies and Tech Families are a paired set of ideas. Technologies are the 'real' idea and represent the ideas and knowledge of people and organizations. They unlock products, processes, jobs, and in some cases can unlock new organizational structures or abilities (cultural tech). They are researched by various means. 

Technologies also have a category. Category is split into three types, Primary, Secondary, and Tertiary. Primary Techs are new ideas, often creating a major advancement of science, but often being rather vague in immediate benefits. If Primary techs are 'pure' science, Secondary techs are Engineering, applying and building on previous ideas to produce new things and processes. Tertiary techs are optimizations of existing techs, making better engines, finding more efficient methods of producing Crayons, etc. Tertiary is also slightly special in that it is repeatable, giving a decreasing bonus the more it is researched. Some Tertiary techs may lead to or assist in discovering other techs.

Techs also have parents and children techs. Parents are those which are required to be known first to learn of the current tech. Children are those which require this tech in order to learn. Tech Tier is a placement in terms of progress, higher tier technology is typically more expensive relative to lower tier techs, additionally, parents should be from a lower tech, children should be in a higher level.

Tech Families are primarily for organization of techs. Grouping them into like categories. Those which have parents in the same family or even share multiple families get a bonus towards researching them.

# Skills and Skill Groups
Skills and Skill Groups are the various abilities and talents of populations. It's used in the production of particular kinds of labor and creates inroads or roadblocks for pops to other jobs.

Skill Groups are collections of skills which share some common core of skills that are easily transferable to each other. For example, the Physical Skill group connects all skills which require some amount of hard labor like mining, longshoring, lumbering, and so on. It provides a floor to skill transferability to those skills within it's group.

Skills are the specific knowledge and training to complete a specific labor. All skills connect to a Labor which they produce directly. When a Pop produces labor, it is this labor, and how much they produce per unit of time is related to their skill level.

Skills are also directly related or Related by Group. Group relation is more general and allows for easy grouping of multiple skills which are related to each other. Specific relations can stretch outside the skill groups of the Skill and also connect within, overriding the rate of the Skill Group, either positively or Negatively. These relations tend to be equal both ways, but may not be for particularly specialized skills. For example, A Brain Surgeon retains more of his skills when becoming a General Surgeon than a General Surgeon becoming a Brain Surgeon.

Skills form a web and can be navigated. When a pop changes firm or job they try to find a location where their skill transfers with the least loss in skill level. If the skill requires multiple steps to reach from the starting point, the 'least costly' path is taken. If no path exists, the default rate is 90% loss (OriginalLevel * 0.1).

# Processes
Processes are one of the largest and most complicated portions of the system, so this summary will be kept short.

A process is anything which transforms one set of products and wants into another set of products and wants. A process can have Variations which alter these to particular products, outputs, or other things. They also have a minimum time, representing the hard limit of how quickly things can be produced. 

Processes are split into 3 sections. Inputs, Capital, and Outputs. Inputs are those things which must go into a process and are consumed by it. Capital are those things which are used by a process, but not consumed by it. Outputs are the results of the process. For example, to make a sword it requires an input of Iron and Blacksmithing Labor, it's capital is the furnace, it's heat, as well as the hammer and anvil used to shape the metal. The output is the sword.

Processes also have an attached skill, which connects to the primary labor it depends on, and there is a minimum and maximum skill level. At the minimum skill level, labor produced by pops is created at a 1:1 ratio. Below it loses 50% (exponentially) per skill level below the minimum. As the skill level rises between minimum and maximum it exponentially (currently 50% bonus per level above skill minimum). This caps at skill maximum and above skill maximum the bonus declines to a small linear bonus (0.5 per level above Maximum).

Processes also have various tags, and the products and wants which use it also have tags, allowing for the process to be made more flexible and highly detailed. These details will be explored in the Process Page.

# Jobs
Jobs are a collection of processes that a pop can work in trivially. Generally, the processes should share a Skill, but this isn't necessarily required in all cases. It also records the primary labor it produces and the skill it uses.

# Firms
Firms are the first real organization of our system and is used for economic actors. Specifically, any organization which produces something which it sells on the market has a firm acting within it. Firms can also be subdivided into child Firms, if the firm is large enough. How independently these firms act is dependent on the structure of the Parent firm(s). 

The Rank of a firm is at what level a Firm is at, with bigger Firms able to own or subdivide themselves into smaller Firms. Currently, there are 4 levels of Firms, Firm, Company, Corporation, and Megacorporation. The lowest level of firm can only act in one Market. Firms that act in many must at least be a Company and it's subdivisions are headquartered in their acting market region.

Firms organize their Processes by the Jobs they do. Those who work there also have a wage and wage type, which defines how/when they are paid. The outputs of these jobs are considered available for sale by default in most cases. Where a process has an output which is another processes input, is where more thought is put into it.

Lastly, the resources of a Firm can either be owned directly by the firm, or are owned by the owners/workers of the firm. Ownership by the workers/owners means that they are Loss Sharing, should the Firm be going down, they may sell or abandon some of their personal property for the firm.

# Markets
Markets are the nexus of activity in our system. Markets are where trades and transactions occur. Territories outside of markets do not have transactions, or are highly simplified, representing the disorganization and separation which exists. Firms, Pops, Territories, Institutions, and Governors all interact in the Market.

Contrary to the name, non-market activities can happen in a Market. Markets are ways to consolidate and manage large regions of space and varied territories.

Formally defined, the smallest market is considered to be any region of space which one could start at any given location, travel out to any other location, then back within one system day (24 hrs) technically. This can expand to more territory, but requires either political control over the connected territories, sufficient infrastructure to combine them naturally, or a change in rules to make it so by default (futuristic rulesets which set a planet as the smallest possible market.

# Pops
Pops are the people of the system. They are logically divided by their Market, Job, and Firm, allowing some pops in the same Market and Job to have better or worse lifestyles than others. Internally, they can be subdivided (currently) by Species(/subspecies) and Culture(/Subculture) with an subdivision that is runtime only currently (Movements).  The full list we hope to implement is Species, Morals(Not Final Name), Culture, Ideology, and Movement. We'll go over all of these parts on the Pop Page.

Pops also have a list of property that they control and own. They may use this to meet their desires which are defined by the sum of their internal subdivisions. Pops act with the intent of fulfilling or improving their ability to satisfy these desires. Pops are the buyers and sellers, workers and owners, producers and consumers. 

# Territory
Territory is currently a placeholder of sorts. In full, a Territory is a representation of a section of land, territory, or similar location. Like a Market, the smallest unit of land we accept by default is the distance one can travel in a day and still return to their home, regardless of their starting point. In practice, this means that a territory is typically a Hex that is 30 km to a side.

How territories store data currently is a stopgap for testing purposes. The primary method will be to use a map to store the data of a large number of territories, in the form of images instead of json files.
Territories have Resources that exist within them, available on the surface. This includes the physical land available and common resources like Water. It also includes Nodes, which are resources buried underground and need to be extracted.

Currently, climate data is simplistic, but eventually maps and territories should store this data as well, allowing for Ecological calculations to be dealt with.