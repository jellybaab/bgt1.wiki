Welcome to the bgt1 wiki!

This is a project I did for a test. Hopefully, it can be of use to others. It still needs a lot of help before it can be a general use utility. For example:

* The keyring uses a local encrypted file backend since I was running it on a headless Linux machine at AWS, but it can always point to a more robust keychain.
* The entropy of the seed probably could be improved? Maybe?
* It also could use some error handling. Sorry.
* The install script needs some beefing to run on Debian-based and other distros as well.
* Right now I have pip installing globally instead of via pyvenv.
* Globals / configs could be a little more consistent, and broken out.
* The create_hd() is pinned to BTC. That should be more flexible.
* Documentation is cryptic.
* Maybe add a -v / --verbose flag and a --use_production (servers) flag
* More commands

