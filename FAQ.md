# STS Design FAQ

Why this and not that?

# Design

## Why XML? Why not JSON? Why not ARF?
We chose XML to hew closely to DMARC reporting.  JSON is another reasonable option and, in particular, aligns nicely with [CSP](https://en.wikipedia.org/wiki/Content_Security_Policy#Reporting) and [HPKP](https://en.wikipedia.org/wiki/Content_Security_Policy#Reporting) reporting. [ARF](https://tools.ietf.org/html/rfc5965) is a bit less ideal because it's a flat key/value list; representing a nested list of something like `{MX hostname: [error list]}` is hard. ARF is also primarily used on a per-message basis, whereas STS reports are summaries over time.

## In WebPKI mode, why do we even need a special DNS record?

We could simply always fetch `https://example.com/.well-known/sts-policy` to determine if a policy exists. If we do so, however, we would run into two problems:

1. Repeatedly fetching a non-existent URI for domains that have no STS policy.
2. Repeatedly fetching a failing policy on delivery failures. Since we specify senders to check for a new policy in the case of policy failures ("Policy Application" in the draft), every policy failure would, in a naive implementation, result in a new policy fetch.

In these two cases, the HTTPS endpoint (if any) would have to handle one-query per SMTP delivery. Domains with a small HTTPS presence may not be able to handle this traffic. 

The obvious solution to this is to provide some sort of "TTL" on the policy, so that senders can (in cases #1 or #2 above) cheaply check for the existence of a policy and whether it has been refreshed. #2 is addressable by adding a TTL to the STS policy itself, but #1 is not. Fortunately, DNS has exactly this property, including for `NXDOMAIN` responses, and is thus ideal for this case. 

So *tl;dr*: In WebPKI mode, DNS is used to transmit a) STS policy existence and b) STS policy currency.

## In WebPKI mode, why does the TXT record have to contain the policy?

It doesn't, but (as described above) it has to contain an indicator of whether the currently cached policy is current to avoid repeated HTTPS requests to the policy HTTPS URI. This could be done by a TXT record that contained a policy version (timestamp, version number, hash value, or nonce). Whether any of these schemes are easier than simply embedding the policy text itself--which would be necessary in the DNSSEC-authenticated case anyway--is not so clear to me.

## In WebPKI mode, why should the policy be hosted at a host or subdomain of the policy domain? Why should it not be?

We have considered three use-cases for ‘example.com’ to host its policy:

1. The policy is always at https://example.com/.well-known/sts-policy (i.e. top-level domain with URI path)
2. The policy is always at https://sts_policy.example.com/current (i.e. 2nd-level subdomain)
3. The policy is always at https://policy.sts.example.com/current (i.e. a 3rd-level subdomain)

There are two considerations here:
a. Making it easy for domains to host the policy, even if their primary ("naked domain") HTTP/S presence goes somewhere outside of their control. 
b. Ensuring that domains who allow untrusted users to control hosts or subdomains are not put at risk. For example, tumblr.com or dyndns.org allow untrusted users to register arbitrary subdomains; could a user register "sts_policy.dyndns.org" and thus serve a valid (and potentailly DoS-inducing) policies.

The risk in (b) is of turning a transient DNS-injection DoS into a long-lived DoS due to policy caching. However, note that this is only possible in the case where the attacker can also serve HTTPS traffic with a cert for example.com. Moreover, if an attacker can do this, the specifics of DNS policy may not matter much; since the attack already presupposes attacker-controlled DNS responses, we can assume an attacker can inject a new A record for "example.com." 

There is, however, one specific case where the DNS policy may matter, and this is the case where the policy domain serves untrusted content over HTTPS, does so as a "virtual host" using the HTTP/1.1 Host header, and allows users to register "sts_policy.example.com." In this case, the attacker can get around the CA cert restriction but, even with attacker-controlled DNS, the attack depends on the sending domain fetching the policy from "sts_policy.example.com."

Whew! 

