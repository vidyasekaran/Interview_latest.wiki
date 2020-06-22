12 Factor Authentication

Backing service - no distinction between local sand remote service, should be able to attach and detract service at will.
Build, deploy,run - have separate stages.
Config - should externalize config spring cloud config helps.
Codebase - have single code base.
Dependencies - isolate dependencies.
Disposability- process to start and be killed gracefully.
Dev prod parity - maintain similar state of Dev prod env.
Process - Execute the app as one or more stateless processes.
Port binding - expose service via port binding.
Process model scale out via process model.
Log consider logs as event streams.
Admin process should be able to run adhocly.