 This class represents a GUI class to present the game.
  the JFrame combine with JPanel.
  the frame include:
  > - timer.
  > - grade per agent.
  > - resizeable frame.
 
### **Features:**<br />
The arena has some features, such as:<br />
• **_gg_**- represents the graph .<br />
• **_agents_**- represents the agents in the game.<br />
• **_pokemons_**- represents the pokemons in the game.<br />
• **_info_**- represents the game info.<br />

### **The methods in the class:**<br />
_**Getters:**_<br />
**_getAgents(String aa, directed_weighted_graph gg)_**- return the _agents parameter of the Arena.<br />
**_getAgents()_**- return the _agents parameter of the Arena.<br />
**_getPokemons()_**- return the _pokemons parameter of the Arena.<br />
**_getGraph()_**- return the _gg parameter of the Arena.<br />
**_get_info()_**- return the _info parameter of the Arena.<br />

_**Setter:**_<br />
_**setPokemons(List<CL_Pokemon> f)**_- set's the _pokemons parameter of the Arena.<br />
_**setAgents(List<CL_Agent> f)**_- set's the _agents parameter of the Arena.<br />
_**setGraph(directed_weighted_graph g)**_- set's the _gg parameter of the Arena.<br />

_**Others:**_<br /> 
_**json2Pokemons(String fs)-**_ return the list of pokemons parameter that was created from JSON file.<br />
_**updateEdge(CL_Pokemon fr, directed_weighted_graph g)-**_ updates the pokemon edge.<br />
_**isOnEdge(geo_location p, geo_location src, geo_location dest)-**_ make sure that the pokemon is on the edge.<br />
_**isOnEdge(geo_location p, int s, int d, directed_weighted_graph g) -**_ make sure that the pokemon is on the edge.<br />
_**isOnEdge(geo_location p, edge_data e, int type, directed_weighted_graph g)-**_ make sure that the pokemon is on the edge.<br />
**GraphRange(directed_weighted_graph g)-**_ return the range of the graph that received.<br />
**w2f(directed_weighted_graph g, Range2D frame)-**_ return the graph frame Range2Range.<br />