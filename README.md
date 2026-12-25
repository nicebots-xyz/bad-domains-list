# Bad Domains List

A blocklist of domains observed in image-based crypto-casino scams impersonating public figures.

The campaign spreads through Discord and similar platforms using fabricated social-media posts, fake celebrity endorsements, and fake withdrawal confirmations. The images direct victims to disposable gambling domains. Some variants contain only an image or an image URL, allowing them to evade text- and keyword-based moderation.

## Use the list

### uBlock Origin

<a href="https://subscribe.adblockplus.org/?location=https%3A%2F%2Fraw.githubusercontent.com%2Fnicebots-xyz%2Fbad-domains-list%2Fmain%2Fcrypto-casino.txt&amp;title=NiceBots%20Crypto%20Casino%20Scams"><img src="assets/add-to-ublock-origin.svg" alt="Add to uBlock Origin" height="44"></a>

Click the button with uBlock Origin installed, then select **Subscribe** on the page that opens. uBlock Origin keeps the list updated automatically.

If nothing opens, go to **Filter lists → Import…** in the uBlock Origin dashboard and paste this URL:

```text
https://raw.githubusercontent.com/nicebots-xyz/bad-domains-list/main/crypto-casino.txt
```

### Other tools

Download the latest version for a moderation bot, DNS filter, or script:

```sh
curl -fsSLO https://raw.githubusercontent.com/nicebots-xyz/bad-domains-list/main/crypto-casino.txt
```

## Format

[`crypto-casino.txt`](crypto-casino.txt) is a plain text file with one lowercase domain per line, sorted alphabetically, with no duplicates, URL schemes, paths, or wildcards.

## Important limitations

- Treat these domains as indicators, not proof of who operates the campaign.
- Shared registrars, nameservers, CDNs, or IP addresses do not by themselves establish common ownership or implicate the service provider.
- Domains may expire, be suspended, change ownership, or stop resolving. A domain remaining in this historical list does not mean it is currently active.
- False positives are possible. Review the list before enforcing it in a high-impact environment.
- Do not visit suspected domains directly. Investigation should use an isolated environment and appropriate network safeguards.

## Contributing

[Open an issue](https://github.com/nicebots-xyz/bad-domains-list/issues/new) to propose an addition, correction, or removal. External pull requests are not accepted.

Include reproducible evidence connecting the domain to this campaign, such as:

- a redacted screenshot
- message context
- archival or registration data

Do not include victims' personal information, credentials, or other sensitive material.

## Disclaimer

This repository is provided for abuse prevention, moderation, and security research. Inclusion identifies a domain observed in the documented scam campaign; it is not a claim about the conduct of a registrar, hosting provider, CDN, or any unrelated current or future domain owner.

## License

Copyright NiceBots.xyz. Released under [The Unlicense](LICENSE).
