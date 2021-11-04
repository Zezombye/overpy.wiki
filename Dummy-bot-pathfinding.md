# Creating a pathmap

To create a pathmap, compile the pathmap editor, or use the code FNT0S.

For your first time, it is recommended to not use more than 10 nodes, to not spend too much time on a potential error.

Place the nodes using left click ; you can delete the last node using right click. Up to 150 nodes are recommended (the more you place, the higher the server load will be), and up to 256 nodes are supported. It is recommended to put nodes at corners and intersections.

![](https://i.imgur.com/KZ3auQX.jpeg)

When you've finished placing the nodes, press ctrl+F to automatically connect the nodes. Remember to do that periodically to check if a node is placed correctly, do not wait until you have covered the whole map in nodes to see there is an error in node 3 :p

![](https://i.imgur.com/qxCjwJJ.jpeg)

The node connection algorithm is as follows:
- If the top of the nodes are in line of sight:
  - If there is no gap deeper than 0.2m or wider than 1m, the nodes are instantly connected.
  - Else, if a gap was detected, the bot is sent to check.
- Else, if the nodes are more than 1m apart vertically and a vertical+horizontal LoS check can be done (eg a node on top of a cliff and another node on the bottom), the bot is sent to check.
- Else, the nodes are not connected.

The bot is a Reinhardt (wider physical hitbox; anywhere he goes through should allow all other heroes to go through) who will walk normally to the destination and jump over cliffs and obstacles. If he is stuck (speed too low for 0.5s, or more than 10s spent overall), the nodes are not connected.

To save your pathmap (which you should do periodically even if you have not finished), simply open the inspector and click on the "Copy variables for current target as workshop actions" button. If the inspector is empty, switch yourself to spectator and back.

![](https://i.imgur.com/DTvSMll.png)

The variables that matter are Global.nodePositions and Global.nodeConnections.

# Compiling to bakemap

Go to https://zezombye.github.io/overpy/modules/bots/pathfinding/generateCompressedPathmap and paste the content of "Copy variables as workshop actions". Click on "Generate" to generate the bakemap.

![](https://i.imgur.com/zws8myJ.png)

You can opt to generate directly to UI (bypassing the need for OverPy) and directly include your bakemap into the example gamemode to better understand how it works.

Make sure to stash somewhere the source nodes positions and connections (not the generated, compressed bakemap) in case a better method of generation is found or added with an update.

# How it works

A two-dimensional array is generated where the value of nodes[A][B] is the node to go to to reach B from A.

This array is generated using Dijkstra's algorithm. Because it takes several seconds to generate (which is not acceptable in a compilation), it is included separately and not as an OverPy module.

The array is then compressed using string compression and run-length encoding, to make it fit into the gamemode.

The pathfinding algorithm is therefore the following:

- Find the target node, which will be the node the bot must go towards. Initialize it with the closest node to the player.
- Find the destination node (usually the closest node to an enemy, or a node on the objective).
- While the bot has not reached the destination:
  - Make the bot walk towards the target node.
  - Once the bot reached the target node, set the target node to nodes[target][destination].

An example gamemode, which you can use to better understand the pathfinding and integrate into your existing gamemode, can be found here: https://github.com/Zezombye/overpy/blob/master/modules/bots/example_gamemode.opy (QD5XA)