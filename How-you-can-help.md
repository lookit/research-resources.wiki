# We **really need** your help!

## Really? Why? 

Currently Lookit is run by two people working at home during a pandemic. One of those is working at home with three children. We are handling security testing, feature development, bug fixes, routine software maintenance (keeping a web application up-to-date and secure is a job in itself), all of your IRBs' and legal departments' questions, tech support and answering questions and triaging feature requests, writing more documentation, and fundraising/grant-writing in an attempt to have more than two people.

## What do you need from me? (What am I signing up for if I use Lookit?)

### 1. Peer-to-peer support

We need everyone who goes through the tutorial to:

1. Work on improving a section that was confusing to you. Early on in the tutorial, you'll learn how to make a "PR" to the docs - you can suggest edits that will get incorporated for other folks right away!

2. Help to answer questions from OTHER researchers in the Slack workspace. A rough rule of thumb is to try to participate in helping with about two times as many questions as you posted, or at least two questions. You may want to set aside a few "shifts" to monitor for questions that you might be able to answer, and respond promptly during those times.

### 2. Funding

Lookit is free for you to use. However, we do not have the funding needed to staff it adequately, and its continued existence depends on changing that. If you're writing a grant proposal and planning to run a study on Lookit, **please write in a share of our hosting/staffing costs if at all possible.** (Contact Kim if you are developing a budget and need an estimate.) 

### 3. Recruitment

Once you start running your study, you will need to actively recruit participants. Yes, there is a shared Lookit participant pool, but we need everyone's combined efforts to build it. 

## Join the team

Beyond those three tasks that all Lookit users need to help with, we encourage you to consider taking the lead on a small project that will benefit the platform and field as a whole. Here are roles we're looking to fill with community volunteers. 

* **Recruitment lead:** Coordinate labs' recruitment efforts, keep track of what's been tried and how well it's worked, maintain an active social media presence, reach out to media, etc. (We can potentially put you in charge of a small advertising budget!)

* **Study review lead:** Provide feedback on Lookit studies under preparation (e.g. for tone and clarity of instructions), and coordinate and document a process for collecting feedback from other researchers as well prior to official study submission. Ideally, you would also form a parent advisory group for getting informal feedback!

* **Research practices lead:** Add to this wiki with general best practices for online research (e.g., showing stimuli ahead of time where possible, how to do parent blinding, how to keep instructions short). Form a group and coordinate with other researchers to cover various topics!

* **Market researcher:** Research what an appropriate pricing structure would look like for the platform to be self-sustaining without pricing out developmental labs - and if that's possible. This will involve both running budget numbers and surveying researchers, then summarizing the findings.

We also need people to take ownership of particular self-contained projects. None of these require specific programming experience - they are all things any determined developmental grad student can do! Comment on the relevant issue to claim it.

* **Exploring other browser-based frameworks**: Eventually we're interested in supporting researchers designing experiments for Lookit using other frameworks like OpenSesame, but this requires some research into current capabilities of those platforms and what integrating the API would look like before we can make any decisions. See [GitHub](https://github.com/lookit/lookit-api/issues/177)

* **Testing webcam recording performance**: We need more information about, and clear documentation of, the technical performance of the webcam recorder wrt exact timing. See [GitHub](https://github.com/lookit/ember-lookit-frameplayer/issues/80)

* **Improving sitewide surveys**: Two possible projects that don't require technical expertise (see [GitHub](https://github.com/lookit/lookit-api/issues/489)):
   * Right now we have a small set of checkboxes for various characteristics that parents can select from when registering a child - ASD, multiple birth, deaf, hard of hearing, dyslexic. It would be useful to have a more comprehensive set of options, but when we started listing conditions/characteristics off the tops of our heads we realized we don't have a good idea of the relative frequencies of various conditions -- or their relative frequencies in specialized research - to put together an appropriate set of options (that won't leave parents wondering why e.g. Down Syndrome is there but another trisomy isn't). This would be a great project for someone to take on - figure out a principled way to build a list, survey experimenters and/or families, etc., and propose an extension.
   * The family demographic survey is also somewhat haphazard - it definitely provides useful information but no individual question has been considered as carefully as it might ideally be (and there may be questions left off). E.g., should we really be querying annual income in USD in increments of 10K up to 200K? What bins would be most appropriate? Do families interpret the question the same way or do we need to clarify the wording? Could we switch to a gender question that isn't literally "other"-ing both on the demographic survey and for children? What is best practice there - offering a custom write-in, just offering non-binary? Another great project for someone to take on and come back with recommendations. 

## If you have programming experience (or employ someone who does)

Lookit is an open-source project, but struggles with the problem that relatively few of its primary stakeholders (developmental researchers) feel equipped to contribute to feature development. If you have experience programming in Python, the most helpful way to contribute is to [set up for local development](https://lookit.readthedocs.io/en/develop/developing-frames.html) on the Lookit codebase, take ownership of an issue in the lookit-api repo and make a PR with your implementation (and your unit tests ;) ). 