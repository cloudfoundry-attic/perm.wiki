# Reading Metrics

## Success and Correctness
We have a monitor that repeatedly runs 6 requests to our Perm server on Prod. They are:
1. CreateRole
1. AssignRole
1. HasPermission (for positive cases)
1. HasPermission (for negative cases)
1. UnassignRole
1. DeleteRole.

We measure that each request is successfully submitted and receives a successful response.
For a response to be considered successful, it must:
1. Have a successful status code.
1. Cannot be above the Max Latency KPI of 100ms. (KPI = Key Performance Indicator)

For HasPermission, we also measure that the response received is correct, i.e. the right value is included in the successful response.

## Measurements and KPI's

KPI = Key Performance Indicator

SLI = Service Level Indicator

SLO = Service Level Objective

Our dashboard measures the following:

| Name | Description |
|:-:|:-:|
| **Correctness KPI**  |  The percentage of requests that went through successfully and returned an expected response. |
|  **Availability SLI**  |  The percentage of successful requests at the 99.9th percentile. Failures can include high latencies and errors. |
| **Latency KPI**  | Different quantiles of all successful request latencies, measured in milliseconds. i.e. the 90th percentile is the longest latency top 10% were dropped. We measure the 50th, 90th, 95th, 99th, 99.9th, and max quantiles.   |
| **Failures KPI** | The number of requests that failed. |

**Our SLO is “three and a half nines” (99.95%)**. If our availability SLI drops below 99.95, then it will be colored red. Our goal as perm is for the availability SLI to be green (at or above 99.95%) for the past hour, day, and week. For more information regarding SLI’s and SLO’s, visit [this link](
https://landing.google.com/sre/book/chapters/service-level-objectives.html).

The dashboard graph is a composition of all the latency KPI’s over the course of a week. We display all the quantiles in the span of a week. The graph also shows us at what points did any of these quantiles exceed our Max Latency KPI of 100ms. If the 99.9th exceeds 100ms, the Availability SLI will drop.

To check for more information regarding individual requests or other things we log from perm, try the _explore_ tab on datadog.
