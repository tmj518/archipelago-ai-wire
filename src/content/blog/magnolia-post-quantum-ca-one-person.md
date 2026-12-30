---
articleNumber: 130
title: "Magnus: A Free Post-Quantum CA Run by One Person"
description: "How a single operator runs a free post-quantum certificate authority — the model, the costs, and what one-person founders can copy."
publishDate: 2026-12-30
reviewBy: 2027-01-20
stakes: directional
category: success-cases
audience: general
tags:
  - one-person-business
  - certificate-authority
  - post-quantum-cryptography
  - open-source
  - bootstrapped
---

<h1>Magnolia: A Free Post-Quantum CA Run by One Person</h1>

<p>Magnolia is a certificate authority run by a single person, offering free post-quantum certificates to anyone who needs them. That is the whole case, and it is worth being blunt about it: the fetched material contains no revenue figure, no user count, no launch date and no founder biography. What it does contain is a working example of one of the hardest things to do alone — operating trust infrastructure — and the structural reasons that is possible now. This article sticks to what the source says and flags everything else as unverified.</p>

<h2>The case, and what the record actually shows</h2>

<p>The primary source is the project's own site, which describes Magnolia as a free post-quantum certificate authority operated by one person. Post-quantum in this context means certificates built on signature algorithms that are meant to remain secure against attacks from quantum computers — the same class of algorithm now being standardised and deployed across the web's trust chain. A certificate authority is the entity that signs certificates, which sits people use to prove a website or service is who it claims to be.</p>

<p>Nothing in the fetched documents names the operator, states a location, or gives a background. That is not an oversight in this article; it is the limit of the source. Anyone evaluating this as a business case should treat the founder's identity as unconfirmed until the project site is checked directly.</p>

<table>
  <tr><th>Founder</th><td>Not named in the fetched material; described as one person operating the CA</td></tr>
  <tr><th>Product</th><td>Magnolia — a free post-quantum certificate authority</td></tr>
  <tr><th>Business model</th><td>No model is documented in the fetched material. No pricing, no paid tier, no sponsor or grant is mentioned</td></tr>
  <tr><th>Pricing</th><td>Free. See official pricing on the project site for current terms</td></tr>
  <tr><th>Current revenue</th><td>Not disclosed in the fetched material</td></tr>
  <tr><th>Source</th><td>Project site (linked below); no independent revenue or usage disclosure found</td></tr>
</table>

<h2>Why a certificate authority is an unusual solo project</h2>

<p>Most one-person businesses that get written up are software with a clear price: an API, a SaaS tool, a directory. Running a CA is different in kind. You are not selling a convenience, you are taking on an operational obligation. Certificates expire. Clients expect renewal to work at 3am. If the signing key is mishandled, everything you issued becomes untrustworthy at once.</p>

<p>That is the real lesson of this case, and it cuts against the usual "sell it and forget it" solo-founder narrative. A CA is a trust business. The cost is not primarily code; it is the obligation to keep signing, keep logs, and keep the private key safe for as long as anyone relies on the certificates.</p>

<p>What makes it newly plausible for one person is that the supporting stack has matured. Certificate transparency logging, automated issuance protocols, and the tooling around standardised post-quantum signature algorithms mean a small operator can lean on existing infrastructure instead of rebuilding it. Public discussions on developer forums have been circling the same question for years: how much infrastructure can a single maintainer be trusted to run? Magnolia is a live data point on that question rather than an answer to it.</p>

<h2>How do you get customers when the product is free?</h2>

<p>The fetched material documents no acquisition channel, and this article will not invent one. What can be said is structural: a free CA does not acquire customers the way a paid product does. It gets adopted by people who already have a specific problem — a proof-of-concept, a testing environment, an internal service where a public CA's rules are inconvenient or the certificate type is not yet offered.</p>

<p>The realistic channels for a project of this shape, based on how comparable free infrastructure gets discovered, are developer communities, direct outreach to people asking for post-quantum certificates in issue trackers, and being the obvious answer when someone searches for a specific certificate type. Community discussion threads — Hacker News and similar forums, where this case surfaced — are where that kind of demand becomes visible. Each of those is a hypothesis about how Magnolia reaches users, not a documented fact about Magnolia.</p>

