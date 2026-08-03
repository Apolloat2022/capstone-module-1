# Discovery Call: Delta-Grid Energy

- **Client:** Delta-Grid Energy, regulated electricity distributor, tri-state service area
- **Call length:** 52 minutes
- **Recorded:** Tuesday, 09:30

**Attendees**
- Sarah Okonjo, Product Lead, Delta-Grid
- Mark Reyes, Head of Operations, Delta-Grid
- Priya Raghavan, Data Platform Engineer, Delta-Grid (joins at 00:14)
- You, Forward Deployed Engineer

> Machine transcript, lightly cleaned. Speaker labels are automatic and may be
> wrong where people talk over each other. Timestamps are approximate.

---

**[00:00] Sarah:** Thanks for hopping on. I'll keep this tight because I've got the board pre-read at eleven. The ask is simple. We have about four thousand grid outages a day across the tri-state, and we need a real-time dashboard so the executive board can see which regions are down and how fast we're clearing them.

**[00:00] You:** Before we get into the shape of it, can I ask who else should be on this call?

**[00:01] Sarah:** Mark's here. Priya's dialling in, she runs the data platform. That's everyone who matters.

**[00:01] Mark:** Sorry, hold on. Four thousand? Sarah, we do maybe three hundred significant outages a month. If you put four thousand a day in front of the board they are going to panic and somebody is going to lose their job. Where is that number from?

**[00:01] Sarah:** It's from the SCADA event log. That's the raw count. Every time a relay trips it writes an event.

**[00:02] Mark:** A relay trip is not an outage. Half of them are auto-reclosers. Tree branch touches a line, relay opens, closes again three seconds later, nobody notices, nobody calls. That's weather. That's not an outage, that's the system working.

**[00:02] Sarah:** Okay, so the number is wrong, fine. Whatever the real number is, the point stands. The dashboard needs to be live. Right now Dev spends four hours every single morning building a spreadsheet by hand and by the time the board sees it, it's yesterday.

**[00:03] You:** Who is Dev?

**[00:03] Mark:** Dev's my ops analyst. He pulls the XML exports out of the historian, runs them through a macro, and cleans up whatever the macro breaks. Four hours is generous. Some mornings it's six.

**[00:03] Sarah:** Which is exactly my point. It should look like a stock ticker. Fast, moving, and when a region goes red it should blink so you can't miss it.

**[00:04] Mark:** Our warehouse is batch. It loads at two in the morning. There is no live anything.

**[00:04] Sarah:** So fix the batch job.

**[00:04] Mark:** That's not a small sentence.

**[00:05] Sarah:** Or don't fix it. Honestly? Just make the UI feel like it's refreshing. Put a little progress bar in the corner, have it tick over every few seconds. If the board sees something moving they feel like they're looking at something live. That's ninety percent of it.

**[00:05] Mark:** I am not signing off on a fake progress bar.

**[00:05] Sarah:** It's not fake, it's a loading indicator.

**[00:05] Mark:** It's indicating a load that isn't happening.

**[00:06] Sarah:** [crosstalk] ...we can argue about the widget later.

**[00:06] You:** Let me come back to that one. Sarah, when the board looks at this, what decision are they making?

**[00:06] Sarah:** Decision? They're not making a decision, they're getting oversight. They want to know we're on top of it. Last quarter Hendricks asked why the Warren County numbers looked flat for three weeks and nobody in the room could answer him. That cannot happen again.

**[00:07] You:** And how often does the board meet?

**[00:07] Sarah:** Quarterly. Next one is the spring review.

**[00:07] Mark:** Can I say something? The board is not who I'm worried about. My problem is at two in the morning. If a transformer is in trouble right now, the way I find out is a customer calls the contact centre, the contact centre emails Dev, Dev doesn't read it until seven. That is my actual problem. Nobody upstairs is losing sleep about it because nobody upstairs knows it happens.

**[00:08] Sarah:** That's a different project.

**[00:08] Mark:** Is it?

---

**[00:08] You:** Mark, walk me through what happens today when something does go wrong overnight.

**[00:09] Mark:** Depends what kind of wrong. Most of it, honestly, doesn't matter. The historian is full of noise. Relay chatter, voltage sag, a recloser cycling on a windy night. If I looked at all of it I'd never do anything else. And none of it is the stuff that actually matters. Transformer over eighty-five degrees with the relief valve open, that's a fire risk, that's a truck rolling tonight whatever time it is. That's maybe two a week. The rest is scheduled maintenance nobody needs to see before breakfast.

**[00:10] Sarah:** Two a week? Out of four thousand a day?

**[00:10] Mark:** Out of whatever the number is, yes. Two.

**[00:10] Sarah:** Then why are we building a dashboard for four thousand.

**[00:10] Mark:** I have been asking that.

**[00:11] You:** When one of those two happens, who gets told, and how?

**[00:11] Mark:** Ideally? Whoever's on shift at the depot covering that feeder. In practice it's me, on my mobile, because the on-call rota lives in a shared calendar that's about six months out of date. I've got eleven dispatchers across three depots, two shifts, and CrewTrak doesn't know which of them is actually sitting down at any given hour.

**[00:12] You:** CrewTrak is the dispatch system?

**[00:12] Mark:** Dispatch and crew assignment. It's fine. It's from 2011 but it's fine. It does not talk to the historian and it never will, the vendor quoted us a number for an integration and Sarah's face did a thing.

**[00:12] Sarah:** It was a big number.

