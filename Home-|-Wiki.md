
```markdown
**Naming Convention for SNS / SQS Queues:**

1. Avoid using 'topic' or 'queue' in the name as they are redundant (e.g., unicorn_invoice is preferable to unicorn_invoice_queue).
[Source](https://stackoverflow.com/questions/49535669/naming-conventions-for-sns-sqs)
```

```
**TOPIC:**
<environment>-<publishing_service>-<purpose>
Example: `stag6-dokumentor-report_updates`
```

```
**SQS:**
<environment>-<subscribing_service>-<purpose>
Example: `stag6-dokumentor-pubsub_subscriber`
```