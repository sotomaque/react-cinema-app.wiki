````### Architecture

## Flow
  - work in `feature` branch
  - PR into `develop` branch
    - approval triggers build
        - build success / failure triggers slack notification
    - if build succeedes:
        - deploy to AWS S3
        - if deployment succeedes: 
            - deploy to AWS Cloudfront:
                - deployment success / failure triggers slack notification


[[./images/architectureOverview.png]]