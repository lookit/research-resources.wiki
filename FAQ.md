## What is the name of this platform? LoOkIt, Look!t, LooKit?

It is called `Lookit`. Like the exclamation. In particular it is not called `LookIt` or `Lookit!`, although the latter does sound extra exciting!

We'll respond to whatever you call us*, this is just for folks writing up results or designing recruitment materials, to avoid confusion.

*Maybe not LooKit, that sounds like a different thing.

## Most of my participants don't speak English. Can I test in another language?

Short answer: Yes, but.

Longer answer: Yes, and we want to support this much more fully in the future. For now, there will be some complications, but if you're up for dealing with them, you're welcome to design your study in any language you want:

* The sitewide registration and demographic forms are currently in English only. It's possible a browser translator would do ok on these.
* You'll need to translate the standard Lookit consent form to the language you want to use, get the translation approved by your IRB, and make the translation available to other researchers who might want to use it. 
* We haven't currently set up to flag which language a study is in and let participants filter (or get the right version of a study) by language. So non-English studies in general will usually to be set up as "non-discoverable" - not listed on lookit.mit.edu/studies, just accessible by direct link - to avoid confusion. 
* You will need to handle any tech support for your participants directly, or translate for us.
* You will still need to get peer feedback from someone outside your research group on your study setup - this is especially important as we may not be able to tell much about the tone and clarity of your instructions.

We're thinking about this long-term but it hasn't been an immediate priority, especially as we're largely funded by the US government. Ideas/comments on how it'd ideally be set up are very welcome [here](https://github.com/lookit/research-resources/wiki/Study-approval-process).

## Where is the data stored?

A1) In the USA.

A2) Video data is stored primarily on Amazon S3. Lookit (including databases with participant and session data) is hosted on Google Cloud Platform.

## How is participant data secured?

Non-video data, including PI/SPI such as children's birthdates and nicknames, are stored using the Google Cloud SQL service of the Google Cloud Platform; the data security measures implemented by the Google Cloud Platform transitively apply to these data. All data are encrypted at rest using AES-256, and encrypted in transit when moving outside Google infrastructure. For an extensive treatment of the security-related provisions of this cloud infrastructure, please see Google's white paper (https://cloud.google.com/security/infrastructure/design/resources/google_infrastructure_whitepaper_fa.pdf). Service Accounts are used for all services provided by the Google Cloud Platform project instance. Permissions for access to data via the Lookit interface and API are handled using Django Guardian according to best practices. 

Researchers are responsible for the security of their Lookit (OSF) credentials and for the security of data that they download using Lookit, although the platform is engineered with a focus on making it more difficult to accidentally disclose sensitive information. (For instance, consent must be confirmed before session data or video are accessible; child names and birthdates are by default omitted from session data downloads.)

Video data are routed securely from the web client to Amazon S3 through the Pipe media player (https://www.addpipe.com/), but not stored by Pipe. The requisite credentials for both accounts are encrypted and stored in the etcd database of a Google Kubernetes Engine instance, per the defaults provided by the platform. Video data are encrypted at rest on S3 using AES-256. 

All dependencies for the Lookit-api and Ember-lookit-frameplayer repositories are continuously scanned by Github for security vulnerabilities, and the unit tests conducted as part of our CI/CD pipeline whenever code is updated cover many of the platform-specific security considerations (e.g. regarding appropriate access to specific data for specific roles). 

We are currently conducting a security risk assessment and detailed manual penetration testing with an outside security firm prior to launch. 