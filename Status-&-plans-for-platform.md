# Current status

We are not yet hosting studies from other labs, except a limited number of collaborations solicited in the service of current priorities (e.g., due to funding arrangements or recruitment potential). However, interested researchers are encouraged to get their studies ready following the directions at [UPDATED: Preparing your study for Lookit](https://github.com/lookit/research-resources/wiki/UPDATED:-Preparing-your-study-for-Lookit).

Our goal is to get the system up and running for everyone as soon as possible, which unfortunately means not dedicating too much time to helping run individual studies during software development. See the [3-year-plan](https://docs.google.com/spreadsheets/d/1b2u4NE75IdbNBVRnh6wQgrZmXVPTNlKv-IazUOWUp5Q/edit?usp=sharing) for what the timeline looks like.

Current & committed studies:

* Shape perception- 7-month-olds’ sensitivity to angle changes in triangles, preferential looking - finished collecting data (Molly Dillon, Liz Spelke)
* Judgments of politeness of utterances in preschoolers - verbal responses - finished collecting data (Erica Yoon, Mike Frank)
* Ingroup/outgroup behavior expectations - preschoolers, verbal responses - collecting data (Lisa Chalik, Yarrow Dunham)
* Longitudinal study of intuitive physics judgements & individual variation in preferential looking - currently collecting data. (Junyi Chu, Melissa Kline, Liz Spelke, Kim Scott)
* Impact of verbal labels on infant category formation - infants/toddlers, preferential looking - collecting data (Bria Long, Mike Frank)
* Baby laughter - collecting data (Caspar Addyman)
* Intermodal matching - collecting data (Halie Olson, Rebecca Saxe)

* Neonatal imitation of parent facial expression (Laurie Bayet)
* Action planning in autism (Pawan Sinha)
* Approximate number system acuity in deaf & hard of hearing children (Stacee Stantos)

* Counting /  number knowledge (Dave Barner)
* Receptive vocabulary (??)
* Math games RCT (Liz Spelke / Esther Duflo)
* Evaluating literacy interventions (Reach Every Reader, Harvard/MIT)

# Getting to launch: what do we need?

1. [COMPLETE] Transition to a multi-lab platform

2. [COMPLETE] IRB protocol setup

3. [COMPLETE] Tech licensing office agreement - all Lookit code disclosed to MIT, released under open-source license & copyright holders adjusted by COS

4. [In progress] Ability to accept payment from other labs for use of platform (in progress)

	We’re working with BCS HQ on the best way to set up to accept payment for services as an MIT entity. We can set this up as a “balance sheet” cost object. We’ll also need to work with legal counsel (Contracts) to work out language and any other considerations. MIT has an short I-Corps course that would also provide some support on “market research.”

5. [In progress] Coverage of standard developmental designs with well-documented general-purpose frames, and documentation about how to adapt example designs

	Right now, setting up a new study on Lookit generally involves Kim implementing at least one custom frame; this is not a viable path for most researchers, and is far less efficient than deliberately designing frames to cover standard use cases from the start. Extensive documentation will likewise be more efficient than guiding labs individually. Documentation should cover not only the technical side of implementation, but design considerations given the non-interactive setup (e.g., word choice and tone for instructions; the importance of clear debriefing information; keeping parents apprised of progress through the study). See Github issues, particularly on exp-addons branch, for plans.

6. [In progress] Some additional functionality for the platform, primarily researcher-facing. See Github issues, particularly on lookit-api branch, for plans. We now have a full-time developer, Rico Rodriguez, who's hard at work making the platform more powerful and usable!

7. [In progress] Ability to contract for continued programming support and to hire at least 1-2 staff members besides me, with reasonable term contracts - i.e., funding.

6. [In progress] A larger, more engaged userbase, and the ability to leverage publicity

	We don’t need to have a huge userbase before we start putting substantially more content up, but we do need for recruitment not to simply rely on calling from databases. The pieces I think are critical before launch are (a) having at least one simple, fun, “permanent” study per age range up so that we can make use of any publicity; (b) starting recruitment efforts so we have a better understanding of the yield and challenges before hiring for this work, and so that when a new study is put online at least some people already registered will try it; (c) an automated way to let registered users know about new studies (see development spreadsheet, email functionality); (d) a way to reward families for their participation (see development spreadsheet, point system). 





# Proposed staff roles
Eventually, we envision the Lookit team consisting of approximately the following people: 

* Study coordinator – “scientific tech support”	
   * Provides technical support to researchers using the Lookit platform, including implementation of new experimental frames as needed to enable researchers’ intended study protocols.
   * Designing training materials, running training sessions, & maintaining documentation for researchers using the platform.
   * Advising researchers on experimental design and appropriate adaptations for online presentation; helping researchers write JSON schemas using existing frames.
   * Implementation of custom frames or other functionality as needed.
   * Monitoring technical issues that arise with existing studies and implementing or reporting the need for fixes.
   * Evaluation of data quality and identification of strategies for improvement.
   * Review of (re)submitted studies and to approve or send feedback (e.g., checking consent forms, making sure sufficient and appropriate instructions & debriefing provided).
   * Requirements: Basic front-end web development & experience working with shared codebase; strong experimental design background; some experience with kids. Probably PhD level, or invest time in training; rotating postdoc position would work well. With two, could specialize somewhat science vs. dev but my experience is they are surprisingly hard to disentangle.
					
* Family outreach
   * Outreach to print and online media outlets
   * Maintenance of an active social media presence
   * Communication with parents who contact Lookit; talking with families to understand their experiences and motivations for participating; and supporting researchers in designing studies to be fun and appealing for families. (Possibly: managing phone support for families, or setting up live chat). Possibly coordinating a parent ambassador program.
   * Identifying ways to reach families potentially interested in participating, including special populations. Selecting and implementing advertising strategies, including e.g. optimizing terms on Google AdWords. Evaluating the effectiveness of various approaches.
   * Tracking and coordinating recruitment efforts across labs to leverage existing recruitment pathways; maintaining materials (e.g. flyers) for labs to use for sitewide recruitment.
   * Managing inventory of rewards available to participants, and monitoring success of point system.
   * Identifying and designing ways to support parent engagement, including e.g. quick feedback
   * Identifying potential business partnerships
   * Requirements: Marketing experience, work or marketing experience with families.		
					
* Research coordinator
   * Designing training materials & maintaining documentation
   * Running training sessions
   * Assign studies to study coordinators, provide support as needed (direct work on study coordination as time allows)
   * Presenting at conferences (?)
   * Contacting potentially interested labs, soliciting studies we would be particularly interested in hosting
   * Designing policies / goals for research conducted on site (e.g., ways to encourage preregistration)		
   * Addressing questions about data quality, yield, recruitment, etc. with data 
   * Review/approve submitted studies (?)
   * Requirements: Developmental psych background / strong experimental design/interpretation skills, some programming, communication. PhD level. 

* Operations/manager			
   * Hiring, training, and supervising staff
   * Establishing & monitoring high-level goals, setting priorities for web development
   * Fundraising, budgeting
   * Designing fee structure for use of platform; handling payment, contracts with labs (?)
   * Presenting at conferences (?)
   * IRB coordination (e.g., putting together example protocols, writing protocol at MIT, talking with other institutions’ IRBs)
   * Requirements: Psych/related background, business/management experience, lab manager experience helpful

* OR: Lab manager (Idea here is that manager / research coordinator jobs would be combined into one general ‘director’ position, but with administrative support.)
   * Hiring & training undergraduate RAs as needed
   * Fundraising support, budgeting
   * Handling payment & contracts with labs
   * IRB coordination (e.g., supporting researchers from other institutions in seeking approval; maintaining written references; communication with MIT IRB as needed for changes and where specific study protocols require review)
   * Routine parent communication
   * Support for payment, budgeting, grant admin/applications as needed
   * Requirements: BS/BA in related field, research or ideally lab manager experience helpful

* Software developer
   * New feature development (~1.5 dev years planned)
   * Maintenance (~.5/yr)		

# Funding - grants for initial investment

See [working draft budget](https://docs.google.com/spreadsheets/d/1z2D_WXIkrvjQ7INd6wiZ4uNK-Gg7SmdS_VZZ8-tWm_Q/edit?usp=sharing), may need to request access. 

Existing/committed: 
* [previous] gift to ECCL from Jeff Halis
* [previous] Reaching Every Reader (Harvard/MIT initiative, via CZI)
* NSF Developmental Sciences, 9/18 - 8/21
* DARPA MCS project
* MIT QI - gift from Siegel Fdn
* MIT QI Bridge in-kind support for automated gaze tracking

Submitted: 
* [not funded] J-WEL (MIT internal), 3/18
* [not funded] Jacobs Foundation Research Fellowship Program
* [not funded] MITili, 6/18	
* [not funded] Spencer Fdn
* [not funded] NSF grant for math game RCT, with Liz/Esther

Leads/potential submissions/collaborations:
* Simons Foundation - SPARK collaboration
* NSF [Cyberinfrastructure Centers of Excellence](https://www.nsf.gov/funding/pgm_summ.jsp?pims_id=505744)
* [Advancing informal STEM Learning](https://www.nsf.gov/pubs/2017/nsf17573/nsf17573.htm)
* [Methodology, Measurement, Statistics (January/August)](https://www.nsf.gov/pubs/2014/nsf14574/nsf14574.htm)
* [Integrative Strategies for Understanding Neural and Cognitive Systems](https://www.nsf.gov/pubs/2018/nsf18533/nsf18533.htm)
* Overdeck conversation; Grant Fdn; Eric Schmidt Foundation

# Steady-state funding

At steady state, we will need funding for software maintenance and staffing. Potential ongoing income sources:

* Fees collected from researchers using the platform after an initial period of free use (with plenty of warning). For budgeting purposes, I’ve focused on a fee-for-service model as an income source, as it’s the most straightforward and reliable. The idea is that instead of getting grants to run Lookit as a method, indefinitely, funding for the individual projects that use Lookit would cover the costs of the method - analogous to paying for scanner time, or paying RAs to spend time calling from a database. As shown in the budget spreadsheet, I think that reasonable fees can probably (but not definitely) cover our costs. We’d need to charge between $500-1000/month/study to break even. (Per study per month is an approximation to actual pricing structure.) This would be considered high within most developmental labs and might prohibit some labs from using it. Labs I’ve talked with informally dislike the idea of directly paying for “support” when starting a new study or using Lookit for the first time, although that would more accurately reflect the structure of our costs. Relevant comparisons: 
   * Running a study for 6 months at $500/month = $3000 = hiring an undergrad for 6 weeks during the summer. (Many labs use “volunteer” undergrad labor, though; regardless of whether that’s ethical, we can’t compete.)
   * Cost to run a child in an in-person lab, compared to on Lookit (once recruitment is faster online)
   * Hosting & services to set up an instance themselves (assuming skilled developer time is free): e.g., using Pipe (200/mo), Amazon S3 for storage (~50/mo), hosting (~150/mo). 

* Continue to write grants, e.g. for specific feature development of use to a particular study, to defray overall costs of development (so that ongoing development doesn’t have to be covered by all users), and/or ongoing partnership with another institution

* Being folded into e.g. MIT QI

* Corporate use. In principle, opening up some uses of the platform or data to carefully-selected companies could benefit both the project and the public. Academic researchers aren’t the only ones doing research that could potentially benefit children and families, although they are more likely to be interested in publishing their results and less likely to profit from them. Rather than excluding companies from using Lookit altogether, I think it makes sense to (eventually) build a set of criteria that determine independently (a) whether research can be conducted using Lookit at all, (b) whether it can be posted to the Lookit studies page, and (c) what rate the researcher should pay. A few examples of potential models:
Companies can pay at a higher rate to run “non-discoverable” studies (not shown on the Lookit studies page) simply to use the setup. They recruit participants on their own using their customer lists. Due to the company’s use of Lookit to run their study, these participants are now registered on Lookit and may also want to participate in other (academic) studies!
Companies can pay at a higher rate to run basic “focus group” studies of products we approve with families on Lookit who have actively opted in to hear about such opportunities. (E.g., “Would this font we’re considering for our books be helpful to children with dyslexia?”) The company is in this case paying in part for access to that subset of our userbase, so we’d want to be careful to vet products they were testing. We’d also want to be very transparent to parents about how this works. However, as a parent, I can imagine being happy to have the opportunity to...
   * Choose to allow Lookit to “sell” the ability to contact me, in effect making a donation to the project, AND
   * Earn some points on Lookit, AND
   * Receive a free sample product in the mail for my child and let a company know about my experience trying it out

# Advisory board

As the project grows, we may gather a small advisory board of people who want to help ensure Lookit’s success. Board members would provide input on priorities, strategies, and policies, as well as (ideally) assuming some responsibility for fundraising. We plan not to do this immediately in order to reserve time for the work described above, as moving from informal advisors to a more formal structure will require some management, spelling out expectations and authority, etc. 

An advisory board might include members with experience in or who can advise on: marketing or online work with families; large-scale online behavioral experiments; software engineering and selection/management of contractors; legal issues around data sharing; working within a university structure; improving reproducibility in psychology; developmental psychology methodology; educational research; early childhood policy; work with clinical populations. 