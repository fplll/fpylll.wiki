If you're getting an exception

```python
ValueError: Float type 'dd' unknown
```

this means that FPLLL was built without [`libqd`](https://www.davidhbailey.com/dhbsoftware/) support. You can either

- install `libqd`, rebuild FPLLL & FPyLLL
- use a different floating point type, e.g. "mpfr" after calling `FPLLL.set_precision(106)` (`dd` has 106 bits of precision)
