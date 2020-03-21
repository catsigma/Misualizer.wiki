This plugin can enable developers to integrate Misualizer into their websites like Tezos explorers and high level language online dev platforms.

## Load the plugin
Just insert the code `<script src="https://misualizer.tezbridge.com/plugin.js"></script>` into the HTML page.
Then a object `Misualizer` will be attached to the global `window` object.

## API
### getGraphRenderer
Get the `SVGRenderer` to render `Valve` data with event bindings.
```javascript
const renderer = Misualizer.getGraphRenderer({
  click: (node) => {
    clickHandler(node)
  },
  mouseenter: (node) => {
    MouseEnterHandler(node)
  }
})
```
### createStack
```javascript
const stack = Misualizer.createStack({
  t: parameter_type_in_JSON,
  val?: parameter_value_in_JSON    // if there is no value input here, the function will mock the value from the parameter type automatically.
}, {
  t: storage_type_in_JSON,
  val?: storage_value_in_JSON    // if there is no value input here, the function will mock the value from the storage type automatically.
}, custom_environment?)
```

The default environment is:
```javascript
{
  self: 'SELF',
  now: 'NOW',
  source: 'SOURCE',
  sender: 'SENDER',
  chain_id: 'CHAIN_ID',
  amount: 'AMOUNT',
  balance: 'BALANCE'
}
```

### createValve
`Valve` is a class combines code nodes. Code nodes are converted from original contract code in Micheline(JSON) by Misualizer.
```javascript
const valve = Misualizer.createValve(
  contract_code_in_JSON, 
  stack    // stack instance created by Misualizer.createStack
)
const renderer = Misualizer.getGraphRenderer()
const svg_result = renderer.renderValve(valve, {
  show_id: true
}?)
```

### diff
Get the graph from two different Michelson values with the same Michelson type.
```javascript
const diff_result = Misualizer.diff(
  michelson_type_in_JSON, 
  michelson_value_in_JSON_1, 
  michelson_value_in_JSON_2
)
const renderer = Misualizer.getGraphRenderer()
const svg_result = renderer.renderDiff(diff_result)
```
