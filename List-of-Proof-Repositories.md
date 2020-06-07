To help people bootstrap and find other users reviewing crates, we collect links to Proof Repositories. Feel free to add yours.

Use `cargo crev repo fetch url <url_to_public_proof_repo>` subcommand to import. 

## Rust reviews on web.crev.dev

A comprehensive list of all repos is here: <https://web.crev.dev/rust-reviews/authors/>  
Click on the author's name to open more details, including the commands to fetch the repo and add author to trusted.  
<a href="https://web.crev.dev/rust-reviews/authors"><img src="https://user-images.githubusercontent.com/31509965/83480917-27fd3780-a4ba-11ea-86c2-eace5ce04cdf.png" width="350">  <img src="https://user-images.githubusercontent.com/31509965/83481034-609d1100-a4ba-11ea-864b-1727689b2ae6.png" width="270">  
</a>
The list fetches regularly from auto-crev-proofs: automated repo collection.  
When a repo is added to auto-crev-proofs in one hour it will be also in rust-reviews.  

## List of repositories

<!-- URLs are wrapped as code to help copy'n'pasting, since GitHub removes the https:// prefix -->

* `https://gitlab.com/crev-dev/auto-crev-proofs` # [link](https://gitlab.com/crev-dev/auto-crev-proofs) - automated repo collecting other IDs and trusting them with `level: none` **RECOMMENDED quick way to discover a lot of other users**
* `https://github.com/dpc/crev-proofs` # [link](https://github.com/dpc/crev-proofs)
* `https://github.com/oherrala/crev-proofs` # [link](https://github.com/oherrala/crev-proofs)
* `https://github.com/Canop/crev-proofs` # [link](https://github.com/Canop/crev-proofs)
* `https://github.com/Mark-Simulacrum/crev-proofs` # [link](https://github.com/Mark-Simulacrum/crev-proofs)
* `https://github.com/kornelski/crev-proofs` # [link](https://github.com/kornelski/crev-proofs)
* `https://gitlab.com/KonradBorowski/crev-proofs` # [link](https://gitlab.com/KonradBorowski/crev-proofs)
* `https://github.com/BurntSushi/crev-proofs` # [link](https://github.com/BurntSushi/crev-proofs)
* `https://github.com/qnighy/crev-proofs` # [link](https://github.com/qnighy/crev-proofs)
* `https://github.com/programmerjake/crev-proofs` # [link](https://github.com/programmerjake/crev-proofs)
* `https://github.com/kpcyrd/crev-proofs` # [link](https://github.com/kpcyrd/crev-proofs)
* `https://github.com/MaulingMonkey/crev-proofs` # [link](https://github.com/MaulingMonkey/crev-proofs)
* `https://gitlab.com/phgsng/crev-proofs` # [link](https://gitlab.com/phgsng/crev-proofs)
* `https://github.com/vorner/crev-proofs` # [link](https://github.com/vorner/crev-proofs)
* `https://github.com/zoechi/crev-proofs` # [link](https://github.com/zoechi/crev-proofs)
* `https://github.com/dbrgn/crev-proofs` # [link](https://github.com/dbrgn/crev-proofs)
* `https://github.com/HeroicKatora/crev-proofs` # [link](https://github.com/HeroicKatora/crev-proofs)
* `https://github.com/niklasf/crev-proofs` # [link](https://github.com/niklasf/crev-proofs)
* `https://github.com/LucianoBestia/crev-proofs` # [link](https://github.com/LucianoBestia/crev-proofs)
* `https://github.com/jhpratt/crev-proofs` # [link](https://github.com/jhpratt/crev-proofs)
* `https://github.com/roblabla/crev-proofs` # [link](https://github.com/roblabla/crev-proofs)
* `https://github.com/tokcum/crev-proofs` # [link](https://github.com/tokcum/crev-proofs)


Additionally, we now get [a list of all people who forked the `crev-proofs` template on GitHub](https://github.com/crev-dev/crev-proofs/network/members) (and [on GitLab](https://gitlab.com/crev-dev/crev-proofs/-/forks)).

# Pre-v0.6 repositories

In version 0.6 we've changed cryptographic primitives into more inter-operable ones. Unfortunately this means that old identities are now invalid. Use `cargo crev import proof` to mass-convert old reviews to new identity. Eg.

```
cd ~/.config/crev/proofs
read -sr CREV_PASSPHRASE && cat (find . -name '*.proof.crev' -type f) | cargo crev import proof
```

The following links will probably lead to reviews created by old-format IDs. Please move them above once they have been converted.

* `https://framagit.org/antoyo/crev-proofs` # [link](https://framagit.org/antoyo/crev-proofs)
* `https://github.com/hirschenberger/crev-proofs` # [link](https://github.com/hirschenberger/crev-proofs)
* `https://github.com/Detegr/crev-proofs` # [link](https://github.com/Detegr/crev-proofs)
* `https://github.com/repi/crev-proofs` # [link](https://github.com/repi/crev-proofs)
* `https://github.com/bjorn3/crev-proofs` # [link](https://github.com/bjorn3/crev-proofs)
* `https://github.com/vi/crev-proofs` # [link](https://github.com/vi/crev-proofs)
* `https://github.com/mglax/crev-proofs` # [link](https://github.com/mglax/crev-proofs)
* `https://github.com/sgeisler/crev-proofs` # [link](https://github.com/sgeisler/crev-proofs)
* `https://github.com/otavio/crev-proofs` # [link](https://github.com/otavio/crev-proofs)
