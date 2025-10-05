# Rent Management System - Notification System

## Overview

The Rent Management System features a comprehensive notification system that automatically sends timely reminders and alerts to tenants, owners, and agents. The system supports multiple communication channels with WhatsApp as the primary method and email as a fallback option.

## System Architecture

### Core Components

1. **Notification Service** (`utils/notificationService.js`)
   - Central service handling all notification logic
   - Implements WhatsApp-first with email fallback strategy
   - Manages template selection and message delivery

2. **Message Templates** (`utils/emailTemplates.js` & `utils/whatsappTemplates.js`)
   - Predefined templates for different notification types
   - Separate templates for email and WhatsApp/SMS
   - India-focused formatting and language

3. **Scheduler** (`jobs/notificationScheduler.js`)
   - Automated daily execution of notification checks
   - Runs at 09:00 server time
   - Triggers various notification types based on dates

4. **Controllers** (`controllers/notificationController.js`)
   - API endpoints for manual notification triggering
   - Handles request validation and response formatting

5. **Routes** (`routes/notificationRoutes.js`)
   - Exposes notification endpoints via REST API
   - Provides access to analytics and testing features

## Notification Types

### 1. Rent Payment Notifications

#### Pre-Due Reminders
- **5 days before due date**: Gentle reminder about upcoming payment
- **3 days before due date**: Final reminder before due date

#### Due Date Notifications
- **On due date**: Payment is due today notification

#### Overdue Notifications
- **1-3 days after due date**: Overdue payment alerts sent to tenant and agents

### 2. Agreement Expiry Notifications

#### Regular Agreements
- **15 days before expiry**: Early notice of agreement expiration
- **7 days before expiry**: Reminder to prepare for renewal or move-out
- **5 days before expiry**: Additional reminder (recently added)
- **3 days before expiry**: Final reminder before expiry (recently added)
- **On expiry day**: Immediate action required notification

#### Lease Agreements
- **90 days before expiry**: Lease renewal reminder
- **60 days before expiry**: Follow-up renewal reminder
- **30 days before expiry**: Final renewal reminder
- **15 days before expiry**: Expiry notice
- **7 days before expiry**: Urgent expiry notice
- **5 days before expiry**: Additional reminder (recently added)
- **3 days before expiry**: Final reminder before expiry (recently added)
- **On expiry day**: Immediate action required notification

### 3. Document Reminders
- **Lease document reminders**: Notifications for pending lease documentation

## Communication Channels

### Primary Channel: WhatsApp
- Uses WhatsApp Business Cloud API
- Instant delivery with high read rates
- Supports rich formatting with emojis
- Automatic phone number formatting for Indian numbers (+91 prefix)

### Fallback Channel: Email
- Used when WhatsApp delivery fails
- Configurable delay before fallback (default: 30 seconds)
- Professional HTML email templates
- Gmail integration with App Password support

## Configuration

### Environment Variables

```env
# Notification Preferences
PREFERRED_NOTIFICATION_METHOD=whatsapp  # 'whatsapp' or 'email'
ENABLE_EMAIL_FALLBACK=true              # Enable email fallback
FALLBACK_DELAY_SECONDS=30               # Delay before email fallback

# Rent Due Date
RENT_DUE_DAY=22                         # Day of month when rent is due

# Development Settings
NOTIFY_RUN_ON_START=true                # Run notifications on server start
NOTIFY_ALLOW_AFTER_14=true              # Allow notifications after 14th of month
ENABLE_DEV_ROUTES=true                  # Enable development/testing endpoints
```

## API Endpoints

### Manual Notification Triggers
```
POST /api/notifications/send-rent-reminder          # Rent payment reminder
POST /api/notifications/send-rent-due-today         # Due today notification
POST /api/notifications/send-rent-overdue           # Overdue payment alert
POST /api/notifications/send-agreement-expiry       # Agreement expiry notice
POST /api/notifications/send-lease-renewal-reminder # Lease renewal reminder
POST /api/notifications/send-lease-expiry-notice    # Lease expiry notice
POST /api/notifications/send-lease-document-reminder # Document reminder
```

### WhatsApp Configuration & Testing
```
GET  /api/notifications/whatsapp/test-config        # Test WhatsApp configuration
GET  /api/notifications/whatsapp/webhook            # WhatsApp webhook verification
POST /api/notifications/whatsapp/webhook            # Receive WhatsApp delivery updates
```

### Analytics & Monitoring
```
GET /api/notifications/delivery-stats               # Message delivery statistics
GET /api/notifications/recent-status                # Recent delivery status
GET /api/notifications/message-history              # Message history log
POST /api/notifications/retry-failed                # Retry failed messages
```

### Development Endpoints
```
POST /api/dev/run-notifications                     # Manually trigger notification cycle
GET  /api/dev/notify-dry-run                        # Preview notifications without sending
```

## Templates

### Email Templates
- Professional HTML formatting
- Property-specific information
- Consistent branding and footer
- Subject lines optimized for deliverability

### WhatsApp/SMS Templates
- Concise messaging within platform limits
- India-friendly formatting with ₹ symbol
- Visual indicators with emojis
- Clear calls to action

## Testing

### Automated Testing
- Scheduler runs daily at 09:00 server time
- Checks all properties for upcoming events
- Sends appropriate notifications based on timing

### Manual Testing
1. Ensure `ENABLE_DEV_ROUTES=true` in environment
2. Use development endpoints to trigger notifications
3. Check delivery status via analytics dashboard

### Dry Run Testing
- Use `/api/dev/notify-dry-run` to preview notifications
- See what would be sent without actually sending
- Useful for verifying configuration

## Monitoring & Analytics

### Delivery Tracking
- Real-time status updates for all messages
- Success/failure rates for each channel
- Detailed error reporting
- Complete audit trail of all notifications

### Message History
- Database logging of all sent messages
- Recipient information and timestamps
- Delivery status and error details
- Retry attempts tracking

## Best Practices

### Message Timing
- Business hours preferred (9 AM - 8 PM)
- Avoid weekends for non-urgent notifications
- Emergency alerts can be sent anytime

### Phone Number Handling
- Always include country code (+91 for India)
- Validate numbers before sending
- Store in international format

### Error Handling
- Monitor failure rates via analytics
- Set up automatic retries for failed messages
- Escalate to email when WhatsApp fails consistently

## Recent Improvements

### Agreement Notification Enhancement
- Added 5-day and 3-day notifications for agreement expiry
- Applies to both regular agreements and lease agreements
- Maintains all existing notification schedules
- Provides better tenant preparation time

## Troubleshooting

### Common Issues
1. **Notifications not sending**: Check scheduler configuration and environment variables
2. **WhatsApp delivery failures**: Verify WhatsApp Business API credentials
3. **Email fallback not working**: Confirm Gmail App Password setup
4. **Missing recipients**: Ensure email and phone numbers are properly set in property records

### Logs & Debugging
- Check server console for error messages
- Review message history in database
- Use development endpoints for testing
- Monitor delivery statistics dashboard

## Future Enhancements

1. Property-agent relationship for targeted notifications
2. Customizable notification schedules
3. Multi-language support for templates
4. Advanced analytics and reporting
5. Integration with additional messaging platforms