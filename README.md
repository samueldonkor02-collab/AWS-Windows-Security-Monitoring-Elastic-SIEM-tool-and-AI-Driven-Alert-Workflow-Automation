# AWS-Windows-Security-Monitoring-Elastic-SIEM-tool-and-AI-Driven-Alert-Workflow-Automation
The project uses Elastic Security to monitor security events and identify potentially suspicious activity. An automated workflow integrates security alerts with AI to generate concise summaries, helping make security findings easier to understand and review.
# Securing an AWS Windows VM with Elastic Security and AI Alert Summaries

## What this project is about

I wanted to see what it takes to keep watch over a cloud server the way a small security team would. So I launched a Windows server on AWS, put an Elastic EDR agent on it, wrote a detection rule that fires when a privileged logon happens, and then connected the alerts to Tines so an AI agent writes a plain English summary and emails it to me with suggested next steps.

The end result is a pipeline that runs on its own. Something happens on the VM, Elastic raises an alert, Tines picks it up, the AI explains it, and an email lands in my inbox.

**Tools used:** AWS EC2, Remote Desktop (RDP), PowerShell, Elastic Cloud Security (Fleet and Elastic Defend), Tines (webhook, AI agent and email), Gmail.

## Why this project matters

A lot of a SOC analyst's day is triage. An alert arrives, and someone has to work out what fired, whether it matters and what to do next. That takes time even when the alert turns out to be nothing. This project is a small, working answer to that problem.

* **A faster first look.** Every alert reaches the analyst as a short plain English summary with suggested next steps, before anyone has opened the console.
* **More consistent triage.** The same questions get asked about every alert, which helps when the queue is long or the shift is tiring.
* **A pattern other teams can reuse.** Anything that can fire a webhook can go through the same pipeline, so it is not tied to one rule or one tool.
* **Small enough to try.** It runs on a trial Elastic project, one VM and Tines, so a small team without a big SOC budget could build something similar.

I did not measure how much time it saves, so I am not claiming numbers. My aim was to prove the pipeline works end to end and to understand where it breaks.

## Part 1: Building the VM on AWS

On 14 November I launched an EC2 instance in the `eu-north-1` region. The console defaulted to Amazon Linux on a small instance, so I changed the image to Microsoft Windows Server 2025 and chose an `m7i-flex.large` (2 vCPU, 8 GiB memory, marked free tier eligible). I created a key pair for the instance and let AWS build a new security group.

![Launch instance defaults](screenshots/aws.png)
![Windows Server 2025 on m7i-flex.large](screenshots/aws1.png)

A new Windows instance has no usable password until you ask for one. AWS encrypts the Administrator password with the public half of the key pair, so you need the private key (an RSA key in a .pem file) to decrypt it. In the console that is Actions, then Security, then Get Windows password. You upload the .pem file, click Decrypt password, and AWS shows you the username and password for Remote Desktop.

![Get Windows password option](screenshots/aws2.png)

I then downloaded the RDP shortcut from the Connect page, accepted the unknown publisher warning (expected, since it is an AWS generated file), and signed in as Administrator.

![RDP security warning](screenshots/aws_9.png)

## Part 2: Setting up Elastic Security

Working inside the RDP session, I opened Elastic Cloud in a browser and created a security project, choosing Elastic for Security (logs, SIEM, endpoint security and cloud protection).

![Elastic onboarding next to the RDP session](screenshots/aws_10.png)

In Fleet I created Agent policy 1 with system logs and metrics switched on, and chose to enroll the agent in Fleet, which is the recommended option. Fleet started out with no agents enrolled, and Elastic generated an install script for Elastic Agent on Windows.

![Creating the agent policy](screenshots/aws_12.png)
![Fleet before the agent was installed](screenshots/aws12.png)

On the VM I opened PowerShell as Administrator and ran the script. It downloads the Elastic Agent zip with `Invoke-WebRequest`, unpacks it with `Expand-Archive`, moves into the folder and runs `elastic-agent.exe install` with my Fleet URL and an enrollment token. The installer asks for confirmation, and after I answered y it installed the agent as a service and enrolled it.

![Installing Elastic Agent in PowerShell](screenshots/aws13.png)

Back in Fleet, the agent showed up as Healthy a few seconds later.

![Healthy agent in Fleet](screenshots/aws15.png)

After that I added the Elastic Defend integration to the policy using the **Complete EDR** preset. It includes everything in Essential EDR plus full telemetry, which is what I wanted for a detection project. The policy then showed Elastic Defend and the System integration with one agent enrolled.

![Complete EDR selected](screenshots/aws_17.png)
![Policy with Elastic Defend and System](screenshots/aws_18.png)

## Part 3: The detection rule

