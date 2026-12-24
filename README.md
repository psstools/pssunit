# pssunit

**Documentation: <https://psstools.github.io/pssunit/>**

A unit-test framework for models written in the Accellera Portable Test and
Stimulus Standard (PSS). The tests are written in PSS too.

**Status:** this repository is a placeholder for the library and holds no code yet.
You can write and run pssunit tests today with
[pssc](https://psstools.github.io/pssc/), which includes the framework:

```console
$ pip install pssc
$ pssc test my_model.pss my_tests.pss --platform fake
```

[Your first unit test](https://psstools.github.io/pssunit/first-test.html) is a
worked example. Its files are in [`docs/examples`](docs/examples).

## License

Apache 2.0; see [LICENSE](LICENSE).
