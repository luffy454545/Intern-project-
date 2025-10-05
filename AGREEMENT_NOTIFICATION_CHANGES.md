# Agreement Notification Changes

## Problem
Tenants were not receiving agreement expiry notifications 3 or 5 days before the agreement expiration date. The system was only sending notifications at 15 days, 7 days, and on the expiry day.

## Solution
Updated the notification scheduler to include notifications at 5 days and 3 days before agreement expiry for both regular agreements and lease agreements.

## Changes Made

### 1. Updated Agreement Expiry Notifications
**File:** [rent-management-backend/jobs/notificationScheduler.js](file:///c:/Users/khans/OneDrive/Documents/Rent%20Management%20system%20-%20Copy/rent-management-backend/jobs/notificationScheduler.js)

**Before:**
```javascript
// 15 days before, 7 days before, or on expiry day: Owner + Tenant + Agent
if (![15, 7, 0].includes(daysToExpiry)) continue;
```

**After:**
```javascript
// 5 days before, 3 days before, 15 days before, 7 days before, or on expiry day: Owner + Tenant + Agent
if (![5, 3, 15, 7, 0].includes(daysToExpiry)) continue;
```

### 2. Updated Lease Agreement Expiry Notifications
**File:** [rent-management-backend/jobs/notificationScheduler.js](file:///c:/Users/khans/OneDrive/Documents/Rent%20Management%20system%20-%20Copy/rent-management-backend/jobs/notificationScheduler.js)

**Before:**
```javascript
// Send lease expiry notices at 15, 7 days before expiry and on expiry day
if ([15, 7, 0].includes(daysToExpiry)) {
```

**After:**
```javascript
// Send lease expiry notices at 5, 3, 15, 7 days before expiry and on expiry day
if ([5, 3, 15, 7, 0].includes(daysToExpiry)) {
```

## Notification Schedule Summary

### Agreement Expiry Notifications
- **5 days before expiry** ✅ (NEW)
- **3 days before expiry** ✅ (NEW)
- **15 days before expiry** ✅ (EXISTING)
- **7 days before expiry** ✅ (EXISTING)
- **On expiry day** ✅ (EXISTING)

### Lease Renewal Reminders
- **90 days before expiry** ✅ (EXISTING)
- **60 days before expiry** ✅ (EXISTING)
- **30 days before expiry** ✅ (EXISTING)

### Rent Payment Notifications
- **5 days before due date** ✅ (EXISTING)
- **3 days before due date** ✅ (EXISTING)
- **On due date** ✅ (EXISTING)
- **1-3 days after due date** ✅ (EXISTING)

## Testing the Changes

### Automated Testing
The notification scheduler runs automatically every day at 09:00 server time (as configured in the cron schedule).

### Manual Testing
If you want to manually trigger the notifications for testing purposes:

1. Make sure `ENABLE_DEV_ROUTES=true` is set in your [.env](file:///c:/Users/khans/OneDrive/Documents/Rent%20Management%20system%20-%20Copy/rent-management-backend/.env) file
2. Make sure you have properties with agreement end dates that match the notification schedule (e.g., agreements ending in 3 or 5 days)
3. Send a POST request to: `http://localhost:5000/api/dev/run-notifications`

### Dry Run Testing
To see what notifications would be sent without actually sending them:
1. Make sure `ENABLE_DEV_ROUTES=true` is set in your [.env](file:///c:/Users/khans/OneDrive/Documents/Rent%20Management%20system%20-%20Copy/rent-management-backend/.env) file
2. Send a GET request to: `http://localhost:5000/api/dev/notify-dry-run`

## Verification

We created a test script that verifies the notification schedule logic:

```
$ node test/scheduleTest.js

Testing agreement notification scheduling logic...

1. Agreement Expiry Notifications:
   Should send notifications at: 5, 3, 15, 7, and 0 days before expiry
   ❌ 90 days: SKIP
   ❌ 60 days: SKIP
   ❌ 30 days: SKIP
   ✅ 15 days: SEND
   ✅ 7 days: SEND
   ✅ 5 days: SEND
   ✅ 3 days: SEND
   ✅ 0 days: SEND
   ❌ 10 days: SKIP
   ❌ 1 days: SKIP
   ❌ -5 days: SKIP

2. Lease Agreement Expiry Notifications:
   Should send notifications at: 5, 3, 15, 7, and 0 days before expiry
   ❌ 90 days: SKIP
   ❌ 60 days: SKIP
   ❌ 30 days: SKIP
   ✅ 15 days: SEND
   ✅ 7 days: SEND
   ✅ 5 days: SEND
   ✅ 3 days: SEND
   ✅ 0 days: SEND
   ❌ 10 days: SKIP
   ❌ 1 days: SKIP
   ❌ -5 days: SKIP
```

## Impact
With these changes:
1. Tenants will now receive agreement expiry notifications 5 days before the agreement expires
2. Tenants will now receive agreement expiry notifications 3 days before the agreement expires
3. All existing notifications (15 days, 7 days, and on expiry day) remain unchanged
4. Both regular agreements and lease agreements will follow the same notification schedule
5. Owners and agents will also receive these new notifications as part of the existing distribution list