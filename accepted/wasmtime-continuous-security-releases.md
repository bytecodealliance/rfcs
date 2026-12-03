# Summary
[summary]: #summary

This RFC proposes replacing Wasmtime's pre-announced security releases with releases of whatever fixes are ready, at most once per business day. To give embedders a chance to respond, this is combined with a trusted embedders program: members get access to vulnerability reports the moment they're opened, and by default at least one business day passes between a report and its disclosure.

# Motivation
[motivation]: #motivation

Today, once fixes for a vulnerability are ready, an upcoming security release is announced on `sec-announce@`, followed by a waiting period of a few days, typically three, before the release. Embedders who want to know more can respond to the announcement and get added to the advisory. The waiting period is meant to give embedders time to prepare for the update.

That trade-off has changed. Nowadays, the most likely way for a vulnerability to be found is through an LLM-based audit. That means that the moment a model becomes available that can find a vulnerability, good and bad actors alike are much more likely to know about it. Wasmtime maintainers are good at fixing issues quickly, but increasingly get multiple independent reports of the same vulnerability before a fix is released, which is a direct symptom of this. Under these conditions, the waiting period mostly extends the time during which a known vulnerability is unpatched, and the announcement itself tells everyone that there's something to look for.

At the same time, embedders benefit much more from learning about a vulnerability early than from a scheduled release date. Many can mitigate long before a fix exists, e.g. by disabling a feature or changing their configuration. Under the current process they only learn about a vulnerability once the fix is ready. And since Wasmtime maintainers are spread across only a few time zones, a report can sit for many hours before anyone looks at it.

The expected outcome is that fixes reach production sooner, and that embedders who care most about security can start responding to a vulnerability immediately, independent of maintainers' availability.

# Proposal
[proposal]: #proposal

## Daily security releases

Security releases are no longer pre-announced. Instead, fixes are released as soon as they're ready, at most once per business day, but no sooner than 24 hours after they're initially reported:

- On business days (Monday to Friday, UTC), maintainers will do a security release in a fixed, published time window if any fixes are ready.
- A fix is ready once it's reviewed and backported to all [supported release branches](https://docs.wasmtime.dev/stability-release.html), including LTS releases.
- All fixes ready at that point ship together, as patch releases of all supported branches.
- The GitHub advisories are published at the same time. There's neither a pre-announcement nor an announcement at all. Instead, embedders who're not part of the Trusted Embedders program are encouraged to subscribe to release notifications, with the release notes containing all the details the current message to `sec-announce@` contains.

### Minimum embargo

Barring exceptional circumstances, vulnerabilities won't be disclosed for at least one business day after a report is opened for them. Concretely, a fix ships in the first release window that starts at least 24 hours after the report was opened, not counting weekends. If the same vulnerability is reported more than once, this is measured from the first report. The minimum embargo gives members of the trusted embedders program time to assess the report and mitigate.

Maintainers can make exceptions in both directions:

- **Shorter**: if a vulnerability is being actively exploited or is already public, maintainers can disclose earlier, including outside the release window.
- **Longer**: reporters and program members can ask for a longer embargo, and maintainers make the call. For requests from reporters, the default is to agree, so as not to discourage anyone from reporting early.

## Trusted embedders program

Program members get access to every vulnerability report filed through GitHub the moment it's opened (modulo automation delay). This lets them start assessing and mitigating right away, potentially before any Wasmtime maintainer has seen the report, e.g. because it came in outside maintainers' working hours.

### Eligibility and joining

Membership is at the discretion of Wasmtime maintainers. As guidance, the invitation to join will state that the program is meant for organizations that use Wasmtime in production, with public evidence of that use for maintainers to evaluate. Where that evidence can't be made public, applicants are encouraged to reach out to maintainers and share it privately.

