
# FAQ

## What is the purpose of `thoroughness: none` and `understanding: none`

Not every Review Proof has to be backed by the actual review. Eg. if a CVE was discovered affecting one of your dependencies, you don't have to actually review the crate to mark it as `rating: dangerous`. If package has a sever functional problems (like performance), you don't have to review it to warn other users about it. Or if you're sure that the package weren't tampered with and is from a trustworthy source, you  might want to mark it as such . As long as you indicate that you actually haven't reviewed it, it allows other people to filter-out such Review Proofs if so they desire.

Similarly, Review Proof with `understanding: none` is more useful than no review at all. You don't have understand the code, to see that at least it isn't obviously malicious. It's better to truthfully and conservatively indicate your understanding, than mislead other people.