---

**[00:14] Priya:** Sorry, sorry. I'm here. What did I miss?

**[00:14] Sarah:** We're scoping the real-time outage dashboard.

**[00:14] Priya:** The what?

**[00:14] Sarah:** For the board. Live regional view.

**[00:15] Priya:** Right. So, live is going to be a conversation. The historian streams into a landing bucket continuously, that part is fine, but nothing downstream of that is continuous. Snowflake loads at 02:00, and the transforms that make the event data legible take about ninety minutes after that. Anything reading the warehouse is looking at yesterday plus a bit.

**[00:16] You:** Could something read the landing bucket directly?

**[00:16] Priya:** In principle. It's raw SCADA XML, so somebody has to write the parser and own it forever, and right now that somebody is me and I'm the only one. I'd want to think about what happens when the schema shifts, because it does, the vendor pushed a firmware update in the autumn that added two fields and broke Dev's macro for a fortnight.

**[00:17] Mark:** Three weeks.

**[00:17] Priya:** Three weeks. Sorry.

**[00:17] You:** How long do you keep the raw events?

**[00:17] Priya:** In the bucket, ninety days, then it ages out to cold storage. In the warehouse, we've got about fourteen months of the modelled tables.

**[00:18] Mark:** That's going to be a problem eventually. The PUC auditor asked me for two years of event history last spring and it took three weeks and a lot of favours to put it together. She was not impressed. I don't want to do that again.

**[00:18] You:** Is two years a formal requirement, or was that a one-off request?

**[00:18] Mark:** I genuinely don't know. It felt formal at the time. Compliance would know. That's Rita, she's not on this call.

---

**[00:20] Sarah:** Can we come back to the interface? Because whatever we build, it needs to live where the board already goes. They're not learning a new tool.

**[00:20] You:** Where do they go today?

**[00:20] Sarah:** The exec portal. There are Tableau dashboards in there.

**[00:21] Priya:** Do they open them?

**[00:21] Sarah:** ...Some of them.

**[00:21] Priya:** Because I pulled usage on those in January and the outage one had four views in six months, and two of those were me checking it still worked.

**[00:21] Sarah:** Then the design is wrong, which is why we're doing this.

**[00:22] Mark:** Or nobody needed it.

**[00:22] Sarah:** Mark.

**[00:22] Mark:** I'm agreeing with you that the design is wrong. I'm just saying which design.

---

**[00:24] You:** Sarah, earlier you mentioned scrolling through XML. Can you say more about that?

**[00:24] Sarah:** Once a week, roughly, someone asks me a question I can't answer from Dev's spreadsheet, and I end up in the raw export with ten thousand lines of XML trying to find the one thing that matters. I don't want to do that. I want a way to flag the big stuff so it surfaces on its own.

**[00:25] Mark:** That is the thing I have been describing for twenty minutes.

**[00:25] Sarah:** Then we agree.

**[00:25] Mark:** I don't think we do, but alright.

**[00:26] You:** What about customer complaints, do those feed in anywhere?

**[00:26] Sarah:** Yes, that's part of it. We should be tracking complaint volume against outages.

**[00:26] Mark:** Complaints are Twitter and the contact centre. That's Zendesk, completely different database, and the contact centre is a different director. That is not ours.

**[00:26] Sarah:** It's the same customer.

**[00:27] Mark:** It's a different database and a different director.

---

**[00:31] You:** Let me ask about access. Who should be able to see this, and how do people sign in today?

**[00:31] Priya:** Depends. The exec portal is on the old LDAP. We're mid-migration to Okta, that was supposed to finish in January, then February, now it's "sometime in spring." I would not build against LDAP if you can avoid it, but I also can't promise you Okta is there when you need it.

**[00:32] You:** And the dispatchers, do they have accounts?

**[00:32] Mark:** They've got CrewTrak logins. Half of them don't have a corporate email that they read. If you're expecting a dispatcher to log into a web app at three in the morning to find out something's on fire, that isn't going to happen. They've got radios and phones. Some of them have phones that are, let's say, not smartphones.

**[00:33] Sarah:** The board is the primary user.

**[00:33] Mark:** The board is quarterly.

---

**[00:38] You:** On timing, when does this need to exist?

**[00:38] Sarah:** Spring review. I'd like to show something.

**[00:38] You:** Show something, or have it running?

**[00:38] Sarah:** Show something. If it's running, better.

**[00:39] You:** And budget, is there a number I should be designing against?

**[00:39] Sarah:** We've got room in the platform line.

**[00:39] Priya:** The platform line is committed through Q3. That's the Okta migration and the Snowflake re-contract.

**[00:39] Sarah:** We'll find it. Don't design around money, design around what's right and we'll have that conversation after.

**[00:40] Mark:** Famously that conversation goes well.

---

**[00:46] Sarah:** I've got to jump for the pre-read. To summarise: live regional dashboard, exec portal, ideally something to show at the spring review. Mark, we'll sort out the alerting thing separately.

**[00:47] Mark:** The alerting thing is the thing.

**[00:47] Sarah:** We'll sort it out separately. Thanks all.

**[00:47] Priya:** I'll send over the historian schema and the Snowflake model. Fair warning, the schema doc is from 2019 and the firmware update isn't in it.

**[00:48] Mark:** Send me whatever you write up before it goes to Sarah. Not to block it. I'd just like to see it while it can still change.

**[00:48] You:** Understood. Thanks both.

**[END OF RECORDING]**
