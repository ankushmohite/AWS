## CloudFront

CloudFront is a Content Delivery Network (CDN) service. It delivers content like images, CSS, JavaScript, and website files to users from the nearest Edge Location, which reduces latency and improves website performance.

### CloudFront Behaviour

CloudFront Behaviour defines how CloudFront handles different types of incoming requests and where to forward them.

**Example:**

| Path Pattern | Origin |
|---|---|
| `/images/*` | S3 Bucket |
| `/api/*` | Application Load Balancer |

**Explanation:**
- When a user requests `/images/logo.png`, CloudFront forwards the request to the S3 Bucket.
- When a user requests `/api/users`, CloudFront forwards the request to the Application Load Balancer.