I created a custom query rule using `event.code : "4672"`. Windows logs event 4672 when special privileges are assigned to a new logon, which is what happens when an administrator or SYSTEM account signs in. It is a good first rule for watching privileged access. I named it **Test admin rule**, and it came out as low severity with a risk score of 21.

![Rule query](screenshots/aws_22.png)

The rule runs across Elastic's default index patterns, which include `logs-*` and `winlogbeat-*`, so it covers the Windows events coming from the agent.

![Index patterns](screenshots/rules.png)

For the rule action I added a webhook connector called Test Tines webhook, set to send a summary of alerts every time the rule runs. The body carries the rule name and description.

![Webhook action on the rule](screenshots/aws_24.png)

The rule started producing alerts straight away. By the end of that first night there were 38. Looking at them in Elastic, the alerts were tagged as iam, authentication and session events from my AWS host, with SYSTEM as the most common user.

![Alerts overview](screenshots/aws_26.png)
![Detection and Response dashboard](screenshots/aws_28.png)
![Alert prevalence](screenshots/aws_32.png)
![Rule page with alert breakdown](screenshots/aws_33.png)

## Part 4: Tines and the AI summary (where it got difficult)

This was the part that took me the longest. The idea was simple: Elastic sends a webhook, an AI agent summarises it, and Tines emails me the result. Getting all three links to work together took roughly an extra day.

**The first attempt looked like it worked, but it didn't.** I started with an AI generated workflow in Tines, which needed Gmail connected before it could send anything. It built a webhook, an AI summary step and an email step, and it sent me a test email about a sample alert at 10:35 PM on 17 November. So the AI and the email worked on their own. My real alerts from Elastic, though, were not being summarised, and nothing arrived for them.

![First Tines workflow attempt](screenshots/aws_19.png)
![The AI builder workflow](screenshots/aws20.png)
![Sample test email](screenshots/aws21.png)

**The culprit was my webhook body.** In Elastic, the body I had written was wrapped in round brackets instead of curly braces, so it was not valid JSON. That fits with the note the workflow gave me, that invalid requests are not analysed. The first screenshot below is the broken version and the second is the fixed one.

![Broken webhook body with round brackets](screenshots/gosh.png)
![Fixed webhook body with curly braces](screenshots/gosh_1.png)

**Then I rebuilt it as a regular Tines story and tested each step separately.** The story has three blocks: a webhook, an AI agent called Summarize data, and a Send Email action. I tested with example data first. Elastic has a Test tab on every connector, which lets you send a hand written request to the webhook without waiting for a real alert, so that was a quick way to check the connection.

![Testing the webhook connector in Elastic](screenshots/Screenshot_2026-11-18_003631.png)

Tines shows every request that hits the webhook, which turned out to be the most useful debugging tool, because it showed me exactly what Elastic was really sending.

I also changed the key `rule.name`, which has a dot in it and is awkward to reference, to `rule_name`. After that, the test request came through with a 201 response and the agent could read it.

![First test of the story with example data](screenshots/aws_34.png)
![Real alert arriving at the webhook](screenshots/aws_final_1.png)

The AI agent runs on AWS Bedrock, provided through Tines, and I gave it a short instruction to summarise the alert in one sentence, suggest next steps for an analyst, and format it as bullet points so it is quick to read.

![AI agent output](screenshots/aws_final_2.png)

For the email step I set a sender name of Elastic Siem automation and the subject line "New alert! AI summary", with the AI output in the body.

![Send email configuration](screenshots/aws_final_5.png)

The first real summary email arrived on 20 November, and the summaries were finally doing what I had been aiming for: a short explanation of what fired, why it might matter, and what an analyst should check next.

![Summary email in Gmail](screenshots/aws_final_6.png)

## Part 5: Disconnecting and reconnecting

By 20 November I had set up a second Windows VM, which I called vm project, and enrolled it with the same PowerShell steps as the first one.

![Enrolling the second VM](screenshots/finals_aws_2.png)

To check that the pipeline reacts to new activity and not just old alerts, I disconnected my Remote Desktop session on that VM and signed back in. Windows warns you that programs keep running after you disconnect, which is a good reminder that the VM carries on whether or not you are watching it.

![Disconnecting the session](screenshots/aws_final_3.png)

The alert count kept climbing, reaching 100 by the end of 20 November, all from the one rule, and more summary emails arrived in my inbox after midnight.

![100 alerts](screenshots/aws_final_8.png)
![Several summary emails in Gmail](screenshots/aws_final_9.png)

## Limitations

I want to be upfront about what this project does not do.

