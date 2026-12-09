# Match and camera notes

## From lobby to race

The lobby handles the queue and forms a match. The race server admits the
expected players, assigns start slots, and runs the race. The client requests
a mode and displays the status it receives.

The shared code in this repo covers the handoff between those Places. The
full queue and race runtime were developed in the larger game workspace;
adding these modules alone doesn't start a matchmaking service.

`MatchProtocol` reads the teleport payload into a known shape. It checks the
schema version, mode, match ID, player IDs, player count, and capacity, along
with the other field types. Repeating a user ID or declaring a count that
doesn't match the list rejects the payload.

`MatchAdmission` adds the runtime context: which Place should have sent the
players, and how old the payload may be. It returns a reason such as
`UnexpectedSource` or `StalePayload` when that check fails. These checks are one
part of admission; they don't authenticate every aspect of a session by
themselves.

The payload is versioned because the two Places can be updated separately.
If their expectations differ, rejecting the handoff is easier to diagnose
than silently reading it with the wrong assumptions.

The client can ask for Solo or Online, cancel, set readiness, and request queue
status. Rewards and start slots aren't parameters on that API.

## Slip recovery

The source snapshot's slip controller separates the slide motion from the
animation sequence. Entry speed sets the initial slide velocity; steering and
chained slips can adjust it while active.

Animation callbacks carry a sequence token and check the current character
before changing state. This matters when recovery is delayed but the player
has already died, reset, or entered a different sequence. The sprint controller
applies the post-slip speed multiplier so two controllers don't independently
write walking speed.

## Ceremony camera

`CameraFit.Collect` gathers corners from visible stage parts and active
participants. It also includes room around the podium and watcher slots.

`CameraFit.Solve` projects those points into a camera basis and works out the
distance needed to fit them horizontally and vertically. The top boundary is
reduced by the results banner. An optional fixed center and minimum distance
let the caller keep the shot steady during animation.

This module handles framing. The caller still chooses the scene, participants,
and when to update the camera.
