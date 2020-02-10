# February 10th, 2020

Present: Frank Hunleth, Hideki Takase, João Freitas
Next meeting: February 24th 2020, 12:00 UTC, https://smartrent.zoom.us/j/2999021001

## Discussion

Frank discussed the current status of the embedded Erlang website proposal. It is waiting for the board.

## Update on projects

* João - Working on improved Yocto support with CI

* Hideki - Working on technical article for Nerves and reported issue found with latest Raspberry Pi Zero system

* Frank - Gave updates on the improved networking in Nerves and the nerves_initramfs project and its possible future use with erlinit on Yocto.

## Update on proposals

No progress on proposals reported.

# January 27th, 2020

Present: Frank Hunleth, Justin Schneck, Hideki Takase, Peer Stritzinger, João Freitas
Next meeting: February 10th 2020, 12:00 UTC, https://smartrent.zoom.us/j/2999021001

## Discussion

Frank discussed the the embedded working group proposal to the board. The results were positive. There are a few revisions to the financial aspects but they seem acceptable

Frank opened the floor to ask around for everyone to share an update on what is happening in their projects.


## Update on projects

João
Building an elixir / erlang image that can be easily deployed. 
Working on automation to integrate the yocto tooling into CI.
Researching a bug with calls to missing linux utilities. 

Peer
First GRiSP 2 hardware has arrived. 
Researching: Improving boot time (working proposal)
New project review meeting: GRiSP had a major impact. Great News! :)

Hideki
Has been spending time writing an article about the power of Nerves in embedded.

Frank
NervesConf will be held in Chattanooga TN Oct 22nd.

Justin
Justin gave an update on Elixir 1.10. Everything seems to be functional except for the Nerves tests. 

## Update on proposals

Peer is making progress on the proposal for improving boot time. 
Peer made a request for more proposals to be crafted and submitted.

The call closed with a discussion about upcoming conferences attendance.

## Upcoming conference attendance 

* EMPEX LA - Peer
* CodeBEAM SF - Frank, Hideki
* CodeBEAM STO - Peer, João
* Lonestar Elixir - Justin

# January 13th, 2020

Present: Frank Hunleth, Justin Schneck, Hideki Takase, Peer Stritzinger, João Freitas
Next meeting: January 27th, 2019, 12:00 UTC, https://smartrent.zoom.us/j/2999021001

## Discussion

Embedded Erlang website proposal

Frank needs to send out an update to the board.
Peer received response from the board that the working group needs to vote to support the proposals. We discussed the voting that is listed in the bi laws.

A vote was held on the proposal for developing a marketing site to promote the working group.

In Favor:
Frank
Peer
Justin
João
Hideki

Frank opened discussion about a new proposal regarding distribution of pre compiled binaries of native code through hex. The example is for ports and nifs with c and c++ code requiring complicated build environment setups cause frustration for developers. The idea has the support of the tools and packaging working group. 

Peer discussed a proposal for speeding up the boot time for Erlang VM. Through discussion with the Erlang core, Peer has discovered that a majority of the start up time is used with loading lots of beam files at boot. 

We discussed who is available to fulfill the engineering that would be required to perform the work on the two new proposals. 

# October 21, 2019

Present: Frank Hunleth, Justin Schneck, Yutaka Kikuchi, Hideki Takase, Peer Stritzinger

Next meeting: November 4th, 2019, 12:00 UTC, https://smartrent.zoom.us/j/2999021001

## Discussion

We recapped the discussion from the previous meeting about reaching out to the marketing team at Very about building out a website to represent our group.

We spent time discussing the need to formalize a request for funds from the EEF. During this time we discussed possible initial projects that these funds could be applied to.

## Action Items

* All: Continue to provide websites to use as examples for marketing to form a look and feel for our site.
* Peer: Take an initial pass at writing up a document for requesting funds from EEF.

# October 7, 2019

Present: Frank Hunleth, Hideki Takase, Peer Stritzinger

Next meeting: October 21, 2019, 12:00 UTC, https://smartrent.zoom.us/j/2999021001

## Discussion

We discussed the initial goals of for the working group:

* Create marketing website that show cases companies using embedded Erlang, GRiSP, and Nerves.
* Find and sponsor projects that benefit embedded and the whole Erlang ecosystem. Examples:
  * Faster BEAM startup time
  * OTP SuperCarrier feature, but this has already been implemented
* Ask for budget from the EEF

We spoke more about the embedded systems marketing site:

* Talk with marketing WG for help creating it
* Add information about memory, CPU, and power budgets needed to run embedded Erlang
* Where do we put the website? Is it it's own site or is it under the foundation? Unresolved.

We spoke about the time and frequency of the call:

* Opinion is that this time is good for those who attended
* Hideki will likely miss the Nov 4th call

## Action items

* Frank to reach out to the marketing team for help with the website 
