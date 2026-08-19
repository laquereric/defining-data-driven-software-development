Follow NVIDEA (and W3C and History)
As an industry we are exhausting ourselves following Foundation Model technology providers. We have been there before and we have have discovered the way out before.
With the latest advice being (I paraphrase) ‘Throw out 80% of all you did in the past’ after collective billions have been spent stings a bit…
So enough about PAIN… Where do we go now?
Well NVIDEA has in many ways lead us to HERE and it might seem unlikely that they might actually lead us OUT of this situation. That said, two recent open source deliveries DO point the way:
Switchyard - https://github.com/NVIDIA-NeMo/Switchyard
Nvidea Object Oriented Agent - NooA  - https://github.com/NVIDIA-NeMo/labs-OO-Agents
Both of these post to a world where cognition is a commodity and governance is a transparent wrapper around it. A more subtle read of NOOA is the move to a ‘Call by reference’ interface from LLM to Context. This reference can encapsulate all the tools, memory, and everything else that populated our worlds (before we threw those worlds away following the NEW ORDER? … sorry). Here is the first example from that REPO:

Python Source:

import asyncio

from nooa import Agent


class FeedbackAgent(Agent, llm=llm):
    """You are an agent specializing in analyzing customer feedback."""

    async def analyze_feedback(self, text: str) -> str:
        """Analyze customer feedback for sentiment and key topics in one sentence."""
        ...


async def main():
    agent = FeedbackAgent()
    result = await agent.analyze_feedback("Great product, but shipping was slow")
    print(result)


asyncio.run(main())

Note the “await agent.[CALL_BY_REFERENCE]”.  CALL_BY_REFERENCE obeys Python semantics and that call is made from inside the LLM. The LLM is building the context it needs from the Python context from which the reference was made. This is a form of dependency injection AND it brings to that process the power of whatever LLM is doing the calling. What is especially interesting to me is this:

There is NO need for a HUMAN to manage that interface directly. Now at first that seems dangerous… After all, we want to GOVERN AI, not give it open access to sensitive resources, right? Here’s the ’TRICK’ => NOOA allows an AI AGENT to access an endpoint thru an almost unmodified API. That API DOES need to obey a few rules to keep the system from a tangle (such as taking a functional approach to error handling ie do not crash and explain the exception). I’ve given this some thought and have published in interface that’s working for me (and soon others…)

Now let me take a moment to relate this to the NVIDEA Switchyard project => NVIDEA is teaching us (it’s a lab source open source project…) to deploy foundation model agnostic code. The choice of API source or local model can be made on a per request basis. If we follow NVIDEA in this way, we can safely ignore the next ’80% Extinction Event’ (sorry again…). NVIDEA supplies the GPU that run LLMs locally and remotely so they ‘win’ either way.

So now on to the W3C… How could a standards body jump into the messy world of defining a seam between deterministic and non-deterministic code?

(Sorry again for ‘old man’ tilt…) When the electronic communication was young, it was the ‘Wild West’ of incompatible systems and a lot of work was done trying to match ‘Device A’ to ‘Device B’. The OSI 7 layer model (https://en.wikipedia.org/wiki/OSI_model) came to the rescue With TCP/IP, HTTP etc. With that standard, programs, devices, ICs could all line up in orderly chains of events to get work done in an orderly way. Hooray!

Similarly, the W3C has produced HTML and CSS standard that make what we de (and developers) and what we enjoy (as users) possible. Lesser known W3C efforts like RDF https://www.w3.org/RDF/ and SHACL https://www.w3.org/TR/shacl/ are widely used as well. So the question I posed to myself:

Hello self => When will the seam between deterministic code (the stuff I have known for some time) and the non-deterministic code (the latest AI that I am learning) clarify to the point where I can explain to a client what parts we are implementing in one way verses the other. Considering the HUGE operating cost differential between those approaches, it would seem reasonable for me to have a general answer BEFORE the contract is signed and have some validation plan in place so that I can get a check signed later.

Honestly… I have been searching… And my patience is done => My audacious proposal is that we simplify this into what my father (now passed) used to say:

Figure out the GOZINTOs then figure out the GOESOUTOFs and then figure out the middle

Sorry Dad... I have to translate for ‘these kids'

Context => LLM => Effect,Context

If the forward channels ( Context => LLM and Context => Effect) and the back channel ( LLM => Context ) meet a standard, then we can ‘plug and play’ AI agents and tools is an environment where the tool surface is the API layer that experienced developers have managed for years. The challenge? OSI Level 7 (the top) is HTTP.  An implementation OF this conversation might well be implemented as an HTTP conversation, the Level 7 specification in not nearly rich enough to carry the complexity of an  LLM <=> Context conversation.

Enter my (audacious) ‘OSI Level 8’ proposal… https://github.com/laquereric/osi-level-8 . Here is the bonus: Per Nvidea, the call by reference is more efficient! Think about it… When you write a SKILL, and LLM has to READ the SKILL to understand the byte by byte contract the API provides. When one writes deterministic code, that mapping is done mechanically through established packaging standards. We make a big deal out if issues like interpreted versus compiled code and garbage collection. Then the very next line of code moves gigabytes before a single byte is generated. And we pay for (a portion) of that monster machine. 

Big foundation model vendors could easily establish a standard, embed the compiled code, and then compete on a service by service basis with others. Maybe someday they will? Do you think they will?

Please comment below. Until then OSI LEVEL 8 a big lift that needs help. Thanks for reading.