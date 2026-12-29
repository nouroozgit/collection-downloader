# Repository guidance

## Default build and artifact delivery (Damavand-first)

Damavand is the owner's preferred build infrastructure. This repository is public: never run its code or public pull requests on the private Damavand runner directly. Before using Damavand for owner-requested artifacts, obtain a separately approved private build path with trusted revision verification. Preserve current signing and verification, never return an old output, and report any missing private registration rather than silently using hosted runner minutes. Do not deploy production just to build an artifact.
