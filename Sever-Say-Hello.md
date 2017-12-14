Below is an example skript that causes the server to say hello to a player 5 times:

```
/*
    Example skript to say hello
*/

if player() do // Check to see if the executor of the skript is a player 
    for a = 1 to 5 do
        qx('msg ${_PLAYER_NAME} Hello');  // We want the server to run the command so we us qx instead of ex
    end
end
```