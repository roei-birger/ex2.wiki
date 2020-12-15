This class represents the **arena** of the game.<br />

### **Features:**<br />
The arena has some features, such as:<br />
• **_gg_**- represents the graph .<br />
• **_agents_**- represents the agents in the game.<br />
• **_pokemons_**- represents the Pokemons in the game.<br />
• **_info_**- represents the game information.<br />

### **The methods in the class:**<br />
_**Getters:**_<br />
**_getAgents(String aa, directed_weighted_graph gg)_**- returns the _agents parameter of the Arena.<br />
**_getAgents()_**- returns the _agents parameter of the Arena.<br />
**_getPokemons()_**- returns the _pokemons parameter of the Arena.<br />
**_getGraph()_**- returns the _gg parameter of the Arena.<br />
**_get_info()_**- returns the _info parameter of the Arena.<br />

_**Setter:**_<br />
_**setPokemons(List<CL_Pokemon> f)**_- sets the _pokemons parameter of the Arena.<br />
_**setAgents(List<CL_Agent> f)**_- sets the _agents parameter of the Arena.<br />
_**setGraph(directed_weighted_graph g)**_- sets the _gg parameter of the Arena.<br />

_**Others:**_<br /> 
_**json2Pokemons(String fs)-**_ returns the list of Pokemons parameters that were created from the JSON file.<br />
_**updateEdge(CL_Pokemon fr, directed_weighted_graph g)-**_ updates the Pokemon edge.<br />
_**isOnEdge(geo_location p, geo_location src, geo_location dest)-**_ makes sure that the Pokemon is on the edge.<br />
_**isOnEdge(geo_location p, int s, int d, directed_weighted_graph g) -**_ Makes sure that the Pokemon is on the edge.<br />
_**isOnEdge(geo_location p, edge_data e, int type, directed_weighted_graph g)-**_ Makes sure that the Pokemon is on the edge.<br />
**GraphRange(directed_weighted_graph g)-**_ returns the range of the graph that was received.<br />
**w2f(directed_weighted_graph g, Range2D frame)-**_ returns the graph frame Range2Range.<br />