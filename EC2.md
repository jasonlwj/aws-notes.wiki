# Elastic Compute Cloud
EC2 essentially provides a resizable VM in the cloud. Allows scaling an instance's compute capacity depending on the workload or requirements.

## Availability
EC2 instances can be tied to one or more AZs in the same region, and are region-locked unless specified (incurs additional charges).

## Pricing Models
* **On Demand Instances**: Fixed hourly rate
  * Suitable for apps with unpredictable workloads that cannot be interrupted
* **Reserved Instances**: 1 or 3 year term contract
  * Suitable for apps with steady/predictable usage (e.g. web servers)
  * Upfront payments can further reduce the cost
    * **Convertible RIs** allow changing its attributes during operation
    * **Scheduled RIs** can be set to launch within specific time windows
* **Spot Instances**: Bid a price to pay for an instance
  * For apps with flexible start & end times, or apps that are only feasible at very low compute prices
  * These will get terminated (with warning) once the usage price goes above your bid price
* **Dedicated Hosts**: A physical dedicated server
  * Useful for using existing server-bound software licenses or regulations that don't allow multi-tenancy
