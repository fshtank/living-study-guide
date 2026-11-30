---
title: "AWS Elastic IPs"
description: "AWS Elastic/Dynamic IP usage and cost"
categories: [Network, Security]
tags: [IP Address, Elastic IP]
---



# AWS Elastic IP Addresses

### From an Ask.Brave Browser Chat 
#### (DejaVuAi Profile M2-MBP)

> Cost of $0.005/Hour applies to Elastic (Static) and non-static IPs alike

Elastic IPs are static public IPv4 addresses in AWS that remain assigned to your account regardless of instance state.

**Key Details:**
- Cost: $0.005 per hour (not free, even with free-tier usage)
- Available in all AWS Regions
- Not part of the AWS Free Tier
- Can be allocated to EC2 instances, NAT Gateways, or load balancers

**Pricing Structure:**
| Status | Hourly Cost | Monthly Cost (at $0.005/hour) |
|--------|-------------|-----------------------------|
| Allocated (idle/unattached) | $0.005/hour | $3.60/month |
| Allocated (in use) | $0.005/hour | $3.60/month |
| Released | $0.00/hour | $0.00/month |

**Key Use Cases:**
- Static public endpoint for services requiring consistent IP addresses
- Fault tolerance and failover scenarios
- Whitelisting requirements for third-party services
- Cross-region connectivity for NAT Gateways

**Management:**
- Available in AWS Console under Network & Security > Elastic IPs
- Can be allocated, associated/disassociated, or released
- Not automatically released when instances are stopped
- IPv6 addresses are not subject to this charge


---

## Details AI Conversation

Based on the AWS console navigation shown in your page, here's how **Elastic IP addresses** work in AWS:

---

## What Is an Elastic IP?

An **Elastic IP (EIP)** is a static, public IPv4 address designed for **dynamic cloud computing** in AWS. Unlike a standard public IP address that changes when you stop and restart an EC2 instance, an Elastic IP **stays with you** until you explicitly release it.

---

## Key Concepts

**1. Static Public IP**
- It does not change unless you manually reassign it.
- Useful for services that require a consistent public endpoint (e.g., mail servers, DNS, web servers).

**2. Associated with EC2 Instances**
- You allocate an Elastic IP to your AWS account, then **associate** it with a running EC2 instance or a NAT Gateway.
- You can **disassociate** and **reassociate** it to another instance quickly—useful for failover scenarios.

**3. "Floating" Address**
- When disassociated from an instance, the Elastic IP is just held by your account—not attached to any resource. This is why it's sometimes called a "floating" IP.

**4. Cost Considerations**
- If an Elastic IP is **associated with a running instance**, there is **no charge**.
- If it is **unassociated** (not attached to anything), AWS **charges a small hourly fee** to prevent hoarding of IP addresses.

**5. Per-Account Limits**
- By default, each AWS account has a limit of **5 Elastic IPs** per Region (can be increased via a support request).

---

## Typical Use Cases

- **Failover / High Availability:** If a primary instance goes down, you disassociate the Elastic IP from it and associate it with a standby instance—making the failover nearly transparent.
- **NAT Gateway:** Elastic IPs are required for NAT Gateways so that instances in private subnets can reach the internet with a consistent outgoing IP.
- **Whitelisting:** Services or clients may require your IP to be whitelisted; a static Elastic IP ensures that never changes.

---

## Lifecycle Summary

| Step | Description |
|---|---|
| **Allocate** | Request a new Elastic IP from AWS (via console, CLI, or API). |
| **Associate** | Link it to an EC2 instance or NAT Gateway. |
| **Disassociate** | Remove it from the resource (it becomes "floating"). |
| **Reassociate** | Attach it to a different instance if needed. |
| **Release** | Return it to AWS pool—stops any associated charges. |

---

In your AWS console, the **Elastic IPs** section (visible under *Network & Security* in the sidebar) is where you manage all of these steps.

---

> Does Elastic IP come with a Free AWS account setup?

I should verify the current pricing rules since AWS changed EIP billing in February 2024, and I'm not certain about their exact free tier treatment. Let me search for the latest information on this.

**No — Elastic IPs are not free**, even on a free-tier AWS account. This is one of the most common surprise charges for new AWS users.

## The Short Answer

Since **February 2024**, AWS charges roughly **$0.005 per hour** (about **$3.60–$3.65/month**) for *every* public IPv4 address allocated to your account — whether it's an Elastic IP or an auto-assigned one, and whether it's actively in use or sitting idle https://c3x.dev/blog/aws-elastic-ip-cost/ https://leanopstech.com/blog/elastic-ip-public-ipv4-cost/.

The same hourly rate applies in us-east-1 whether the address is attached to a running instance or left unattached https://signalcost.com/blog/elastic-ip-public-ipv4-cost.

## What Changed

