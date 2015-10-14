DevOps Hackathon FAQ
===

1. Azure 
---
### 1.1. How to start Azure using Azure Pass.

You can refer to [Azure Pass step-by-step guide](http://1drv.ms/1LIcy3E) to set up Azure Pass.

### 1.2. What is new portal?

Microsoft Azure has 2 portals. 1 is current portal. 2 is preview portal which is called new portal.

After login in this current portal [Azure Portal](https://azure.microsoft.com/), Click your e-mail address, then you can find Preview portal link. 

If you want to use [Resource Group](https://azure.microsoft.com/en-us/documentation/articles/resource-group-portal/), you need to use preview portal. 

2. Client 
---
### 2.1. How do I use git? 

### 2.2. How do I run PartsUnlimited on Visual Studio 2015?

You need to install Visual Studio 2015 Enterprise and Azure SDK 2.7.
You should use aspnet45 branch.  

### 2.3. How do I use xPlat SDK? 

You can refer this document (Sorry, Japanese only) [Azure CLIとChefを始めるためのSubscription関係まとめ](http://qiita.com/TsuyoshiUshio@github/items/27bc5e9d7e93214c01f0). This document explains about how to start Azure CLI include setting of your Subscription)

### 2.4. xPlat SDK throws error 

 It require to add organization account and need to tie it with subscription.

You can refer this document (Sorry, Japanese only) [Azure CLIとChefを始めるためのSubscription関係まとめ](http://qiita.com/TsuyoshiUshio@github/items/27bc5e9d7e93214c01f0). This document explains about how to start Azure CLI include setting of your Subscription)

### 2.5. Visual Studio requires LocalDB. What should I do?

You need to install Loacal DB. Click following link and click Download then Download LocalDB 64BIT\SqlLocalDB.msi

[Microsoft® SQL Server® 2014 Express](https://www.microsoft.com/en-US/download/details.aspx?id=42299)
[Microsoft® SQL Server® 2012 Express](https://www.microsoft.com/en-us/download/details.aspx?id=29062)

If you want to use AspNet45 branch and windows 10, you may need to download 2012 Express, also you may need to download ENU\x64\SqlLocalDB.MSI.

2.6. I can't get User Telemetry using Application Insight for PartsUnlimited.

First of all you need add Application Insight. Right click on PartsUnlimitedWebsite and add Application Insight.
Then Visual Studio will add an entry for Web.config and ApplicationInsights.config to your application. Then 
you can collect telemetry data and can see on your Azure New Portal.

3. Visual Studio Online 
---
### 3.1. I'd like to add sixth member, however it requires standard plan.

Log in Windows Azure then click Visual Studio Online, then you can create an account for Visual Studio Online.
If you follow this procedure, your account's subscription will be the same subscription as Windows Azure.
Which means, you can use Azure Pass as a usage of Visual Studio online. 

### 3.2. Build on Ubuntu doesn't work.

You can refer [HOL - Parts Unlimited MRP App Continuous Integration with Visual Studio Online Build](https://github.com/Microsoft/PartsUnlimitedMRP/blob/master/docs/HOL_Continuous-Integration-with-Visual-Studio-Online-Build/HOL_Continuous-Integration-with-Visual-Studio-Online-Build.md)

However, you can check these point to handle this problem.

* Have you created Ubuntu build server?
* Have you started vso agent on Ubuntu build server?
* VSO > Build Definitions > Edit > General > Default queue should be the ubuntu server's
* Control panel > Agent pools You can find agent pool and it is colored green with server information
* Agent Pool name is same as VSO > Build Definitions > Edit > General > Default queue
* VSO > Build Definitions > Edit > Variables you need set up these. refer  [HOL - Parts Unlimited MRP App Continuous Integration with Visual Studio Online Build](https://github.com/Microsoft/PartsUnlimitedMRP/blob/master/docs/HOL_Continuous-Integration-with-Visual-Studio-Online-Build/HOL_Continuous-Integration-with-Visual-Studio-Online-Build.md) 


4. Build Server
---
### 4.1. How do I invoke `node agent/vsoagent` command as a background process?

Unfortunately, you can't do it right now. However, they plan to create Ubuntu service agent. 
See [GitHub: Microsoft/vso-agent](https://github.com/Microsoft/vso-agent)

5. Production Server 
---