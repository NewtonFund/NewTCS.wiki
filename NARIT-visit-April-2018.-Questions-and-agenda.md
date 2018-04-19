## List of questions/topics

Error handling and reporting

Auxiliary mechanisms (Focus. Dome slit. Dome rotation. Deliberate secondary mirror tip-tilt. Science fold pickoff mirror. Primary mirror cover.) and control flow. Which (if any) will pass through the ACS? Some system somewhere (not the ACS) must have a state model that decides things like, "I cannot start the exposure until the focus gets to the correct position, but I can be moving the science fold pick-off mirror at the same time as the focus."

Safety interlocks. The ACS has no control of safety critical functions. The ACS **never moves any mechanism**, not even the axes. The ACS tells the controllers where they would need to be to make the observation but **makes no statement at all as to whether it is currently safe to move the telescope there**. The ACS knows _nothing_ about whether someone's head is in the way of the telescope.

Non-safety interlocks. The ACS only considers interlocks that are specifically astrometric. For example, the ACS does generate errors if the main drive axes are going to go beyond configured software limits. The ACS does not generate errors for any auxiliary mechanisms (e.g., mirror cover closed, dome closed, focus not yet in position). The telescope state model exists outside the ACS scope. 

The ACS provides no controller profiling. I.e., it knows nothing about safe current or torque limits of motors and makes no distinction between demanding moves of sub-arcond or the opposite side of the sky.

We have two design paradigms on the table. One is a command 'set' and the other is to wrap all requests into just SET/GET requests. Discuss the pros and cons of each and agree on one.

Zej has philosophical/design issues with the publish/subscribe paradigm. I failed to understand the point being made. Zej, can you specify the questions here?

Scope of this ACS is TNT only? That's probably a statement for the 'pointy-head document' rather than here.

There is no unwrap command. There is `TrackDuration` in `TrackInit`, but do we need to be able to force an unwrap or force a maximum wrap in either direction?

Is the 'TCS' machine guaranteed to be a single physical hardware including both TCS and ACS functions? 

Is comms to/from the ACS _always_ from the same place? I.e., are _all_ comms to the ACS via some kind of command broker / command centre or can there be messages from distributed systems? Autoguiders? GUI? Axis Controllers?

Single autoguider or multiple autoguiders?

Expected timescale to use the second Nasmyth?

Provide NARIT use cases that we can collaboratively encode into this command set there in the meeting rather than just using our [[ListOfUseCases]] ([[UseCaseImplementations]]).

Clarify each side of the ICD's understanding and response to commands arriving out of sequence. (NodeID vs MsgSequence) 

Do axis encoders need calibrating every night? I.e., the `POINT CALIB` command.

## Proposed agenda