| Era | Pricing Model |
|---|---|
| **Before Feb 2024** | Elastic IPs were free while attached to a running instance; only *idle/unassociated* EIPs were billed at $0.005/hr https://c3x.dev/resources/aws/aws_eip/. |
| **After Feb 2024** | Every public IPv4 costs ~$0.005/hr regardless of attachment status https://c3x.dev/blog/aws-elastic-ip-cost/. |

## Important Free Tier Caveat

The **AWS Free Tier** does *not* include any allowance that offsets public IPv4 charges. There is no "free Elastic IP" quota. So even a brand-new account with a t2.micro/t3.micro instance in the free tier will still accrue:

- ~$3.60/month for the Elastic IP itself
- Plus the standard EC2 usage beyond the 750 free hours/month

## Where Charges Hide

The per-address fee isn't limited to Elastic IPs you explicitly create. It also applies to https://leanopstech.com/blog/elastic-ip-public-ipv4-cost/:

- Auto-assigned public IPs on EC2 instances in public subnets
- Each AZ's IP on an internet-facing load balancer
- NAT Gateway public IPs
- Public RDS instances

> 1 idle Elastic IP = $0.005 × 720 h = **$3.60/month**<br>10 idle Elastic IPs = **$36.00/month** https://signalcost.com/blog/elastic-ip-public-ipv4-cost

## How to Avoid the Charge

1. **Release unused Elastic IPs** — if nothing is using it, release rather than just disassociate https://c3x.dev/blog/aws-elastic-ip-cost/.
2. **Consolidate traffic** — route outbound through one NAT Gateway and inbound through one load balancer instead of giving every instance its own public IP https://c3x.dev/blog/aws-elastic-ip-cost/.
3. **Use IPv6 where possible** — the charge applies specifically to public IPv4 addresses; IPv6 avoids it https://c3x.dev/blog/aws-elastic-ip-cost/.
4. **Use private subnets + a bastion/NAT** — instances without public IPs don't incur the fee.

::search[AWS public IPv4 pricing official page]{type=web}It looks like my previous reply actually came through complete — it ended with the IPv6 tip and a search suggestion, nothing was truncated.

If you'd like to keep going, here are natural next steps:


::search[how to release unused Elastic IPs AWS console]{type=web}There's genuinely nothing left to continue — my last message was complete and self-contained. Rather than repeat it, here's a quick recap of the bottom line:

> Elastic IPs are **not** covered by the AWS Free Tier. Expect ~$0.005/hour (~$3.60/month) per public IPv4, charged whether attached or idle.

If you want, I can help with any of these next:

- **Audit your actual charges** — walk through the Billing dashboard in your account (the `DejaVuAI, INC` account from your console) to find where IPv4 fees are coming from.
- **Estimate your monthly cost** — tell me how many instances, NAT gateways, and load balancers you run, and I'll calculate the total public IPv4 spend.
- **Migrate to IPv6** — steps for enabling dual-stack subnets so you can drop IPv4 addresses entirely.

Which one would be useful?

--- 

> what is $0.005 * 24 * 30 days?

0.005×24×30=∗∗3.60**

That's the hourly charge multiplied by 24 hours per day and 30 days per month — which is why AWS public IPv4 addresses cost about $3.60/month each.

--- 

> So whether a service is being used or not, as long as the Elastic IP address is allocated I will get charged .005/hour regardless ... correct?

Correct — with one small nuance worth flagging.

**Yes, you're right on the core point.** Since February 2024, AWS bills **$0.005/hour for every public IPv4 address allocated to your account**, regardless of whether it's actively serving traffic or sitting idle[1][4]. The meter starts the moment the address is allocated to you, not when something uses it.

## The Nuance

The billing technically keys off **allocation**, but there are two distinct line items in AWS pricing that both happen to be $0.005/hr:

| Line Item | When It Applies |
|---|---|
| **Public IPv4 address charge** | Any public IPv4 in use by a resource (attached EIP, auto-assigned instance IP, NAT Gateway, load balancer IP) |
| **Idle Elastic IP charge** | An EIP that is allocated but *not* associated with anything |

Both cost the same rate, so in practice the outcome matches what you said: **allocated = billed**. But if you ever see an itemized bill, you may notice them listed separately rather than as one combined "Elastic IP" fee.

## Practical Implications

- **Disassociating is not enough.** Detaching an EIP from an instance just converts it from "in-use public IPv4" to "idle EIP" — still $0.005/hr[1].
- **Only releasing stops the charge.** You must explicitly release the address back to AWS[1].
- **Stopping the instance doesn't help.** If the EIP stays allocated while the instance is stopped, you keep paying for it.
- **Deleting the instance doesn't help either.** An EIP survives its associated resource; it won't auto-release.

## Quick Sanity Check

For your account (`DejaVuAI, INC`), it's worth checking the **Elastic IPs** page in the console and noting how many are allocated versus actually associated. Anything allocated-but-unused is pure waste at $3.60/month each.

--- 

> If I were to only allocated Elastic IPs while I am working on a site .. willl that release the IP back to a pool or does the IP stay assigned to me?

