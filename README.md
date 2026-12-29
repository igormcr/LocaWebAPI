# LocaWebAPI

Email automation API on top of Locaweb's email service: sending and campaign tracking.

## Overview

- **Framework:** ASP.NET Web API 2 on .NET Framework (`LocaWebAPI.sln`)
- **Controller:** `LocaWebController` — integration with Locaweb's email service
- Built as part of the integration work for educational clients

## Getting started

1. Clone the repository and open `LocaWebAPI.sln` in Visual Studio (or build with MSBuild).
2. Restore NuGet packages.
3. Configure the Locaweb account and SMTP/API settings in `Web.config` (keep credentials out of source control).
4. Run the project in IIS Express.

```bash
git clone https://github.com/igormcr/LocaWebAPI.git
```
