# CloudFront
CloudFront is Amazon's CDN service that uses **Edge Locations** around the world to distribute cached content to users. Requests for your content are automatically routed to the nearest Edge Location to ensure best possible performance. CloudFront is also used by S3 Transfer Acceleration to reduce latency for S3 uploads.

Objects on CloudFront are cached based on the TTL. You can manually **invalidate** (clear and refresh) cached objects for an extra charge.

Whenever there is new content on a CloudFront distribution, the first user request will have a longer response time as the content is not cached yet. Subsequent requests to the same content will be much quicker.

## Terminology
* **Edge Location**: The location where content is cached to be accessed by users. These are READ/WRITE.
* **CDN**: A collection of Edge Locations that can distribute content around the world.
* **Origin**: The origin of all files the CDN will distribute. E.g. 
  * an S3 bucket hosting some images, or hosting a static website
  * an EC2 instance running a website with dynamic content
  * an ELB pointing to several EC2 instances
  * a DNS endpoint using Route53
  * any origin server, even non-AWS
* **Distribution**: The name of the CDN.
  * **Web Distribution**: Used for delivering content over HTTP/HTTPS. Can be either an S3 bucket or a web server (EC2/non-AWS). Cannot serve multimedia content.
  * **RTMP Distrubtion**: Uses RTMP for media streaming and flash multimedia content. Probably what Netflix uses.

## Distribution Settings
* **Restrict User Access**: Require signed URLs or cookies to access cached content e.g. when distributing paid content.

