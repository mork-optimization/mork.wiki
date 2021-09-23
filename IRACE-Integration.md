# What is Irace?
In short, Irace is a software package that implements a number of automatic configuration procedures, that allows us to easily tune our algorithms when manually testing each possible configuration is not viable.

Irace is integrated in Mork, so tuning your algorithms is extremely easy.

See the official documentation for more information about Irace.
https://cran.r-project.org/web/packages/irace/vignettes/irace-package.pdf


# Requirements

Inside the default `application.yml` you may see a section similar to this:
```YML
# Enable irace integration? Check IRACE Wiki section before enabling
irace:
  enabled: false

  # False: use GraalVM implementation, does not need R installed locally
  # True: Use shell to execute R scripts, R/Rscript need to be locally installed and in path
  shell: true
```

When `irace.enabled` is true, user defined experiments are ignored, and a special tuning experiment is executed using the user provided scenario. 

In order to use Irace, you need to either use GraalVM (and set `irace.shell` to `false`) or install R/Rscript locally (and set `irace.shell` to `true`).


# How to use it
Please carefully follow the following steps to be able to use IRACE in Mork:
1. Define your irace experiment.
2. Define the arget algorithm parameter description. 
3. Define scenario options. 

## Define your irace experiment

 1. Create a new java class and extend `IraceAlgorithmGenerator`. 
 2. Override the method`buildAlgorithm`. This method must return an `Algorithm` object, unlike the other experiments where a list of experiments must be returned (`List<Algorithm>`).
 3.  The `buildAlgorithm` method receives a `IraceConfiguration` object as an input parameter. This parameter is used to determine the configuration of the algorithm to be tuned. To access the value of each of the parameters that configure the algorithm you must access through the method `getValue`. This method, recieve a string as a parameter that references the name of a parameter that will be defined next in the `parameters.txt` file. Additionally, getValue method could receive another input parameter that will be used as a default value in case of a null value is given.  

**Tip**: use `orElseThrow()` on the value returned by `getValue` to make sure you have defined the parameter names correctly. 

**Warning**:  When the irace option is activated ( `irace.enabled = true` ), no other experiments will be run. Just one class can extends `IraceAlgorithmGenerator`.

## Configuring Parameters
 The parameters of the target algorithm are defined by a parameter file `parameters.txt` located in `src/main/resources/irace/parameters.txt`. 

Each target parameter has an associated type that defines its domain and the way irace handles them internally.  The four basic types supported by irace are: *Real*, *Integer*, *Categorical* and *Ordinal*. The parameter file format follows a table scheme, where each row is defined as: 

    <name> <label> <type> <range> [| <condition>]

 - The `name` of the parameter as an unquoted alphanumeric string. 
 - A `label` for this parameter. This label will be referenced in the `getValue` method of `IraceConfiguration` object. 
 - The `type` of the parameter, either integer, real, ordinal or categorical, given as a single letter: ‘i’, ‘r’, ‘o’ or ‘c’.
 - The `range` or set of values of the parameter delimited by parentheses. e.g., (0,1) or (a,b,c,d).
 - An optional `condition` that determines whether the parameter is enabled or disabled, thus making the parameter conditional. If the condition evaluates to false, then no value is assigned to this parameter, and neither the parameter value nor the corresponding label are passed to algorithm. The condition must be a valid R logical expression. 

## Configuring Scenario 
The scenario allows specifying a text file that contains an initial set of configurations to start the execution of irace. Particularly, this configuration is defined in `scenario.txt` file located in `src/main/resources/irace/scenario.txt` . 

The format of the configurations file is one configuration per line, and one parameter value per column.

## Need help?
Please, find more information in the guidelines provided in the published article: ["The irace package: Iterated racing for automatic algorithm configuration"](https://doi.org/10.1016/j.orp.2016.09.002), or in the *irace* package documentation: ["The irace Package: User Guide"](https://cran.r-project.org/web/packages/irace/vignettes/irace-package.pdf). 