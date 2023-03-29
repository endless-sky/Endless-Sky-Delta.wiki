# Proposed GitHub Structure:

**Endless-Sky-Delta (Repository)**
* Mirror (this is the “master” branch that remains synced with Endless-Sky’s master)
* * Main (this is our long-term stable branch that holds the changes we’ve agreed on)
* * * Experimental (based on Main, this is the branch we collect everything into)
* * * Temporary test branches as needed if we’ve got something so wild that it doesn’t even fit into experimental… Hopefully minimal need for these.

### Parity with Mainstream:
It is expected that Mirror will be kept up to date and synchronized with Endless Sky’s master, and any changes to that are merged into main and experimental on a regular basis. The intent is that Main and Experimental are “everything in Master, with our own additions/changes on top.” In terms of conflicts, it is hoped that we can handle them constructively. That is to say that they don’t actually oppose or interfere with each other, they just happen to change the same area. If they are destructive conflicts, meaning they cannot coexist at all, then it is expected that generally our own changes will take precedence, but we will probably want to discuss it.

Note: If someone knows of better or more  proper terminology for constructive or destructive conflicts, please comment them in and I will switch them.

### Versioning:
In order to keep it conceptually positioned in regards to the mainstream branch, we have adopted a versioning scheme that mirrors it, with our own additions as necessary. For instance, mainstream has most recently released “Endless Sky 0.10.0”, and the Delta version will be starting based on that, so we would currently be “Endless Sky Delta 0.10.0”. If we were to issue a release now, we would add an identifier on the end, thus making it “Endless Sky Delta 0.10.0.01”. If we want it to stand out, we could use letters instead of numbers. It is unlikely that we issue more than 26 releases before we update to include the next upstream version.  As such, at a glance, people can look at the folder they have installed and immediately identify that it’s an Endless Sky Delta installation, that it was from the time period between the 0.10.0 and 0.10.1 releases, and which Delta release it was.

### Merging criteria for experimental:
* Functional: It does what it is supposed to do.
* Doesn’t break existing unrelated stuff.
* Likely positive impact

**Philosophy**: If something does not have any negative impacts and looks like it may have positive impacts, then it should be considered for merging. We shouldn’t be rejecting things out of hand unless we’ve got good reasons for it. This is the experimental zone, after all. 

Note: It will probably occur that someone wishes to do a change that alters, reverses, or otherwise impacts an already existing change. Such changes should be discussed prior to merging, and perhaps held back for a time so that the initial change can be evaluated before the second one is applied. In these cases, the PR should be clearly labelled and documented with a explanation as to how long it will be held and the reasoning behind it. Every effort should be made to ensure PRs never are left to feel abandoned or ignored.

### Merging criteria for main:
Community discussion on the current state of experimental, and what we like/dislike, and potential changes.
Four options:
* Consensus approval: it is merged.
* Majority approval: merged, but with efforts to provide mitigating measures to satisfy those who don’t like it. Preferences and gamerules are an option to allow users to disable in some circumstances. Tweaks and adjustments are also good.
* Majority non-committal: discussion to improve. Truly no-effect things could be merged anyway, but more likely adjust, make changes, and continue testing.
* Majority and Consensus disapproval: Discussion as to what we can learn from it, examination of interplay with other aspects of the game, and discussion as to whether we can improve/change/tweak it for further testing, or if it is just simply a not-productive thing to continue, and is removed.

**Note:** It is important that, even when we decide not to carry something forward, we take the time to think about it and how it affected things. What might be a poor fit for us, may inspire better ideas. 


### Lore:
The main arbiters of lore are those writing the stories. Those writing major campaigns take precedence over shorter stories, which takes precedence over things that aren’t connected to the story. Precedence also goes to how far along the work is. A mostly complete and in-game medium campaign takes precedence over a major campaign that just has a few introductory missions written. People writing content takes precedence over people who are just spectating.

### Disagreement Resolution:
Being a community project in which we all have invested a significant amount of time and effort, we all naturally feel we have a stake in it. This is normal, and desirable. It is likely that we will have disagreements in the future.

The first rule is that our baseline assumption when dealing with each other is that we all treat each other with respect, and accept that the other person honestly wants what they think is best for the game. This doesn’t mean we have to accept what they say as actually being best for the game, but we have to believe that *they* think what they are proposing is best for it. No-one is out to sabotage the game, or to make it inferior.

Beyond this, we need to commit to and make an effort to work with each other, and have a willingness to try new things. This is especially true with the “Experimental” branch that will get most of our efforts, especially early on. It is expected that there will be plenty of things in there that one or more of us dislikes, and that one of the main points of this (just like the previous Revamp) is to experience the sum totality of the changes instead of focusing on any one little thing; and thus give everything a fair shake.

If a new point of lore is not relevant to an existing storyline but is disputed, then it should be referred to either the most relevant writer, faction lead, or the community as a whole, in that order. If something’s contentious, I would suggest we adopt something akin to a debate format or other formalized proceedings, with a vote or designated decider to pick our course moving forward. (In some formal debates, each side gets 5mins to make a single statement, then a second shorter rebuttal statement after they have heard what the other side has to say, and then a decision is made. Sometimes there is a Q&A section in the middle where the jury get to ask a few questions (typically a fixed number each). 

Overall, best practice will be to consult with those within the community that have expertise in establishing governance structures and dispute resolution processes, and build something in conjunction with them.


