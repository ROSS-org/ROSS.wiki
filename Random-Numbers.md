The base uniform RNG is based on L'Ecuyer's Combined Linear Congruential Generator.  
For all RNG functions, the LP identifier (lpid) is used to determine which set of seeds is to be used. 
In this simulator engine, each LP is given its own set of seeds to prevent correlations among seeds. 
The seeds are approximately `2^70` calls apart. 
The overall period of this generator is `2^121`.
When using multiple RNGs, the tw_rng_stream variable is an array which can be indexed. 

The RNG seeds are initialized based on a seed jumping technique that is possible with this generator. 
The technique is extremely fast. 
It is much faster than reading a file of pre-generated seeds. 
Additionally, when you want to have 100K or even 1 million LP simulations, such seed files are not very practical.

#### How to use the new RNG functionality
As of [b5235de113](https://github.com/carothersc/ROSS/commit/b5235de113a34788d7f00f6b7d1e831ff3f63cd6) each RNG has a member holding the number of random numbers it has generated.  This is required for delta encoding and has the potential to help model developers reverse their RNG calls correctly.  Example usage follows.

    // Put this at the top of your event handler
    long start_count = lp->rng->count;

We need something similar to the block above to retain our RNG count before executing the current event.

    // Put this near (any) function exit
    msg->rng_count = lp->rng->count - start_count;

Similarly, we need to save our (local, i.e. per this message) RNG count within the message itself so it can be "un-called" the appropriate number of times.

    // Put this in your reverse event handler
    long count = msg->rng_count;
    while (count--) {
        tw_rand_reverse_unif(lp->rng);
    }

Lastly, put the above code in your reverse event handler.  Some ROSS RNG functions make multiple internal calls to the `rng_gen_val()` function.  These counters already deal with this scenario.

#### Global Variables

- `g_tw_nRNG_per_lp`
User set variable that contains the number of RNGs per LP. 
This is used to support multiple RNGs per LP. 
*The default value is 1.*
NOTE: this variable must be constant across all PEs/MPI-processes/LP-types in the system.
If not, there is a risk for seed collisions. 

#### Functions for random distributions

- `double tw_rand_unif(tw_rng_stream * g)`
returns a double between 0 and 1.
*Note: this is actually a macro.*

- `long tw_rand_integer(tw_rng_stream * g, long low, long high)`
returns a uniform random number between the ranges of `low` to `high` inclusive. 

- `long tw_rand_binomial(tw_rng_stream *g, long N, double P)`
returns the number of successes (i.e., less than probability *P*) of the *N* Bernoulli trials.

- `double tw_rand_exponential(tw_rng_stream *g, double Lambda)`
returns a exponentially distributed random number with mean, `Lambda`.

- `double tw_rand_gamma(tw_rng_stream *g, double shape, double scale)`
returns a Gamma distributed random number of a particular shape and scale.
**WARNING: may need to be reversed more than once!**

- `long tw_rand_geometric(tw_rng_stream *g, double P)`
returns the number of trials up to and including the first success (i.e., less than probability `P`).

- `double tw_rand_normal01(tw_rng_stream *g)`
returns a *unit* or standard normal distributed random number,
where the mean and standard deviation of the distribution are 0 and 1 respectively.
**WARNING: may need to be reversed more than once!**

- `double tw_rand_normal_sd(tw_rng_stream *g, double Mu, double Sd)`
returns a normal distributed random number where the mean is `Mu` and the standard deviation is `Sd`.

- `double tw_rand_pareto(tw_rng_stream *g, double scale, double shape)`
returns a Pareto distributed random number of a particular shape. 
The `scale` parameter is used to adjust it to fit a particular mean. 
The mean of the distribution is *shape/shape-1*.

- `long tw_rand_poisson(tw_rng_stream *g, double Lambda)`
returns the number of arrivals in a given time period *t* assuming some average arrival rate, *Lambda*.
**WARNING: may need to be reverse more than once!**

#### Function for reverse computation

- `double tw_rand_reverse_unif(tw_rng_stream *g)` 
this routine is used to reverse or undo the uniform part of the RNG exactly one call. 
Thus, for distributions that make multiple calls to the RNG, you will need to save that information and call this function that many times in order to restore the RNG seeds to the state prior to the execution of this event. 
This routine is to only be used for reverse execution. 
It should not be used in the forward execution of the simulation.
*Note: this is actually a macro.*