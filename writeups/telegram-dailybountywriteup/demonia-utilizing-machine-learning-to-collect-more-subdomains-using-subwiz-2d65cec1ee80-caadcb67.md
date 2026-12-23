# Utilizing machine learning to collect more subdomains using subwiz

- **Source URL:** https://medium.com/@demonia/utilizing-machine-learning-to-collect-more-subdomains-using-subwiz-2d65cec1ee80?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241220095733/https://medium.com/@demonia/utilizing-machine-learning-to-collect-more-subdomains-using-subwiz-2d65cec1ee80
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8233 (id 8233)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Utilizing machine learning to collect more subdomains using subwiz

I recently came across a new recon tool called “subwiz” by [hadriansecurity](https://github.com/hadriansecurity), It’s simply a tool that utilizes machine learning to *predict* subdomains for a target based on subdomains that you already found

I been using it for a while since it got released, and I love it so far, I would get around 14–26 more subdomains on my recon data for targets that already have a small scope, just using subwiz on subdomains I already collected, and trust me that’s way more than good, with that said I will guide you through the process of using subwiz to get the best results.

# Installing subwiz:

`pip install subwiz`
# Subwiz usage:

“Subwiz” itself is pretty simple to use, there isn’t much arguments we need to worry about as you can see

```
usage: cli.py [-h] -i INPUT_FILE [-o OUTPUT_FILE] [-n NUM_PREDICTIONS]
              [--no-resolve] [--force-download] [-t TEMPERATURE]
              [-d {auto,cpu,cuda,mps}] [-q MAX_NEW_TOKENS]
              [--resolution_concurrency RESOLUTION_LIM]
options:
  -h, --help            show this help message and exit
  -i INPUT_FILE, --input-file INPUT_FILE
                        file containing new-line-separated subdomains.
                        (default: None)
  -o OUTPUT_FILE, --output-file OUTPUT_FILE
                        output file to write new-line separated subdomains to.
                        (default: None)
  -n NUM_PREDICTIONS, --num_predictions NUM_PREDICTIONS
                        number of subdomains to predict. (default: 500)
  --no-resolve          do not resolve the output subdomains. (default: False)
  --force-download      download model and tokenizer files, even if cached.
                        (default: False)
  -t TEMPERATURE, --temperature TEMPERATURE
                        add randomness to the model, recommended ≤ 0.3)
                        (default: 0.0)
  -d {auto,cpu,cuda,mps}, --device {auto,cpu,cuda,mps}
                        hardware to run the transformer model on. (default:
                        auto)
  -q MAX_NEW_TOKENS, --max_new_tokens MAX_NEW_TOKENS
                        maximum length of predicted subdomains in tokens.
                        (default: 10)
  --resolution_concurrency RESOLUTION_LIM
                        number of concurrent resolutions. (default: 128)
```
We only care about the `-i` and `-n` arguments here, Where we provide the input file that contains the subdomains, and the number of predictions for the model

I been testing subwiz for a week or two now, and the number of predictions actually matter, whenever the normal 500–5000 number of predications would fail to locate any new subdomain I would use 10000 and such high numbers and end up finding more and more subdomains, yet the process takes time and set your laptop on fire


A simple subwiz usage would be something like this

`subwiz -i nba_subdomains.txt -n 500` Subwiz’s default number of predictions is actually 500 by default, once subwiz stops giving you results you should always increase the predictions number until it can’t anything anymore


# Automating subwiz for your recon:

Finally for the fun part, subwiz is okay but it lacks the actual functionality to be affective as a recon tool, in order to make it an affective tool it must enumrate until there’s no results anymore, and we wouldn’t do that manually

That’s why I did write [wizsub.sh](https://github.com/DEMON1A/wizsub.sh), a bash script that automates the process of subdomains prediction using subwiz **and appends the subdomains found by subwiz to the original subdomains file**

Once you can download wizsub.sh and use it using the following commands

```
git clone https://github.com/DEMON1A/wizsub.sh
cd wizsub.sh/
chmod +x wizsub.sh
./wizsub.sh
```
Wizsub’s usage is pretty simple

`Usage: ./wizsub.sh <domain_name> <number_of_loops> <subdomains_file_path> <number_of_predictions>`
You just need to provide the domain name, number of loops, and the path to your subdomains file

Number of predictions is optional, it’s set to 500 by default by the bash script script too, yet if wizsub says subwiz stopped giving results you should run wizsub again but with a higher number of predictions number


Wizsub do have an infinite loop option too, setting the number of loops to `x` would do an infinite loop that would only be stopped **when subwiz stop giving results**

`./wizsub.sh nba.com x nba_subdomains.txt`
And with that, we simply found **33 more subdomains**, that we wouldn’t have found without subwiz, and we can find more and more increasing the number of predictions

With that said, I hope that was helpful to you and it helps you improve your recon setup, If you have any questions you can always reach me out on X: [DemoniaSlash](https://x.com/DemoniaSlash)

Make sure to follow me LinkedIn: [mohamed-dief-b87649184](https://www.linkedin.com/in/mohamed-dief-b87649184/) for more technical content and Twitch: [mohammeddief](https://twitch.tv/mohammeddief) as I go live sometimes doing bug bounty and creating bug bounty and recon tools
