# Week 6 AWS Elastic Beanstalk Deployment Evidence

- **Student Name:** Nikhilesh Maharjan
- **Student ID:** 77576121
- **AWS Region:** `ap-southeast-2` (Sydney)
- **Elastic Beanstalk URL:** `http://wcfservicecalc-env.eba-vaui5uz5.ap-southeast-2.elasticbeanstalk.com/`
- **WSDL Endpoint Tested:** `http://wcfservicecalc-env.eba-vaui5uz5.ap-southeast-2.elasticbeanstalk.com/Service1.svc?wsdl`
- **Cleanup Confirmed (EB Environment Terminated):** Yes. The environment was terminated and the Elastic Beanstalk application was deleted after testing.

## Reflection & Observations

1. `wwwroot/default.html` gives the root path `/` a lightweight HTTP 200 response. The lab used a single instance, so there was no load balancer. A load-balanced environment could use `/` as its HTTP health check path without issuing a SOAP request.
2. Elastic Beanstalk reported health `Ok`. The deployed home page loaded and the WSDL listed all six operations. `ClientCalc` connected to the live AWS endpoint and returned `Add(9, 2) = 11`, `Subtract(9, 2) = 7`, `Multiply(9, 2) = 18`, `Divide(9, 2) = 4.5`, `Power(9, 2) = 81`, and `SquareRoot(9) = 3`.
3. The .NET 8 service uses CoreWCF to provide SOAP endpoints through ASP.NET Core. It can be published using the `dotnet` CLI and hosted on Amazon Linux. Legacy WCF server applications on .NET Framework 4.8 require Windows, and some legacy WCF features require changes when migrating to CoreWCF.
4. The ZIP was built from the contents of the publish directory so `Procfile` and `ServiceCalc.dll` were at the archive root. The `Procfile` used LF line endings and ZIP entry paths used forward slashes for Linux. The instance deployed the archive successfully on .NET 8 on Amazon Linux 2023.
5. Terminating the environment releases the lab's running infrastructure, including its EC2 instance, which helps prevent charges for unused resources.