Maintaining a project like Wasmtime requires a lot of effort and investment, so we additionally ask that applicants include information about how they're helping to make Wasmtime development sustainable. If applicants aren't able to provide this information (e.g. because they're not in a position to provide the help itself), we ask that applicants explain the circumstances preventing them from doing so.

To apply, organizations send an email to wasmtime-security@bytecodealliance.org, stating that they agree to the obligations listed below.

There's no limit on the number of members.

### Access

Each member organization nominates one or more individuals, whose affiliation with the member organization must be public on GitHub. Their GitHub accounts are added to a dedicated GitHub team. A private repository lists member organizations and the accounts nominated by each of them, and serves as the source of truth for the team's membership.

A bot adds the team to every new private vulnerability report in scope (see below) as soon as it's opened. This gives members access to the report, the discussion on it, and the private fork associated with the report.

A daily job checks that the affiliation of every team member is still public. If one isn't, it sends a notification to a private Zulip channel, so maintainers can follow up and remove access if needed. Members must also tell maintainers when a nominated individual leaves the organization or no longer needs access.

Members see all reports, including ones that turn out to be invalid or duplicates. It's up to each member whether to start their own triage right away, or to wait until maintainers have accepted a report.

### Obligations

Members agree to:

- Keep all information about a vulnerability confidential until its disclosure, and share it within their organization only on a need-to-know basis.
- Only apply mitigations that don't reveal anything about the vulnerability. Private mitigations are fine, including deploying patched builds of Wasmtime on infrastructure they operate. Public mitigations are fine only if they give nothing away: pausing sign-ups is ok, announcing that a certain feature is disabled due to a security issue isn't, unless approved by Wasmtime maintainers.
- Not distribute patched builds or source code before disclosure.

Breaking these rules can result in a warning or immediate removal from the program, at maintainers' discretion.

## Changes for reporters

Wasmtime's security policy will state up front that reports filed through GitHub's private vulnerability reporting are shared with program members immediately. There's no opt-out for these reports. Reporters who want more private handling can instead email wasmtime-security@bytecodealliance.org and ask for it, with maintainers deciding how to handle the report.

## Scope

This applies to Wasmtime, including Cranelift, and to Bytecode Alliance projects Wasmtime depends on, such as wasm-tools or regalloc2. The bot covers private vulnerability reports in all of these repositories.

As is already the case for Cranelift, an issue in one of these projects is only treated as a security vulnerability under this process if it creates a vulnerability in Wasmtime.

The program might be extended to other projects later.

## Process changes

Once this RFC is accepted, the [Wasmtime vulnerability runbook](https://docs.wasmtime.dev/security-vulnerability-runbook.html) will be updated to replace the pre-announcement and opt-in advance notice steps, and the [Bytecode Alliance disclosure policy](https://bytecodealliance.org/security#disclosure-policy) will be updated accordingly.

Apart from the bot, the daily affiliation check, and the private membership repository described above, this doesn't depend on changes to Wasmtime's tooling. Integrating multiple patches into a single release is somewhat cumbersome today, and a private integration repository that can run full CI would help with that. That's a separate effort, though.

## No public membership

Membership in the program isn't public. This mitigates the risk of bad actors trying to identify and attack weak points in a public list.

## A low bar for membership

Several projects run pre-disclosure programs with published criteria and establish a fairly high bar for membership. For details, see [prior-art](#prior-art) below.

Many of the criteria typically used are built around categories that don't map well to Wasmtime: there's no equivalent of OS distributions, and embedders range from large platforms to small but security-critical deployments. Objective criteria would either exclude legitimate embedders or be easy to meet for anyone. This RFC instead leaves membership to maintainers' judgment, with published guidance on what the program is for.

This does mean that the bar for joining is fairly low, and a bad actor could try to get access to unfixed vulnerabilities by joining. Several things limit that risk: maintainers evaluate every application; nominated individuals' affiliation must be public and is checked daily, while membership in the program itself is private; members can be removed immediately; and the default embargo is only one business day. And as stated above, given that LLM-based audits are increasingly the source of reports, bad actors are increasingly likely to find the same vulnerabilities on their own anyway.

## Prior art

- [Xen](https://xenproject.org/developers/security-policy/) has published eligibility categories (hosting providers, large-scale users, vendors, distributions), with size thresholds as rules of thumb. Applications go to a public mailing list. Members get advisories and patches once those exist, usually two working weeks before publication, and may deploy fixes during the embargo if the security team permits it, which it normally does.
- [linux-distros](https://oss-security.openwall.org/wiki/mailing-lists/distros#membership-criteria) admits actively maintained OS distributions with a public track record, discussed in public and vouched for by existing members. Reporters share issues once fixes exist, with a maximum embargo of 14 days. Deploying fixes during the embargo is only allowed for maximally non-revealing changes in rare cases.
- [Kubernetes' private distributors list](https://github.com/kubernetes/committee-security-response/blob/main/private-distributors-list.md#membership-criteria) admits certified distributions with a public track record, via public application and vouching. Its [embargo policy](https://github.com/kubernetes/committee-security-response/blob/main/private-distributors-list.md#embargo-policy) explicitly allows deploying patched, fully-hosted components before disclosure.
- [OpenSSL](https://openssl-library.org/policies/general/security-policy/) pre-notifies OS distributions and some other organizations at its own discretion, usually two weeks before a release, and may stop notifying organizations that leak.
- [Go](https://go.dev/doc/security/policy) has no pre-disclosure list and pre-announces security releases publicly three to seven days in advance, similar to Wasmtime's current process.


# Alternatives considered
[alternatives-considered]: #alternatives-considered

Some considered and rejected alternatives to the RFC's proposal as a whole or individual aspects of it:

## Keep the current process, or shorten the waiting period

A fixed waiting period only helps if attackers don't already know about the vulnerability. With LLM-based audits being the most likely way vulnerabilities are found, that can't be assumed anymore. Shortening the period reduces the cost, but keeps the signal a pre-announcement sends, and still leaves embedders without any information until a fix is ready.

Embedders who aren't members lose the few days' notice a pre-announcement gives them today. That notice only told them when to expect a release, not what it fixes. Getting fixes out sooner outweighs that, and any embedder using Wasmtime in production can apply to join the program.

## Release immediately, without a minimum embargo

This would get fixes out fastest, but leave embedders no time to respond: the first they'd hear of a vulnerability might be its public disclosure. One business day is the shortest period that reliably gives members in all time zones a chance to act. Maintainers can still disclose earlier when that's warranted, e.g. in case of active exploitation.

Additionally, while the premise of this RFC is a high likelihood that bad actors learn about vulnerabilities in a similar timeframe to us, and thus that there might not be a time window in which it's not exploitable, entirely removing the embargo would turn that into a certainty, which seems strictly worse.

## Release fixes for `main` first

Releasing a fix for `main` before backports are ready would disclose the vulnerability to users of all other supported branches without a fix being available. All supported branches are always patched together.

## Only share reports once a fix exists, or once they're accepted

This is what most existing pre-disclosure programs do, and it reduces noise for members. It also removes most of the benefit: members couldn't start mitigating before maintainers have triaged a report or developed a fix. Instead, members see everything and decide for themselves when to start their own triage. Offering a second, "accepted reports only" list is listed as an open question below.

## Use a mailing list instead of GitHub

A mailing list would work for sharing reports, but wouldn't give members access to the advisory discussion or the private fork, and would split the conversation across two places. GitHub private vulnerability reporting is already how Wasmtime receives and handles reports, so the program builds on it.

# Open questions
[open-questions]: #open-questions

- **Low-severity fixes**: should these go out in the daily releases as well? The proposal is to bundle them into a weekly release, but to include them in an earlier release if one happens for a higher-severity fix. OpenSSL does something similar, bundling low-severity fixes into a weekly summary.
- **One list or two**: should there be a second list that only gets access to reports once maintainers have accepted them? That would reduce noise for members who don't want to do their own triage, at the cost of less time to respond and more administration for maintainers.
- **Release window**: what's the exact time window for daily releases? This doesn't need to be decided as part of the RFC, and can be documented in the runbook.
- **Contributions from members**: members have access to the private fork, so they could help with analysis and fixes. Should that be explicitly encouraged?
