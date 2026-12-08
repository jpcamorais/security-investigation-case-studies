# Case Study: Phishing Report Triage at Scale on a Managed Service Desk

## Overview

On a managed service desk supporting a corporate client, users report suspicious emails through a report button, and each report lands in the ticketing system as a triage record. Over time I worked more than 800 of these reports through to closure.

The challenge was consistency. Most reported messages are spam, legitimate senders or internal phishing simulations, and a small number are genuine threats. Every report needs the same careful look, and the real threats must not get lost among the noise.

This case study describes the triage workflow I followed and what the volume taught me. It is a process write-up, not a single investigation.

## Scope and Role

- First-line triage and closure of user-reported emails
- Escalation or containment actions available to a service desk analyst, such as adding a sender to the email gateway's blocked list
- Communication back to the reporting user

Deeper incident response, such as SOC-led investigations, followed separate escalation paths and is out of scope here.

## Technologies Used

- IT service management platform (ticketing, triage records, parent/child incidents)
- Mimecast Email Security (sender block lists, message search)
- Microsoft Defender and Microsoft 365 message tools
- Email header analysis and DNS-based authentication results (SPF, DKIM, DMARC)
- Sender IP reputation and blacklist checks

## Workflow

1. **Convert the triage record to an incident.** Assign it, and fill in category, subcategory and business service so that reporting stays meaningful.
2. **Analyse the headers.** Check the sending IP, the SPF, DKIM and DMARC results, and whether the IP or domain appears on blacklists. Compare the display name, envelope sender and reply-to address.
3. **Analyse the message content.** Look at the language, the urgency, the claimed sender and the call to action, and compare these with the header findings.
4. **Classify the message.** Every ticket ended in one of a small set of outcomes:

| Outcome | Typical action |
|---|---|
| Malicious or phishing | Block the sender, advise the user, escalate if there is evidence of interaction |
| Spam | Block the sender where repeated, advise the user |
| Legitimate sender | Advise the user it is safe, no block |
| Internal phishing simulation | Confirm from the headers, no action required |

5. **Act.** Where warranted, add the sender to the blocked sender list in the email gateway.
6. **Advise the user.** Tell them what the message was and what to do next, so the reporter gets an answer.
7. **Link duplicates.** When many users reported the same message, the reports were linked as child incidents of one parent, so a campaign was worked once and recorded consistently.
8. **Close with a clear work note** stating what was analysed and why the outcome was chosen.

## Observations

- **Most reports are not threats.** A large share were spam, legitimate senders or simulations, so a fast, consistent classification routine matters more than deep analysis on every ticket.
- **Header analysis is the cheapest strong signal.** Authentication results and sender IP checks resolved most cases before content analysis was needed.
- **Campaigns appear as bursts.** Several users reporting the same message in a short window was the clearest sign of a wider campaign, and grouping the reports into a parent incident made that visible.
- **The reporter needs an answer.** Telling users whether their report was a threat, a simulation or safe encouraged them to keep reporting.

## Outcome

All reported messages were triaged and closed with a documented classification. Repeat senders were blocked at the gateway, and campaign-style reports were grouped rather than worked as isolated tickets.

## Possible Improvements

- Track reports by outcome type to spot repeat senders and trends
- Add a short, standard note template so every closure records the same checks
- Feed confirmed campaigns back into user awareness communications

## Skills Demonstrated

Email threat triage, header analysis, SPF/DKIM/DMARC interpretation, sender reputation checks, Mimecast administration, incident classification, duplicate and campaign grouping, user communication, consistent documentation at volume.