* **The rule is noisy.** Event 4672 fires whenever a privileged account logs on, including routine SYSTEM activity. Most of my alerts appear to be normal behaviour rather than threats. In a real SOC this rule would need heavy tuning, or it would bury analysts.
* **It has not caught a real attack.** The alerts came from ordinary activity on the VM. I have shown that the pipeline works, not that the detection catches anything malicious.
* **The AI summaries are generic.** My webhook only sent the rule name and description, so the model had very little to work with. Its advice reads like a checklist that could apply to any alert.
* **The AI is advisory only.** It can misread an alert or sound more certain than it should. A person has to review everything, and it should never close alerts or take action on its own.
* **Alert data leaves the environment.** Sending alert details to a third party AI service is a data handling decision. With real logs you would need to check what they contain and whether policy allows it.
* **Email is a weak delivery channel.** Some emails were blocked at delivery when alerts arrived in a burst, and the body still shows a raw JSON wrapper around the summary. A real team would send this to a ticketing system or a chat tool.
* **It is a lab, not a production design.** One VM, one rule and trial accounts. There is no alert deduplication, no high availability and no retention planning.

![Tines logs showing blocked emails](screenshots/aws_final_7.png)

## What I learned

* How AWS protects a Windows password with an RSA key pair, and how to decrypt it with the private key. That key file is as sensitive as a password and never belongs in a repository.
* How Elastic Fleet, agent policies and Elastic Defend fit together, and what the Complete EDR preset collects.
* What Windows event 4672 means and why it is useful for watching privileged logons.
* Test each link in an automation on its own. Almost every problem I had was in the plumbing between tools, not in any single tool.
* Look at the real data. Tines showed me exactly what Elastic was sending, and that told me more than guessing ever did.
* A detection is only as useful as its tuning. Even one low severity rule produced 100 alerts in a few days, and that is how alert fatigue starts.
* AI is a helper, not a decision maker. Its output depends on the context you give it, and vague input gives vague summaries.
* Secrets leak through screenshots too. Keys, tokens and instance details need redacting before anything goes public.

## What I would do differently next time

* **Start with a question, not a convenient event.** I picked an easy event and built around it. Next time I would decide what behaviour I want to catch first, then write the rule for it.
* **Plan the data before the automation.** I would decide which fields an analyst actually needs, such as host, user, source IP and time, and send them from the very first version.
* **Test each step with a fixed example before connecting the next one.** Webhook first, then the AI step, then the email. I did this in the end, but doing it from the start would have saved me a lot of time.
* **Build noise control in early.** Tune the rule, add exceptions and group alerts from the beginning, not after the alerts pile up.
* **Choose a better place to send alerts.** A ticket or a chat channel suits a team better than one email per alert.
* **Test against a real attack.** A project like this is much more convincing when the rule catches something I simulated on purpose.

## Where I want to take it next

* Add a rule for failed logons (event 4625) and test it with a brute force attack against RDP, mapped to MITRE ATT&CK technique T1110.
* Send host, user, source IP and timestamp in the webhook so the summaries say something specific.
* Tidy the email so it shows only the summary text, and group alerts so one email covers a batch.
* Add a simple enrichment step, such as an IP reputation lookup, with a person making the final call.
* Route alerts to a ticket or chat tool instead of email.

References
Amazon Web Services (AWS) (n.d.-a) Get started with Amazon EC2. Available at: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html (Accessed: 24 December 2026).

Amazon Web Services (AWS) (n.d.-b) GetPasswordData – Amazon EC2 API Reference. Available at: https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_GetPasswordData.html (Accessed: 24 December 2026).

Elastic (n.d.-a) Fleet and Elastic Agent overview. Available at: https://www.elastic.co/docs/reference/fleet (Accessed: 24 December 2026).

Elastic (n.d.-b) Configure endpoint protection with Elastic Defend. Available at: https://www.elastic.co/docs/solutions/security/configure-elastic-defend (Accessed: 24 December 2026).

Elastic (n.d.-c) Custom query rules. Available at: https://www.elastic.co/docs/solutions/security/detect-and-alert/custom-query (Accessed: 24 December 2026).

Microsoft (n.d.) 4672(S): Special privileges assigned to new logon. Microsoft Learn. Available at: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4672 (Accessed: 24 December 2026).

MITRE (n.d.) Brute Force: T1110. MITRE ATT&CK. Available at: https://attack.mitre.org/techniques/T1110/ (Accessed: 24 December 2026).

Tines (2026a) Introduction to Webhooks. Tines Stories Knowledge Base. Available at: https://explained.tines.com/en/articles/14007076-introduction-to-webhooks (Accessed: 24 December 2026).

Tines (2026b) Introduction to AI Agents. Tines Stories Knowledge Base. Available at: https://explained.tines.com/en/articles/11571096-introduction-to-ai-agents (Accessed: 24 December 2026).

Tines (2026c) Using the Send Email action. Tines Stories Knowledge Base. Available at: https://explained.tines.com/en/articles/14618126-using-the-send-email-action (Accessed: 24 December 2026).

If you work in a SOC and spot something I should change, I would genuinely like to hear it.
