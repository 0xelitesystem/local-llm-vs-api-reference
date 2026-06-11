# Cost

A local LLM has a fixed cost in hardware and electricity but no per-use charge, so heavy use is effectively free once the hardware is in place. An API has little or no fixed cost but charges per use, so cost scales directly with volume.

## Local: fixed cost

Running locally means the cost is mostly up front: capable hardware, and the electricity to run it. Once that is in place, each additional request adds essentially nothing, because you are using compute you already own. For very high volume, this can make local far cheaper per request than an API, since the marginal cost approaches zero. The investment is the hardware, not the usage.

## API: variable cost

An API has little fixed cost to start, often just an account and a small funded balance, but charges per use, typically per token. Cost scales directly with how much you use it: more requests and longer prompts and outputs mean a larger bill. For low or moderate volume this is efficient, because you pay only for what you use and avoid buying hardware that would sit idle.

## The crossover

The two cost models cross over at some level of usage. Below it, the API's pay-as-you-go is cheaper than buying and running hardware. Above it, the local model's near-zero marginal cost wins, because the fixed hardware cost is spread across enough usage to beat the per-request API charges. Where the crossover sits depends on your volume, your hardware cost, and the API rates for the models you would otherwise use.

## The hidden costs

Each side has costs beyond the obvious. Local includes your time to set up and maintain the system, plus hardware that depreciates and may need upgrading as models grow. API includes the ongoing attention to caps and usage so the variable bill does not surprise you. A full cost comparison weighs setup and maintenance time against ongoing usage charges, not just hardware price against per-token rate.
