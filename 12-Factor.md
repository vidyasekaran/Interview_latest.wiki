12 Factor Authentication

1.Backing service - no distinction between local sand remote service, should be able to attach and detract service at will.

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