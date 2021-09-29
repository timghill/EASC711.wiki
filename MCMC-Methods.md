Initialize Model instance

Model attributes control the details of the MCMC method:
 * `jumping_model` (jumping distribution function): Jumping
    distribution used to draw new samples. Function with call
    signature:

    ```python
    theta_prop = jumping_model()
    ```

 * sample_pdf: Sample probability density function. Function with
    call signature:

    ```python
    prob_theta = sample_pdf(theta)
    ```

At each step in the MCMC chain, let the current variable value be
theta. Then, a new proposed value is drawn from the jumping
distribution:

```python
theta_prop = self.jumping_model()
```

The probability of the original and proposed values are calculated:::

```python
p_theta = self.prob_model(theta)
p_prop = self.prob_model(theta_prop)

accep = min(1, p_prop/p_theta)
```

And the new value (theta_prop) is accepted with a probability
equal to the acceptance ratio