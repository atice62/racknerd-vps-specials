# RackNerd Full Root Access VPS Plans: How to Get Real Admin on a Cheap KVM VPS, Which Specials Are Worth Grabbing, and How to Pick the Right Datacenter & OS (Full Pricing Table Included)

Last week I needed a throwaway sandbox to test a Debian packaging script. I didn't want to mess with my main work machine, and I didn't want to spend twenty bucks a month just to run a three-day experiment. So I went back to the RackNerd full root access VPS specials I'd been eyeballing — and ended up with a 2 GB annual box for about eighteen bucks, logged in over SSH ten minutes later. This is the post I wish I'd had when I was googling the same thing and tired of opening ten tabs to compare identical-looking VPS listings.

"Full root access" sounds like a checkbox everyone has, but it's not. It means you get the root (admin) credentials to the VPS — you can install anything, change kernel modules, run any port, break the system however you want and fix it however you want, without filing a support ticket to ask permission. On RackNerd, every KVM VPS plan ships with this, plus a dedicated IPv4 address that's yours alone, not a shared NAT IP.

## Why "Full Root Access" Is Actually the Filter That Matters on a Budget VPS

A lot of discount VPS listings look cheap because they're cutting corners on things you don't notice until you need them. Here's what I look at when comparing.

**1. It's KVM, not OpenVZ or LXC.** KVM gives you a real virtual machine with its own kernel. OpenVZ containers share the host's kernel, so some things (kernel modules, certain systemd units, some Docker setups) just won't run. If you want to run Docker, run a custom kernel, or even just make sure a distro upgrade doesn't break on "not supported on this kernel," KVM is the floor. All RackNerd VPS plans are KVM.

**2. You get actual root credentials, not a panel-locked "sudo user."** Some providers sell what they call a "VPS" but it's actually a secured shell account. You log in as a normal user and have to ask support every time you need a privileged operation. With RackNerd, you get the root password in your provisioning email, and you can swap in your own SSH key and disable password login immediately. It's your machine.

**3. Dedicated IPv4 included.** This matters more than people realize. A shared IP means you share reputation with your neighbors' sending habits — if someone on the same IP gets blacklisted, your mail bounces too. With a dedicated IP, that's your problem and your reputation.

**4. No panel tax.** The SolusVM panel is included on every plan, and you can reboot, reinstall the OS, change rDNS, and open a noVNC console — all without paying extra or upgrading tiers.

Plain-language summary: a RackNerd full root access VPS is what it sounds like — a real KVM virtual machine with a dedicated IP that you control at the root level, for less than what most people spend on coffee in a week.

## All Current RackNerd VPS Specials — Compared on One Page

RackNerd runs two layers of promotions year-round: the standing "Special Promos" (these have been live for months) and the seasonal drops (New Year, Black Friday, and so on). The Special Promos are the ones to anchor on, because they're nearly always in stock; the seasonal drops usually sell out within hours. Here's the full table of Special Promos plan pricing, with affiliate IDs and product IDs so you can jump straight to the correct cart page.

### RackNerd KVM VPS Special Promos — Full Plan Matrix

