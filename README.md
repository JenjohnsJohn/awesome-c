# awesome-c

C resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [en.cppreference.com/w/c](https://en.cppreference.com/w/c)
- [cmake.org](https://cmake.org/)
- [ThrowTheSwitch/Unity](https://github.com/ThrowTheSwitch/Unity)
- [www.gnu.org/software/gcc](https://www.gnu.org/software/gcc/)

## Practical comparison

Write a bounded CSV field reader. Exercise empty rows, truncation and the final row without a newline.

Compare a caller-owned buffer with a dynamically grown buffer under the same fixtures.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
