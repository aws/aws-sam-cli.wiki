The roadmap for the SAM CLI (Serverless Application Model Command Line Interface) reflects customer conversations and interactions on Github, Stack Overflow, and Twitter. This document outlines the high level direction we are working towards, and for each project there is a tracking issue where you can leave feedback. We update this doc on a monthly basis to reflect any changing priorities.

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
#### Cloud based development
SAM CLI will continuously sync your local changes with your AWS developer account, making sure the AWS resources defined in your application in the AWS cloud are up to date and ready for testing, and your deployed application code reflects what’s in your local IDE. As part of this development experience, we will also pull aggregated logs from AWS CloudWatch and add the ability to pull AWS X-Ray traces. We are also designing `environments` which is a construct tied to an AWS account and stack name, so you can define your developer environments with user friendly names and switch between them quickly. Click on the linked issues to learn more and leave your comments.

* 🛠️ [sam sync](https://github.com/aws/aws-sam-cli/issues/3264) - keep your development workspace in sync with the AWS cloud
* 🛠️ [sam logs](https://github.com/aws/aws-sam-cli/issues/3264) - pull aggregated logs from multiple AWS services 
* 🛠️ [sam trace](https://github.com/aws/aws-sam-cli/issues/3264) - pull x-ray traces for your application
* 🔍 [sam env](https://github.com/aws/aws-sam-cli/issues/3264) - create a dev environment to iterate quickly in as you develop your application


#### Support popular IaC tools
We are exploring ways to enable running `sam build`, `sam package` and `sam local` and in the near future, `sam sync --watch`, on your Terraform/CDK project. Click on the linked issues to learn more and leave your comments.

* 🛫 [CDK support](https://github.com/aws/aws-sam-cli/issues/3242)
* 👂🏽 [Terraform integration RFC](https://github.com/aws/aws-sam-cli/issues/3154)


#### Plugin interfaces
In addition to supporting the popular IaC frameworks, we are exploring adding a plugin interface to add the ability to run SAM CLI on your existing projects without having to change the infrastructure code, and use features like `sam sync --watch` to quickly iterate over the function code. You can build plugins to extend local testing functionality by adding emulators, and add custom code in SAM CLI workflows. Click on the linked issues to learn more and leave your comments.

* 🔍 [IaC plugins](https://github.com/aws/aws-sam-cli/issues/3265) - extend SAM CLI to be able to parse infrastructure code on other platforms
* 🔍 [Local emulator plugins](https://github.com/aws/aws-sam-cli/issues/3265) - build plugins that can be run with sam invoke local
* 🔍 [Workflow customization](https://github.com/aws/aws-sam-cli/issues/3265) - build plugins to add custom code in the SAM CLI workflow


#### Application testing and delivery
SAM Pipelines helps you create CI/CD (Continuous Integration/ Continuous Delivery) pipelines for serverless applications with Jenkins, GitLab, GitHub Actions, and AWS CodePipeline. It comes pre-packaged with a set of default pipeline templates for all supported systems that showcase AWS best practices for secure, multi-account and multi-region deployments.
We are identifying ways to make it easier for you to write integration tests to test your application’s integration with AWS managed services. If you have thoughts on this, we would like to hear them in the linked issue! 

* 🚀 [sam pipelines](https://aws.amazon.com/blogs/compute/introducing-aws-sam-pipelines-automatically-generate-deployment-pipelines-for-serverless-applications/) - creating cross-account and cross-region pipelines that follow AWS' best practices
* 🚀 [CI container images](https://aws.amazon.com/about-aws/whats-new/2021/06/new-tools-to-simplify-continuous-integration-systems/)
* 🚀 [setup-sam GitHub Actions](https://aws.amazon.com/about-aws/whats-new/2021/06/configure-github-actions-workflows-with-new-github-action-for-building-serverless-applications/)
* 🔍 Exploring ideas on how we can improve the [serverless integration test](https://github.com/aws/aws-sam-cli/issues/3266) experience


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

