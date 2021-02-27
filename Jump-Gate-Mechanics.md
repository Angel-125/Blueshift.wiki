![](SpaceAnomalies2.png)
![](JumpGate2.png)
Jump gates offer a mode of FTL travel that revolves around finding and/or building a network of gates to travel through. The concept is simple: approach a gate, select the desired destination, wait for the gate to finish activation, and then move through the portal. In reality, there are nuances. Gates belong to a network, which restricts which destinations you can select. Gates can have limited range, which further restricts the destination list. And gates can require a resource toll to be paid before they grant access. All of these nuances are optional; a gate could forego a resource toll, have unlimited range, and even belong to any network.

In Blueshift, jump gates come in two varieties: anomalies and player-built. Jumpgate anomalies are a specialized type of Space Anomaly that can be discovered. If enabled in the Game Difficulty settings jumpgate anomalies appear in orbit around the last planet in every star system. For the stock game, the gate appears around Eeloo. Once the player approaches within physics range of a jumpgate anomaly, it is added to the network of jumpgates and becomes an available destination.

Player-built jumpgates are available when the player unlocks the Jump Technologies node. Once unlocked, the player launches a series of Astria Porta parts and docks them together to form a jumpgate. Once assembled, the new gate joins the network and becomes a new destination.
There is one other type of jumpgate: the wormhole. This gate exists in its own network and has only two gates. Unlike the jumpgate anomaly and the player-made Astria Porta, wormholes don't require resources to traverse.

The **WBIJumpGate** part module controls the jumpgate functionality, and is detailed elsewhere in this wiki. It has numerous fields with which to customize and configure a gate.

Additionally, the **WBIGateAssemblyChecker** part module provides a helper class that checks to see if a jumpgate has been assembled. If so, then the player can access the jumpgate functionality. If not, the functionality is disabled.