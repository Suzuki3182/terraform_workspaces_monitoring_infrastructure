# WorkSpaces Monitoring Infrastructure

This Terraform configuration creates a complete monitoring solution for Amazon WorkSpaces that detects inactive WorkSpaces and sends automated alerts.

## Architecture

The solution includes:

- **Lambda Function**: Python-based function that queries CloudWatch metrics for WorkSpaces activity
- **EventBridge Rule**: Scheduled trigger for the Lambda function (default: daily)
- **SNS Topic**: Alert distribution with email notifications
- **IAM Roles**: Secure permissions following least privilege principle
- **CloudWatch Alarms**: Monitoring for Lambda function health
- **KMS Encryption**: Secure SNS topic encryption

## Features

- ✅ Configurable inactive period threshold (default: 30 days)
- ✅ Automated daily monitoring (configurable schedule)
- ✅ Email alerts with detailed WorkSpace information
- ✅ Error handling and notification
- ✅ CloudWatch logging for troubleshooting
- ✅ Cost optimization recommendations in alerts
- ✅ Secure encryption for SNS topics
- ✅ Lambda function monitoring with alarms

## Prerequisites

- AWS CLI configured with appropriate permissions
- Terraform >= 1.0
- AWS account with WorkSpaces deployed

## Required AWS Permissions

The deploying user/role needs permissions for:
- Lambda (create, update, delete functions)
- IAM (create, update, delete roles and policies)
- SNS (create, update, delete topics and subscriptions)
- CloudWatch (create, update, delete alarms and log groups)
- EventBridge (create, update, delete rules and targets)
- KMS (create, update, delete keys and aliases)

## Deployment

1. **Clone and navigate to the directory**:
   ```bash
   git clone <repository>
   cd workspaces-monitoring
   ```

2. **Copy and configure variables**:
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   ```
   
   Edit `terraform.tfvars` with your values:
   ```hcl
   alert_email = "your-email@example.com"
   inactive_days_threshold = 30
   environment = "prod"
   ```

3. **Initialize and deploy**:
   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

4. **Confirm email subscription**:
   - Check your email for SNS subscription confirmation
   - Click the confirmation link

## Configuration Options

### Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `alert_email` | Email for receiving alerts | - | Yes |
| `inactive_days_threshold` | Days to consider WorkSpace inactive | 30 | No |
| `environment` | Environment name | "prod" | No |
| `lambda_function_name` | Lambda function name | "workspaces-monitor" | No |
| `schedule_expression` | EventBridge schedule | "rate(1 day)" | No |
| `lambda_timeout` | Lambda timeout (seconds) | 300 | No |
| `lambda_memory_size` | Lambda memory (MB) | 256 | No |

### Schedule Examples

```hcl
# Daily at 9 AM UTC
schedule_expression = "cron(0 9 * * ? *)"

# Twice daily
schedule_expression = "rate(12 hours)"

# Weekly on Mondays
schedule_expression = "cron(0 9 ? * MON *)"
```

## Monitoring and Troubleshooting

### CloudWatch Logs
- Log Group: `/aws/lambda/workspaces-monitor`
- Retention: 14 days
- Contains detailed execution logs

### CloudWatch Alarms
- **Lambda Errors**: Triggers on any function errors
- **Lambda Duration**: Triggers if execution time exceeds 4 minutes

### Manual Testing
```bash
# Invoke Lambda function manually
aws lambda invoke \
  --function-name workspaces-monitor \
  --payload '{}' \
  response.json
```

## Alert Format

Alerts include:
- WorkSpace ID and user information
- Current state and configuration details
- Inactive period duration
- Cost optimization recommendations
- Timestamp of detection

Example alert:
```
WorkSpaces Monitoring Alert - PROD Environment

Found 2 WorkSpace(s) inactive for more than 30 days:

WorkSpace ID: ws-1234567890abcdef0
  User: john.doe
  State: STOPPED
  Computer Name: DESKTOP-ABC123
  Bundle ID: wsb-1234567890abcdef0
  Directory ID: d-1234567890

Recommendation: Review these WorkSpaces for potential cost optimization.
Consider terminating unused WorkSpaces or converting them to AutoStop mode.
```

## Cost Optimization

This solution helps identify:
- Unused WorkSpaces consuming resources
- Opportunities to switch to AutoStop billing
- WorkSpaces that can be terminated
- Users who may need training on WorkSpaces usage

## Security Features

- **IAM Roles**: No hardcoded credentials
- **Least Privilege**: Minimal required permissions
- **KMS Encryption**: SNS topics encrypted at rest
- **VPC**: Lambda can be deployed in VPC if needed
- **CloudTrail**: All API calls are logged

## Customization

### Adding Custom Metrics
Modify the Lambda function to check additional metrics:
```python
# Add SessionLaunchTime metric
response = cloudwatch_client.get_metric_statistics(
    Namespace='AWS/WorkSpaces',
    MetricName='SessionLaunchTime',
    # ... other parameters
)
```

### Multiple Notification Channels
Add additional SNS subscriptions:
```hcl
resource "aws_sns_topic_subscription" "slack_alerts" {
  topic_arn = aws_sns_topic.workspaces_alerts.arn
  protocol  = "https"
  endpoint  = "https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK"
}
```

## Cleanup

To remove all resources:
```bash
terraform destroy
```

## Support

For issues or questions:
1. Check CloudWatch logs for Lambda execution details
2. Verify IAM permissions
3. Confirm WorkSpaces are generating CloudWatch metrics
4. Test SNS topic manually

## License

This project is licensed under the MIT License - see the LICENSE file for details.
# terraform_workspaces_monitoring_infrastructure
