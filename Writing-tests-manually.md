Some times, it's easier to write a specific test programmatically rather than using the limited simulator UI.

# Test format

A test is saved in its **own JSON file** and is composed of 2 required fields:

- *"protocol"* which is a string containing the protocol's name to use for this test
- *"states"* which is an array of drone states representing every drone in the test

and an optional one:

- *"target"* representing the search team target position on the ground (relative to the base ground position) as a 2 floats array

A drone state is an object which requires at least 2 attributes:

- *"id"* which is a unique identifier in $\mathbb{N}$
- *"position"* which is a 3D vector relative to the base's drone deployment position represented by an 3 floats array (**Y** coordinate corresponds to the height of the drone)

💡 If not specified, any other attribute used by the chosen protocol will be initialized by its default value.

# Parameterizing positions

You can express a position component relative to the protocol's maximum movement distance by using a string parameterized with the letter $D$ (ex: `"8 * D + 4"`).

# Example

```json
{
	"protocol" : "PReturnO2_final",
    "states" : [
        {"id":0, "position":[0, 0, 0]},
        {"id":1, "position":["8*D", "2*D", 0]},
        {"id":2, "position":["14*D+D", "3*D", 0]}
    ]
	"target" : ["2 * 7 * D - 10 * D", "7*D"]
}
```