Good instinct — that's exactly the right cost-control habit. Here's how it works:

## Releasing = Returning to the AWS Pool

When you **Release** an Elastic IP, it goes back into AWS's general pool of available addresses[1]. It is **no longer yours**, and billing stops immediately.

The key distinction:

| Action | What Happens | Still Billed? |
|---|---|---|
| **Disassociate** | Detaches from instance, but stays allocated to your account | ✅ Yes, $0.005/hr |
| **Release** | Returns address to AWS pool, gone from your account | ❌ No charge |

So "release" is genuinely a full return, not a pause.

## The Catch: You Won't Get the Same IP Back

This is the important tradeoff. Once released, there is **no guarantee** you'll get that same address when you allocate again tomorrow. AWS may hand you a completely different IP.

That matters if:
- You've given clients or partners the IP for **firewall whitelisting**
- You have **DNS records** pointing at it (though DNS can be updated)
- Third-party services expect a stable source IP

If none of those apply — say you're just doing personal dev work on a site — then allocating and releasing freely is perfectly fine and the cheapest approach.

## A Better Pattern for Your Use Case

Rather than allocate/release daily, consider these alternatives:

**1. Just don't assign a public IP at all**
Launch instances *without* auto-assigned public IPs, and access them via **Session Manager** (Systems Manager) or a bastion host. Zero IPv4 charges entirely.

**2. Use SSM Session Manager instead of SSH**
No public IP needed at all — you connect through the AWS API over an encrypted channel. This eliminates the EIP requirement for admin access.

**3. Keep one EIP, stop the instance when done**
If you truly need a static IP, note that stopping the instance doesn't save you the $3.60/month — so this only helps if you release too.

**4. Use IPv6 / dual-stack**
IPv6 addresses aren't subject to the per-address IPv4 charge[1]. If your clients support it, this sidesteps the problem.

## Bottom Line

For intermittent work on a site, **allocate → work → release** is a legitimate strategy and will keep costs near zero. Just accept that the IP will change each time, and update any DNS `A` records accordingly.

--- 

> Everytime I start an instance it will get a new IP.
> Session management will allow me to access the instance directly wihtout knowing the dynamically assigned IP address -- which I will receive regardless.  Is there a charge for a dynamically allocated IP address?

Let me verify the current details on auto-assigned public IPs and Session Manager.

Let me correct something important in your premise first, because it changes the answer significantly.

## Correction: A Stopped Instance Keeps Its Public IP

An auto-assigned public IPv4 does **not** change every time you start an instance. It only changes if you **stop and restart** — and even then, AWS usually gives it back... actually, let me be precise:

- **Reboot** → same public IP
- **Stop then start** → the public IP is **released and a new one assigned**. This is the case you're describing, and it's correct.
- **Terminate** → released for sure

So yes, for stop/start cycles, you get a new dynamic IP each time. Your understanding there is right.

## Now Your Actual Question: Is the Dynamic IP Charged?

**Yes.** Since February 2024, the $0.005/hour charge applies to *all* public IPv4 addresses, including the auto-assigned ones EC2 hands out automatically https://repost.aws/questions/QULrTmDDYnQNu-JoP4KtzhOQ/why-the-amount-is-charged?sc_ichannel=ha&sc_ilang=en&sc_isite=repost&sc_iplace=hp&sc_icontent=QULrTmDDYnQNu-JoP4KtzhOQ&sc_ipos=2 https://costgoat.com/pricing/aws-data-transfer. It is not an Elastic-IP-only fee.

This is worth restating clearly, because it means **avoiding Elastic IPs does not avoid the charge**:

| Type | Hourly Cost |
|---|---|
| Elastic IP (allocated) | $0.005/hr |
| Auto-assigned public IP on instance | $0.005/hr |
| No public IP at all | $0.00 |

## The Real Way to Avoid It

Since Session Manager works without any public IP, you can eliminate the charge entirely:

1. Launch the instance with **"Auto-assign public IP" = Disabled**
2. Install the SSM agent (pre-installed on most AWS AMIs)
3. Attach an **IAM role** with `AmazonSSMManagedInstanceCore`
4. Connect via Session Manager — no SSH, no port 22 open, no public IP

> With no public IPv4 allocated, the address charge is exactly **$0.00**, regardless of how long the instance runs.

One caveat: for Session Manager to reach the instance from a private subnet, the instance needs outbound internet access via a NAT Gateway — which itself has a public IP and costs $0.045/hr plus data processing. To avoid that too, use a **VPC Interface Endpoint (Gateway/Interface endpoint for SSM)**, which keeps traffic on AWS's private network.

## Also Watch Data Transfer

Separate from the IP charge, outbound traffic to the internet gets **100 GB/month free**, then $0.09/GB for the first 10 TB https://egresscost.com/aws/data-transfer-pricing/. Inbound traffic is always free https://www.bacancytechnology.com/blog/aws-data-transfer-pricing. For light dev work you'll almost certainly stay inside the free allowance.

--- 



