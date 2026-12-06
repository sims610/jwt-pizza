![Digital art of a honeypot surrounded by circuit traces and bugs](curiosityImages/honeypot-banner.svg)

# Curiosity Report: Honeypots and Deception-Based Detection

## 1. The topic and why it interests me

A **honeypot** is a decoy resource that no legitimate user has any reason to touch. Because real users never interact with it, any interaction is suspicious by definition. That gives honeypots a property most detection systems lack: an alert almost always means something real.

I built a low-interaction honeypot into the JWT Pizza service. It adds trap endpoints, bait that leaks fake credentials, and a tripwire that detects when those credentials are used. Every stage reports to the same Grafana logging and metrics pipeline built during the course.

Honeypots had been mentioned a couple times in this class, and before this semester I had never heard of the concept. From what I heard in class, I took an initiative to learn more about a honeypot and how it could be useful to a system. I decided to learn about this with the penetration deliverable coming up in my mind, so I thought it would be helpful to learn about for that reason. A couple days after we put alerts on our metrics, I was alerted that someone was scanning my endpoints trying to find any loose data. The honeypot that I built would have given the bot some of these fake credentials, so it applies to real-world situations.

## 2. How I researched it

I researched what a Honeypot was through some google searching. I discovered some of the top honeypot software on the market. These include [Cowrie](https://github.com/cowrie/cowrie), [Canary](https://github.com/thinkst/opencanary) and [T-Pot](https://github.com/telekom-security/tpotce).

<p align="center">
  <a href="https://github.com/cowrie/cowrie"><img src="curiosityImages/cowrie.png" alt="Cowrie logo" height="100"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/thinkst/opencanary"><img src="curiosityImages/canary.png" alt="Thinkst Canary logo" height="100"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/telekom-security/tpotce"><img src="curiosityImages/tpot.png" alt="T-Pot logo" height="100"></a>
</p>

I decided against using one of these solutions and instead built my own to get hands-on experience. I worked with AI to learn the scope of things that I could do with my honeypot, as well as the best practices in a professional industry.

### Sources

1. Open-source honeypots: Cowrie (SSH/Telnet), https://github.com/cowrie/cowrie; OpenCanary, https://github.com/thinkst/opencanary; T-Pot, https://github.com/telekom-security/tpotce
1. AWS, *X-Forwarded headers* for Application Load Balancers. https://docs.aws.amazon.com/elasticloadbalancing/latest/application/x-forwarded-headers.html

## 3. Current state of the art

<img src="curiosityImages/clifford-stoll.jpg" alt="Clifford Stoll" width="180" align="right">

**History:** The first public documentation of honeypot concepts was in 1990. Clifford Stoll wrote a book called The Cuckoo's Egg. Throughout the 90's software and practices continued to develop. In the 2000's they became more popular. Organizations adopted them as a way to detect and research new threats.

<sub>Photo of Clifford Stoll by heipei, [CC BY-SA 2.0](https://commons.wikimedia.org/wiki/File:San_Diego,_California,_USA_-_53946478090_(Clifford_Stoll_crop).jpg), via Wikimedia Commons.</sub>
<br clear="right">

**Interaction levels:** This is the central trade-off in honeypot design:

| Type | What the attacker gets | Value | Risk |
|---|---|---|---|
| **Low-interaction** | Simulated responses only | Cheap, safe, low noise | Learns little about the attacker's methods |
| **High-interaction** | A real (sacrificial) system | Full view of the attacker's tools and behavior | Can be taken over and used to attack others |

**Honeytokens.** Modern practice has moved from whole fake machines toward individual decoy *pieces of data*: fake AWS keys, database rows, documents and DNS names. Each one raises an alert when used. Thinkst's Canarytokens and commercial "deception platforms" work this way, and MITRE Engage treats deception as a formal defensive discipline. NIST SP 800-53 lists decoys as a security control (SC-26).

**Production tools.** Cowrie logs SSH brute-force attacks and records the commands attackers type. OpenCanary imitates network services. T-Pot bundles more than 20 honeypots with a dashboard. Cloud providers offer similar services, for example AWS GuardDuty findings based on known-malicious infrastructure.

**Why it matters for DevOps.** The bait in this project imitates the real attack technique **T1552.001**: secrets left in readable files such as a public `.env`. Scanning for exposed `.env` files and `.git` folders is constant on the public internet. That is why a single web service can run a useful honeypot without any extra infrastructure.

## 4. Experiments

I created a honeypot system that leaves fake credentials open inside of a .env file. I then added a honeypot section to my grafana dashboard that documents when someone touches the honeypot. It sends me an alert when someone hits the tripwire.

All code is in [sims610/jwt-pizza-service](https://github.com/sims610/jwt-pizza-service): `src/honeypot.js`, `src/tests/honeypot.test.js` and `generateHoneypotTraffic.sh`.


### Design

The honeypot has 4 stages, each a stronger sign of intent than the one before:

| Stage | Trigger | Response to attacker | Log | Metric |
|---|---|---|---|---|
| 1. **Trap** | Request to one of 10 paths scanners probe (`/wp-login.php`, `/.git/config`, `/phpmyadmin`, `/api/admin`, …) | Identical to a normal 404 | `warn`, `baited:false` | `kind="scan"` |
| 2. **Bait** | `GET /.env` | A convincing fake environment file containing **canary credentials** | `warn`, `baited:true` | `kind="bait"` |
| 3. **Tripwire** | Canary email or password sent to any endpoint, or a JWT **signed with the canary secret** | The normal failure (`unknown user` / `unauthorized`) | `error`, `tripwire:…` | `kind="tripwire"` |
| 4. **Response** | Metric and alert rule | No automatic blocking; a person decides what to do | | Grafana alert |


### Experiment: Detecting use of the canaries without tipping off the attacker

**Options considered:** (a) respond "you've been caught", (b) give back a fake success with a decoy token, (c) fail exactly like any wrong password.

**Method:** I chose (c). `canaryTripwire` middleware checks every request body for the canary email or password, and checks whether the `Authorization` token verifies with the canary secret. It logs at `error` level and then calls `next()`, changing nothing. The canary admin does not exist and a forged token was never issued, so the real routes reject them on their own.

**Test:** the canary login response is compared **field by field** with a stranger's failed login, and the forged-token response with an invalid token's. Matching only the status code would not be enough.

**Result:** the responses are identical (`404 unknown user` and `401 unauthorized`), and both tripwires log at `error` level. A real user's login and token never trip it.

### Experiment: Can the attacker fake the IP address I log?

**Finding:** the original logging code read the **leftmost** `X-Forwarded-For` entry. That entry is written by the client, so an attacker could put any IP into my logs. Had I blocked IPs automatically, an attacker could have sent canary credentials with someone else's IP and gotten the honeypot to lock that person out.

**Fix:** `app.set('trust proxy', 1)`. The service runs behind exactly one AWS load balancer, which *appends* the real address. Express then uses the **rightmost** entry and ignores anything the client added.

**Test:** a request with `X-Forwarded-For: 203.0.113.7, 198.51.100.9` (a forged address, then the one the load balancer would add) logs `198.51.100.9`.

**Limit:** this prevents *spoofing* but not *hiding*. A VPN, Tor or botnet still masks the real source. IPs are a clue, not an identity, which is a second reason to have a person decide on blocking.

### Grafana Observation

`generateHoneypotTraffic.sh` runs 4 concurrent simulated attackers: a scanner every 5 s, a bait grabber every 30 s, a canary login every 2 min and a forged token every 3 min. Each request uses scanner User-Agents and documentation-range IPs (RFC 5737). Sample output:

```
Scanning GET /wp-admin... 404
Grabbing .env bait... 200
Trying canary login ops-admin@jwt.pizza... (tripwire) 404
Using forged admin token... (tripwire) 401
```
![Honeypot Logs](/honeypotLogs.png)
![Honeypot Metrics](/honeypotMetrics.png)

### Reproduction path

1. Clone [jwt-pizza-service](https://github.com/sims610/jwt-pizza-service), run `npm install`, and create `src/config.js` with your database and Grafana settings. Optionally add a `honeypot: { canaryEmail, canaryPassword, canaryJwtSecret }` block; otherwise defaults are used.
2. Run the tests: `npx jest src/tests/honeypot.test.js` (Experiments 1, 2, 3 and 5).
3. Start the service: `cd src && node index.js 3000`
4. In Git Bash, try each stage by hand:
   ```bash
   curl -s localhost:3000/wp-login.php                       # trap  -> 404
   curl -s localhost:3000/.env                               # bait  -> fake .env
   BAIT=$(curl -s localhost:3000/.env)
   EMAIL=$(echo "$BAIT" | grep ADMIN_EMAIL | cut -d= -f2)
   PASSWORD=$(echo "$BAIT" | grep ADMIN_PASSWORD | cut -d= -f2)
   curl -s -X PUT localhost:3000/api/auth -H "Content-Type: application/json" \
     -d "{\"email\":\"$EMAIL\",\"password\":\"$PASSWORD\"}"   # tripwire -> unknown user
   ```
5. Run the simulated attackers: `./generateHoneypotTraffic.sh http://localhost:3000`
6. In Grafana Explore:
   - Logs: `{component="jwt-pizza-service-dev", type="honeypot"} | json`
   - Metrics: `sum by (kind) (increase(honeypot_events_total{source="jwt-pizza-service-dev"}[$__range]))`
7. Build the dashboard and alert: a stat panel for tripwires, a time series of `rate(honeypot_events_total[$__rate_interval])` by `kind`, and an alert rule `increase(honeypot_events_total{kind="tripwire"}[5m]) > 0`.

## 5. What I learned

The first thing I learned was how useful and fun a honeypot can be. They can be elaborate and big, and a fun way to mess with hackers. They can also be relatively simple. While high-interaction and low-interaction are the two biggest categories, there is still a lot of variety within that.

I also had to make the decision between pranking the attacker with a "gotcha" and remaining silent and observing. I chose to just observe so that I remain undetected by the hacker. If they don't know that I'm observing, they will be less likely to change methods and become invisible to me.

I also learned what spoofing an ip means as part of this. I learned that spoofing means a user can send any fake ip as their own on X-Forwarded-For, which is an easy way to blame someone else. Hackers could use that if the system automatically blocked troublesome ips.

All in all, this was a fun learning experience and gave me a lot of help knowing how honeypots work and why they're useful.
