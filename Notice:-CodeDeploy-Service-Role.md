# CodeDeploy Service Role

The SAM transform creates an unnecessary CodeDeployServiceRole created when template contains at least one enabled and one disabled DeploymentPreference, as reported in [issue 1496](https://github.com/aws/serverless-application-model/issues/1496). While most customers will be unaffected by this issue when it is resolved in the future, some customers may be directly referencing this extra service role in their applications. 

# Mitigation

If you see a warning in the SAM cli while deploying your application that references this page, please verify that your application doe not directly reference an extra CodeDeploy service role. You would have had to manually and directly referenced this service role, so if you have not done this in your application, you do not have to do anything.

If you have referenced this service role directly and you want to retain the service role after SAM and SAM cli have addressed this issue, all you have to do is enable the DeploymentPreference:

Before

<pre>preTrafficHook:
    Type: AWS::Serverless::Function
    Properties:
      Handler: hook.lambda_handler
      ...
      DeploymentPreference:
        Enabled: false
        ...
        Type: Linear10PercentEvery1Minute
</pre>

After

<pre>preTrafficHook:
    Type: AWS::Serverless::Function
    Properties:
      Handler: hook.lambda_handler
      ...
      DeploymentPreference:
        Enabled: true
        ...
        Type: Linear10PercentEvery1Minute
</pre>

## SAM cli mitigation plan

1. as of Aug 31 2020 SAM cli version 1.3.0 will produce a warning to developers when they deploy a potentially affected application, including a link to this page.
2. On or after Sept 30 2020, a new version of SAM cli and the SAM translator will be released that no longer creates this extra service role. The SAM cli will warn customers that the extra service role will be removed from their application, and any applications that directly reference this service role will raise an error.

### Related links

* [Issue: "Unnecessary CodeDeployServiceRole created when template contains at least one enabled and one disabled DeploymentPreference"](https://github.com/aws/serverless-application-model/issues/1496)