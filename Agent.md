This class represents an agent in the game.

The agent in the game represents the moves on the graph.<br />
If an agent catches a Pokemon it gets points and starts to move faster.<br />

The grade at the end of the game is the sum of all agent's scores.

### **Features:**<br />
Each agent has some features, such as:

• **_id_**- Each agent has his own id number.<br />
• **_value_**- The amount of points earned by the agent in chatching the Pokemons.<br />
• **_curr_node_**- represents the current agent node .<br />
• **_curr_edge_**- represents the current agent edge.<br />
• **_speed_**- The speed of the agent.<br />
• **_pos_**- 3D location on the graph .<br />
• **_gg_**- represents the graph .<br />

### **The methods in the class:**<br />
_**Getters:**_<br />
**_getID()_**- returns the _id parameter of the CL_Agent.<br />
_**getValue()**_- returns the _value parameter of the CL_Agent.<br />
_**getSrcNode()**_- returns the the next dest of the CL_Agent.<br />
**_getSpeed()_**- returns the _speed parameter of the CL_Agent.<br />
_**getLocation()**_- returns the _pos parameter of the CL_Agent.<br />
_**get_sg_dt()**_- returns the _sg_dt parameter of the CL_Agent.<br />

_**Setter:**_<br />
_**setNextNode(int dest)**_- sets the next dest of the CL_Agent.<br />
_**setMoney(double v)**_- sets the value parameter of the CL_Agent.<br />
_**setSpeed(double v)**_- sets the _speed parameter of the CL_Agent.<br />
_**setCurrNode(int src)**_- sets the _curr_node parameter of the CL_Agent.<br />

_**Others:**_<br /> 
_**Update(String json)-**_ updates the agent's parameters from data at the JSON file.<br />
_**toJSON()-**_ returns the CL_Agent data as JSON format.<br />
_**isMoving()-**_ returns true if the CL_Agent is moving.<br />
_**toString()**_- returns a string represents a Pokemon.<br />

