# When each fits

Local fits high-volume, privacy-sensitive, or stability-critical work where you have or can justify the hardware and the setup effort. API fits low-to-moderate volume, top-capability needs, and cases where you want to start immediately with nothing to maintain.

## When local fits

Local is the better fit when volume is high enough that per-use API charges would add up, when the data must not leave your machine for privacy or compliance reasons, when you need the model to stay stable and independent of a provider, or when you are running many small automated tasks where a smaller model suffices. It also fits when you have capable hardware already and the time to set it up. The benefits of local reward exactly these conditions.

## When API fits

An API is the better fit when volume is low or moderate so per-use cost stays small, when you need the most capable models available, when you want to start now without buying or configuring hardware, or when you would rather not maintain a system. It also fits occasional heavy tasks that would not justify dedicated hardware. The convenience and capability of an API reward these conditions.

## The agent and automation angle

For agents and automation that make many model calls in loops, the choice sharpens. High call volume favors local on cost, and the privacy of keeping an agent's data in house can matter, but agents often need strong reasoning, which favors API capability. A common pattern is to run frequent, simple agent steps on a local model and route the few steps that need real reasoning to an API, balancing cost against capability per step.

## The per-task habit

The most useful habit is to decide per task rather than once for everything. Some tasks are cheap, private, and simple enough for local; others are occasional, demanding, and better on an API. Routing each task to where it fits captures the cost and privacy of local where they matter and the capability and convenience of API where they matter. The choice is rarely all-or-nothing, and treating it that way usually costs more than it should.
