# Creating a pathmap

To create a pathmap, compile the pathmap editor, or use the code FNT0S.

For your first time, it is recommended to not use more than 10 nodes, to not spend too much time on a potential error.

Place the nodes using left click ; you can delete the last node using right click. Up to 150 nodes are recommended (nothing technically prevents you from placing more, but the more you place, the higher the server load will be). It is recommended to put nodes at corners and intersections.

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