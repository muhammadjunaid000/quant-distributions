# Five distributions in quantitative finance

How much evidence is there in 58 wins out of 100 trades? How often will a busy order desk see ten arrivals in one minute? This Python notebook starts with a question for each distribution, works through the calculation, and shows how to check the answer against data.

**[Read the executed notebook](Quant_Distributions.ipynb)** · [Download the visual field guide](Quant_Distributions_Field_Guide.png)

![A visual guide to the binomial, lognormal, Poisson, Student’s t, and Pareto distributions and their uses in quantitative finance.](Quant_Distributions_Field_Guide.png)

## What you’ll study

| Distribution | Experiment |
| --- | --- |
| Binomial | Test a strategy’s hit rate and see how sample size affects the chance of detecting an edge. |
| Lognormal | Simulate price paths and measure how volatility changes the median terminal price. |
| Poisson | Forecast order arrivals and compare a pooled rate with separate rates for the open and later minutes. |
| Student’s t | Hold volatility constant and compare extreme-loss probabilities, value at risk, and expected shortfall with a Gaussian model. |
| Pareto | Fit the tail of incident costs and see how the threshold changes the estimate of rare losses. |

The final lab fits four return models to historical S&P 500 data through December 2014 and evaluates their forecasts on 89 subsequent months. The adaptive Student’s t earns the best average log score, yet nine monthly returns fall below its forecast 5th percentile. The notebook shows the dates of those misses and compares downside calibration across models.

## Run it locally

With Python 3 installed, run these commands from the repository directory.

```sh
python -m pip install jupyterlab numpy scipy pandas "matplotlib>=3.8"
python -m jupyterlab Quant_Distributions.ipynb
```

Choose **Restart Kernel and Run All** to reproduce the experiments. The simulations use fixed seeds. The historical lab reads the monthly S&P 500 price index bundled with Matplotlib and runs offline after installation. [Historical data source](https://matplotlib.org/stable/gallery/showcase/stock_prices.html)
