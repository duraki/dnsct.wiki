Welcome to the dnsct wiki!

## What is Certificate Transparency?
> Certificate Transparency is a Google‘s project that aim to eliminate these flaws by providing an open framework for monitoring and auditing SSL certificates.

## What is dnsct?
> dnsct is an Certificate Transparency abuser to create wordlist enumerated via DNS cert provided by the root.

## How it works?

* By abusing DNS Certificate and CT
* By abusing prior wordlist via translation (ie. jhaddix english -> dnsct croatian, or [SecList//...//Other])

## End result
> The end result is custom subdomain wordlist. We can then use gobuster to evaluate valid subdomain(s) on the target.

References:
* https://github.com/internetwache/CT_subdomains
* https://github.com/ninoseki/crtsh