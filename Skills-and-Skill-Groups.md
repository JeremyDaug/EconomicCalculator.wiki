Skills and Skill Groups are a pretty simple component of our system.

Skills are the names of the talents and abilities that a population has. Skills are attached to Processes and Jobs, they also have a labor which they produce when given nothing to work with. Both are fairly simple in action beyond this, acting as markers more than functional parts of the architecture.

Skills are referenced by Processes, Jobs, and Pops primarily, though they can be referenced elsewhere such as tags.

# The Skill Web

Skills are not isolated from each other, instead connecting to each other. Skills are part of Skill groups and Skills also connect to other Skills. The result is a web of connections. Skills related to each other have a weight to their connection, this amount is typically less than 1, though higher values are allowed, and more than zero. These weights are also not reciprocal, transferring to one skill may not have the same weight as transferring back. 

To minimize skill gain exploits, we dictate that a path and it's reciprocal path must be less than 1 when multiplied. This won't remove all of them, but will reduce the likelihood and give a quick check before we have to check all cycles. Second, we check all cycles and ensure that no cycle creates a positive loop. To keep our processing on this to a minimum we only do this on user demand during editing, on saving during editing, and on any load.

Groups are similar to this, however they connect a bunch of skills together quickly. Transferring between skills in the same group ensures that there is a minimum skill loss that occurs. Skills can be in multiple groups and when transferring from one skill to another seeks the path with the lowest loss rate. Their 'default' rate should always be between 0 and 1 and should tend to the lower side.

For example, lets say we have Skills A, B, and C all in Skill Group G. G's default is 0.4. A -> B has a weight of 0.6. B->C also has a 0.6 weight between them. If one were to try to transfer between A and C, by skills they would have a total retention rate of 0.36, but travelling through the Skill group would improve the loss rate to just 0.4.

For simplicity and shortcutting sake, all skills have a default transfer rate of 0.05. If a path cannot be found before it reaches below this level, then it transfers instantly.

### Fun Zone Starring Feedback Cycles in Directed Graphs
This is a zone to think of how to optimize our directed graph feedback loop search. The goal of the search is to find a feedback loop within our graph.

By Brute Force we would need to check every possible cycle in the graph, this will guarantee success or failure.

From this we can immediately say there is no feedback loop if all of our connections are 1 or less. At easy sanity check before we start.

If there are any connections which are greater than one we can simplify our search to the starting points of these connections, looking for feedback loops starting there. We don't need to start anywhere else as the value will improve with each cycle regardless of starting point. Of course, once one is found, we have proven a feedback loop exists and can return it.

We can improve this further by finding all cycles which produce a feedback loop and organizing the most 'worn' connections are singled out and returned for the user to rework appropriately. The most worn could be simplified to the values above 1, but there may be more well worn paths that have values less than 1.