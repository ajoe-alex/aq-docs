> [!WARNING]  
> 🚨 FOR INTERNAL USE ONLY  
> This document contains internal information intended strictly for authorized team members. Do not share externally.


# ACCELQ Agent Execution Checklist and Detection Guide

## URL Whitelisting Requirements

To enable uninterrupted connectivity, organizations must configure their
firewall settings to allow outbound requests from the ACCELQ Agent
machine to the relevant ACCELQ server. The following endpoint requires
whitelisting:

- `https://<your-accelq-url>/*` (PORT: 443)

To allow the agent to auto-update ChromeDriver, whitelist the following
URL patterns:

- `https://raw.githubusercontent.com/bonigarcia/webdrivermanager/*`
- `https://*.googleapis.com/*` or `https://storage.googleapis.com/*`
- `https://googlechromelabs.github.io/*`

To allow the agent to auto-update EdgeDriver, whitelist the following
URL pattern:

- `https://msedgedriver.azureedge.net/*`

To download the ACCELQ agent, whitelist the following URL pattern:

- `https://s3.amazonaws.com/accelq/*`

We highly recommend whitelisting the wildcard URL pattern below, which
will cover all the above endpoints and any future API additions:

- `https://<your-accelq-url>/*` (PORT: 443)

This checklist is intended for internal team usage to diagnose ACCELQ
Agent execution issues without losing the original technical context.

------------------------------------------------------------------------

## 1. Chrome and Edge Policies Affecting Execution

