# Follow NVIDIA (and W3C—and History)

As an industry, we are exhausting ourselves chasing foundation-model technology providers. We have been here before, and we have discovered a way out before.

The latest advice—paraphrasing here—seems to be: “Throw out 80% of all you did in the past.” After the collective billions already spent, that stings a bit.

So enough about PAIN. Where do we go now?

Well, NVIDIA has, in many ways, led us to HERE. It may seem unlikely that they could also lead us OUT of this situation. That said, two recent open-source deliveries point in that direction:

- [Switchyard](https://github.com/NVIDIA-NeMo/Switchyard)
- [NVIDIA Object Oriented Agent — NooA](https://github.com/NVIDIA-NeMo/labs-OO-Agents)

Both point to a world where cognition is a commodity and governance is a transparent wrapper around it. A more subtle read of NooA is its move to a **call-by-reference** interface from LLM to context. That reference can encapsulate all the tools, memory, and everything else that populated our worlds—before we threw those worlds away following the NEW ORDER? Sorry.

Here is the first example from that repo:

```python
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
```

Note the “await agent.[CALL_BY_REFERENCE]”.  CALL_BY_REFERENCE obeys Python semantics and that call is made from inside the LLM. The LLM is building the context it needs from the Python context from which the reference was made. This is a form of dependency injection AND it brings to that process the power of whatever LLM is doing the calling. What is especially interesting to me is this:

There is NO need for a HUMAN to manage that interface directly. Now at first that seems dangerous… After all, we want to GOVERN AI, not give it open access to sensitive resources, right? Here’s the ’TRICK’ => NOOA allows an AI AGENT to access an endpoint thru an almost unmodified API. That API DOES need to obey a few rules to keep the system from a tangle (such as taking a functional approach to error handling ie do not crash and explain the exception). I’ve given this some thought and have published an interface that’s working for me (and soon others…)

## Model Choice Is Not the Architecture

Now let me connect this to NVIDIA Switchyard. NVIDIA is teaching us—it is a lab-source, open-source project—to deploy foundation-model-agnostic code. The choice of API source or local model can be made on a per-request basis.

If we follow NVIDIA in this way, we can safely ignore the next “80% Extinction Event” (sorry again…). NVIDIA supplies the GPUs that run LLMs locally and remotely, so they “win” either way.

But avoiding model-vendor churn is only half the job. If the LLM can call into context through references, then the missing piece is a standard for the seam between deterministic and non-deterministic code. That is where the W3C—and a little history—enter the picture.

## The Seam Needs a Standard

So now on to the W3C. How could a standards body jump into the messy world of defining a seam between deterministic and non-deterministic code?

Sorry again for the “old man” tilt. When electronic communication was young, it was the Wild West of incompatible systems. A lot of work went into matching “Device A” to “Device B.” The [OSI 7-layer model](https://en.wikipedia.org/wiki/OSI_model) gave us a way to think about that problem, alongside TCP/IP, HTTP, and so on. With standards, programs, devices, and ICs could line up in orderly chains of events to get work done in an orderly way. Hooray.

Similarly, the W3C has produced HTML and CSS standards that make what we do as developers—and what we enjoy as users—possible. Lesser-known W3C efforts such as [RDF](https://www.w3.org/RDF/) and [SHACL](https://www.w3.org/TR/shacl/) are widely used as well.

So I posed a question to myself:

> Hello self: When will the seam between deterministic code—the stuff I have known for some time—and non-deterministic code—the latest AI that I am learning—become clear enough that I can explain to a client which parts we are implementing one way versus the other?
>
> Considering the HUGE operating-cost differential between those approaches, it seems reasonable for me to have a general answer **before** the contract is signed—and to have some validation plan in place so that I can get a check signed later.

Honestly, I have been searching. And my patience is done.

My audacious proposal is that we simplify this into what my father, now passed, used to say:

> Figure out the GOZINTOs, then figure out the GOESOUTOFs, and then figure out the middle.

Sorry, Dad. I have to translate for “these kids”:

> Context → LLM → Effect, Context

If the forward channels—Context → LLM and Context → Effect—and the back channel—LLM → Context—meet a standard, then we can plug and play AI agents and tools in an environment where the tool surface is the API layer that experienced developers have managed for years.

The challenge? OSI Layer 7 is the application layer, and HTTP lives there. An implementation of this conversation might well be implemented as an HTTP conversation, but the Level 7 specification is not nearly rich enough to carry the complexity of an LLM ↔ Context conversation.

## My Audacious Level 8 Proposal

Enter my audacious [OSI Level 8 proposal](https://github.com/laquereric/osi-level-8).

Here is the bonus: per NVIDIA, call by reference is more efficient. Think about it. When you write a SKILL, an LLM has to read the SKILL to understand the byte-by-byte contract the API provides. When one writes deterministic code, that mapping is done mechanically through established packaging standards. We make a big deal out of issues like interpreted versus compiled code and garbage collection. Then the very next line of code moves gigabytes before a single byte is generated. And we pay for (a portion) of that monster machine.

Big foundation-model vendors could easily establish a standard, embed the compiled code, and then compete on a service by service basis with others. Maybe someday they will? Do you think they will?

Please comment below. Until then OSI LEVEL 8 is a big lift that needs help. Thanks for reading.
