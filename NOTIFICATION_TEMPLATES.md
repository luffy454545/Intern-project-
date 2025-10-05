# 📧 Email & 📱 WhatsApp Notification Templates (India-Focused)

This document showcases the updated notification templates for the Rent Management System, designed specifically for the Indian market with local conventions and preferences.

## 📧 Email Templates

### 1. Rent Payment Reminder (Before Due Date)

**Subject:** Friendly Reminder: Rent of ₹{amount} due on {dueDate}

```
Dear {tenantName},

This is a kind reminder that your rent of ₹{amount} for {propertyName} is due on {dueDate}.

To avoid any late charges, please ensure your payment is made on or before the due date through UPI, bank transfer, or your usual method.

Thank you for your prompt payment.

Sincerely,
Property Management Team
```

### 2. Rent Due Today

**Subject:** Rent Payment Due Today – {propertyName}

```
Dear {tenantName},

Your rent of ₹{amount} for {propertyName} is due today ({dueDate}).

Kindly make the payment by end of the day to avoid late charges. If already paid, please ignore this message.

Thank you for your cooperation.

Sincerely,
Property Management Team
```

### 3. Overdue Rent Alert

**Subject:** URGENT: Rent Payment Overdue – {propertyName}

```
Dear {tenantName},

Our records show that your rent of ₹{amount} for {propertyName} is overdue by {daysOverdue} day(s).

We request you to make the payment immediately to avoid penalties. If you are facing any issue, please contact your property manager today.

This requires your urgent attention.

Sincerely,
Property Management Team
```

### 4. Agreement Expiry Notice

**Subject:** Rental Agreement Expiry – Action Required

```
Dear {recipientName},

This is to inform you that the rental agreement for {propertyName} is set to expire on {expiryDate} ({when}).

Please contact us to discuss renewal or handover arrangements at the earliest.

Best regards,
Property Management Team
```

### 5. Lease Renewal Reminder

**Subject:** Lease Renewal Reminder – {propertyName}

```
Dear {recipientName},

Your {leaseTermYears}-year lease agreement for {propertyName} is expiring on {expiryDate} ({when}).

If you plan to renew, please start the process early to avoid any gaps. If not, kindly provide notice as per the agreement.

We value you as our tenant and look forward to your response.

Best regards,
Property Management Team
```

### 6. Lease Expiry Notice

**Subject:** IMPORTANT: Lease Expiry – Immediate Action Needed

```
Dear {recipientName},

Your lease agreement for {propertyName} {daysToExpiry <= 0 ? 'has expired on' : 'will expire on'} {expiryDate}.

{daysToExpiry <= 0 ?
'Please contact us immediately for renewal or move-out formalities.' :
'Kindly finalize your lease renewal or handover plans before the expiry date.' }

Thank you for your urgent attention.

Best regards,
Property Management Team
```

### 7. Lease Document Reminder

**Subject:** Pending Lease Documentation – {propertyName}

```
Dear {recipientName},

This is a reminder about pending documentation for {propertyName}.

Required: {documentType}
Due Date: {dueDate}

Please submit the document at the earliest to keep your lease active.

For assistance, contact our office.

Best regards,
Property Management Team
```

## 📱 WhatsApp / SMS Templates (India-Friendly)

### 1. Rent Reminder

```
*Rent Reminder* 🏠

Hello {tenantName},

Your rent payment is due soon.

📅 Due Date: {dueDate}
💰 Amount: ₹{amount}

Kindly pay before the due date to avoid late fees.
For any help, contact us.

– Property Management Team
```

### 2. Rent Due Today

```
*URGENT: Rent Due Today* ⚠️

Hello {tenantName},

Your rent of ₹{amount} is due *TODAY* ({dueDate}).

Please complete your payment by tonight to avoid late charges.
If already paid, please ignore.

– Property Management Team
```

### 3. Overdue Rent Alert

```
*OVERDUE RENT ALERT* ❌

Hello {tenantName},

Your rent for {propertyName} is overdue.

⏳ Days Overdue: {daysOverdue}
💰 Amount Due: ₹{amount}

Please pay *immediately* to avoid penalties.
If facing issues, contact your manager today.

– Property Management Team
```

### 4. Agreement Expiry

```
*Agreement Expiry Notice* 📑

Hello {recipientName},

The rental agreement for {propertyName} {daysToExpiry === 0 ? 'expires TODAY' : `expires in ${daysToExpiry} day(s)`}.

📅 Expiry Date: {expiryDate}

{daysToExpiry === 0 ? '⚠️ Action Required Today: Please contact us for renewal or move-out arrangements.' : 'Kindly contact us soon to confirm renewal or provide notice.'}

– Property Management Team
```

### 5. Lease Renewal Reminder

```
*Lease Renewal Reminder* 🔔

Hello {recipientName},

Your lease for {propertyName} is expiring in {daysToExpiry} days.

📅 Expiry Date: {expiryDate}
📄 Lease Term: {leaseTermYears} year(s)

Please confirm renewal or move-out plans at the earliest. Early action avoids last-minute issues.

– Property Management Team
```

### 6. Lease Expiry Notice

```
*Lease Expiry Notice* ⚠️

Hello {recipientName},

Your {leaseTermYears}-year lease for {propertyName} {daysToExpiry === 0 ? 'EXPIRES TODAY' : `expires in ${daysToExpiry} day(s)`}.

📅 Expiry Date: {expiryDate}

{daysToExpiry === 0 ? 'Immediate action required – contact us today for renewal/move-out.' : 'Kindly finalize your plans immediately.'}

– Property Management Team
```

### 7. Lease Document Reminder

```
*Lease Document Reminder* 📝

Hello {recipientName},

Pending documentation for your lease at {propertyName}:

📄 Required: {documentType}
📅 Due Date: {dueDate}

Please submit soon to keep your lease active.

– Property Management Team
```