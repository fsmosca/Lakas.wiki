#### python lakas.py -h

```python
usage: Lakas v0.15.0 [-h] --engine ENGINE [--hash HASH] [--base-time-sec BASE_TIME_SEC] [--inc-time-sec INC_TIME_SEC]
                     [--depth DEPTH] [--optimizer OPTIMIZER] [--oneplusone-noise-handling ONEPLUSONE_NOISE_HANDLING]
                     [--oneplusone-mutation ONEPLUSONE_MUTATION] [--oneplusone-crossover ONEPLUSONE_CROSSOVER]
                     [--tbpsa-naive TBPSA_NAIVE] [--tbpsa-initial-popsize TBPSA_INITIAL_POPSIZE]
                     [--bo-utility-kind BO_UTILITY_KIND] [--bo-utility-kappa BO_UTILITY_KAPPA]
                     [--bo-utility-xi BO_UTILITY_XI] [--bo-initialization BO_INITIALIZATION]
                     [--bo-gp-param-alpha BO_GP_PARAM_ALPHA] [--spsa-scale SPSA_SCALE] [--budget BUDGET]
                     [--concurrency CONCURRENCY] [--games-per-budget GAMES_PER_BUDGET]
                     [--best-result-threshold BEST_RESULT_THRESHOLD] [--use-best-param]
                     [--match-manager MATCH_MANAGER] --opening-file OPENING_FILE [--variant VARIANT]
                     [--input-data-file INPUT_DATA_FILE] [--output-data-file OUTPUT_DATA_FILE]
                     [--optimizer-log-file OPTIMIZER_LOG_FILE] --input-param INPUT_PARAM [--common-param COMMON_PARAM]

Parameter optimizer using nevergrad library.

optional arguments:
  -h, --help            show this help message and exit
  --engine ENGINE       Engine filename or engine path and filename.
  --hash HASH           Engine memory in MB, default=64.
  --base-time-sec BASE_TIME_SEC
                        Base time in sec for time control, default=5.
  --inc-time-sec INC_TIME_SEC
                        Increment time in sec for time control, default=0.05.
  --depth DEPTH         The maximum search depth that the engine is allowed, default=1000.
                        Example:
                        --depth 6 ...
                        If depth is high say 24 and you want this depth
                        to be always respected increase the base time control.
                        tuner.py --depth 24 --base-time-sec 300 ...
  --optimizer OPTIMIZER
                        Type of optimizer to use, can be oneplusone or tbpsa or bayesopt, or spsa, or cmaes, or ngopt, default=oneplusone.
  --oneplusone-noise-handling ONEPLUSONE_NOISE_HANDLING
                        Parameter for oneplusone optimizer, can be optimistic or random,
                        or a tuple, default=optimistic.
                        Example:
                        --oneplusone-noise-handling random ...
                        --oneplusone-noise-handling optimistic ...
                        --oneplusone-noise-handling "('optimistic', 0.01)" ...
                        where:
                          0.01 is the coefficient (the regularity of reevaluations),
                          default coefficient is 0.05.
  --oneplusone-mutation ONEPLUSONE_MUTATION
                        Parameter for oneplusone optimizer, can be gaussian or cauchy,
                        or discrete or discreteBSO or fastga or doublefastga or
                        portfolio, default=gaussian.
  --oneplusone-crossover ONEPLUSONE_CROSSOVER
                        Parameter for oneplusone optimizer. Whether to add a genetic crossover step
                        every other iteration, default=false.
  --tbpsa-naive TBPSA_NAIVE
                        Parameter for tbpsa optimizer, set to false for noisy problem, so that the best points
                        will be an average of the final population, default=false.
                        Example:
                        --optimizer tbpsa --tbpsa-naive true ...
  --tbpsa-initial-popsize TBPSA_INITIAL_POPSIZE
                        Parameter for tbpsa optimizer. Initial population size, default=4xdimension.
                        Example:
                        --optimizer tbpsa --tbpsa-initial-popsize 8 ...
  --bo-utility-kind BO_UTILITY_KIND
                        Parameter for bo optimizer. Type of utility function to use among ucb, ei and poi, default=ucb.
                        Example:
                        --optimizer bayesopt --bo-utility-kind ei ...
  --bo-utility-kappa BO_UTILITY_KAPPA
                        Parameter for bayesopt optimizer. Kappa parameter for the utility function, default=2.576.
                        Example:
                        --optimizer bayesopt --bo-utility-kappa 2.0 ...
  --bo-utility-xi BO_UTILITY_XI
                        Parameter for bayesopt optimizer. Xi parameter for the utility function, default=0.0.
                        Example:
                        --optimizer bayesopt --bo-utility-xi 0.01 ...
  --bo-initialization BO_INITIALIZATION
                        Parameter for bayesopt optimizer. Can be Hammersley or random or LHS, default=Hammersley.
                        Example:
                        --optimizer bayesopt --bo-initialization random ...
  --bo-gp-param-alpha BO_GP_PARAM_ALPHA
                        Parameter for bayesopt optimizer on gaussian process regressor, default=0.001.
                        Example:
                        --optimizer bayesopt --bo-gp-param-alpha 0.05 ...
  --spsa-scale SPSA_SCALE
                        Parameter for spsa optimizer to increase/decrease param perturbation, default=500000.
                        Example:
                        --optimizer spsa --spsa-scale 600000 ...
  --budget BUDGET       Iterations to execute, default=1000.
  --concurrency CONCURRENCY
                        Number of game matches to run concurrently, default=1.
  --games-per-budget GAMES_PER_BUDGET
                        Number of games per iteration, default=100.
                        This should be even number.
  --best-result-threshold BEST_RESULT_THRESHOLD
                        When match result is this number or more, update the best param, default=0.5.
                        When the flag --use-best-param is enabled, the best param will be used by the
                        base engine against the test engine that uses the param from the optimizer.
  --use-best-param      Use best param for the base engine. A param becomes best if it defeats or equalize the
                        current best by --best-result-threshold value.
  --match-manager MATCH_MANAGER
                        Match manager name, can be cutechess or duel, default=cutechess.
  --opening-file OPENING_FILE
                        Start opening filename in epd format.
  --variant VARIANT     Game variant, default=normal
  --input-data-file INPUT_DATA_FILE
                        Load the saved data to continue the optimization.
  --output-data-file OUTPUT_DATA_FILE
                        Save optimization data to this file.
  --optimizer-log-file OPTIMIZER_LOG_FILE
                        The filename of the log of certain optimization session. This file can be used to create a plot. Default=log_nevergrad.txt, Mode=append.
  --input-param INPUT_PARAM
                        The parameters that will be optimized.
                        Example 1 with 1 parameter:
                        --input-param "{'pawn': {'init': 92, 'lower': 90, 'upper': 120}}"
                        Example 2 with 2 parameters:
                        --input-param "{'pawn': {'init': 92, 'lower': 90, 'upper': 120}}, 'knight': {'init': 300, 'lower': 250, 'upper': 350}}"
  --common-param COMMON_PARAM
                        The parameters that will be sent to both test and base engines.
                        Make sure that this param is not included in the input-param.
                        Example:
                        --common-param "{'RookOpenFile': 92, 'KnightOutpost': 300}"

Lakas v0.15.0
```