# Sukka Ruleset for Surge

This directory mirrors the `List/` directory of [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe/tree/d3b7e535466eea1ecd241168f9b7ab5f41698deb/List) at commit `d3b7e535466eea1ecd241168f9b7ab5f41698deb`. The rule files use the `.list` extension instead of `.conf`. On 2026-12-07, ordinary comments were removed without changing or reordering any active rule lines. Original licensing and attribution notices remain in the files.

- `domainset/`: 10 Surge `DOMAIN-SET` files.
- `non_ip/`: 39 Surge non-IP `RULE-SET` files.
- `ip/`: 21 Surge IP `RULE-SET` files.

## Attribution and licenses

Sukka Ruleset © [Sukka](https://github.com/SukkaW) and contributors. See [the upstream source, build scripts, and notices](https://github.com/SukkaW/Surge) and the individual file headers for attribution and source data.

- The distributed headers of `ip/china_ip.list` and `ip/china_ip_ipv6.list` identify [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/). Their listed sources include [Misaka Network, Inc. (chnroutes2)](https://github.com/misakaio/chnroutes2) and, for IPv6, [gaoyifan/china-operator-ip](https://github.com/gaoyifan/china-operator-ip). The source-project README expressly identifies the IPv4 exception and separately notes the MIT-licensed IPv6 source. All original notices are retained; the [CC BY-SA 2.0 legal code](LICENSE-CC-BY-SA-2.0.html) is included.
- The upstream project generally distributes its rules under [AGPL-3.0](LICENSE-AGPL-3.0.txt). The editable rules and build scripts are available in the upstream source repository linked above. Original rule headers and notices are retained.
