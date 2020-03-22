Misualizer can show graph for Michelson contracts.

<img width="665" alt="misualizer-doc" src="https://user-images.githubusercontent.com/26104967/77246876-64184e80-6c66-11ea-9257-44c72a5c2e93.png">

## Explanation

1. The place to input contract address, select net type and confirm to fetch and parse the contract content.
2. This tab can switch between the **graph** and **raw** mode. The **raw** mode directly shows the fetched content from the target contract.
3. These two buttons can zoom in and zoom out the SVG graph.
4. When your mouse hover on a single node in the current flow path, this part will display the actual code content of the node.
5. The nodes graph shows the entire code structure of the contract. The glowing ones are from the current selected path. **Dark** node is normal node which contains linear block of codes. **Green** node is branch node which is one of the 'IF', 'IF_LEFT', 'IF_NONE', 'IF_CONS', 'LOOP', 'LOOP_LEFT' or 'ITER'. **Blue** node is an end node which presents the end of the current flow path. **Red** node is also an end node but with `failure` result.
6. When your mouse hover on a single node in the current flow path, this part will display the result stacks after pass though the current node. Each small yellow block is an stack item.
7. All the possible paths you can select when you click one node.

<img width="590" alt="diff-doc" src="https://user-images.githubusercontent.com/26104967/77246883-77c3b500-6c66-11ea-86c4-c8b69ab8f148.png">

1. To diff two Michelson value, the two value must share the same type. You can input the Michelson type here.
2. The place to put the first Michelson value.
3. The place to put the second Michelson value.
4. The diff graph shows up here. **Red** node means it belongs to the first Michelson value. **Green** node means it belongs to the second Michelson value. **Brown** node means it belongs to the both values.