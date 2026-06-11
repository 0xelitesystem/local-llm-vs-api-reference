# What each means

A local LLM is a model that runs on your own computer or server, doing its work entirely on your hardware. An API model runs on a provider's infrastructure, and you send requests to it over the internet and get responses back. The difference is where the computation happens.

## Local LLM

A local LLM is downloaded and run on hardware you control, such as your own machine or a server you operate. The model weights live on your disk, and generating a response uses your processor, memory, and where available your graphics hardware. Nothing about the request leaves your machine, and there is no per-request charge, because you are using compute you already own.

## API model

An API model lives on the provider's servers. Your tool sends the prompt to the provider, the provider runs it on their hardware, and the response comes back over the internet. You never handle the model itself; you handle requests to it. The provider bills you for usage, typically per token, and in return manages all the hardware and the model.

## The split that follows

Almost every difference between the two flows from where the computation happens. Local means your hardware, your data staying put, no per-use cost, and the limits of what your machine can run. API means the provider's hardware, your data sent out, per-use cost, and access to models far larger than most local hardware could handle. The following sections work through each of these in turn.

## Not mutually exclusive

Local and API are not an either-or for a whole operation. Many builders use a local model for some tasks and an API for others, routing each request to wherever it fits best. A small, frequent, privacy-sensitive task might run locally while a heavy, occasional, capability-demanding task goes to an API. Thinking per-task rather than per-operation often gives the best of both.
