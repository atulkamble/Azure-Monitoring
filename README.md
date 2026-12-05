# Azure Monitoring & Observability Lab

**Lab goal:** Monitor a Linux VM and a Flask app. Generate a Syslog event and an HTTP 500, find both in Log Analytics, configure a CPU alert, and build a dashboard.

**Prerequisites:** An Azure subscription, a resource group named `rg-monitor-lab`, an Ubuntu VM named `vm-monitor-lab` in that group, and Python 3. The Flask app can run on your laptop.

## 1. Theory points to remember

| Topic | What to remember |
|---|---|
| Azure Monitor | The umbrella service for collecting, analyzing, visualizing, and alerting on telemetry. |
| Metrics | Numeric measurements over time. Use Metrics Explorer for trends such as average VM CPU. |
| Logs | Records you can filter, aggregate, and correlate using Kusto Query Language (KQL). |
| Log Analytics workspace | Stores the log data for this lab. Open **Logs** on the workspace to run the KQL examples below. |
| Azure Monitor Agent (AMA) | Collects guest OS data from the VM. Azure provides host metrics such as `Percentage CPU` by default. |
| Data Collection Rule (DCR) | Defines what to collect and where to send it. A DCR association links the rule to a VM. |
| Alerts and action groups | The alert rule evaluates a condition. The action group sends notifications or runs configured actions. |
| Application Insights | Collects application telemetry such as requests, failures, exceptions, and dependencies. |
| Dashboard and workbook | A dashboard gives you a quick overview of key charts. A workbook supports interactive investigation across metrics and logs. |

## 2. View VM metrics and collect Linux logs

1. Open **Virtual machines → vm-monitor-lab → Metrics**.
2. Select **Percentage CPU**, set aggregation to **Avg**, and choose **Last 30 minutes**. This host metric is available without installing an agent. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-machines/monitor-vm?utm_source=chatgpt.com)
3. Search for **Log Analytics workspaces → Create**. Create `law-monitor-lab` in `rg-monitor-lab`.
4. Open **Monitor → Data Collection Rules → Create**. Name it `dcr-linux-syslog`, select **Linux** as the platform, and use the workspace’s region.
5. Under **Resources**, add `vm-monitor-lab`. Under **Collect and deliver**, add **Linux Syslog**. Set the minimum level for the `user` facility to **Warning**, then select `law-monitor-lab` as the Log Analytics destination. Review and create. The portal installs AMA and associates the rule when you add the VM through this flow. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-enable?tabs=portal\&utm_source=chatgpt.com)

On the VM, confirm that `rsyslog` is active. If the service is missing on your Ubuntu image, install it and enable it before generating the test event.

```bash
systemctl is-active rsyslog

# Run these two commands if rsyslog is missing or inactive.
sudo apt-get install -y rsyslog
sudo systemctl enable --now rsyslog

logger -p user.warning -t azure-monitor-lab "AZMON-LAB test warning"
```

Open **law-monitor-lab → Logs** and run these queries separately. Allow a few minutes for the first records to arrive. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection?utm_source=chatgpt.com)

**Check whether the agent is reporting**

```kusto
Heartbeat
| where TimeGenerated > ago(30m)
| summarize LastSeen = max(TimeGenerated) by Computer, _ResourceId
| order by LastSeen desc
```

**Find the test warning**

```kusto
Syslog
| where TimeGenerated > ago(30m)
| where SyslogMessage contains "AZMON-LAB test warning"
| project TimeGenerated, Computer, Facility, SeverityLevel, SyslogMessage
| order by TimeGenerated desc
```

## 3. Create and test a CPU alert

1. Open **Monitor → Alerts → Action groups → Create**. Name the group `ag-monitor-email` and add your email under **Notifications**.
2. Save it, open the action group, and select **Test**. Confirm that the test email arrives. This verifies notification delivery. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups?utm_source=chatgpt.com)
3. Open **Monitor → Alerts → Create → Alert rule**. Select `vm-monitor-lab` as the scope.
4. Select **Percentage CPU** as the signal. Set a **Static** threshold of **Greater than 70**, aggregation **Average**, lookback **5 minutes**, and evaluation frequency **1 minute**.
5. Attach `ag-monitor-email`, name the rule `alert-vm-high-cpu`, and create it. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-metric-alert-rule?utm_source=chatgpt.com)

Run this on the **lab VM** to load every vCPU for up to eight minutes. Press **Ctrl+C** in the foreground shell to stop the test early.

```bash
pids=()

for ((i = 0; i < $(nproc); i++)); do
  timeout 8m yes > /dev/null &
  pids+=("$!")
done

trap 'kill "${pids[@]}" 2>/dev/null' INT TERM
wait
trap - INT TERM
```

