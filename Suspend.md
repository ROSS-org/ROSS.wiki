# LP Suspend

During an optimistic simulation, it is possible for an LP to enter an erroneous state.
Perhaps it receives message B before the expected message A.
In these scenarios, it is appropriate to *suspend* LP message handling, until the event causing the error state is rolled back. 

## Example Usage

See the Suspend-test model [here](https://github.com/carothersc/ROSS-Models/tree/master/suspend-test).

## Implementation Discussions

See the original feature request [here](https://github.com/carothersc/ROSS/issues/15) and the pull request [here](https://github.com/carothersc/ROSS/pull/75).