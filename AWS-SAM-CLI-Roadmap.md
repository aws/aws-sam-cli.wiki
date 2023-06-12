The roadmap for the AWS SAM CLI (Serverless Application Model Command Line Interface) reflects customer conversations and interactions on Github, Stack Overflow, and Twitter. This document outlines the high level direction we are working towards, and for each project there is a tracking issue where you can leave feedback. We update this doc on a periodic basis to reflect any changing priorities.

Each project begins with an issue describing very high level goals for the project to encourage discourse on it from the community. This will be followed by a RFC (request for comments) to get community feedback on the design if there are multiple options being considered. After considering feedback on the RFC, a final decision will be made on whether to continue work on the project or defer it, and we will update the roadmap with the next steps.

Follow our videos on [serverlessland](https://serverlessland.com/video?tag=AWS%20SAM) to learn what's new in AWS SAM CLI.

Security and stability of the SAM CLI is a top priority. If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions [here](https://aws.amazon.com/security/vulnerability-reporting/) or email [AWS security directly](mailto:aws-security@amazon.com).

### Our Core Tenets (which guide prioritization decisions)

* Applications built using our tooling follow AWS security best practices
* We simplify building applications that work with multiple AWS services 
* We embrace collaboration and take actions to enable community contributions

### List of Annotations

Mark | Description
------------ | -------------
🔍 | Exploration
👂🏽 | Waiting for feedback
🚦 | Work ready to begin
🛠️ | Work in progress
🛫 | In Beta release
🚀 | Released
🔴 | Blocked 

Don’t see something you really wanted? [Create an Issue](https://github.com/aws/aws-sam-cli/issues/new?assignees=&labels=&template=Feature_request.md&title=) here to make a new feature request! 

### Themes
#### Community Engagement
We are working on improving our issue/PR response times. Listening and working with the open source community is really important to us. If you would like to give us your feedback on how we are doing, you can [comment/vote on this issue](https://github.com/aws/aws-sam-cli/issues/3632). Also feel free to reach our [developer advocate](https://twitter.com/edjgeek) or [product owner](https://twitter.com/praneetaprakash) via Twitter. To report a bug or create a feature request, [create an issue here](https://github.com/aws/aws-sam-cli/issues/new?assignees=&labels=&template=Feature_request.md&title=).

#### Visually Build SAM applications with AWS Application Composer (Preview)
In re:Invent 2022, AWS launched [Application composer](https://aws.amazon.com/application-composer/), a visual canvas on the AWS console which includes support for building SAM applications using a drag and drop visual interface, as well as visualize an existing SAM or CloudFormation template by connecting your browser to your file system. 

* 🛫 [Re:Invent talk on using Application Composer](https://www.youtube.com/watch?v=txzU1Go9oxc)

![use-your-ide-and-tool](https://user-images.githubusercontent.com/1148878/210876332-c50f7bf2-fdbb-41b4-b312-4a7558d23a44.gif)

#### User Experience
We are working on improving the core user experience on SAM CLI and would love to hear from the community on the pain points in [this tracking issue](https://github.com/aws/aws-sam-cli/issues/4639)

* 🚀 Improving the SAM CLI installation experience - [One-click install here](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
* 👂🏽 `sam config` [Improving the configuration file dev-ex](https://github.com/aws/aws-sam-cli/discussions/4591)
* 🚀 `sam list` - [show stack/resource details](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-list.html)
* 🚀 `sam validate --lint` [cfn-lint support in AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/validate-cfn-lint.html)

#### Speed up development
SAM Accelerate (cloud based development) was [launched in GA](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/accelerate.html) in July 2022! The ability to quickly test your changes in the cloud shortens the development loop significantly. 

* 🚀 Native support for [NodeJS projects with ESBuild](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-build-typescript.html)
* 🚀 Enable fast cloud testing - [SAM Accelerate on Nested Stacks](https://aws.amazon.com/blogs/compute/speeding-up-incremental-changes-with-aws-sam-accelerate-and-nested-stacks/)
* 🛠️ Integration testing Serverless apps. [Leave comments here](https://github.com/aws/aws-sam-cli/issues/3631)
* 🚀 [SAM Accelerate container build support and `sam sync --watch --code`](https://github.com/aws/aws-sam-cli/releases/tag/v1.60.0)
* 🚀 [Custom authorizer support]([https://github.com/aws/aws-sam-cli/discussions/4619](https://github.com/aws/aws-sam-cli/issues/137) (https://github.com/aws/aws-sam-cli/issues/137)) for API Gateway emulation (sam local start-api)
* 🛠️ [Build in source directory](https://github.com/aws/aws-sam-cli/discussions/4537) to significantly speed up node builds
* 🚀 [SAM Accelerate on the IDE toolkits](https://aws.amazon.com/blogs/developer/faster-iteration-experience-for-sam-applications-in-the-aws-toolkit-for-jetbrains-and-vs-code/)
* 🛠️ [SAM Remote Invoke](https://github.com/aws/aws-sam-cli/discussions/5018)
* 🚦 [SAM Accelerate lifecycle hooks](https://github.com/aws/aws-sam-cli/discussions/5061)
* 🚦 AppSync support (RFC coming soon!)

#### Support popular IaC tools
SAM CLI is a tool that specializes in speeding up your serverless development, and our vision is to make it work with popular IaC tools. We launched CDK integration that lets you locally invoke your CDK Lambda functions and API Gateways, but that is just the beginning. To give us feedback on the Terraform support and help shape the product roadmap, please [give us feedback here](https://github.com/aws/aws-sam-cli/discussions/4553) 

* 🛫 [SAM local on Terraform in Beta](https://aws.amazon.com/blogs/compute/better-together-aws-sam-cli-and-hashicorp-terraform/), [video here](https://www.youtube.com/live/xUag7BSv6iE?feature=share)


#### CI/CD
We launched [sam pipelines](https://aws.amazon.com/blogs/compute/introducing-aws-sam-pipelines-automatically-generate-deployment-pipelines-for-serverless-applications/) which helps you create cross-account and cross-region pipelines that follow AWS' best practices. To help build better integrations with CI/CD systems, we launched [CI container images ](https://aws.amazon.com/about-aws/whats-new/2021/06/new-tools-to-simplify-continuous-integration-systems/) and [setup-sam GitHub Actions](https://aws.amazon.com/about-aws/whats-new/2021/06/configure-github-actions-workflows-with-new-github-action-for-building-serverless-applications/). 

* 🚀 [OIDC support](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/deploying-with-oidc.html) for GitHub Actions, GitLab and BitBucket
* 🚀 Get started with a [Monorepo pipeline template](https://github.com/aws/aws-sam-cli-pipeline-init-templates/tree/main/AWS-CodePipeline/sam-monorepo-pipeline-template)


#### Educational content
To make serverless more accessible and easier to understand, we publish educational content like blog posts, videos and workshops. Here are some from AWS.

* [Workshop] [The Complete AWS SAM Workshop](https://s12d.com/jKo46elk)
* [Workshop] [AWS Serverless Developer Experience](https://catalog.us-east-1.prod.workshops.aws/workshops/9a27e484-7336-4ed0-8f90-f2747e4ac65c/en-US)
* [Blogpost] [Application Composer](https://aws.amazon.com/blogs/compute/visualize-and-create-your-serverless-workloads-with-aws-application-composer/)
* [Blogpost] [Better together - AWS SAM and Hashicorp Terraform](https://aws.amazon.com/blogs/compute/better-together-aws-sam-cli-and-hashicorp-terraform/), [video here](https://www.youtube.com/live/xUag7BSv6iE?feature=share)
* [Blogpost] [SAM Accelerate on Nested Stacks](https://s12d.com/wt1ajjwB)
* [Videos] [AWS SAM on ServerlessLand](https://serverlessland.com/video?services=AWS+SAM)
* [re:Invent Content] Search through [all content here](https://awsstash.com/)

* * *

### Disclaimer

The AWS SAM CLI team values feedback and guidance from its community of users, although final decisions on inclusion into the project will be made by AWS. We determine the high-level direction for our open roadmap based on customer feedback and popularity (👍🏽 and comments), security and operational impacts, and business value. Where features don’t meet our goals and longer-term strategy, we will communicate that clearly and openly as quickly as possible with an explanation of why the decision was made.

* * *

### FAQs

Q: Why did you build an open roadmap?

A: Your feedback and suggestions would help in ensuring that we are working on the most important and impactful issues. And if you are making decisions and plans based on what we are developing, this will provide insights on what is coming down the road for SAM CLI.

Q: Why are there no dates on your roadmap?

A: Because security and operational stability trumps new features, we can't provide specific target dates for features. The roadmap is subject to change at any time, and roadmap issues in this repository do not guarantee a feature will be launched as proposed.

Q: Is everything on the roadmap?

A: We will publish high-level direction that is within the scope of SAM CLI. Minor features and performance improvement tasks are not on the roadmap currently, but we are constantly trying to improve the roadmap so please leave your suggestions [here](https://github.com/aws/aws-sam-cli/issues/3267).

Q: How can I provide feedback or ask for more information?

A: When in doubt, please create an issue! Issues will be reviewed and/or forwarded appropriately. A great time to provide feedback is when the project is in Exploration, RFC stage, or when the feature is in beta release. As always, we listen to your feedback and adapt our plans if needed.

Q: Can I 👍🏽 existing issues?

A: We strongly encourage you to do so, as it helps us understand which issues will have the widest impact. You can navigate to the issue details page and add a reaction (👍🏽). 

Q: How can I request a feature be added to the roadmap?

A: We encourage you to open an issue, even if you’ve requested it before via other channels. Issues submitted will be reviewed by the roadmap maintainers. If you find an issue already created for the feature, please upvote it (👍🏽) and leave comments specific to your use case. If you want to create a new issue, here is a [template](https://github.com/aws/aws-sam-cli/issues/new?assignees=&labels=&template=Feature_request.md&title=) to get started. 

