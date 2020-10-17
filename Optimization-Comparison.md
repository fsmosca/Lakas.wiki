## Conditions

The loss is just the result of the optimizer param against the default param in a match of 1k games. If optimizer param won by a score of 0.51 from (wins+draw/2)/games, the loss that will be sent to the optimizer will be `1.0 - 0.51` or `0.49` as the optimizer tries to minimize it. [Stockfish](https://github.com/fsmosca/Lakas/tree/main/engines/stockfish-modern) engine is used in this optimization.

#### Optimization
* Budgets: 100
* Games/budget: 1000
* Game move control: depth 6

#### Game Verification Test
* Games: 10k
* Game move control: depth 6
* Optimized param vs default param

#### Parameters to be optimized
```
--input-param "{'RazorMargin': {'init':527, 'lower':100, 'upper':700}, 'KingAttackWeights[2]': {'init':81, 'lower':0, 'upper':150}, 'eMobilityBonus[0][7]': {'init':20, 'lower':-20, 'upper':50}, 'mMobilityBonus[1][7]': {'init':63, 'lower':-50, 'upper':150}, 'eMobilityBonus[3][21]': {'init':168, 'lower':50, 'upper':250}, 'eThreatByRook[1]': {'init':46, 'lower':0, 'upper':150}, 'mThreatByMinor[3]': {'init':77, 'lower':0, 'upper':150}, 'eThreatByKing': {'init':89, 'lower':10, 'upper':150}, 'eThreatByPawnPush': {'init':39, 'lower':0, 'upper':100}}"
```

## Algorithms
1. OneplusOne  
`--optimizer oneplusone`
2. TBPSA  
`--optimizer tbpsa`
3. BayesOpt or Bayessian Optimization  
`--optimizer bayesopt --bo-utility-kind ei`
4. BayesOpt or Bayessian Optimization  
`--optimizer bayesopt --bo-utility-kind poi`

## Result table

<table>
  <thead>
    <tr>
      <th><sub>Num</sub></th>
      <th><sub>Optimizer</sub></th>
      <th><sub>Elo</sub></th>
      <th><sub>Error</sub></th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th><sub>1</sub></th>
      <th><sub>OnePlusOne</sub></th>
      <th><sub>-8.1</sub></th>
      <th><sub>+/- 6.4</sub></th>
    </tr>
    <tr>
      <th><sub>2</sub></th>
      <th><sub>TBPSA</sub></th> 
      <th><sub>+0.6</sub></th>
      <th><sub>+/- 6.4</sub></th>
    </tr>
    <tr>
      <th><sub>3</sub></th>
      <th><sub>BayesOpt ei</sub></th>
      <th><sub>-5.9</sub></th>
      <th><sub>+/- 6.4</sub></th>
    </tr>
    <tr>
      <th><sub>4</sub></th>
      <th><sub>BayesOpt poi</sub></th>
      <th><sub>-</sub></th>
      <th><sub>-</sub></th>
    </tr>
  </tbody>
</table>