We suspect a doubly-nested subdomain (option #3, above) is slightly safer than #2 (for the reduced likelihood that people widely serve content for untrusted nested subdomains) but is as easy to deploy.

## Why not communicate the STS policy "in-channel" as part of the SMTP handshake?

This has two problems:

1. It requires SMTP servers to support STS, which raises the bar for initial "report-only" deployments. Presently, the recipient need never modify their SMTP server, and the sender can do a "report-only" deployment without modifying their SMTP server (as long as it logs sufficient data--DANE or WebPKI certificate validity and TLS status--for later analysis). 
2. It presents problems for policy revocation in the case where a user migrates to an MTA that cannot serve policies.

Issue #2 is a subtle issue, but a critical one for users of hosted mail services. In the case where customer.com is hosted at `stshost.com` and wishes to use STS, `stshost.com` can serve an STS policy during SMTP exchanges. But if customer.com then migrates their hosting to `nonstshost.com`, they have no mechanism to serve the "do not enforce" policy (effectively revoking their earlier policy) because their new host doesn't support STS to begin with! Thus the only safe way for them to migrate is to stop serving a policy and wait until their last-served policy expires! This kind of customer lock-in seems unacceptable to us, though others have suggested that migrating to a host with lesser security should be made difficult.

## How do we expect mail hosting to work?

There are a lot of considerations here, but a few points:
* Providers will probably wish to define the policy for their customers, along the lines of "Copy this TXT record into your DNS" or "serve this .txt file from your webserver." This is similar to [how DKIM is done today](https://support.google.com/a/answer/173535?hl=en&ref_topic=2752442).
* Unlike the DKIM scenario, in the WebPKI case customers will have to copy the policy into both a TXT record and onto their web servers. This is a bit tricky, but the failure scenario is to fail open, so the risks are at least controlled.
* Because of the lack of a way to delegate policies to the host (e.g. for customer.com to delegate its HTTPS-serving to host.com), it's unfortunately tricky for hosts to update the policy without first notifying all of their customers (unless the host is also the DNS or HTTPS host for the customer). 

## What CAs should senders trust?  Will CA trust failures be catastrophic because there's no UI to allow users to override such failures?

We do not specify the set of trusted CAs; this is up to the sender. A frequently mentioned concern with this design is the risk that, unlike with browsers, users will be unable to override trust failures because there is no UI with which to do so. I (editorializing a little) believe this fear to be mostly overstated; modern browsers make it [fairly difficult](https://docs.oracle.com/cd/E24628_01/install.121/e39876/procure_browser_cert.htm) to use untrusted CAs, to the point that this is unlikely to be an acceptable user flow, thus removing it seems of little concern. Conversely, major browsers have, in the past, [successfully](https://blogs.technet.microsoft.com/mmpc/2015/12/17/microsoft-updates-trusted-root-certificate-program-to-reinforce-trust-in-the-internet/) [removed](https://blog.mozilla.org/security/2015/04/02/distrusting-new-cnnic-certificates/) [some](https://security.googleblog.com/2015/10/sustaining-digital-certificate-security.html) CAs, a process that I believe works. So maintaining this flexibility and not specifying a canonical set of trusted CAs is a feature, not a bug.

# Deployment

## How do I host a policy if I don't run a webserver?

Either `a=dnssec` (i.e. DNSSEC-based authentication) or by using a hosting provider who can serve HTTPS for your domain. (For hosting providers, [SNI](https://tools.ietf.org/html/rfc3546#section-3.1) (supported by e.g. Apache) may be a reasonable option.)

## Can I use a self-signed certificate?

In WebPKI mode, this will not work; the policy will not be authenticated by senders who do not trust your certificate. (Unauthenticated policies will be ignored, so mail will continue to flow, but without the security that STS provides.) We do not, however, mandate which CAs will or should be trusted; see ["Which CAs should senders trust?"](https://github.com/mrisher/smtp-sts/wiki/FAQ#what-cas-should-senders-trust--will-ca-trust-failures-be-catastrophic-because-theres-no-ui-to-allow-users-to-override-such-failures).

A policy with `a=dnssec` can, however, be used to enforce a given WebPKI certificate for an MX (as long as the MX has a valid certificate).

## Do I need a new SSL certificate to host a policy?

No. And we do not specify a key usage constraint. We expect policy retrieval to be "standard" [HTTPS](https://tools.ietf.org/html/rfc2818), so anything that validates for the policy URI should be accepted.