The roadmap for the SAM CLI (Serverless Application Model Command Line Interface) reflects customer conversations and interactions on Github, Stack Overflow, and Twitter. This document outlines the high level direction we are working towards, and for each project there is a tracking issue where you can leave feedback. We update this doc on a periodic basis to reflect any changing priorities.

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

#### Speed up development
SAM Accelerate (cloud based development) was [launched in Beta](https://aws.amazon.com/blogs/compute/accelerating-serverless-development-with-aws-sam-accelerate/?sc_icampaign=launch_sam-accelerate&sc_ichannel=ha&sc_icontent=awssm-9887_launch&sc_iplace=ribbon&trk=ha_awssm-9887_launch) in October 2021! The ability to quickly test your changes in the cloud shortens the development loop significantly, and this year we are adding more features to make it even more powerful. Have you tried it yet? Leave your feedback in [this issue](https://github.com/aws/aws-sam-cli/issues/3264). We want to hear from you about the challenges in testing Serverless applications. Please comment on [this issue](https://github.com/aws/aws-sam-cli/issues/3631) or reach out to our [product owner](https://twitter.com/praneetaprakash) to set up a call.


* 🛠️ Native support for NodeJS projects with ESBuild
* 🛠️ Enable [SAM Accelerate on CDK](https://github.com/aws/aws-sam-cli/issues/3264)
* 🛠️ Enable [SAM Accelerate on Nested Stacks](https://github.com/aws/aws-sam-cli/issues/3264)
* 🔍 Support for more resources in SAM sync (e.g. AppSync) [TODO link] https://github.com/aws/aws-sam-cli/issues/3264
* 🔍 Collaborative Environments - Accelerated development in a shared account 
* 👂🏽 Exploring ideas on [testing Serverless applications in the cloud](https://github.com/aws/aws-sam-cli/issues/3631)


#### Support popular IaC tools
SAM CLI is a tool that specializes in speeding up your serverless development, and our vision is to make it work with popular IaC tools. We launched CDK integration that lets you locally invoke your CDK Lambda functions and API Gateways, but that is just the beginning. 

* 🛠️ Enable [SAM Accelerate on CDK](https://github.com/aws/aws-sam-cli/issues/3264)
* 🔍 [Terraform integration](https://github.com/aws/aws-sam-cli/issues/3154)
* 🔍 Run SAM Transform locally
* 🔍 [Next steps for the SAM Transform](https://github.com/aws/serverless-application-model/issues/2319)
* 🚀 [SAM local on CDK applications](https://aws.amazon.com/about-aws/whats-new/2022/01/aws-serverless-application-model-sam-cli-aws-cloud-development-kit-cdk/)

#### Plugin interfaces
In addition to supporting the popular IaC frameworks, we are exploring adding a plugin interface to add the ability to run SAM CLI on your existing projects without having to change the infrastructure code, and use features like `sam sync --watch` to quickly iterate over the function code. You can build plugins to extend local testing functionality by adding emulators, and add custom code in SAM CLI workflows. Click on the linked issues to learn more and leave your comments.

* 🔍 [IaC plugins](https://github.com/aws/aws-sam-cli/issues/3265) - extend SAM CLI to be able to parse infrastructure code on other platforms
* 🔍 [Local emulator plugins](https://github.com/aws/aws-sam-cli/issues/3265) - build plugins that can be run with sam invoke local
* 🔍 [Workflow customization](https://github.com/aws/aws-sam-cli/issues/3265) - build plugins to add custom code in the SAM CLI workflow

#### CI/CD
In 2021, we launched [sam pipelines](https://aws.amazon.com/blogs/compute/introducing-aws-sam-pipelines-automatically-generate-deployment-pipelines-for-serverless-applications/) which helps you create cross-account and cross-region pipelines that follow AWS' best practices. To help build better integrations with CI/CD systems, we launched [CI container images](https://aws.amazon.com/about-aws/whats-new/2021/06/new-tools-to-simplify-continuous-integration-systems/) and [setup-sam GitHub Actions](https://aws.amazon.com/about-aws/whats-new/2021/06/configure-github-actions-workflows-with-new-github-action-for-building-serverless-applications/). 

* 👂🏽 [Feedback on SAM pipelines](https://github.com/aws/aws-sam-cli/issues/3633)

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

