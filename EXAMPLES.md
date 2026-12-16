# pezuj examples

Worked examples for pezuj: each one shows a small input with a issuer guard problem and the exact report it produces.

## Example 1

```
$ pezuj sample1.txt
pezuj: certificate 1: warn (issuer guard)
```

Exit status: 1.

## Example 2

```
$ pezuj sample2.txt
pezuj: certificate 2: warn (issuer guard)
```

Exit status: 1.

## Example 3

```
$ pezuj sample3.txt
pezuj: certificate 3: ok (issuer guard)
```

Exit status: 0.

