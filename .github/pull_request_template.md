## Closes

Closes #

## What and why

<!-- What changed, and the problem it solves. Two lines. No generated walls of text. -->

## Batches

<!-- Angular subjects, <=30 chars, no body. Each batch builds and tests green alone. -->

- [ ] `feat: ...`
- [ ] `test: ...`

## Verification

<!-- Exact commands you ran and their result. -->

```sh
blood test
blood check
blood lint <touched files>
# live (if behavior-facing): <commands + output>
```

## Checklist

- [ ] `blood test` green; `blood check` ok; `blood lint` 0 findings on touched files
- [ ] Tiger Style: bounded loops, every error path tested, functions <=70 lines, lines <=100 cols
- [ ] Planted bug fails the suite, replayed, reverted (behavior-facing changes)
- [ ] No unrelated changes; no secrets, local paths, or generated files in the diff
- [ ] AI assistance disclosed; every line read and verified