Reference:
[Chrome/Edge Policies Affecting Execution](https://support.accelq.com/hc/en-us/articles/360027240691-Hardware-and-software-config-requirements-for-ACCELQ-Agent#h_01JNHTWT6JM3CKSY2TAXDYHTDX)

On the machine where execution is failing (where the agent is
installed), navigate to `chrome://policy` or `edge://policy` and search
for the policy names described below.

### 1.1 UserDataDir

Policy: [UserDataDir](https://chromeenterprise.google/policies/?policy=UserDataDir)

Setting this policy can prevent test automation from accessing the
correct user data profile, leading to session inconsistencies and
browser invocation failures.

During test execution: - WebDriver creates a random browser profile
folder in %TEMP% with prefix `scoped_dir` - Firefox creates random
directories with prefix `rust_mozprofile` - These folders are
automatically deleted after execution

This policy must be removed for automated runs.\
Admins must also allow read and write access to the %TEMP% directory
because these random folders are critical for spawning fresh, isolated
browser instances (no cache, cookies, history, session storage, or local
storage).

**Detection:**
In job run logs, look for this error message pattern:
- `session not created: DevToolsActivePort file doesn't exist`

------------------------------------------------------------------------

### 1.2 DeveloperToolsAvailability

Policy: [DeveloperToolsAvailability](https://chromeenterprise.google/policies/?policy=DeveloperToolsAvailability)

Setting this policy to 1 enables access to Developer Tools and the
JavaScript console in all contexts, including enterprise-installed
extensions.

For automation, this policy must be set to 1. The IT team should either
remove the policy or configure it accordingly.

**Detection:**
In job run logs, look for these error message patterns:
- `unknown error: DevToolsActivePort file doesn't exist`
- `Chrome failed to start: exited normally`
- `session not created: DevToolsActivePort file doesn't exist`
- `The process started from chrome location is no longer running`

------------------------------------------------------------------------

### 1.3 RemoteDebuggingAllowed

Policy: [RemoteDebuggingAllowed](https://chromeenterprise.google/policies/?policy=RemoteDebuggingAllowed)

Disabling remote debugging blocks automation frameworks from interacting
with Chrome and Edge browsers.

This policy must be removed or set to Enabled.

**Detection:**
In job run logs, look for these error message patterns:
- `session not created: cannot connect to chrome at 127.0.0.1:<port>`
- `disconnected: not connected to DevTools`
- `failed to establish a connection to the DevTools endpoint`
- `unable to connect to renderer`
- `chrome not reachable`
- You may see sequences like `DevTools listening on ws://127.0.0.1:<port>` followed by `disconnected: received Inspector.detached event`
- `connection refused`
- `WebDriverException: unable to connect to DevTools`

------------------------------------------------------------------------

## 2. Browser Profile Popup During Scenario Run

During execution on Chrome or Edge, the run browser may open a popup
prompting the user to choose or sign in to a profile.\
This behavior is not supported for automation runs and must be avoided.

<img width="802" height="642" alt="image" src="https://github.com/user-attachments/assets/81606ee3-524a-45ac-9005-2306c5e33c38" />


------------------------------------------------------------------------

## 3. Agent Auto Update

Agent auto-update must be enabled at all times to ensure compatibility
with browser and WebDriver versions.

------------------------------------------------------------------------

## 4. Chrome and Edge Driver Not Updating

Possible Reasons:
- JDK version is lower than 11.
- WebDriver auto-update is disabled.
- Network restrictions on the agent machine are blocking driver downloads.

Recommended Actions:
1. Enable verbose logging in the agent.
2. Restart the agent.
3. Review the agent dashboard console logs for WebDriver download failure messages caused by network restrictions.

------------------------------------------------------------------------

## 5. WebDriver Executables Blocked by System Policies or Antivirus

WebDriver executables may be blocked due to system security policies or
antivirus software.

Validation Steps:
1. Navigate to `C:\Users\<username>\Agent\ACCELQAgent\AgentInstances\agent\web_drivers\windows`.
2. Manually double-click each WebDriver executable.
3. Verify whether the terminal launches with the corresponding driver version.
4. If any security popup indicates the executable is blocked, coordinate with system administrators to whitelist the executables.

------------------------------------------------------------------------

## 6. Browser Not Installed in Default Location

Browsers installed with user-level permissions may not be present in
default directories.\
ACCELQ test runs only check default browser installation paths.

Default Locations:

| Browser | Platform | Default Path |
| --- | --- | --- |
| Google Chrome | 64-bit Windows | `C:\Program Files\Google\Chrome\Application\chrome.exe` |
| Google Chrome | 32-bit Windows (x86 on 64-bit OS) | `C:\Program Files (x86)\Google\Chrome\Application\chrome.exe` |
| Microsoft Edge (Chromium) | 64-bit Windows | `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe` |
| Mozilla Firefox | 64-bit Windows | `C:\Program Files\Mozilla Firefox\firefox.exe` |
| Mozilla Firefox | 32-bit Windows (x86) | `C:\Program Files (x86)\Mozilla Firefox\firefox.exe` |

**Detection:**
In job run logs, look for these error message patterns:
- `unknown error: cannot find Chrome binary`
- `session not created: cannot find Chrome binary`
- `no chrome binary at <path>`
- `chrome not reachable`
- `Failed to locate Chrome binary`

------------------------------------------------------------------------

## 7. Browser Does Not Open Manually for Normal User

If Chrome, Edge, or Firefox does not open normally and requires "Run as
Administrator," automation will fail.

**Detection:**
In job run logs, look for this error message pattern:
- `session not created: DevToolsActivePort file doesn't exist`

------------------------------------------------------------------------

## 8. Agent Installed by One User and Started by Another User

If the agent is installed by one user and started by another user, it
can cause file and folder permission issues.

This also applies when ACCELQ Agent Dashboard is configured to start
from Task Scheduler, but the user configured in Task Scheduler to start
the agent in the background is not the same Windows user who installed
the agent.

### Permissions for ACCELQ Agent

The ACCELQ Agent software is a **user-level installation** and **must
not be started as an Administrator or as a SYSTEM user**.

The ACCELQ Agent software **must always be started by the local user who
installed it**. **Other users must not** log in to the machine with a
different Windows user ID and attempt to start the agent from the agent
installation folder.

The ACCELQ Agent **must not be installed on a shared drive**.

After successful installation, users can search for "ACCELQ Agent" in
Windows search.

**Important:** The ACCELQ Agent is a **single-user installation**. Only
the Windows user who installed the agent **can start or manage it**.
Neither the SYSTEM user nor any other Windows user is authorized to
operate the agent.

For instance, if the ACCELQ Agent was installed while logged in as the
Windows user John.Todd, the agent software will be associated with that
specific Windows user profile. Only John.Todd should start or manage the
agent process. Other users **must not attempt to start the ACCELQ
Agent** or manually launch `ACCELQAgentDashboard.exe` from the
installation directory. This ensures proper functionality and maintains
security protocols.

Key Requirements: - The agent is a user-level installation - It must be
installed, started, and managed by the same login user - It must not be
started by another local user, admin user, or system user

**Detection:**
In the agent dashboard, look for these repeated errors:
- Frequent "file not found" errors in agent dashboard
- Frequent "access denied" errors in agent dashboard
In job run logs, look for this error message pattern:
- `session not created: DevToolsActivePort file doesn't exist`

------------------------------------------------------------------------

## 9. Environment Variables Impacting Test Execution

User-configured environment variables can impact test execution and
typically cause compilation or runtime errors.

Focus on variables starting with: - `JAVA_` - `_JAVA_`

Recommended Action: - Remove these variables from User and System
Environment Variables - Close the Agent Dashboard - Restart the Agent
Dashboard after cleanup

**Detection:**
Look for these runtime symptoms:
- Compilation errors not related to test assets
- Runs continuously retriggering
- Runs becoming stale without valid execution progress

------------------------------------------------------------------------

## 10. Runs Retriggering, Browser Crash, or Stale Runs Mid Execution

Possible Reasons:
1. Any of the items mentioned in the above sections.
2. The agent does not meet the minimum hardware and software requirements, as explained in [Technical Requirements & Considerations](https://support.accelq.com/hc/en-us/articles/360027240691-Hardware-and-software-config-requirements-for-ACCELQ-Agent#h_01JVVQEXWS9KE5X8YGKTFEB5NM).

------------------------------------------------------------------------

## Summary

For stable and efficient ACCELQ execution, ensure the agent machine
meets all pre-requisites: correct system/software setup, required
permissions, and compatible browser policies. Agent installation and
runtime behavior should align with the official requirements:

> **Important**
> Always validate agent setup against:
> [Hardware and software config requirements for ACCELQ Agent](https://support.accelq.com/hc/en-us/articles/360027240691-Hardware-and-software-config-requirements-for-ACCELQ-Agent)
