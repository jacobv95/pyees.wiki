# pyees documentation

pyees is a python package for uncertainty propagation, unit handling, regression with uncertain data, equation solving and material property lookup.

## Installation

```
pip install pyees
```

The core package needs numpy, scipy and odrpack. Optional features are installed with extras:

| Extra | Installs | Needed for |
|---|---|---|
| `pyees[plot]` | matplotlib, plotly | plotting of fits and uncertainties |
| `pyees[excel]` | openpyxl, python-calamine | reading and writing sheets from Excel files |
| `pyees[fluids]` | pyfluids | `prop` (material property lookup) |
| `pyees[all]` | all of the above | |

Using a feature without its extra raises an `ImportError` that names the extra to install.

## Pages

 - [[Variables]]
   - [[Units]]
     - [[Temperature]]
     - [[Add new units]]
     - [[Logarithmic units]]
 - [[Sheets]]
 - [[Single Variable Fitting]]
   - [[Create New Single Variable Fit Class]]
 - [[Multi Variable Fitting]]
   - [[Create New Multi Variable Fit]]
 - [[Prop]]
 - [[Solving]]
 - [[Monte Carlo]]

Runnable examples are found in the [examples folder](https://github.com/jacobv95/pyees/tree/main/examples) of the repository.
