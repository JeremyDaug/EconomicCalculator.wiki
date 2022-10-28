Processes are how products and wants transform into other products and wants. It splits these into three parts: inputs, which are consumed by the processes. Capital, which is used by the process but not consumed; And Outputs, which are the final result of the process. Additionally, all of these can be divided into products and wants. Products act straightforwardly, inputs destroyed, capital not destroyed, and outputs created. Wants act slightly differently in each category. As an input, Wants can be supplied by any process except a Use process, as capital, it must come from use processes, and as Output, it can be either given to the owner directly or it can be consumed in another process.

Processes have unique Name(VariantName) Combos, and the variant name allows for the easy creation of new processes based on others. Processes also have an attached set of technologies, a Primary or more often Secondary tech which unlocks it, and a Tertiary tech which improves its efficiency asymptotically for each level of this Tertiary tech. 

## Minimum Time

Processes have a Minimum Time of how quickly a process can be done. The minimum time is used to lock out the capital involved for a work day. For example, if a process takes 6 hours to complete and uses an engine, it is effectively 'used' for those 6 hours and can be used for 18 more hours before it is 'used-up' for the day. This process can be done four times with the same engine before. As a counterpoint, a process that takes four days minimum locks out its capital for four days. To produce one daily requires four engines working on four separate process lines. Processes with no minimum time don't lock out their capital during their duration. As a result, it is advised to keep processes with capital but no Minimum Time to a minimum.

## Skills
Processes can also have an attached skill which it draws from the Pop doing it, and a minimum and maximum level. This helps define how efficient a process is, allowing for greater throughput (inputs and outputs) for the same period of time. Labor Processes get even more out of the skill bonus, taking the same input for more output. When a pop has a skill level below the minimum it reduces their efficiency by 50% per point below the minimum (exponentially: 0.5^(minimumSkillLevel - PopSkillLevel)). Between the minimum and maximum skill the pop gains efficiency exponentially upwards at [20%] per level above Minimum (1.2^(PopSkillLevel - MinimumSkillLevel)). Lastly, above Maximum Skill Level, efficiency gains are linear and only 10% per level (MaxStandardBonus*1.1*(PopSkillLevel - MaximumSkillLevel)).

Processes without skills cannot be improved by skill and have Skill Minimums and Maximums of 0. Failure Processes are the prime example of this, as they don't happen because of a Pop's skill but automatically. Consumption processes can also have many similar processes. Maintenance and Use may or may not have a skill requirement attached to them and many other processes may not have skills attached.

Because of this, skills should be applied only to either that skill's labor or to all other processes which consume its labor, not both. Alternatively, labor inputs should be fixed to limit double dipping.

## Special Considerations

### Capital Wants
Wants can be included as input, capital, or output, but special consideration is used for Capital Wants. Capital wants are wants that are specifically satisfied by a use process. Because of this, any process with a Use Capital _**MUST**_ be combined with another process to satisfy and remove it. 

For now, the system is set up to throw an error on any process which has a Capital Want.

## Special Process Types

### Labor Processes
Labor Processes are made for skills. They have only two requirements, taking in time and outputting the labor for said skill. Nothing else should be required as tools would be connected to the process the labor is fed to.

### Use Processes
Use Processes are ways in which a product can be used. It has only two requirements, a unit of the product used as Capital, and it cannot have any Capital Wants. It should also take some time as Input, but this isn't a hard requirement.

A product can only have one Use Process currently.

### Consumption Processes
Consumption processes are ways in which a product can be consumed. It requires that one unit of the product in question be taken as input. Some amount of time is also common but hardly required. The last requirement is that it should have no Capital Wants.

Each product can only have one consumption process.

### Failure Processes
Failure processes are how a product decays, malfunctions, or otherwise is destroyed. These must have only one input, a product unit, and no capital inputs. Its output should be a chance output between the product normally and whatever it decays into. The chance weight of it decaying vs. not should be included within it.

### Maintenance Processes
Maintenance processes are the counter to Failure Processes. If these are called on a product, they don't even roll for failure. It requires 1 unit of the product as an input and should have it as an output, it might be a chance output, but that is not required.

### Scrapping Processes
Scrapping processes are kind of like forced Failure processes, they take products and intentionally degrade them, often expending labor, and using capital to cause the items to decay more rapidly.

## The Most Complex Process(es) Example
To show much how all of this works together, we'll create a process which is as complex as possible, including everything we've mentioned before.

### Labor Process
Input: 1 Hour, Output: 1 Laboring, Skills 2-3, Minimum Time 0
### Heating Element Process
Input: 1 Fuel, Capital: 1 Heater, Output: 10 Heat, 1 Exhaust, Skill 0-0, Minimum Time: 1
### BS Chemical Alteration
- Inputs: 1 Laboring (Fixed), 1 Reactants, 1 Accelerant (Optional+20%), 1 Surfactant (Consumed), 10 Heat

- Capital: 1 Catalyst (Optional+30%), 1 Utensil Set, 1 Pot (Fixed)

- Output: 0.5 Resultant, 0.25 Resultant (Chance A-1), 0.25 Reactants (Chance A-1), 0.5 Resultant (Chance B-2), 2 CO2 (Pollutant)




## Process Nesting
The primary way processes are made more flexible is through Process Nesting. Processes can be added together and chained into synthetic processes. However, processes which are joined must meet certain conditions. The process being combined must have as an output one of the inputs of the other. Capital products cannot be replaced by this, however capital wants can, though the process being combined with the Capital want must be a Use Process.