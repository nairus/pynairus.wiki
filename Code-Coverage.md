# CODE COVERAGE DOCUMENTATION

## INSTALL

First step we need to install `coverage` module like this:

```bash
pip install coverage
```

## SIMPLE USAGE

Before running the code coverage generation, you need to erase previous generation:

```bash
coverage erase
```

Then we can generate coverage datas like this:

```bash
coverage run run.py 10 20 2
```

This command generate a `.coverage` file that contains the datas of code coverage
during the execution of the script.
Then you can output a simple report like this:

```bash
coverage report
```

It will output:

```bash
Name                                        Stmts   Miss  Cover
---------------------------------------------------------------
pynairus\__init__.py                            5      0   100%
pynairus\actions\__init__.py                    1      0   100%
pynairus\actions\list_operators_action.py      10      2    80%
pynairus\actions\version_action.py             11      2    82%
pynairus\config\__init__.py                     4      0   100%
pynairus\config\app_config.py                 142     60    58%
pynairus\config\app_context.py                 84     21    75%
pynairus\errors\__init__.py                     1      0   100%
pynairus\errors\app_error.py                   11      0   100%
pynairus\helpers\__init__.py                    1      0   100%
pynairus\helpers\file_helper.py                11      3    73%
pynairus\helpers\string_helper.py               7      4    43%
pynairus\pymath.py                             67     21    69%
pynairus\strategies\__init__.py                 1      0   100%
pynairus\strategies\operator_strategy.py       70     22    69%
pynairus\validators\__init__.py                 1      0   100%
pynairus\validators\operator_validator.py      17      3    82%
run.py                                         23      3    87%
---------------------------------------------------------------
TOTAL                                         467    141    70%
```

You can also generate a HTML report more detailed using this command:

```bash
coverage html -d coverage
```

It will generate the report into the `coverage` folder.
You can see the report launching the `index.html` file with a web navigator.

## USAGE WITH UNIT TESTS

You can also use coverage with your unit tests.
Proceed like this:

```bash
coverage run --source=pynairus -m unittest discover -s tests/
```

**Note:** `--source` option specify the source for collecting coverage datas.
It will exclude the `tests` folder.

To see a detail report launch the command:

```bash
coverage report -m
```

And it will output:

```bash
Name                                        Stmts   Miss  Cover   Missing
-------------------------------------------------------------------------
pynairus\__init__.py                            5      0   100%
pynairus\actions\__init__.py                    1      0   100%
pynairus\actions\list_operators_action.py      10      4    60%   14-16, 20-21
pynairus\actions\version_action.py             11      4    64%   15-17, 21-22
pynairus\config\__init__.py                     4      0   100%
pynairus\config\app_config.py                 142      0   100%
pynairus\config\app_context.py                 84      0   100%
pynairus\errors\__init__.py                     1      0   100%
pynairus\errors\app_error.py                   11      0   100%
pynairus\helpers\__init__.py                    1      0   100%
pynairus\helpers\file_helper.py                11      0   100%
pynairus\helpers\string_helper.py               7      0   100%
pynairus\pymath.py                             67     51    24%   64-142
pynairus\strategies\__init__.py                 1      0   100%
pynairus\strategies\operator_strategy.py       70      4    94%   19-21, 26
pynairus\validators\__init__.py                 1      0   100%
pynairus\validators\operator_validator.py      17      0   100%
-------------------------------------------------------------------------
TOTAL                                         444     63    86%
```

## ANNEXE

For more information see:

* [Official documentation](https://coverage.readthedocs.io/en/latest/index.html) (en)
* [Code coverage Tutorial](http://deusyss.developpez.com/tutoriels/Python/Coverage/) (fr)