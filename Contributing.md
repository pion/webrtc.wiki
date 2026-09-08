Thank you for contributing! Pion is a community project, and only exists because of the hard work of many different people. Contributing doesn't just involve code either, you can be involved in many different ways.
Before starting here are some things to remember that will make the whole process a whole lot more fun and effective.

### Everyone has different time constraints and schedules
Don't take it personally when your work doesn't get reviewed or merged in a timely manner. Feel free to add other contributors, or send a message on Slack. People have busy schedules and it is easy to get pulled in lots of directions

### Start with small tasks/Don't burn yourself out
It is better to get something done, then nothing at all. Try starting with a small task first, and grabbing larger things as time moves on

# Where Pion needs your help
### List of issues
Check out our [Goals](Goals-2021) page. We maintain a list of everything we want to accomplish. We need help in lots of different areas. Even if you don't know Go or WebRTC we have tasks for you!

### Supporting users on Slack or Stackoverflow
Answering questions and working with the community is really important. Most community members use <a href="https://pion.ly/slack/" target="_blank">Slack</a>, but it would also be helpful to work with people on Stackoverflow

### Triaging user issues
We have lots of issues that have been filed, but not addressed yet.

* If it is a question, or a simple issue you might be able to fix yourself!
* If it is a bigger task add a difficulty label ('easy', 'medium' or 'hard') and the 'triaged' label
* If feedback is requested add the 'question' label. If we haven't heard in 30 days resolve. Leave a comment telling the user to re-open if they are still interested though.


It also is helpful to review old triaged issues, they haven't got the attention they need

* <a href="https://github.com/search?q=-label%3A%22triaged%22+is%3Aopen+type%3Aissue+org%3Apion" target="_blank">untriaged issues</a>
* <a href="https://github.com/search?o=asc&q=label%3A%22triaged%22+is%3Aopen+type%3Aissue+org%3Apion&s=updated&type=Issues" target="_blank">stale triaged issues</a>
* <a href="https://github.com/search?o=asc&q=label%3A%22question%22+is%3Aopen+type%3Aissue+org%3Apion&s=updated&type=Issues" target="_blank">question issues</a>
* <a href="https://github.com/search?o=asc&q=is%3Aopen+type%3Aissue+org%3Apion&s=updated&type=Issues" target="_blank">all issues</a>

### AI-Assisted Pull Requests

> This policy applies to pull requests submitted after September 8, 2026.

We don't consider AI use to be a problem, but **you are responsible for the code you submit**. You should review the code, understand how it works, and be able to explain and discuss the implementation during review.

We also expect review discussions to be human. Please respond to questions and feedback yourself rather than simply passing them through an AI agent and sending the AI generated responses directly back to the discussion.

Please write the PR description yourself, in your own words. Avoid submitting long, automatically generated descriptions. The description should clearly explain:

* What problem does this PR solve?
* Why is this change needed? For example, do you have a specific use case, or does it fix interoperability with another client?
* Any related specifications or other implementations, if applicable.

If an AI tool helped identify an issue, please verify that the issue is real and reproducible before opening a PR. We have found that many CVEs and DoS vulnerabilities identified by AI agents are false positives or simply unreachable in practice.

PRs that appear to be un-reviewed agent output, have unnecessarily long AI-generated descriptions, or whose authors can't explain the changes may be deprioritized (we'll start adding tags to these PRs) or closed if we are unable to understand the change.

### Documentation
[WebRTC for the Curious](https://webrtcforthecurious.com) is a Open Source book we are working on. Your feedback and involvement would really help the WebRTC community.

### Supporting Community Projects
Many Open Source projects use Pion. The following projects would love your help, and please add your project if you are interested in getting outside help! See [awesome-pion](https://github.com/pion/awesome-pion) for a list of Pion users.

### Review Unmerged PRs
A great way to learn/get involved would be to review existing PRs. You can see them <a href="https://github.com/search?q=is%3Aopen+type%3Apr+org%3Apion" target="_blank">here</a>

We should aim to have zero unmerged PRs, but sometimes they get stuck in review or the original author runs out of time.

### Writing Code
Contributing to Pion should be an easy and fun process! After you land your first PR you will become a Pion developer, and you will have the ability to review and merge others code.

We try to have a high standard for quality, please review the <a href="#writing-a-good-pr">Writing a good PR</a> before selecting an issue

Time to code! To find a good task here are our open issues in order of difficulty .

* <a href='https://github.com/search?q=label%3A"good+first+issue"+is%3Aopen+type%3Aissue+org%3Apion' target='_blank'>good first issue</a> - Issues with zero ambiguity that can be easily merged

* <a href='https://github.com/search?q=label%3A"difficulty%3Aeasy"+is%3Aopen+type%3Aissue+org%3Apion' target='_blank'>easy</a> - Issues that are technically challenging but no ambiguity

* <a href='https://github.com/search?q=label%3A"difficulty%3Amedium"+is%3Aopen+type%3Aissue+org%3Apion' target='_blank'>medium</a> - Issues that are technically challenging and some ambiguity, a solution should be agreed on first

* <a href='https://github.com/search?q=label%3A"difficulty%3Ahard"+is%3Aopen+type%3Aissue+org%3Apion' target='_blank'>hard</a> - Issues that are technically challenging and require a significant time investment


# Writing a good PR
### Find a reviewer
Talk to a developer on <a href="https://pion.ly/slack/" target="_blank">Slack</a> or Github before you start work. Things may have changed since the issue was reported, so don't start work until you are sure everything will work!

The following developers are available for mentoring, and are happy to help you through the whole process.

* Sean DuBois <a href='https://github.com/Sean-Der' target='_blank'>Sean-Der</a>
* Jo Turk <a href='https://github.com/joturk' target='_blank'>Jo Turk</a> - Discord: <a href='https://discord.com/users/748788223324454922' target='_blank'>@joixio</a> 

### Run all automated tests and checks before submitting.
Your code will likely not be reviewed if it fails the automated checks. The code may be high quality, but most developers assume it isn't ready until the build is green.

We use GitHub Actions and all our checks can be see [here](https://github.com/pion/.goassets/tree/master/ci). These are the commands you will need to run locally.

* `golangci-lint run` [How to install](https://golangci-lint.run/welcome/install/#binaries)
* `go test -race ./...`

You will also need to run the following scripts from [Pion's common goassets](https://github.com/pion/.goassets/tree/master/scripts):
* `scripts/lint-commit-message.sh`
* `scripts/assert-contributors.sh`
* `scripts/lint-disallowed-functions-in-library.sh`
* `scripts/lint-filename.sh`
