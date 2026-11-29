<img src="assets/logo.png" width="112" height="112" alt="Blyx penguin comparing departure and arrival clocks along a packet route.">

# TransitSpan

Summarize observed packet transit differences and arrival reorderings. This Blyx library is part of the networking and cache control collection.

Absolute one-way delay depends on clock alignment. Changes in transit can still reveal jitter when the clock offset is stable. [IETF RFC 3550, interarrival jitter](https://www.rfc-editor.org/rfc/rfc3550.html#appendix-A.8)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-transitspan](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-transitspan.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-transitspan)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-transitspan.git
cd blyx-transitspan
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-transitspan) · [Package page](https://www.blyx-lang.space/packages/transitspan) · [Handbook](https://doc.blyx-lang.space/guide/cormorant)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-transitspan.git vendor/transitspan
```

```blyx
use vendor::transitspan::transitspan;

fn main() {
    let sent = [0, 10, 20];
    let arrived = [4, 18, 22];
    let result = transitspan_profile(sent, arrived);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
2
8
0
```

## API

`transitspan_profile(sent, arrived)`

Returns [minimum arrival minus send, maximum, backward arrival steps]. Times use the same tick unit and a stable offset between clocks. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| sent | Vector of values, each a exact signed integer |
| arrived | Vector of values, each a exact signed integer |

## In use

[Cormorant](https://github.com/Rahulchaube1/blyx-cormorant) uses this module to separate variation in packet delivery from a constant difference between clocks.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-transitspan/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). Read the [artwork notice](assets/NOTICE.txt) for credits.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).
