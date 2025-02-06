This module (from $${\color{blue}\text{PoissonDistr.java}}$$) creates exponential nbr from mean.  

1. PoissonDistr(double mean)
   RandomEngine engine = new MersenneTwister(new Date()); // MT is a pseudorandom nbr generator
   Poisson poisson = new Poisson(mean, engine);
   $${\color{blue}\text{This function sleeps for 10ms in order not to have same seed for iterative PoissonDistr. }}$$

2. double sample();
   $${\color{blue}\text{It creates next random number in the sequence as double; }}$$

3. Poisson getPoisson();
   $${\color{blue}\text{It gets a poisson nbr from Poisson class.}}$$

4. void setPoisson(Poisson poisson);
   $${\color{blue}\text{It sets the poisson nbr }}$$

5. RandomEngine getEngine();
   $${\color{blue}\text{It gets an engine from RandomEngine class. }}$$

6. void setEngine(RandomEngine engine);
   $${\color{blue}\text{It sets the engine. }}$$

