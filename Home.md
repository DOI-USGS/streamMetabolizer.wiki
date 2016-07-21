Welcome to the streamMetabolizer wiki!

# FAQ

1. How do I check the output of a JAGS or Stan model?

> After fitting a `streamMetabolizer` model, you can pull out the original JAGS or Stan model object[s] using `get_mcmc(mm)` where `mm` is your fitted metabolism model. If you originally fitted the model with `split_dates=TRUE`, `get_mcmc()` returns a list of mcmc objects and you'll need to select one before inspecting it. You'll need the `runjags` or `rstan` packages to inspect the outputs from there. 

> For inspecting Stan MCMC outputs, see `?stanfit` for some ideas. My go-to first method is `traceplot()`, which they actually don't mention until the Examples section (the `inc_warmup=TRUE` arg to `traceplot()` can be handy). `plot()`, `print()`, and `summary()` might also be useful. Run `library(rstan)` before trying any of these.

> For JAGS MCMC outputs, see `?runjags::`\``runjags-class`\`. Try `plot(get_mcmc(mm), 'trace')`, `plot(as.mcmc.list(get_mcmc(mm)), density=FALSE)`, `print()` or `summary()` or `summary(as.mcmc.list(get_mcmc(mm)))`, and `plot(get_mcmc(mm), 'density')`. 
