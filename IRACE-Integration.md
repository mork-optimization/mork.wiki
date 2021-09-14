# What is Irace?

Irace is integrated in Mork, so tuning your algorithms is extremely easy.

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

When `irace.enabled` is true, a special tuning experiment is executed (and user defined experiments ignored!).
In order to use irace, you need to either use GraalVM (and set `irace.shell` to `false`) or install R/Rscript locally (and set `irace.shell` to `true`)


# How to use it

## Adjusting Irace configuration
Irace is configured using scenarios, see file scenarios.txt in 

## Configuring parameters 