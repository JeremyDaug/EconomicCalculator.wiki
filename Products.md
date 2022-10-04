Products are specific things that can be bought, sold, and traded in our system. They can be physical goods or immaterial services, but they must be specific as opposed to Wants which are non-specific categories and not exchangeable.

# Names

Products have a primary name, called Name in the system, and a Variant Name, allowing for easier duplication and variation. Together these names form the proper name of the product which is used in the system for organization and referencing elsewhere. For a Product with no Variant Name, it's just it's primary name. If it has a Variant Name, it is named Primary(Variant). When referencing a product in JSONs, this is the rule for them.

A Product also has a unit name, but this is mostly for decoration and should not be given much thought. This may eventually be used as part of a Localization method.

# Numerical Data

Products also have Various Data for products which are used elsewhere.

## Quality
Quality is the 'fineness' of a product. The higher the Quality the nicer the product. It's primary use is to prioritize which products will be desired first if all else is equal. It is also used for product generation. The nicer the product the more nice features the product can have, the more wants it can satisfy, the less likely the product is to break, and so on. Exact rules for this are not ironed out however.

## Mass and Bulk
Mass and Bulk are data on the size and weight of the product. The more Mass the heavier, and the more Bulk the larger it is physically. These are used for storage and transportation calculations. The larger and heavier the item the more expensive they will be. For 'Normal' Products these should always be positive values. Services and non-material items should be 0. Products are allowed to have a negative Mass or Bulk value, allowing one to buy them and offset the capacity or weight of other products. However, these negative mass or volume products should be treated as either magical(or Clarketech) in nature. 

## Fractional
Lastly, a product can be marked as Fractional. This is a simple Boolean and if true allows the product to be bought and sold in decimal amounts. This is mostly used for items like Grain, Ore, Raw Metal, and so on. Processes can also inherit this property from constituent products, though if any input or output is not Fractional the process will also not be fractional.

# Technology Requirement

Products can also have a tech requirement. If someone has the tech they may see the product. If a product does not have a requirement it is always visible. These are generally Primary or Secondary Techs.

# Processes
Products also connect to all the various processes that depend on them. But products also have four unique types that they relate to.

The **Failure Process** is called by the end of the day 'degrade' processing if nothing else. If the product has no Failure process, then it either disappears at the end of the day (like unused labor and services), or it cannot degrade. A single unit of the product is taken in as an input, there are no capital requirements, and there is no restriction on outputs. (Bread fails into Biowaste)

The **Use Process** is the way an item can be used without being consumed. It takes 1 unit of the Product as capital, typically some amount of time as an input, and can output whatever. (Time and an operating bath produces Cleanliness)

The **Consumption Process** is the way an item is consumed. It takes one unit of the Product as input and should not produce it as an output. (Eating Bread produces Food satisfaction)

**Maintenance Processes** are those processes that keep a product from degrading. It takes the Product as an input, and has it as a possible output. (Maintaining an Engine with Oil and Maintenance)

Of these processes, a product should only ever have 1 Failure, Use, and Consumption process. This is for simplicity and sanity reasons and might be possible to improve later.

We don't attach to just any process that contains them, but these will likely be added as we progress. Product JSONs do not store these connections to Processes, instead, the process connects to them.