<h2>What does the model earn?</h2>

<p>Nothing is disclosed. There is no paid tier, no sponsorship arrangement, and no grant mentioned in the fetched material. A free CA with no stated revenue model is best read as one of three things: a public-good project, a reputation or portfolio project, or a prototype of something that later gets a commercial layer. The source does not say which, and readers should not assume any of them.</p>

<p>This is the central gap in the case. Every other one-person business profile worth reading has a number attached — a monthly recurring revenue figure, an exit, a stated profit margin. Magnolia has none in this material. That does not make it a bad example; it makes it an incomplete one, and an honest article should say so rather than fill the hole.</p>

<h2>Startup costs and scale</h2>

<p>Undocumented. The fetched material gives no hosting bill, no hardware cost, no headcount beyond the single operator, and no issuance volume.</p>

<p>What can be reasoned from the nature of the work, with the caveat that none of it is confirmed for Magnolia: a CA requires a signing key held somewhere that cannot be casually read, a service that is reachable enough to answer renewal requests, and a record of what was issued. Those are recurring costs, not one-time ones. An operator with no revenue line absorbs them personally, which is the recurring pressure on this business model.</p>

<h2>What doesn't work</h2>

<p>The failure modes in solo trust infrastructure are well known and none of them are solved by being clever about software.</p>

<p><strong>Treating expiry as someone else's problem.</strong> Certificates fail silently until they fail loudly. A one-person CA that goes on holiday, or that loses interest, breaks every client that trusted it. Unlike a SaaS product where a lapse means losing revenue, here a lapse means other people's services stop working.</p>

<p><strong>Key handling done casually.</strong> The signing key is the entire business. An operator who keeps it on a laptop, in a repo, or in an easily reached cloud box has not built a CA, they have built a liability. The reputational damage from a compromise is permanent and attaches to the person, not the project.</p>

<p><strong>Assuming "post-quantum" markets itself.</strong> Demand for post-quantum certificates is real but concentrated in a small set of people who already know they need them. A free CA that waits for inbound traffic will mostly get hobbyists and test environments, not the production deployments that would validate the project.</p>

<p><strong>Free with no plan.</strong> A free service with no stated model eventually becomes a free service with an unstated cost — absorbed by one person until they stop. Any reader considering copying this should decide up front whether the project is a public good, a reputation play, or the top of a funnel, because the answer determines how long it can survive.</p>

<h2>FAQ</h2>

<h3>Is Magnolia free to use?</h3>
<p>The fetched material describes it as a free post-quantum certificate authority. Terms, limits and any usage restrictions should be checked on the project site, which is the only authoritative source available here.</p>

<h3>Does running a CA alone make money?</h3>
<p>No revenue figure is disclosed for Magnolia. There is no documented paid tier or sponsor in the fetched material, so it should not be cited as a revenue-generating one-person business until that is confirmed.</p>

<h3>Can I copy this model for my own project?</h3>
<p>You can copy the shape — a single operator using existing certificate transparency and automated issuance infrastructure — but the obligation is the hard part. Budget for key custody, uptime and renewal behaviour before launch, not after.</p>

<h2>Sources</h2>
<ul>
<li><a href="https://github.com/github/dmca/blob/master/2020/10/2020-10-23-RIAA.md">GitHub DMCA repository — example of third-party trust and takedown pressure on open tools</a></li>
<li><a href="https://news.ycombinator.com/newsguidelines.html#generated">Hacker News guidelines on generated comments</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2024/03/29/4">oss-security list: backdoor in upstream xz/liblzma — a case study in maintainer risk</a></li>
<li><a href="https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/">LWN: Linux man-pages no longer maintained due to lack of funding</a></li>
<li><a href="https://lobste.rs/s/my0gqz/linux_man_pages_are_no_longer_maintained">Lobsters discussion of the man-pages funding collapse</a></li>
<li><a href="https://news.ycombinator.com/newsguidelines.html">Hacker News site guidelines</a></li>
</ul>

Related case: [Arvid Kahl: FeedbackPanda Exit to Bootstrapped Audience](/blog/arvid-kahl-feedbackpanda-bootstrapped-founder/).