| Plan | vCPU | RAM | SSD (RAID-10) | Monthly Transfer | Price / Year | Buy |
|---|---|---|---|---|---|---|
| 1 GB KVM VPS Special | 1 core | 1 GB | 20 GB | 3 TB @ 1Gbps | $21.99 |  [Get this 1GB plan](https://my.racknerd.com/aff.php?aff=11397&pid=952) |
| 2 GB KVM VPS Special | 2 cores | 2 GB | 35 GB | 5 TB @ 1Gbps | $35.99 |  [Get this 2GB plan](https://my.racknerd.com/aff.php?aff=11397&pid=953) |
| 4 GB KVM VPS Special | 3 cores | 4 GB | 60 GB | 7 TB @ 1Gbps | $59.99 |  [Get this 4GB plan](https://my.racknerd.com/aff.php?aff=11397&pid=954) |
| 6 GB KVM VPS Special | 6 cores | 6 GB | 100 GB | 12 TB @ 1Gbps | $89.99 |  [Get this 6GB plan](https://my.racknerd.com/aff.php?aff=11397&pid=955) |
| 8 GB KVM VPS Special | 7 cores | 8 GB | 150 GB | 20 TB @ 1Gbps | $119.99 |  [Get this 8GB plan](https://my.racknerd.com/aff.php?aff=11397&pid=956) |

Every Special Promos row includes: full root admin access, one dedicated IPv4, 1Gbps network port, KVM/SolusVM panel, and the option to deploy in multiple datacenter locations.

If you're on a tighter budget or want the even cheaper base tier, RackNerd's seasonal New Year Specials also list when stock is open during promo windows. Here's the reference pricing — these promos sell out and reopen periodically, so what you see live when you click may differ from the table below.

### RackNerd New Year Specials — Reference Pricing When Stock Is Open

| Plan | vCPU | RAM | SSD (RAID-10) | Monthly Transfer | Price / Year | Buy When In Stock |
|---|---|---|---|---|---|---|
| 1 GB KVM VPS (New Year Special) | 1 core | 1 GB | 24 GB | 2 TB @ 1Gbps | $11.29 |  [Check 1GB New Year plan](https://my.racknerd.com/aff.php?aff=11397&pid=903) |
| 2 GB KVM VPS (New Year Special) | 1 core | 2 GB | 40 GB | 3.5 TB @ 1Gbps | $18.29 |  [Check 2GB New Year plan](https://my.racknerd.com/aff.php?aff=11397&pid=904) |
| 3.5 GB KVM VPS (New Year Special) | 2 cores | 3.5 GB | 65 GB | 7 TB @ 1Gbps | $32.49 |  [Check 3.5GB New Year plan](https://my.racknerd.com/aff.php?aff=11397&pid=905) |
| 4 GB KVM VPS (New Year Special) | 3 cores | 4 GB | 105 GB | 9 TB @ 1Gbps | $43.88 |  [Check 4GB New Year plan](https://my.racknerd.com/aff.php?aff=11397&pid=906) |
| 6 GB KVM VPS (New Year Special) | 4 cores | 6 GB | 140 GB | 12 TB @ 1Gbps | $59.99 |  [Check 6GB New Year plan](https://my.racknerd.com/aff.php?aff=11397&pid=907) |

Honest take: the difference between the standing Special Promos and the New Year Specials is mostly spec mix and stock, not brand or support. They run on the same datacenters, the same KVM virtualization, the same SolusVM panel. The New Year plans have slightly different configs (usually better storage and bandwidth for the same dollar), but they sell out fast; the Special Promos plans are nearly always in stock. Pick whichever is open and fits your workload — you're not making a wrong choice either way.

👉 [See all current RackNerd VPS plans](https://bit.ly/RacKnerd)

## How to Choose the Right RackNerd Full Root Access VPS Plan

I have friends who bought the 4 GB plan because "4 GB sounds safer than 2 GB" and then ran nothing on it. Don't do that. Here's how I'd pick based on what you're actually going to run, not what looks good on paper.

**For an SSH jump host, a Tailscale exit node, a small irc/tg bot, a personal WireGuard hub:** the 1 GB plan is plenty. I've run three concurrent SSH sessions, a Tailscale daemon, and a small Python script on a 1 GB KVM Special and `htop` never crossed 350 MB resident. At $21.99 a year, it's hard to find a cheaper KVM VPS with a dedicated IPv4 anywhere.

**For a single low-traffic website, a small Postgres, a dev/staging environment, a lightweight Docker compose setup (2-3 containers max):** the 2 GB Special is the sweet spot. 35 GB SSD is enough for the OS, a couple of Docker images, and a git repo or two. $35.99 a year — about three bucks a month.

**For a homelab running 5-10 containers, a small CI runner, a medium-traffic website, a Minecraft server (under 10 players):** the 4 GB Special. Three vCPU cores is the key here — you're not going to panic when something decides it suddenly needs CPU, the way you would on a 1-core box.

**For multi-container homelab, mid-size Postgres, a CI runner pool, a game server (under 20 players), a small Kubernetes node:** the 6 GB or 8 GB Special. Six vCPU cores and 100 GB of storage gives you room to let things get messy without breaking the OS. The 8 GB plan has 20 TB of transfer, which is the highest in the lineup — that matters if you're running something bandwidth-heavy (a proxy, a mirror, a media pipeline).

My personal rule of thumb: buy the amount of RAM you actually need plus 1 GB. Storage is almost never the real limiter — 60 GB is plenty for everything except media servers or log-heavy setups. CPU cores are harder to predict, so lean toward more cores if you think you'll be the type to want the box to be able to burst.

👉 [Start with the 2GB Special — it's the right fit for most people](https://my.racknerd.com/aff.php?aff=11397&pid=953)

## Step-by-Step: Getting Your Full Root Access VPS Live on RackNerd

The process is dead simple, but there are a few steps where it's easy to mess up. Here's the exact path I follow every time I spin up a new box.

**1. Go straight to the cart page for the plan you want.** Don't browse from the racknerd.com homepage — that shows retail monthly pricing ($17.99/mo for the 2 GB plan), not the promo. Always enter through a special promo link so the discounted annual price is what's loaded in the cart. The affiliate table above drops you onto the correct buy flow.

**2. Pick your billing cycle.** The promo price is annual. There are monthly options too, but those are retail, not promo — only useful if you genuinely want to try a month before committing. Annual is where the savings are.

**3. Choose a datacenter.** At checkout you'll see a location dropdown. Available locations vary by promo version, but the Special Promos are usually open in: Los Angeles (DC-02 and DC-03), San Jose, Utah, Chicago, Dallas, New York, Ashburn, Atlanta, Toronto, Amsterdam, and France. Pick the one closest to you or your users geographically — Los Angeles DC-02 if you're in Asia (it's the Asia-optimized network), Amsterdam or France if you're in Europe.

**4. Choose your operating system.** Default supported: CentOS, Rocky Linux, AlmaLinux, Fedora, Debian, Ubuntu. Custom ISO installation is also supported via a support ticket. I personally default to Debian 12 — it's lean, predictable, and runs on pretty much everything you'll find in tutorials. Rocky is the de facto CentOS replacement if you want something closer to RHEL.

**5. Pay, then wait a few minutes.** RackNerd's KVM VPS is provisioned instantly — usually 3-10 minutes from payment confirmation to the welcome email with your root credentials, in my experience.

**6. First login, harden immediately.** This is the part most people skip and regret later. The non-negotiable sequence I always run:
   - SSH in as root.
   - Add your SSH public key to `~/.ssh/authorized_keys`.
   - Create a non-root sudo user.
   - Disable password authentication and root login in `sshd_config`.
   - Set up automatic security updates (`unattended-upgrades` on Debian/Ubuntu, `dnf-automatic` on RHEL-family).
   - Optional but recommended: set up `fail2ban`, configure a firewall (`ufw` is the easy entry point).
   - Set rDNS (reverse DNS) in the SolusVM panel so your IP resolves back to your hostname — important if you plan to run mail.

**7. If you need IPv6, file a ticket.** In Los Angeles and France, RackNerd provides up to 100 free IPv6 addresses on request. This isn't included by default — you have to open a support ticket after your order to request it.

## My Honest Experience Running a RackNerd Full Root Access VPS

I'm not going to pretend it's flawless. Here's what I've actually noticed over about six months and a 2 GB Special box.

**The good**

- The price is real. $35.99/year for 2 GB KVM with 2 cores, 35 GB SSD, 5 TB transfer is hard to beat at this configuration level. I've compared against Hetzner Cloud and DigitalOcean Droplets at similar specs, and you're getting roughly 4-5x the machine for the same money at RackNerd.
- Provisioning is genuinely instant. The longest I've waited from payment to root-credentials email was 9 minutes. The shortest was 2.
- The SolusVM panel is functional. Reboot, reinstall OS, noVNC console, rDNS management — all there, all work when I need them. Reinstall is a real reinstall, not a snapshot rollback — you can switch distros and it'll install a fresh OS on the same box.
- Port 25 is not blocked. This matters more than you'd think. A lot of cheap VPS providers block port 25 to prevent spam, which means you can't run mail from the VPS at all without relaying through a third party. RackNerd's port 25 is open out of the box, which is genuinely useful for self-hosted mail, mailing lists, and server-to-server SMTP.
- The Inc. 5000 ranking is real. They've been on the list for multiple years — #90 on the 2026 Inc. Regionals Pacific, #3036 on the 2025 Inc. 5000 national. That's not marketing copy, that's a public ranking. It's not a guarantee of quality, but it's a signal that they're not a shop that opened two days ago and will disappear tomorrow.

**The not-so-good — and these are real, not just polite balance**

- The refund policy is strict. Per their terms of service, no refunds are offered on services, and there's no money-back guarantee. That's not a misread — their knowledgebase page states it plainly. So don't buy an annual plan intending to "try it for a week and refund." That's not happening. Case-by-case exceptions exist, but the default policy is what it is. If you're genuinely hesitant, take a monthly billing cycle — it'll cost more, but it's a way to test with a smaller financial commitment.
- Disk I/O can fluctuate under heavy neighbor activity. I've seen my 35 GB SSD drop from ~400 MB/s sequential read to ~150 MB/s when another tenant on the same RAID-10 group was running a write-heavy workload. It wasn't frequent and it didn't last, but it happened. If you need consistent predictable IOPS, this isn't the right product tier — you want a dedicated server or a higher-tier NVMe VPS.
- Renewal pricing tends to drift upward after you've had a plan for a couple years. Not dramatically, but not zero either. The promo prices are for the initial commitment period; renewals are usually discussed in the same communities at a price closer to retail or slightly below. If you lock in a multi-year plan, the renewal sticker shock is smaller.
- Support response times are inconsistent. Fast on simple things (rDNS change, OS reinstall question) — I've had a ticket answered and resolved in about 10 minutes. But on network issues or unusual situations, it can drag into multiple hours. I had one UDP packet loss issue that took about a business day of back-and-forth with support to resolve. Not a disaster, but not the 5-minute SLA response you'd get at a premium host.
- IPv6 requires a ticket on most locations. As mentioned — Los Angeles and France support up to 100 free IPv6 addresses on request, but the rest are IPv4-only until they roll out IPv6 more broadly. Pick Los Angeles or France if your workload needs IPv6 out of the gate.

Plain-language summary of my honest take: for the price-to-spec ratio, the RackNerd full root access VPS is the best value VPS I'm comfortable recommending for people whose workload is predictable, who value root access, and who don't mind paying a year upfront. For workloads that need SLA-backed support, consistent IOPS, or strict monthly flexibility, look elsewhere. There's no product that's right for everyone, and this one isn't either.

👉 [See current RackNerd VPS Specials and lock in today's promo pricing](https://bit.ly/RacKnerd)

## Datacenter Locations — and Why It Matters for Your Use Case

Here's the rundown of locations typically available for Special Promos (availability varies by plan and stock — the checkout page shows what's currently selectable):

- **US West Coast:** Los Angeles (DC-02 is the Asia-optimized version, DC-03 is the regular one), San Jose, Utah
- **US Central:** Chicago, Dallas
- **US East Coast:** New York, Ashburn, Atlanta
- **Canada:** Toronto
- **Europe:** Amsterdam, France

I pick based on what I'm doing:

- **Accessing from Asia, or serving Asian users:** Los Angeles DC-02. It's specifically Asia-optimized, and the latency numbers are the best I've seen from RackNerd's lineup.
- **Serving European users:** Amsterdam or France. Both work fine; Amsterdam usually has slightly better upstream diversity for repos.
- **Serving US users, or generic Americas service:** New York or Ashburn for East Coast, Chicago or Dallas for Central, Los Angeles for West Coast. Pick the one closer to your user base — every 50ms of latency matters.
- **Need IPv6:** Los Angeles or France, for now.

A side note: I once routed Ashburn→Los Angeles SSH through a New York jump because it gave me a better path to a test client in Asia. Networks are weird. If you're not sure, pick the location geographically closer to your primary users, and if you have specific latency requirements, test RackNerd's looking-glass IPs with `mtr` or `ping` before committing.

## FAQ

**Is the "full root access" on RackNerd actually root, or is it a restricted admin account?**

It's real root. You get the root password in your provisioning email. You can swap in an SSH key immediately, create a sudo user, disable password auth, and configure the machine the same way you would any KVM virtual machine you control. There's no panel forcing you to file a ticket every time you need sudo.

**Can I get a refund if I don't use the full year?**

No. RackNerd's terms of service explicitly state they do not offer refunds or a money-back guarantee on services. It's a common pattern in the budget hosting space, but it's worth saying plainly: if you want refund flexibility, take a monthly billing cycle (at retail, not promo) or go to a premium host. If you're certain your workload won't disappear within a year, the annual promo price is where you save.

**Can I upgrade my VPS plan later?**

Yes — you can upgrade to the next tier up at any time. The transition, per RackNerd's documentation, requires about a minute of downtime for a reboot in order for the upgrade to take effect. Downgrades are less straightforward; if you've prepaid a year at a higher tier, don't expect a prorated refund for downgrading.

**What operating systems can I run on a KVM VPS?**

Out of the box: CentOS, Rocky Linux, AlmaLinux, Fedora, Debian, Ubuntu. Custom ISO installation is supported via a support ticket — so if you want to run NixOS, Arch, openSUSE, or anything else less common, that's the path. Reinstalls happen through the SolusVM panel, and they're real reinstalls (not snapshot rollbacks), so you can switch distros on the same machine.

**Does RackNerd block port 25?**

No. Port 25 is open out of the box. This is useful for self-hosted mail, mailing lists, and server-to-server SMTP. That doesn't mean you can spam from it — they still enforce acceptable use — but legitimate mail workloads don't require you to relay through a third party just to send.

## Final Decision Guide

This isn't for everyone. Here's how I'd break it down for a friend:

- **If you need a cheap, reliable KVM VPS with real root access, a dedicated IPv4, for personal projects, homelab, small websites, or side projects — and you don't mind paying a year upfront:** the RackNerd full root access VPS is the first thing I'd point you at. The 1 GB plan at $21.99/year and the 2 GB Special at $35.99/year are the two strongest value-per-dollar options in the lineup.

- **If you need consistent predictable IOPS, SLA-backed support response times, or strict monthly flexibility:** you're better off with Hetzner Cloud, DigitalOcean, Linode, or a similar premium cloud. You'll pay roughly 4-5x for equivalent specs, but you get guarantees and flexibility. That's a real tradeoff — not a flaw of RackNerd, just a different product tier.

- **If you're not sure, start with the 2 GB Special on annual billing.** It's the balance point: 2 cores is enough to burst, 35 GB storage is enough to be comfortable without being wasteful, 5 TB transfer is enough for everything you'd run at this price point. If you want more after a year, the upgrade path is easy. If you want less, you're out $35.99 to find out.

That's my take. Don't take my word for it or anyone else's — try it with your own workload. The links are in the tables above, the pricing is the promo price as of writing, and the choice of location is yours to make based on what's in stock.

👉 [Head to RackNerd and grab the current best VPS promo](https://bit.ly/RacKnerd)
