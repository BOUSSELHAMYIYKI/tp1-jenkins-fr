# tp1-jenkins-fr

Sample PHP project with PHPUnit tests and a Jenkins pipeline.

Quick start

1. Install dependencies:

```bash
composer install
```

2. Run tests:

```bash
composer test
```

CI

The included `Jenkinsfile` runs `composer install` then `composer test`.
