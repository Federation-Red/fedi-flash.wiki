## Objectives
Developing should become as simple as committing changes to a source repository. To this end the pipeline should automate the build, testing, verification, and deployment of the project. Because this is a self-directed practice project to build skills and experience with professional developer practices and technologies, we want to minimize cost. To remain cost-effective we have to use CI/CD sparingly so that we stay within the monthly rate limits.

## Execution Strategy
In the effort to minimize cost we will use multiple different execution strategies across the pipeline. In this way on feature branches only a small subset of the stages and jobs will execute whereas when we merge into develop and from develop into master the entire pipeline will be executed. Each section of this document will include the triggers for the pipeline execution.

## Stages
The stages in order will be: validate, build, test, and deploy. If any stage should fail then the pipeline will stop, in this way we ensure that the pipeline does not waste time on the more costly steps if it does not have a chance of suceeding.
### validate
During the validate stage basic metadata about the project will be checked and SAST (static application security testing) tools will be employed. A linting tool will be run against the commit messages and source code whenever changes are pushed to ensure consistency in reporting and code quality. When develop is merged into main SAST tools will be run against the codebase, because of this develop must be considered insecure by default. Simple checks like secret scanning can be employed on every pipeline execution.
### build
One of the more expensive parts of the process but also non-negotiable. The amount that is built can potentially be restricted for feature branches but ideally a fast runner and compiler should not take too long. Builds will always be run. By publishing artifacts to the Github package registry we should also be able to minimize build time by only re-building repositories that have changed.
### test
Testing is the second time-hog when it comes to pipelines and as the project grows so will the tests. We can mitigate the cost here by running tests selectively and making extensive use of mocking for external API calls etc. Integration tests should be run when merging develop into main whereas we can limit unit testing to merges onto develop. Tests run on normal branches can be allowed to fail as that is part of the development process but they should always succeed on develop and main to ensure those branches at the very least are always stable.
### deploy
To begin with we will not have much in terms of deployment. We can build containers here and publish them to a registry and likewise for java artifacts, but that should be the limit initially. In future when things are merged into main we can trigger IaC scripts to deploy the flagship instance and potentially the same for development if we want 2 environments.
## Cost Optimization
Our pipeline will be limited only in Github Actions minutes (2000/month at time of writing). To minimize this we should look at ways to optimize the duration of our build and testing processes, and how often we execute certain elements of each stage. If each pipeline were to run for an average of 5 minutes then we would have 400 runs a month, just over ten a day - considering work will not be daily this is unlikely to be surpassed. We should aim to stay within 5 minutes and exceed no more than 10 minutes to ensure optimal usage.
## Summary