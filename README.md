# Spring Check

> **Contributor giveaway:** get a pull request merged and get a free week of Claude Pro. 9 passes. [How it works →](https://github.com/Siddardha-CH/spring-check/issues/31)

Finds common beginner mistakes in Spring Boot projects and shows them on your pull request.

It is plain Java with no libraries, and it needs no API key. Your code is never sent anywhere.

## What it finds

| Rule | The mistake |
|---|---|
| `hardcoded-secret` | A password, secret, token or API key written in `application.properties` or `application.yml` |
| `field-injection` | `@Autowired` on a field, instead of passing it through the constructor |
| `controller-returns-entity` | A `@RestController` that returns an `@Entity`, so your table fields become your API |
| `missing-valid` | A `@RequestBody` parameter with no `@Valid`, so your validation rules never run |
| `open-in-view` | `spring.jpa.open-in-view` left on, which is the default |
| `console-output` | `System.out.println` or `System.err.println` left in application code, instead of using a logger |
| `print-stack-trace` | `e.printStackTrace()` left in a catch block, instead of logging the error properly |
| `transactional-on-private` | `@Transactional` on a private method, where Spring's proxy can't intercept it so it has no effect |
| `wildcard-cors` | `@CrossOrigin` allowing every origin (`"*"`), instead of listing the sites that are allowed |
| `sql-concatenation` | SQL built by joining strings together, instead of a parameterised query |
| `catch-exception` | Catching plain `Exception`, which also hides bugs like a null pointer |
| `todo-comment` | A `TODO` or `FIXME` comment left in the code |

It also warns when a file has more than 300 lines (`large-file`) or a method more than 50 (`large-method`).

## Use it on GitHub

Add a file called `.github/workflows/spring-check.yml`:

```yaml
name: Spring Check

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: Siddardha-CH/spring-check@main
```

That is all. On every pull request, Spring Check looks at the code, says what is wrong and how to fix it, and posts the findings as a comment on the pull request.

By default it checks the whole repository. To check one folder instead:

```yaml
      - uses: Siddardha-CH/spring-check@main
        with:
          path: backend
```

The check fails if it finds a problem.

To report problems without failing the step, set `fail-on-problems` to `false` (it defaults to `true`):

```yaml
      - uses: Siddardha-CH/spring-check@main
        with:
          fail-on-problems: 'false'
```

Problems are still printed, but the step passes. A crash (exit code 2) still fails the step.

## Try it now

```bash
git clone https://github.com/Siddardha-CH/spring-check.git
cd spring-check
javac -d out src/springcheck/*.java
java -cp out springcheck.Main examples
```

You will see it find problems in the example project.

## Run it on your own project

```bash
java -cp out springcheck.Main /path/to/your/project
```

It prints every problem, then exits with `1` if it found any and `0` if it did not. That is how it fails a build.

To see every rule and how to fix it:

```bash
java -cp out springcheck.Main --list-rules
```

## Turn off a rule

Put a file called `.springcheck.yml` in your project:

```yaml
disabled:
  - field-injection
  - large-file
```

## Contributing

New to open source? This is a good place to start. The code is small and plain, and every rule is one simple check.

Look at the [good first issues](https://github.com/Siddardha-CH/spring-check/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). Comment on one to claim it, then open a pull request.

Want to add a rule? Read [CONTRIBUTING.md](CONTRIBUTING.md). It walks you through it.
