# Reading metrics from the "perm-monitor" bosh job

## What is the perm-monitor?
The perm-monitor is a bosh job that deploys a go client and periodically makes the following requests to the perm service:
1. CreateRole 
1. AssignRole 
1. HasPermission (for positive cases)
1. HasPermission (for negative cases)
1. UnassignRole
1. DeleteRole

We have a perm-monitor that is deployed to PWS. The monitor generates traffic and the data is used to generate the dashboard below.

## Datadog dashboard generated from perm monitor data
![](https://github.com/cloudfoundry-incubator/perm/wiki/images/datadog_metrics.png)

Here is a [link to the datadog dashboard.](https://pivotalcloudopspws.datadoghq.com/screen/233756/perm-monitor)

| Dashboard Label | Description |
|:-:|:-:|
| Correctness KPI  |  The percentage of HasPermission requests that went through successfully and returned an expected response. Note that a response doesn't have to be within the Max Latency KPI to be considered correct. |
|  Availability SLI  |  The percentage of successful requests. A successful request has both a successful status code and a latency below the Max Latency KPI of 100ms. |
| Latency KPI  | Different quantiles of all successful request latencies, measured in milliseconds. |
| Failures KPI | The number of requests that were not successful or were marked incorrect. |

| Key Term | Description |
|:-:|:-:|
| KPI  |  Key Performance Indicator |
|  SLI  |  Service Level Indicator |
| SLO  | Service Level Objective |

| Graph Legend | Description |
|:-:|:-:|
| Red horizontal dotted line | This is the Max Latency KPI, where we expect our service to respond within 100 ms |
| Red vertical overlay | This red overlay represents deployment downtime, i.e. when our service is unavailable. |

We measure different percentiles to track the latency characteristics of our service. Percentiles let us track what percentage of latencies are below a certain latency value. For example, the 90th percentile is the highest latency if the top 10% were dropped in an ordered array of latencies.


To check for more information regarding individual requests or other things we log from perm, try the _explore_ tab on datadog.

## Perm SLO

**Our SLO is “three and a half nines” (99.95%)**. If our availability SLI drops below 99.95, then it will be colored red. Our goal as perm is for the availability SLI to be green (at or above 99.95%). We track this for the past hour, day, and week. For more information regarding SLI’s and SLO’s, visit [this link](
https://landing.google.com/sre/book/chapters/service-level-objectives.html).


