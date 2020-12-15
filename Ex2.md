This class is the "main" method to run the whole project.
In addition, this class is responsible to start the game.
 
### **Features:**<br />
The arena has some features, such as:<br />
• **_ar_**- represents the arena data.<br />
• **_win_**- represents the frame.<br />
• **_fullTime_**- represents the games running time.<br />
• **_busy_**- represents the agents destenation.<br />
• **_n0,n1_**- represents the id of the user & the game level.<br /> 
• **_lg_**- game data string.<br />
• **_dt_**- represents the sleep time between the moves.<br />
• **_client_**- the client thread.<br />

### **The methods in the class:**<br />
**_main()_**- the main class that starts the game.<br />
**_run()_**- starts the game's algorithm by loading the data from a JSON file.<br /> 
The function also starts the game's graphics.<br />
**_moveAgents(game_service game, directed_weighted_graph gg)_**- Moves each of the agents along the edge.<br />
**_nextNode(directed_weighted_graph g, int src, game_service game, int id)_**- chooses for the given agent his next destination<br />
**_nextNode(directed_weighted_graph g, int src)_**- chooses the next destination by using a very simple random implementation!.<br />
**_init(game_service game)_**- creates a frame from the received data.<br />


###  Entry:
 This inner class represents a GUI class to present the game login.

### **The methods in the class:**<br />
**_title()_**- outlines the graphics in the frame.<br />
**_input()_**- This function creates all the files that are responsible to intake<br />
 values from the user and update the relevant parameter in the game.<br />