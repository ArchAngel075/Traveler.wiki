# Welcome to the Traveler wiki!

Traveler is a A* pathfinder library that aims to create a useful and large collection of pathfinding tools.

Traveler is written in LUA and is targeted towards LOVE2D framework.
***
## Usage :
There are 4 Classes in Traveler.
* TravelerClass (init.lua)
* SolverClass (solver.lua)
* WorldClass (world.lua)
* NodeClass (node.lua)

To use Traveler simply require the module
```lua
local traveler = require("traveler")
```
Returns a Instance of TravelerClass (TravelerClass can not be instanced, it is a singleton)

With the TravelerClass we have access to every other class and helper utilities.

Pathfinding in TravelerClass involves using `Solvers` that are given `Worlds` that contain `Nodes`
***
## Worlds :
Worlds are what store and manage the Nodes.

To create a world use the TravelerClass method :newWorld()
```lua
TravelerClass:newWorld(xSize,ySize)
```
You can specify the size of the world. It will automatically generate Nodes internally for you.

_note that nodes in worlds start from 1 and not 0. ie the first node created will be at 1,1 not 0,0_

One can access a node at a specific position using 
```lua
WorldClass:GetNodeAt(x,y)
```
This returns the node at the position (x,y) or FALSE if there is no such node.

Next we need a Solver. Solvers are what perform the actual magic. They take all the information and then solve the path.
***
## Solvers :
```lua
--main.lua
local traveler = require("traveler")
local MyWorld = traveler:newWorld(9,9)

local MySolver = traveler:newSolver(MyWorld,{1,1},End)
```

Looking at the newSolver() method in detail : 
```lua
traveler:newSolver(MyWorld,Start,End)
```
The first argument is the World we wish to use in the problem.

Start is a table that specifies the x,y coordinates of the node we path from. Format `{x,y}`

End is a table that specifies the x,y coordinates of the node we path to. Format `{x,y}`

**returns** A SolverClass instance.

Currently the Solver will not do anything until we tell it to setup and solve.

**THOUGH** before we pathfind we need to prepare our problem properly, that is - we need to specify what nodes are connected to one another and what nodes are better or unpathable and in more advanced setups the tags of nodes and the solver.

### connections, aka Neighbors
Nodes are dumb. They simply exist and are unaware of their adjacent partners. BY DEFAULT Traveler considers no nodes to be adjacent to another node unless SPECIFICALLY told.

Q. Why does adjacency matter?

A. When the Solver is looking for a path, it checks nodes adjacent to a node to determine which adjacent node will be best to move to to get to the End node. If no node is adjacent to the node it steps to then it will never find a path.

It is left up to users of Traveler to determine how their connections are done.
```lua
function ConstructNeighbors()
  for x = 1 , MyWorld.size_x , 1 do
    for y = 1 , MyWorld.size_y , 1 do
      local node = MyWorld:GetNodeAt(x,y)
      node:AddTag("grass")
      node:AddTag("air")
      for k,v in pairs(traveler.adjacent) do
        local neighbor = MyWorld:GetNodeAt(x+v[1],y+v[2])
        if(neighbor) then
          node:AddNeighbor(neighbor)
        end
      end
    end
  end
end
```
Here is a function that will construct normal adjacency for every node in the world.

It uses a traveler.adjacent table. This table contains a list of coordinates that when applied to a coordinate will produce the coordinates above, below, right/left of the node. It does not do nodes up right or down left (diagonals).

Use traveler.adjacent_and_diagonal for all directions.

Q. What is that `node:AddTag("grass")` block doing?

A. It is adding a tag...

### What are tags?
Tags are a term to describe a named cost given to a node or a filter for a solver.

The cost specifies 'how difficult is it to walk on this node?' and the tag specifies a certain name for filtering.

Example :

```lua
MySolver:AddTag("grass")
MySolver:AddTag("air")

MyWorld:GetNodeAt(5,2):AddTag("air",100)
MyWorld:GetNodeAt(5,3):AddTag("water")
MyWorld:GetNodeAt(5,4):SetInternalG(50)
```

Lets examine the above in detail :
```lua
MySolver:AddTag("grass")
MySolver:AddTag("air")
```
The above, using the SolverClass Method `:AddTag()` will add the passed tag to the Solvers list of tags to use when filtering.

Here the Solver is given the tags 'grass' and 'air' .

```lua
MyWorld:GetNodeAt(5,2):AddTag("air",100)
MyWorld:GetNodeAt(5,3):AddTag("water")
```

The above, using the NodeClass Method `:AddTag()` will add the specific tag to the node. 

It can also optionally specify the new cost of the tag on that node which otherwise would default to 0.

When the Solver solves it will use its filter rule to specify what nodes are pathable and non-pathable.

There are three filter rules that can be set using 
```lua
SolverClass.Rule = "stringRule"
```
* "any" : Node must contain at-least one of the Solver tags
* "all_ignore_extras" : Node must contain all tags the Solver contains, extra tags the node contains are ignored.
* "all_false_extras" : Node must contain all tags the Solver contains and no extras else results to non-traversable.

By default the solver is set to "all_false_extras"

This means that the above nodes whom gain the "water" tag will become non-traversable since the solver wants specifically the two tags "grass" and "air" in nodes.

The Other node is told that its "air" tag applied a cost of 100. Making it very costly to walk upon.

If you would like to use no tags but also use costs yourself, perhaps your own cost management system or such, then using :
```lua 
NodeClass:SetInternalG(cost)
``` 
will set the internal _unnamed_ cost which is applied onto the total cost.
This means the node at (5,4) will have a cost of 50.

We have set costs, tags and adjacency. Now we can actually solve the problem!
***
## Solving :
Solving is simple. First Setup the Solver
```lua
MySolver:SetupSolver()
```
This initializes and performs the first ever step.

next calling
```lua
MySolver:Step()
```
will step the solver by one. the method returns a Boolean. True means the solver is complete. False means it is not.

So using this we can have the solver run till it is done :
```lua
local isDone = false
repeat
    isDone = MySolver:Step()
until isDone == true
```

Once completed use
```lua
table_Nodes = MySolver:GetPath()
```
to return a table of the nodes used in the path. The order is from back to front (index 1 is the end node, index #(GetPath()) is the start node)
***
## DEBUG

It is possible to render the Solver and its data on the go as it solves.
```lua
function love.draw()
  MySolver:debugDraw(offset_x,offset_y,scale_x,scale_y)
end
```
the offsets will translate the entire render.

the scale will scale the render.

The rendering contains ALOT of info. using color coded and sized bands inside nodes one can at a glimpse gather info about that node.
![Debug Rendering](http://i.imgur.com/rsMXa6K.png)

* A Node is a Green Outer band when it is traversable by the solver.
* A Node is a Red Outer band when it is not traversable by the solver.
* A Node has a Cyan or Orange band next to specify it is the START or END Node.
* A Node has a Yellow Band next to specify that it is a Neighbor to the currently looked at node by the solver.
* A Node has a Magenta band next if it is part of the end path found by the solver.
* A Node has a Red or Green band next if it is CLOSED(Not considered again by the solver) or OPEN(can be considered next)
* A Node has a solid Cyan-ish inner if it is the currently being considered by the solver.

The Node will point a line from it to its Parent.

A Small Purple band is used to indicate where the line originates from.

Nodes have three Numbers internally, from top to bottom :
* The F Cost, or G and H combined.
* The G Cost gathered from tags and internal unnamed G cost.
* The H Cost, or Heuristic cost of the node to the end goal.

