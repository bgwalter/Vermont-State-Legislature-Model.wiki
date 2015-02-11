While a bill goes through many steps, from formation to passing, this model will look at only the initial steps in the committee forming the bill. 

When the model is run, it is assumed that a bill has already been drafted, and that the committee has chosen to hear it. The committee's resulting discussion is broken down into 4 distinct steps:

1. **Initial impressions of the bill** - Committee members read the bill for the first time and form an opinion on it.
2. **Witnesses (and other outside influences)** - WItnesses come into the committee room and speak to the members and try to sway the members one way or another. In this step, influence from other outside sources (such as the media, a legislator's constituency, etc.) will also sway members.
3. **Discussion of the bill** - The committee discusses the bill, and each member attempts to bring the bill more inline to their own beliefs. Member opinions may or may not change during this stage, depending on what is being tested.
4. **Vote** - A vote is called, it is recorded which way each member voted.

Each step is laid out in more detail below.


# Initial Impressions of the Bill

The functions describing how a committee member first feels about a bill are simple linear functions. A positive outcome (0 < x <= 1) indicates that the bill's position falls inside the member's opinion segment. The higher the number, the more the member approves of the bill. An outcome of 0 indicates the the bill falls exactly on the edge of the member's opinion segment. A negitive number indicates that the bill's position is outside of the member's opinion segment and that they disagree with the bill.

One way to think of this is to imagine that the bill is comprised of 10 statements, each statement proposing something unique, and each statement holding equal weight to each other. When the member forms an opinion of '1', they agree with all 10 statements on the bill and would not change them. An opinion of '0'  would mean that they agree and would not change half of the 10 statements, but they would change the other 5. When their opinion is a negative number, they completely disagree with each statement and would change all of them. The larger the negative number, the more strongly they feel against the bill.

The function to form this opinion is titled `formOpinion` and is in `Agent.cpp`. The equations used in the code are as follows:

```c++
// if the bill is to the left of the agent's opinion
if (billOpn < opn) return (1 + (billOpn - opn) / uncrtn);
// if the bill is to the right of hte agent's opinion
if (billOpn > opn) return (1 + (opn - billOpn) / uncrtn);
// if the bill's position is the same as the agent's
else return 1;
```

# Witnesses (and other outside influences) 

[More information about agent-witness interactions](https://github.com/vpascow/Vermont-State-Legislature-Model/wiki/Agents-%28Committee-Members%29#witnesses)

# Discussion of the bill


# Vote