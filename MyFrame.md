 This class represents a GUI class to present the game.
  the JFrame combine with JPanel.
  the frame include:
  - timer.
  - grade per agent.
  - resizeable frame.
 
### **Features:**<br />
The arena has some features, such as:<br />
• **_ar_**- represents the arena data.<br />
• **_w2f_**- represents the frame size.<br />
• **_timeToEnd_**- represents the time to end the game.<br />
• **_numLevel_**- represents the game level.<br />
• **_n1_**- represents the id of the user.<br /> 
• **_entryScreen_**- represents the entry screen.<br />

### **The methods in the class:**<br />
_**draw:**_<br />
**_drawGraph(Graphics g)_**- draw the graph.<br />
**_drawNode(node_data n, int r, Graphics g)_**- draw the nodes at the graph.<br />
**_drawEdge(edge_data e, Graphics g)_**- draw the edge at the graph.<br />

_**Setter:**_<br />
**_setTimeToEnd(long time)_**- set's the timeToEnd parameter of the MyFrame.<br />
**_setLevel(int level)_**- set's the numLevel parameter of the MyFrame.<br />

_**Others:**_<br /> 
**_update(Arena ar)_**- update the arena data at the frame.<br />
**_paint(Graphics g)_**- make a repaint to the graphics.<br />
**_updateFrame() _**- updates the size of the frame in order to make the frame resizeable.<br />
**_initPanel()_**- create a myPanel according to MyFrame.<br />
**_initLogin()_**- create a login screen.<br />

###  MyPanel:
 This inner class represents a JPanel class to present the game in the JFrame.

### **The methods in the class:**<br />
_**draw:**_<br />
**_drawValues(Graphics g)_**- draw all the grade per agent.<br />
**_drawTimer(Graphics g)_**- draw the timer of the game.<br />
**_drawLevel(Graphics g)_**- draw the level of the game.<br />
**_drawInfo(Graphics g)_**- draw the info of the game.<br />
**_drawPokemons(Graphics g)_**- draw all the pokemons on the graph.<br />
**_drawAgents(Graphics g)_**- draw all the agents on the graph.<br />

_**Other:**_<br /> 
**_paintComponent(Graphics g)_**- make a repaint to the graphics.<br />