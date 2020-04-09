Misualizer can show graph for Michelson contracts.

# Browser compatibility
Chrome, Microsoft Edge, Safari on desktop operation systems(Windows, MacOS, Linux).

<img width="665" alt="misualizer-doc" src="https://user-images.githubusercontent.com/26104967/77246876-64184e80-6c66-11ea-9257-44c72a5c2e93.png">

## Operation
1. You need to click one node to activate the path finding algorithm, and the current path will glow. Usually you can choose a blue(purple) node(because it means to be an end node of the flow).
2. Then you can select each potential path to change the current glowing path.
3. You can hover on the glowing nodes to check the detailed **Code**, **Stack** infomations.

## Explanation

1. The place to input contract address, select net type and confirm to fetch and parse the contract content.
2. This tab can switch between the **graph** and **raw** mode. The **raw** mode directly shows the fetched content from the target contract.
3. These two buttons can zoom in and zoom out the SVG graph.
4. When your mouse hover on a single node in the current flow path, this part will display the actual code content of the node.
5. The nodes graph shows the entire code structure of the contract. The glowing ones are from the current selected path. **Dark** node is normal node which contains linear block of codes. **Green** node is branch node which is one of the `'IF', 'IF_LEFT', 'IF_NONE', 'IF_CONS', 'LOOP', 'LOOP_LEFT' or 'ITER'`. **Blue(purple)** node is an end node which presents the end of the current flow path. **Red** node is also an end node but with `failure` result.
6. When your mouse hover on a single node in the current flow path, this part will display the result stacks after pass though the current node. Each small yellow block is an stack item.
7. All the possible paths you can select when you click one node.
8. What is **`CURSOR`**? The `CURSOR` is a custom instruction which is derived from the `DIP`. `CURSOR +{offset}` means the start of `DIP` and `CURSOR -{offset}` means the end of `DIP`.
```
DIP {         ...         }
    ^                     ^
    |                     |
CURSOR +1              CURSOR -1
```


## How to use custom parameters

Custom parameters allow users to change the default stack variables before the parsing. By default, Misualizer will use a mocked `parameter` from the type of the contract parameter, a mocked `storage` from the type of the contract storage and some default definitions(like the value of SOURCE instruction is `SOURCE` and the value of SELF instruction is `SELF`, etc). After confirming the parameters, the parsed stack result of each node will change due to your input.

Users can change these values easily. 
* For the custom parameter and storage part, you have to set a JSON Michelson value([Micheline](https://gitlab.com/tezos/tezos/-/blob/master/docs/whitedoc/michelson.rst#L2057)) for the field. 
* For the custom environment arguments, you can just input any string value for each field.

## How to get Micheline from Michelson?
Get the official `tezos-client` and pick a RPC node.

Try this command:

`tezos-client -l typecheck data {michelson-data} against type {michelson-type}` to get the Micheline form of `{michelson-data}` and `{michelson-type}`. 

`-l` will log all requests to the node, which means you can get the Micheline values that being transferred to a RPC node.

Go check [https://tezos.gitlab.io/api/cli-commands.html](https://tezos.gitlab.io/api/cli-commands.html) for details.