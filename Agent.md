This class represents an agent in the game.

The agent in the game represents the user moves on the graph.<br />
Can be moved by an algorithm.<br />
If an agent eats pokemon it gets points and gets faster.<br />

The points at the end of the game are the sum of all agent scores.

### **Features:**<br />
Each pokemon has some features, such as:

• **_id_**- Each agent has his own id number.<br />
• **_Value_**- The amount of points earned by the agent in eating the pokemons.<br />
• **_curr_node_**- represents the current agent node .<br />
• **_curr_edge_**- represents the current agent edge.<br />
• **_Speed_**- The speed of the agent.<br />
• **_Pos_**- 3D location on the graph .<br />
• **_gg_**- represents the graph .<br />

### **The methods in the class:**<br />
_**Getters:**_<br />
**_getID()_**- return the _id parameter of the CL_Agent.<br />
_**getValue()**_- return the _value parameter of the CL_Agent.<br />
_**getSrcNode()**_- return the the next dest of the CL_Agent.<br />
**_getSpeed()_**- return the _speed parameter of the CL_Agent.<br />
_**getLocation()**_- return the _pos parameter of the CL_Agent.<br />
_**get_sg_dt()**_- return the _sg_dt parameter of the CL_Agent.<br />

_**Setter:**_<br />
_**setNextNode(int dest)**_- set's the next dest of the CL_Agent.<br />
_**setMoney(double v)**_- set's the value parameter of the CL_Agent.<br />
_**setSpeed(double v)**_- set's the _speed parameter of the CL_Agent.<br />
_**setCurrNode(int src)**_- set's the _curr_node parameter of the CL_Agent.<br />

_**Others:**_<br /> 
_**Update(String json)-**_ update the agent parameters from data at the JSON file.<br />
_**toJSON()-**_ return the CL_Agent data as JSON format.<br />
_**isMoving()-**_ return true if the CL_Agent is moving.<br />
_**toString()**_- returns a string represents a robot.<br />

