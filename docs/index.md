# pssunit

pssunit is a unit-test framework for models written in the Accellera Portable
Test and Stimulus Standard (PSS). The tests are written in PSS too. It is for
anyone who writes PSS models, such as register-level drivers and the operations
built on them, and wants to check each one by itself before running it in a
simulation or on hardware.

```{admonition} Status: nothing to install from this repository yet
:class: important

The [pssunit repository](https://github.com/psstools/pssunit) is a placeholder
for the library and holds no code. There is no `pssunit` package to install.

You can still write and run pssunit tests today, with
[pssc](https://psstools.github.io/pssc/). It includes the framework, as the PSS
package `pssunit_pkg`, and a test runner, `pssc test`.
```

## Start here

```console
$ pip install pssc
$ pssc test my_model.pss my_tests.pss --platform fake
```

`pssc test` adds `pssunit_pkg` to your sources by itself. `--platform fake` runs
the tests against simulated registers, so you need no simulator and no hardware.

A test is a function in a fixture component:

```{literalinclude} examples/pwm_tests.pss
:language: pss
:lines: 13-18
:dedent: 4
```

[Your first unit test](first-test.md) builds this one up from the model to a bug
that a random test finds.

## Reference

pssc's documentation covers the framework in full:

| To find out | Read |
|---|---|
| which checks, annotations and register helpers there are | [Writing tests](https://psstools.github.io/pssc/writing-tests.html) |
| how to select tests, set the seed and write reports | [pssc test](https://psstools.github.io/pssc/test-command.html) |
| how to use something other than the simulated registers | [Platforms and doubles](https://psstools.github.io/pssc/platform-doubles.html) |

```{toctree}
:maxdepth: 2
:hidden:

first-test
```

## Related tools

- [pssc](https://psstools.github.io/pssc/): the PSS compiler that runs the tests.
- [agent-skills-pss](https://psstools.github.io/agent-skills-pss/pssunit.html):
  teaches AI coding agents to write pssunit tests.
- [PSS for VS Code](https://psstools.github.io/vscode-pss-support/): editor
  support for PSS.
- [All psstools projects](https://psstools.github.io/)