Check **Monitor → Alerts** for the fired alert and verify the email. If the rule stays quiet, compare the VM’s **five-minute average CPU** with the threshold in Metrics Explorer.

## 4. Monitor a Flask app with Application Insights

1. Search for **Application Insights → Create**. Name it `appi-monitor-lab` and select `law-monitor-lab` as the workspace.
2. Copy the **Connection String** from the Application Insights **Overview** page.
3. Set up the project in Bash or zsh.

```bash
mkdir azure-monitor-lab
cd azure-monitor-lab

python3 -m venv .venv
source .venv/bin/activate

python -m pip install flask azure-monitor-opentelemetry

export APPLICATIONINSIGHTS_CONNECTION_STRING='<paste-connection-string>'
export OTEL_SERVICE_NAME='flask-monitor-lab'
```

Create **`app.py`**. Configure OpenTelemetry before importing Flask so auto-instrumentation can capture incoming requests. [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-monitor/app-insights/telemetry/opentelemetry-troubleshooting-python?utm_source=chatgpt.com)

```python
import time

from azure.monitor.opentelemetry import configure_azure_monitor

configure_azure_monitor()

from flask import Flask

app = Flask(__name__)


@app.get("/")
def home():
    return {"status": "ok"}


@app.get("/slow")
def slow():
    time.sleep(1)
    return {"status": "ok", "delay_seconds": 1}


@app.get("/fail")
def fail():
    raise RuntimeError("AZMON-LAB intentional failure")
```

Start the app with `python -m flask --app app run`. In a second terminal, generate one successful request, one slow request, and one intentional HTTP 500.

```bash
curl -i http://127.0.0.1:5000/
curl -i http://127.0.0.1:5000/slow
curl -i http://127.0.0.1:5000/fail
```

Open **law-monitor-lab → Logs** after telemetry arrives.

**Compare endpoint latency and failures**

```kusto
AppRequests
| where TimeGenerated > ago(30m)
| where AppRoleName == "flask-monitor-lab"
| summarize Requests = sum(ItemCount),
            Failures = sumif(ItemCount, Success == false),
            AvgDurationMs = round(avg(DurationMs), 1)
    by Name, ResultCode
| order by Failures desc, AvgDurationMs desc
```

**Find the exception**

```kusto
AppExceptions
| where TimeGenerated > ago(30m)
| where AppRoleName == "flask-monitor-lab"
| project TimeGenerated, ExceptionType, OuterMessage, OperationId
| order by TimeGenerated desc
```

`OperationId` lets you correlate telemetry for the same operation across tables. For this lab, look up the exception’s `OperationId` in `AppRequests` to find the request that triggered it.

## 5. Create the dashboard

1. Search for **Dashboard hub → Create**, then name the dashboard `Azure Monitor Lab`.
2. Open the VM’s **Metrics** page and chart **Percentage CPU** with **Avg** aggregation. Use **Save to dashboard → Pin to dashboard** and select `Azure Monitor Lab`.
3. Open `appi-monitor-lab → Metrics` and pin **Server requests**, **Failed requests**, and **Server response time** as separate charts.
4. Generate more Flask traffic and check the dashboard’s time range. Verify that the CPU spike and app telemetry appear. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-portal/dashboard-hub?utm_source=chatgpt.com)

## 6. Troubleshooting checklist

| Symptom | What to check |
|---|---|
| VM CPU chart is empty | Confirm the VM is running and check the metric scope, namespace, and chart time range. |
| `Heartbeat` is empty | Verify that the AMA extension provisioned successfully, the VM is associated with the DCR, and you opened the correct workspace. Check agent connectivity if those are correct. |
| `Heartbeat` works but `Syslog` is empty | Run `systemctl status rsyslog`. Check that the DCR collects facility `user` at level `Warning`, then generate a fresh event. |
| Flask responds but `AppRequests` is empty | Check the connection string in the shell running Flask, outbound HTTPS connectivity, and the Application Insights workspace. Remove the `AppRoleName` filter briefly to check the actual role name. |
| HTTP 500 appears but the exception query is empty | Confirm `/fail` raises an exception, inspect the Flask terminal, and check `AppExceptions` in the same time window as the failed request. |
| Alert doesn’t fire | Check VM scope, signal, threshold, evaluation window, and whether the rule is enabled. |
| Alert fires but email doesn’t arrive | Confirm the correct action group is attached, rerun its email test, check junk mail, and review any alert processing rule that suppresses notifications. |

**Cleanup:** Stop Flask. If `rg-monitor-lab` contains only resources created for this lab, delete the resource group when finished.
