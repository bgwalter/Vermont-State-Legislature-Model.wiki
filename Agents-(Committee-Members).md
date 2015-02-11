
Every agent (committee member) has a series of attributes the denote their political ideology, their position on the committee, their friends, how influencial they are, etc.

Agents are derived from the 'object' class which has the attributes 'opinion', 'uncertainty', and 'opinion segment'. Please refer to the [object page](https://github.com/vpascow/Vermont-State-Legislature-Model/wiki/Objects#object-class) for a detailed outline of each of those terms. 


# Interaction

## between agents

The model for agent interaction was guided by a paper titled Meet, Discuss, and Segregate! by Gerard Weisbuch et. al. (2002). 

From the above paper, it is assumed that agents that have similar opinions on a subject are willing to speak to one another and have influence over each other's opinions on said subject. It is also assumed that agents with very different viewpoints will fail to influence each other one way or another due to lack of common ground. 

In this model, agents are 'similar in idealology' if their opinion segments overlap. When they interact with one another, the first step in the program is to check for this common ground. If it exists, they speak and both agents adjust their opinions to be closer to one another. Agents who are more certain in their opinions (smaller value of uncertainty) will change their opinions less with each interaction, as opposed to an agent who is very uncertain of their opinion and can easily be swayed.

To simulate this, equations 1 and 2 from Weisbuch et. al. were used and slightly modified. From the paper:

> Suppose that the two agents have opinion x and x'. (...)
>
> ```
>    x = x + μ * (x' - x)       (1)
>    x' = x' + μ * (x - x')     (2)
> ```   
> where μ is the convergence parameter whose values may range from 0 to 0.5.

For the purposes of this simulation, μ was changed to reflect the agent's [uncertainty](https://github.com/vpascow/Vermont-State-Legislature-Model/wiki/Objects#uncertainty), which varies from agent to agent.


#### Belief hardening

A future implementation will include the ability for agents to 'harden' their beliefs. Essentially, after each interaction with another agent, an agent becomes more certain in their beliefs and so their uncertainy value decreases, thus slimming their opinion segment. Please refer to section 5 (Threshold Dynamics) in Weisbuch et. al., particularlly equations 3 through 6, for more detail.


## with outside sources

#### Witnesses

A witness holds an opinion that is represented as a number between -1 and 1. In this scenario, we're assuming that committee members will be more open minded when listening to witnesses and so to simulate this, the witness' uncertainty is automatically set to 1. As an example if a witness comes in with an opinion of -0.5, a somewhat conservative committee member with an opinion of 0.2 would be influenced by the witness despite their ideological differences, but someone who is much more conservative, say 0.8 (with an uncertainty of less than 0.3), would be so different from the witness that their opinion would remain unchanged.

Witness-agent interaction is accomplished in a function (`talkToWitness()` in `Agent.cpp`) called by the agent. The function is identicle to agent-agent interaction, with the exception that the wtiness' opinion does not shift.

The reasoning for the witness holding a steadfast opinion is that they are representing one point of view on the bill to the committe and are assumed to hold fast to their opinion throughout talking to the committee.

## with the bill