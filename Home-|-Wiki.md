Certainly! Here's your markdown beautified:

```markdown
**Naming Convention for SNS / SQS Queues:**

1. Avoid using 'topic' or 'queue' in the name as they are redundant (e.g., unicorn_invoice is preferable to unicorn_invoice_queue).
[Source](https://stackoverflow.com/questions/49535669/naming-conventions-for-sns-sqs)

---

**TOPIC:**
```
<environment>_<publishing_service>_<purpose>
```
Example: `stag6_dokumentor_report_updates`

**SQS:**
```
<environment>-<subscribing_service>-<purpose>
```
Example: `stag6-dokumentor`
```

```