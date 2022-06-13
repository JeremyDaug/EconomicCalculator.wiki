Products are specific things which can be bought, sold, and traded in our system. They can be physical goods or immaterial services, but they must be specific as opposed to Wants which are non-specific categories and not exchangeable.

# Names

Products have a primary name, called Name in system, and a Variant Name, allowing for easier duplication and variation. Together these names form the proper name of the product which is used in system for organization and referencing elsewhere. For a Product with no Variant Name it's just it's primary name. If it has a Variant Name it is named Primary(Variant). When referencing a product in JSONs, this is the rule for them.

A Product also has a unit name, but this is mostly for decoration and should not be given much thought. This may eventually be used as part of a Localization method.

# Numerical Data

Products also have Various Data for products which are used elsewhere.

## Quality
Quality is the 'fineness' of a product. The higher the Quality the nicer the product. It's primary use is to prioritize which products will be desired first if all else is equal. It is also used for product generation. The nicer the product the more nice features the product can have, the more wants it can satisfy, the less likely the product is to break, and so on. Exact rules for this are not ironed out however.

## Mass and Bulk
Mass and Bulk are data on the size and weight of the product. The more Mass the heavier, and the more Bulk the larger it is physically. These are used for storage and transportation calculations. The larger and heavier the item the more expensive they will be. For 'Normal' Products these should always be positive values. Services and non-material items should be 0. Products are allowed to have a negative Mass or Bulk value, allowing one to buy them and offset the capacity or weight of other products. However, these negative mass or volume products should be treated as either magical(or Clarketech) in nature. 

## Fractional
Lastly, a product 