# Find the latency for both the clients.

### Make sure the 

`advanceFrameAfterTime` > 2 * max(ClientLatency1, ClientLatency2)

Currently, after server state is received by client, animations trigger to interpolate from old state to new state. This adds `animationDuration` time after which the client knows what the current state is.

Time taken to get the correct state to end user =

* `clientLatency` + 
* (remaining time in)`advanceFrameAfterTime` + 
* `clientLatency` + 
* `entitiesAnimationDuration`

### With Client Prediction

On keypress, setState() to re-render.
Time taken to get the correct state to end user =
* `entitiesAnimationDuration`

Need a setInterval for non-interactive state updates and event listener for the interactive state changes.
 