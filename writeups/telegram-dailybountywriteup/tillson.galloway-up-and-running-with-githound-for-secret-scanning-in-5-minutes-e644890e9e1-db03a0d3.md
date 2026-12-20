# Up and Running with GitHound for secret scanning in 5 minutes

- **Source URL:** https://medium.com/@tillson.galloway/up-and-running-with-githound-for-secret-scanning-in-5-minutes-e644890e9e16?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821173335/https://medium.com/@tillson.galloway/up-and-running-with-githound-for-secret-scanning-in-5-minutes-e644890e9e16
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10496 (id 10496)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Up and Running with GitHound for secret scanning in 5 minutes

**Get GitHound 3.0 at https://github.com/tillson/git-hound**

GitHound is a GitHub recon tool that uses GitHub Code Search API to find secrets (and other sensitive information) across GitHub. This article serves as a reference guide on how to set up GitHound. This guide is for v3.1 (latest as of August 2025), but should work for the foreseeable future.

# Why GitHound?

If you have never heard of GitHound, here’s a quick overview of GitHound’s use case versus other secret scanning tools you may have heard of.

TruffleHog ([https://github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog)) and GitLeaks ([https://github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)) take as input a repo or an org, and allow you to scan them. This helps you do deep scans of a particular target you know of (e.g., the “Uber” GitHub org or “all users with ‘Yahoo’ in their username”), but this misses some true positive secrets that cannot be easily found. Using dorks also unlocks a bug bounty search strategy I like to call *breadth-first*, a topic I discussed more in [https://tillsongalloway.com/finding-sensitive-information-on-github/](https://tillsongalloway.com/finding-sensitive-information-on-github/).

Another tool, GitGrabber ([https://github.com/hisxo/gitGraber](https://github.com/hisxo/gitGraber)) also finds dorks, but uses Python. GitHound uses Go, so it can search repos and commits faster.

Ok, ok, lets get to the actual guide.

# Downloading GitHound

GitHound is written in Go, so you run it as a compiled binary.

To download, visit the **Releases** page on GitHub ([https://github.com/tillson/git-hound/releases](https://github.com/tillson/git-hound/releases))

Here, you should download the version of GitHound appropriate for your operating system.

Press enter or click to view image in full size

We try to cover most common operating systems, but we will likely miss some. If your operating system is not here, you should file an issue at [https://github.com/tillson/git-hound/issues](https://github.com/tillson/git-hound/issues) so we can add it to the compile list. To get started immediately, you will need to install Go ([https://go.dev/doc/install](https://go.dev/doc/install)) and compile it from source. This can be accomplished by downloading the “Source code” zip and accessing it over the command line (e.g., with `cd [download_directory]` on Mac/Linux or `dir [download_directory]` on Windows). From here, if Go is installed correctly, you can run `go run .` to run GitHound. You can run `go build .` to build a new GitHound binary, or `go install .` to be able to call it from any directory. Alternatively, you can add the binary to your $PATH variable so that you can call the `git-hound` binary from anywhere (linux/mac: [https://stackoverflow.com/questions/22465332/setting-path-environment-variable-in-macos-permanently](https://stackoverflow.com/questions/22465332/setting-path-environment-variable-in-macos-permanently)).

You can test whether the binary is built by running `./git-hound` or `git-hound`, depending on how you installed GitHound. If the installation worked, you should see something like this:

Press enter or click to view image in full size

# Setting up config.yml

GitHound requires that you put a config.yml either in your current folder or in`~/.githound/config.yml` folder (where `~` is your current user’s home directory). You could also pass it to GitHound using`--config-files`. The config requires a **GitHub Access Token**, which you can generate at [https://github.com/settings/tokens](https://github.com/settings/tokens). The access token does not require any permissions beyond the default (i.e., no private data/repos).

Here is an example `config.yml`:

```
# DO NOT CHECK YOUR ACCESS TOKEN INTO GIT!
github_access_token: "API_TOKEN_HERE"
```
Now, you’re ready to go!

# Running GitHound

You can feed GitHub search queries into GitHound in two ways:

`cat "AKIA amazonaws.com" | git-hound``git-hound --query "AKIA amazonaws.com"`
*Note that the GitHub Search API does not support parentheses, so these are not supported by GitHound.*

You will probably find it useful to use `--json` , which outputs GitHound as JSON instead of plaintext:

`cat "AKIA amazonaws.com" | git-hound``git-hound --query "AKIA amazonaws.com"`
`--dig` and `--dig-commits` run deep searches of the repos related to the GitHub Code Search findings:

```
cat "AKIA amazonaws.com" | git-hound --dig-files
cat "AKIA amazonaws.com" | git-hound --dig-files --dig-commits
```
Finally, `--dashboard` pipes your results to a free web UI hosted by [https://githoundexplore.com](https://githoundexplore.com/)

`cat "AKIA amazonaws.com" | git-hound --dashboard`
# Wrap-up

We hope this guide was helpful. If you have any further questions, don’t hesitate to ask on [https://github.com/tillson/git-hound/issues](https://github.com/tillson/git-hound/issues) or [https://githoundexplore.com/contact](https://githoundexplore.com/contact).
