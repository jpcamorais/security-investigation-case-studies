# Phishing Report Triage Checklist

## 1. Record
- [ ] Convert the triage record to an incident
- [ ] Set category, subcategory and business service
- [ ] Assign to yourself

## 2. Headers
- [ ] Sending IP and its reputation
- [ ] SPF, DKIM and DMARC results
- [ ] Display name vs envelope sender vs reply-to
- [ ] Domain age or look-alike domain

## 3. Content
- [ ] Urgency or threat language
- [ ] Claimed sender vs actual sender
- [ ] Links and attachments (do not open; inspect safely)
- [ ] Does it match a known campaign?

## 4. Classify
- [ ] Malicious / phishing
- [ ] Spam
- [ ] Legitimate sender
- [ ] Internal phishing simulation

## 5. Act
- [ ] Block sender if malicious or repeated spam
- [ ] Escalate if the user clicked, entered credentials or opened an attachment
- [ ] Link duplicate reports as child incidents of one parent

## 6. Close
- [ ] Advise the user of the outcome
- [ ] Work note records what was checked and why the outcome was chosen