This module (from $${\color{blue}\text{PoissonDistr.java}}$$) creates exponential nbr from mean.  

1. PoissonDistr(double mean)
   RandomEngine engine = new MersenneTwister(new Date()); <br>
   MT is a pseudorandom nbr generator <br>
   Poisson poisson = new Poisson(mean, engine); <br>
   $${\color{blue}\text{This function sleeps for 10ms in order not to have same seed for iterative PoissonDistr. }}$$

2. double sample(); <br>
   $${\color{blue}\text{It creates next random number in the sequence as double; }}$$

3. Poisson getPoisson(); <br>
   $${\color{blue}\text{It gets a poisson nbr from Poisson class.}}$$

4. void setPoisson(Poisson poisson); <br>
   $${\color{blue}\text{It sets the poisson nbr }}$$

5. RandomEngine getEngine(); <br>
   $${\color{blue}\text{It gets an engine from RandomEngine class. }}$$

6. void setEngine(RandomEngine engine); <br>
   $${\color{blue}\text{It sets the engine. }}$$

