## List of questions/topics

Error handling and reporting

Auxiliary mechanisms (Focus. Dome slit. Dome rotation. Deliberate secondary mirror tip-tilt. Science fold pickoff mirror. Primary mirror cover.) and control flow. Which (if any) will pass through the ACS? Some system somewhere (not the ACS) must have a state model that decides things like, "I cannot start the exposure until the focus gets to the correct position, but I can be moving the science fold pick-off mirror at the same time as the focus."

Safety interlocks. The ACS has no control of safety critical functions. The ACS **never moves any mechanism**, not even the axes. The ACS tells the controllers where they would need to be to make the observation but **makes no statement at all as to whether it is currently safe to move the telescope there**. The ACS knows _nothing_ about whether someone's head is in the way of the telescope.

Non-safety interlocks. The ACS only considers interlocks that are specifically astrometric. For example, the ACS does generate errors if the main drive axes are going to go beyond configured software limits. The ACS does not generate errors for any auxiliary mechanisms (e.g., mirror cover closed, dome closed, focus not yet in position). The telescope state model exists outside the ACS scope. 

ACS detects reports state transitions. It could provide more information on the cause. e.g. AG timeout.
Would this be of use or is this already handled by the TCS?

The ACS provides no controller profiling. I.e., it knows nothing about safe current or torque limits of motors and makes no distinction between demanding moves of sub-arcsecond or the opposite side of the sky.

We have two design paradigms on the table. One is a command 'set' and the other is to wrap all requests into just SET/GET requests. Discuss the pros and cons of each and agree on one.

Zej has philosophical/design issues with the publish/subscribe paradigm. 
I have no objection to pub/sub. My question is how to handle delivery failures i.e. subscriber not listening so ACS/TCS state models become out of sync.

Scope of this ACS is TNT only? That's probably a statement for the 'pointy-head document' rather than here.

There is no unwrap command. There is `TrackDuration` in `TrackInit`, but do we need to be able to force an unwrap or force a maximum wrap in either direction?

Is the 'TCS' machine guaranteed to be a single physical hardware including both TCS and ACS functions? 

Is comms to/from the ACS _always_ from the same place? I.e., are _all_ comms to the ACS via some kind of command broker / command centre or can there be messages from distributed systems? Autoguiders? GUI? Axis Controllers?

Single autoguider or multiple autoguiders?

AG guide packets are always interpreted as Az,Alt errors, never rotation, flexure or optic tip-tilt errors?

Expected timescale to use the second Nasmyth?

Provide NARIT use cases that we can collaboratively encode into this command set there in the meeting rather than just using our [[ListOfUseCases]] ([[UseCaseImplementations]]).

Clarify each side of the ICD's understanding and response to commands arriving out of sequence. (NodeID vs MsgSequence) 

Do axis encoders need calibrating every night? I.e., the `POINT CALIB` command.

How fast does the UI want to poll the ACS? What is UI screen update rate? Are there ACS efficiency issues making polling or publish-subscribe preferable?

## Proposed agenda

As well as agenda, who will attend? I wrote something about this a while ago, but cannot remember where. I am not sure if we are going to be able to get everyone together the entire time, but we do at least need access to input from individuals who represent i] software (Pakawat?), ii] controllers (TGI?), iii] night operations (a telescope operator?). 

I think we start from high level questions about functionality they need, looking at the details of Zej's command set and implementing their use cases. I say that for two reasons. 
1) Science motivation and requirements should drive the low level design, not vice versa. 
2) I don't think the mechatronics team will immediately know the answers off-hand and will need time to find the people who do.

I think the questions about formatting JSON, how many computers there are etc etc can be looked at later and are more likely to generate quick definitive agreement.