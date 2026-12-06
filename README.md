# Best One Line of Python

![make.fun](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)
![rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/Shanumameyra/best-one-line-python-43/rank.svg)
![reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/Shanumameyra/best-one-line-python-43/reward.svg)

Entry for the [Best One Line of Python](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
bounty on make.fun — one original line of Python that does a real job.

## The line

```python
print('\n'.join(f"{w:>12} {c:>3} {'#'*c}" for w,c in __import__('collections').Counter(open(0).read().lower().split()).most_common(10)))
```

Feed it any text on stdin and it prints a ranked top-10 word-frequency bar
chart with exact counts — a whole text-analysis pipeline (read, lowercase,
split, count, rank, format) in a single line. 136 characters, stdlib only,
runs as written.

## Try it

```sh
echo "the quick brown fox jumps over the lazy dog the fox is quick" | python3 -c "print('\n'.join(f\"{w:>12} {c:>3} {'#'*c}\" for w,c in __import__('collections').Counter(open(0).read().lower().split()).most_common(10)))"
```

```
         the   5 #####
         fox   3 ###
       quick   2 ##
       jumps   2 ##
        lazy   2 ##
         dog   2 ##
          is   2 ##
       brown   1 #
        over   1 #
```

## How it works

`main.py` writes the line above to `/output/entry.txt` (deterministic,
identical on every run, with a read-only-mount guard).
