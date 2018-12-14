# Step 1

Get the access agreement signed and start an IRB proposal.

# Step 2

Create an outline of how you'd like your study to work, so that we can check the necessary functionality exists (or implement things for you) and make you a little mockup to start from. The simplest way to do this is to provide a list of experiment frames, like this:

1. Video configuration frame [standard]

2. Video consent frame [standard, you'll specify some pieces of the consent document regarding the purpose of the particular study]

3. Survey [unless you want to do something really fancy, you probably don't need to describe this since the exp-lookit-survey frame will work]

3. Instructions with guidance on how to position self and child

4. Test trials: for most studies this is where you'll really need to think through how things should work. You can check the existing frames to see if you think you can just use those; if not it's important to sketch the screen during a test trial - showing where instruction text, webcam view, buttons to show/hide webcam, button to indicate parent is done with this one, survey questions, any images, etc. are. Note if there should be any voiceover audio and how it works. I don't need actual text/stimuli, but do need a description of anything that "happens" at the level of "video recording starts right away when the trial starts. Once the parent clicks "done" recording ends, and the survey questions show up below. The recording has to be at least 10 seconds long, don't let the parent end the recording before that. They have to fill out all the questions before they can click "next" to go to the next trial." 

5. Exit survey / consent to share video [standard, you just specify debriefing info]

You can see a list of already-available frames [here](https://lookit.github.io/exp-addons/modules/frames.html).

Try out studies at staging-lookit.cos.io first as a participant to get a feel for what it's like to participate and what some of the standard/existing frames look like. That's the staging server; you won't be confusing anyone trying to collect real data.

Essentially, you'll want to provide enough detail that someone could program your experiment. You may be surprised at how many details you need to think about when you don't have a human running the experiment! If you want to show images or video on the page, please make a diagram specifying how they are positioned and describing how they are scaled (or not!) depending on screen resolution. Remember that monitors come in different sizes **and shapes**. If you want to play audio or videos, note what triggers them to stop and start, whether they have to complete before something else can happen, etc.

Describe any condition assignment and counterbalancing structure in enough detail that you would be happy to replicate the study if it were someone else's. If what should happen next in the experiment depends on participant responses, make sure you cover all the possible responses. 

You do not, however, need to specify at this point what the stimuli ARE or what text should be shown. In parallel, you can start thinking about:
* any actual text / images / video used in the study
* the study description, shown at lookit.mit.edu/studies: a thumbnail image & some text about the purpose of the study
* age range for the study
* any participant compensation

# Step 2.5

Please edit this wiki to improve the directions above :)

# Step 3

   Once a mockup of your study is ready, you can fine-tune it on the Lookit staging server until it works just like you want it to. Log in at https://staging-lookit.cos.io/exp/ using a *staging OSF* account (you may need to create one; this is separate from a regular OSF account). For now, let Kim know when you've done that and she'll manually approve access. The  [docs](lookit.readthedocs.io) have the information you'll need about how to define your study.

   We'll invite you to the Lookit research slack channel to hear about technical updates.