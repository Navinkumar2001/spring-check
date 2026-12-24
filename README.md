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

It also warns when a file has more than 300 lines (`large-file`) or a method more than 50 (`large-method`).

## Use it on GitHub

Add a file called `.github/workflows/spring-check.yml`:

```yaml
name: Spring Check

on:
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Siddardha-CH/spring-check@v0.2.0
```

That is all. On every pull request, Spring Check looks at the code and says what is wrong and how to fix it.

By default it checks the whole repository. To check one folder instead:

```yaml
      - uses: Siddardha-CH/spring-check@v0.2.0
        with:
          path: backend
```

The check fails if it finds a problem.

To report problems without failing the step, set `fail-on-problems` to `false` (it defaults to `true`):

```yaml
      - uses: Siddardha-CH/spring-check@v0.2.0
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

You will see it find 5 problems in the example project.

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
