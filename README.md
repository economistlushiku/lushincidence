# lushincidence

Stata command for the Lushiku Shock Incidence Model. It estimates who pays when an imported cost rises: buyers, the State, and each seller whose margin is part of the price. The shares add up to one. Requires Stata 17 or later.

**Author:** Eliya C. Lushiku, Department of Economics, Institute of Finance Management (IFM), Dar es Salaam, Tanzania. [ORCID 0009-0007-0660-5448](https://orcid.org/0009-0007-0660-5448)

## Install

```stata
net install lushincidence, from("https://raw.githubusercontent.com/economistlushiku/lushincidence/main/") replace
help lushincidence
```

## Use

The price must equal the imported cost plus the parts you list. Set the data with `xtset` or `tsset` first.

```stata
lushincidence tax margin, price(price) shock(cost) lags(3) path
lushincidence tax margin, price(price) shock(cost) lags(3) asymmetric
test [rise]tax = [fall]tax
```

The help file has a complete example with simulated data.

## Method

The command fits a distributed lag in first differences with unit effects, using the same regressors for every part of the price. Standard errors are Driscoll-Kraay. Options separate rises from falls or use an outside instrument.

The shares are causal only if the cost change is outside the control of the units studied. The command measures who paid. It is not a forecasting tool.

## Tests

`lushincidence_test.do` checks that known shares are recovered, that shares add up to one, that coefficients agree with `xtreg`, and that a missing payer stops the command. All checks passed in StataNow/BE 19.5 for Windows. In 500-sample simulations with 264 periods, 95% intervals covered the true share in 90 to 94% of samples.

## Cite

Lushiku, E. C. 2026. lushincidence: Stata command for the Lushiku Shock Incidence Model. Version 1.0.1. https://github.com/economistlushiku/lushincidence
