Below is an example skript that causes the server to say hello to a player 5 times:

```
/*
    Example skript to have the server say hello to a player
    5 times using the qx function call
*/

if player() do // Check to see if the executor of the skript is a player 
    for a = 1 to 5 do
        // We want the server to run the command so we use qx instead of ex
        qx('msg ${_PLAYER_NAME} Hello');
    end
end
```