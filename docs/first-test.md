# Your first unit test

This page tests a small model, then changes it to show what a failing test looks
like. It needs Python and pssc (`pip install pssc`); the output shown is from pssc
0.8.0.

## The model

The device makes a pulse of adjustable width. It has two registers: the length of
a period, and the part of it in which the output is high. The model has one
operation, `set_duty`, which takes the width as a percentage.

```{literalinclude} examples/pwm.pss
:language: pss
:caption: pwm.pss
```

## The tests

```{literalinclude} examples/pwm_tests.pss
:language: pss
:caption: pwm_tests.pss
```

- The **fixture**, `pwm_tests_c`, derives from `fixture_c` and holds the
  component under test.
- The function marked **`setup`** runs before each test. `base("pwm")` gives the
  device an address among the simulated registers.
- Each function marked **`test`** is one test. It calls the operation, then
  `check_reg` compares a register with the value it should hold.
- An action marked **`property`** is a test that runs many times, with new values
  for its `rand` fields each time.

Every test starts with a new fixture, so no test depends on another.

## Run them

Save both files in a folder and run, in that folder:

```console
$ pssc test pwm.pss pwm_tests.pss --platform fake --seed 1
pwm_tests_c
  any_period_a ................................ PASS    0.09s  200/200 checks  200 runs
  t_quarter_duty .............................. PASS    0.00s  2/2 checks
  t_fully_on .................................. PASS    0.00s  1/1 checks

3 passed    seed 1    0.09s
```

`--seed 1` makes the random values the same on every run. Without it, pssc picks a
seed and prints it.

## See a test fail

The model multiplies in 64 bits. To see why, change that line of `pwm.pss` to the
version most people would write first:

```pss
            regs.COMPARE.write_val(period * percent / 100);
```

Run the same command again:

```console
$ pssc test pwm.pss pwm_tests.pss --platform fake --seed 1
pwm_tests_c
  any_period_a ................................ FAIL    0.00s  0/1 checks  1 run
  t_quarter_duty .............................. PASS    0.00s  2/2 checks
  t_fully_on .................................. PASS    0.00s  1/1 checks

FAIL pwm_tests_c::any_period_a
  run 1 of 200 failed (seed 1, shrunk: period=42949673 (from 2176359130)): 1 of 1 check(s) failed
  FAIL pwm_tests.pss:33:13  pwm_tests_c::any_period_a  seed=1
    100% is the whole period
    check_reg("pwm.regs.COMPARE", period, "100% is the whole period")
                                  │
                                  42949673 (0x28f5c29)
    pwm.regs.COMPARE = 0x00000000
    last bus activity (2 of 2):
      #1   W32 0x1000_0000  pwm.regs.PERIOD = 0x028f5c29   pwm.pss:27:13
      #2   W32 0x1000_0004  pwm.regs.COMPARE = 0x00000000   pwm.pss:29:13
  replay: pssc test pwm.pss pwm_tests.pss pwm_tests_c::any_period_a --platform fake --seed 1

2 passed, 1 failed    seed 1    0.00s
```

The two tests with hand-picked numbers still pass. The property test fails, and the
report gives what you need to find the bug:

- **The smallest failing value.** The first failure had a period of 2176359130.
  pssc then looked for a smaller one and found 42949673. Multiplied by 100, that is
  just more than 32 bits can hold, so the product wraps.
- **The check**, with the value it expected and the value in the register.
- **The register writes** that led there, each with its source line.
- **A replay command** that runs only this test, with the same seed.

pssc also saves the failing seed in `.pssunit/regressions` and tries it first on
later runs. Commit that folder to keep testing for a bug you have fixed.

## Run them in CI

`pssc test` exits with 0 when every test passes and 1 when one fails. Most CI
systems can show a JUnit report:

```console
$ pssc test pwm.pss pwm_tests.pss --platform fake --junit results.xml
```

If your project already uses pytest, pssc's plugin can
[run the PSS tests under it](https://psstools.github.io/pssc/test-command.html#under-pytest).

## What these tests do not show

The simulated registers only store what is written to them. A passing test says the
model writes the right values, not that the device responds as the model expects.
To test an operation that waits for the device, write a stand-in for that part of
its behaviour; the
[timer example](https://psstools.github.io/agent-skills-pss/pssunit.html) has one.
