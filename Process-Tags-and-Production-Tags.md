# Process Tags
Process Tags are tags which apply to a whole process, not a component of it. It gives additional information about a process and can refine or limit what a Process should look like. Most are Exclusive from each other, but some aren't.

## Failure
A Failure process is a process which a Product calls when it fails naturally. Typically, such a Failure Process should also be a Chance Process, though this is not required. It should only ever have one input, the product which is failing. It should have no Capital requirements.

## Maintenance
Maintenance Processes are processes which can be used to offset or mitigate Losses from Failure Processes. The should take an input of the Product being maintained, and have the Product as a possible output. Maintenance Processes can also be chance processes and a Possible output set may or may not have an output of the initial product. Beyond this, any Capital requirements may be used.

## Consumption
Consumption Processes are processes that use and destroy a Product, these can be based on Failure processes. It must contain a unit of the product it consumes as an Input. It can have multiple inputs, and capital requirements. A product can also have multiple Consumption Processes, representing different uses for the product.

## Use
Use Processes are like Consumption Processes, however instead of taking the product as an input, it takes it as a Capital. Beyond this it is the same as Consumption.

## Chance
A Chance process has multiple possible outputs, arranged in groups. Each group is weighted base on the chances that they happen. The greater the weight the more likely the event. This type is used alongside many other tags. More details will be given in the Chance Production Tag.

## Crop
A Crop is a process which takes a long time for it to complete. It also draws on environmental data which can effect the Process. Currently, this is a placeholder for future possible logic. 

## Mine
A Mine Process has an additional value in the Node it is attached to in a territory. Along with the products and wants which it draws upon to work, it extracts items from the attached node. It also scales it's difficulty with the depth of the Node.

## Extractor
Extractor Processes connect to a Territory, but instead of attaching to a node, they are able to pull Products from the environment directly, typically pulling from the local territory. Hunting and scavenging would be in this category.

## Tap
Tap Processes are Processes which are able to draw from an entire planet's material, looking for particular products. However, this process is monstrously expensive and tends to be slow. It also slows down as the resource is taken from the planet's mass.

## Refiner
Refiners are processes that take in raw, unsorted material, and extract a particular product from it.

## Sorter
Sorters are like refiners, but instead of extracting one product they produce all of them in sorted fashion.

## Scrapping
Scrapping is a process which encourages a failure process to accelerate. Often this is used to turn products that are less useful in their current form into more useful products.

## Scrubber
A Scrubber is a process that can negate the outputs of other processes which are normally impossible to collect or store, like Carbon Dioxide. This process can be attached 

# Production Tags
Production Tags are applied to the inputs, capital, or outputs of a process and effect them. Additionally, either Products or Wants can have these and apply to both.

## Consumed
An Item marked as consumed uses it's own consumption process and as such is removed from the balancing calculations.

## Optional (Bonus)
A Product or Want that is optional is not required for the process to run, however, it gives a throughput bonus equivalent to (1+bonus) to all other parts if applied. Multiple parts can be optional, and they do stack linearly.

## Fixed
A Fixed Product or Want ignores all bonuses to a process. A Product can be fixed in any category, Input, Capital, and Output. It is often advised to take this into account. Fixed inputs are destroyed like normal inputs unless also marked as Consumed.

## Investment
An Investment product is typically used for a long process, like crops. Only Inputs can be morked as an investment. A Long term process only takes in an Investment product once, and all at once, at the start. Using an investment in a process that has a minimum time of less than 1 day is meaningless.

## Pollutant
A Pollutant is an output of a process which cannot be trivially captured by a process and will be immediately expelled into the environment. This output can be offset by a Scrubbing Process.

## Chance (Group, Weight)
Chance products are Outputs which are not guaranteed. There should be multiple options, which can be selected from. Each option is put into a different group which is defined by a single letter. The weight attached to each in the same group is added together to get the final group weight currently. One group will be selected from all available groups. If there is only one group, it will always be selected.