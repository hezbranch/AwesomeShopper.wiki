Layer 0: Object Avoidance
-method tells agent to go walk around
-take an input string and go to location associated
-if agent detects a collision, back up and turn around
-go to new location

Layer 1: cross item off of shopping list
-items received are stored in new array for foods acquired
-if item is in food acquired and is in shopping list, remove item from shopping list
-check that # of items needed is the same as items acquired

Layer 2: Agent goes to get Cart
-start at location entracne
-walk to carts
-interact with one if it doesn't have a cart
-return up north/ back from location

Layer 3: Find Item from shelf and take it
-agent finds item on shelf
-agent compares item to one on list
-agent interacts with item to grab it
-agent is now holding item

Layer 4: Agent returns item to cart
-agent is holding item of value
-agent walks to cart location
-agent puts item back in cart
-item is no longer held && item is crossed off of list

Layer 5: Agent pays/completes items transaction
-agent's location is at register
-agents list is also completed
-agent interacts with register
-assume that agent interacting with register means that it is paying for items

Layer 6: Comparing list ot item on shelf
-if item is on shelf and matches item that is stored in shopping list
-flag behavior <find item and take it>
-if item can't be found or if item is indicated as zero
-put a 0 item on the missing item into cart
-0 item will be indexed later at register

Layer 7: agent goes to register
-agent checks that list is completed
-if completed, agent's shopping list is flagged as done
-agent pushes cart to register location

**Gift from Hezekiah** <br/>
`System.out.println("Player currently at coordinate (X,Y): (" + obs.players[0].position[0] + " , "  + obs.players[0].position[1] + ")");`

