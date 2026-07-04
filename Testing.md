This RI prioritizes functional and behavioral assertions exercised through working components.
Tests run inside a dedicated test container service, ensuring behavior is verified against real interfaces,
dependencies, and environment variables. We use [pytest](https://docs.pytest.org/en/latest/getting-started.html)
and [tox](https://tox.readthedocs.io/en/latest/) to manage testing. In addition, tox handles
linting, code style, formatting, coverage reporting, and safety checks.  Commands support the following

- Build the test image as needed i.e. **_after updating_** `tox.ini`
- Run the full tox test suite
- Run just pytest
- Run just pytest with positional arguments

```shell
make test-build
make test
make test-po
make test-po arg="-- -k {args}"
```

_**GitHub Actions uses the same test container service.**_

## Formatting, Linting, and Code Style

Tox executes the following commands:

```shell
black src tests
pylint --rcfile=tox.ini src
pylint --rcfile=tox.ini --disable=C0103 tests
pycodestyle src tests
```

The goal is to maintain [PEP 8](https://www.python.org/dev/peps/pep-0008/) compliance and Python best practices.

## Tests

- Tests are stored in `tests/pytest/`
- Fixtures supporting tox tests are stored in `tests/fixtures/`
- Fixtures are configured with `tests/conftest.py`

[Fixtures](https://docs.pytest.org/en/latest/fixture.html) are reusable pytest components.

## Safety

We use:

- [Bandit](https://pypi.org/project/bandit/) for static security analysis
- [pip-audit](https://pypi.org/project/pip-audit/) to check installed dependencies for known vulnerabilities
