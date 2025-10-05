# 📧 Rent Reminder Guide

## **Quick Setup for Rent Reminders**

### **Method 1: Using Frontend Interface** ⭐ (Recommended)

1. **Open your frontend application**
   - Visit: http://localhost:5173
   - Login to your dashboard

2. **Navigate to Email Test Panel**
   - Click "Email Test" in the sidebar (bottom left)
   - Or go directly to: http://localhost:5173/notifications/test

3. **Send Rent Reminder**
   - Fill in the form:
     - **Tenant Email**: recipient@example.com
     - **Tenant Name**: John Doe
     - **Due Date**: 2024-10-22 (YYYY-MM-DD format)
     - **Amount**: 12000
   - Click "Send Rent Reminder" button

### **Method 2: Using API Directly**

```bash
# Rent Reminder (5 days before due)
curl -X POST http://localhost:5000/api/notifications/send-rent-reminder \
  -H "Content-Type: application/json" \
  -d '{
    "tenantEmail": "tenant@example.com",
    "tenantName": "John Doe",
    "dueDate": "2024-10-22",
    "amount": "12000"
  }'

# Due Today Reminder
curl -X POST http://localhost:5000/api/notifications/send-rent-due-today \
  -H "Content-Type: application/json" \
  -d '{
    "tenantEmail": "tenant@example.com",
    "tenantName": "John Doe", 
    "dueDate": "2024-10-22",
    "amount": "12000"
  }'

# Overdue Alert
curl -X POST http://localhost:5000/api/notifications/send-rent-overdue \
  -H "Content-Type: application/json" \
  -d '{
    "tenantEmail": "tenant@example.com",
    "agentEmail": "agent@example.com",
    "tenantName": "John Doe",
    "propertyName": "Sunrise Apartments A-302",
    "daysOverdue": 3,
    "amount": "12000"
  }'
```

### **Method 3: Test Script** (Technical Testing)

```bash
# Navigate to backend directory
cd "rent-management-backend"

# Run test script
node test-notifications.js
```

## **Automated Rent Reminders**

Your system has **automatic scheduling** that sends reminders:

### **Reminder Schedule:**
- **5 days before due date** → Pre-reminder
- **3 days before due date** → Final reminder  
- **On due date** → Due today notification
- **1-3 days after due date** → Overdue alerts (to tenant + agents)

### **Current Settings:**
- **Rent Due Day**: 22nd of each month
- **Auto-run**: Enabled on server start
- **Development routes**: Enabled for testing

### **Manual Trigger:**
```bash
# Trigger automatic notification cycle
curl -X POST http://localhost:5000/api/dev/run-notifications

# Preview what emails would be sent (dry run)
curl http://localhost:5000/api/dev/notify-dry-run
```

## **Email Templates Available**

1. **Rent Reminder Template**
   ```
   Subject: Rent Payment Reminder
   Content: Professional reminder with amount and due date
   ```

2. **Due Day Template**
   ```
   Subject: Rent Due Today
   Content: Urgent same-day payment reminder
   ```

3. **Overdue Alert Template**
   ```
   Subject: Overdue Rent Alert - [Property Name]
   Content: Late payment notification with days overdue
   ```

4. **Agreement Expiry Template**
   ```
   Subject: Agreement Expiry Notice - [Property Name]
   Content: Lease expiration warning
   ```

## **Troubleshooting**

### **If emails aren't received:**
1. ✅ Check spam/junk folder
2. ✅ Verify email address is correct
3. ✅ Check Gmail delivery (can take 1-5 minutes)
4. ✅ Ensure EMAIL_USER and EMAIL_PASS are set in .env

### **Testing Email Configuration:**
```bash
# Test basic email connection
node test-email.js
```

### **Check Server Status:**
- Backend should be running on: http://localhost:5000
- Frontend should be running on: http://localhost:5173
- Check terminal for error messages

## **For Manager Explanation:**

**What We Have:**
- ✅ Complete automated rent reminder system
- ✅ Professional email templates
- ✅ Multiple testing methods
- ✅ Automatic scheduling based on due dates

**How It Works:**
1. System automatically checks for upcoming/overdue rent payments
2. Sends appropriate reminders based on configured schedule
3. Tenants receive professional, branded email notifications
4. Agents get notified for overdue payments

**Business Benefits:**
- Reduces manual follow-up work
- Improves payment compliance
- Professional tenant communication
- Prevents revenue loss from forgotten payments

**Ready for Production:**
- Zero additional development needed
- All infrastructure in place
- Can be enabled immediately