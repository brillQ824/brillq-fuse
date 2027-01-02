# Test coverage of brillQ Fuse

**100.0% of all lines and branches are run by the tests**: 1,944 of 1,944 lines and 570 of 570 branches.

- Commit: [`925acd6`](https://github.com/brillQ-today/brillq-fuse/commit/925acd624a257b058a60041498533361eefbe423)
- Test run: [number 53352246994](https://github.com/brillQ-today/brillq-fuse/actions/runs/53352246994)
- 8 runs counted together: Linux with Python 3.10 to 3.15 · Windows with Python 3.13 · macOS with Python 3.13

| File | Covered | Lines | Branches | Not reached |
|---|--:|--:|--:|---|
| [`brillq_fuse/__init__.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/__init__.py) | 100.0% | 8 of 8 | 0 of 0 |  |
| [`brillq_fuse/__main__.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/__main__.py) | 100.0% | 4 of 4 | 2 of 2 |  |
| [`brillq_fuse/_console.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/_console.py) | 100.0% | 246 of 246 | 70 of 70 |  |
| [`brillq_fuse/_stage.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/_stage.py) | 100.0% | 254 of 254 | 68 of 68 |  |
| [`brillq_fuse/cli.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/cli.py) | 100.0% | 154 of 154 | 40 of 40 |  |
| [`brillq_fuse/demo.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/demo.py) | 100.0% | 47 of 47 | 4 of 4 |  |
| [`brillq_fuse/fuse.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/fuse.py) | 100.0% | 545 of 545 | 154 of 154 |  |
| [`brillq_fuse/progress.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/progress.py) | 100.0% | 137 of 137 | 46 of 46 |  |
| [`brillq_fuse/replay.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/replay.py) | 100.0% | 193 of 193 | 62 of 62 |  |
| [`brillq_fuse/savings.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/savings.py) | 100.0% | 59 of 59 | 26 of 26 |  |
| [`brillq_fuse/usage.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/usage.py) | 100.0% | 80 of 80 | 32 of 32 |  |
| [`brillq_fuse/visual.py`](https://github.com/brillQ-today/brillq-fuse/blob/925acd624a257b058a60041498533361eefbe423/src/brillq_fuse/visual.py) | 100.0% | 217 of 217 | 66 of 66 |  |

A branch is each way that a condition or a loop can go. The page is written by the [test workflow](https://github.com/brillQ-today/brillq-fuse/actions/workflows/ci.yml) after every push to `main`. The same measurement on your machine:

```bash
git clone https://github.com/brillQ-today/brillq-fuse && cd brillq-fuse
python -m pip install -e . --group test
python -m coverage run -m pytest
python -m coverage combine
python -m coverage report
```
