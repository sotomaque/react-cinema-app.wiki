## CircleCI

### CI/CD
- React Cinema is configured to use CircleCI for a more automated development experience.
- Within the root of the repo, the `.circleci` directory houses a `config.yml` file that defines the jobs and workflows we expect our pipeline to be composed of

### Orbs
- slack orb: `circleci/slack@4.1.4`

### ENV
- constant among all of our jobs.
- app-executor:
    - docker image: `circleci/node:12.19.0`
- slack-executor:
    - docker image: `cibuilds/bas:latest`

### Resuable Funcs
- `showCurrentBranchName`
- `restoreCache`
- `installDependancies`
- `saveCache`
- `installAWSCLI`
- `buildProject`

### Jobs
- build
- linting
- prettier
- deploy-to-aws-s3
- deploy-to-aws-cloudfront
- notify-via-slack


### Workflows
- build_and_deploy
  - jobs:
    - build:
        filters:
          branches:
            only:
              - develop
              - staging
              - main
    - linting:
        requires:
          - build
        filters:
          branches:
            only:
              - develop
              - staging
              - main
    - prettier:
        requires:
          - build
        filters:
          branches:
            only:
              - develop
              - staging
              - main
    - deploy-to-aws-s3:
        requires:
          - linting
          - prettier
         filters:
           branches:
             only:
               - develop
               - staging
               - main
    - deploy-to-aws-cloudfront:
        requires:
          - deploy-to-aws-s3
        filters:
          branches:
            only:
              - develop
              - staging
              - main
    - notify-via-slack:
        requires:
          - deploy-to-aws-cloudfront
        filters:
          branches:
            only:
              - develop
              - staging
              - main
