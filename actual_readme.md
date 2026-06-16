## Manifest
- vite 8.0.12 with upgrades being allowed to minor and patch versions
- ts-eslint 8.59.2 with upgrades being allowed to minor and patch versions
- ts 6.0.2 with upgrades being allowed to only patch versions
- react 19.2.6 with upgrades being allowed to minor and patch versions
- eslint 10.0.1 with upgrades being allowed to minor and patch versions
- react compiler 1.0.0 with upgrades being allowed to minor and patch versions
- node 24.12.3 with upgrades being allowed to minor and patch versions

## CI
- merging fails if the job "test-and-deploy" fails, the criterion for "test-and-deploy" to fail is anyone one of the steps failing:
    - grabbing code
    - linting errors
    - failure to pass test cases
    - failure to build / compile
    - failure to deploy

## Meaningful commit
-  this acts as a meaningful commit

## Reading
- https://www.ignek.com/blog/semantic-versioning-guide-caret-tilde-asterisk