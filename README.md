# CI/CD Tools and Practices Final Project Template

Project name: `ci-cd-final-project`

This repository contains the template to be used for the Final Project for the Coursera course **CI/CD Tools and Practices**.

## Counter service

This Flask service creates, lists, reads, increments and deletes named counters. Counters live in memory and reset on process restart. The health endpoint is `GET /health`.

## Continuous integration

Pushes and pull requests to `main` run two flake8 checks and the nose test suite in Python 3.9. The IBM course environment uses pinned dependencies. From a dedicated virtual environment, run:

```sh
python -m pip install -r requirements.txt
flake8 service --count --select=E9,F63,F7,F82 --show-source --statistics
flake8 service --count --max-complexity=10 --max-line-length=127 --statistics
nosetests -v --with-spec --spec-color --with-coverage --cover-package=service
```

## Delivery lab

`.tekton/tasks.yml` defines cleanup and test tasks. Bind only the dedicated, disposable lab volume to the workspace. The cleanup task removes the previous checkout. In OpenShift the pipeline cleans the workspace, clones the repository, checks the code, runs the tests, builds the image and deploys the service.

## License and attribution

Adapted from the [IBM Skills Network project template](https://github.com/ibm-developer-skills-network/vselh-ci-cd-final-project-template) and [practice tasks](https://github.com/ibm-developer-skills-network/wtecc-CICD_PracticeCode). Original work © IBM Corporation 2023. Licensed under the [Apache License 2.0](LICENSE).
