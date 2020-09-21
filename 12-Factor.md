12 Factor Authentication

1.Backing service - no distinction between local sand remote service, should be able to attach and detract service at will.

The code for a twelve-factor app makes no distinction between local and third party services. To the app, both are attached resources, accessed via a URL or other locator/credentials stored in the config. A deploy of the twelve-factor app should be able to swap out a local MySQL database with one managed by a third party (such as Amazon RDS) without any changes to the app’s code. Likewise, a local SMTP server could be swapped with a third-party SMTP service (such as Postmark) without code changes. In both cases, only the resource handle in the config needs to change.

2.Build, deploy,run - have separate stages.

3.Config - should externalize config spring cloud config helps.

4.Codebase - have single code base.

5.Dependencies - isolate dependencies.

6.Disposability- process to start and be killed gracefully.

7.Dev prod parity - maintain similar state of Dev prod env.

8.Process - Execute the app as one or more stateless processes.

9.Port binding - expose service via port binding.

10.Process model scale out via process model.

11.Log consider logs as event streams.

12.Admin process should be able to run adhocly.