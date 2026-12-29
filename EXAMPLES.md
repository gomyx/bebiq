# bebiq examples

Worked examples for bebiq: each one shows a small input with a unix fix problem and the exact report it produces.

## Example 1

```
$ bebiq sample1.txt
bebiq: timestamp 1: warn (unix fix)
```

Exit status: 1.

## Example 2

```
$ bebiq sample2.txt
bebiq: timestamp 2: ok (unix fix)
```

Exit status: 0.

## Example 3

```
$ bebiq sample3.txt
bebiq: timestamp 3: fix (unix fix)
```

Exit status: 1.

