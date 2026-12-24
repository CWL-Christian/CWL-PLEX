# Hardware assembly and no-POST troubleshooting

## Starting point

Woodserver was not a previously assembled computer converted into a server. I built the machine from components salvaged from my past PC builds. The motherboard was the exception: I purchased a replacement ASUS Prime Z270-family board after discovering a problem with my original motherboard.

![Conceptual hardware recovery: no POST, bent socket contacts found during teardown, replacement motherboard.](assets/hardware-recovery.svg)

## Initial failure

During the initial build, the system would not POST (power-on self-test). That is a pre-operating-system failure, so changing Windows, Linux or Plex would not have addressed it.

I tore the system down and physically inspected the components. During this inspection I found bent pins in the motherboard's CPU socket. The i7-7700K uses an LGA socket, so these contacts are on the motherboard rather than on the CPU itself.

## Remediation

I purchased a replacement motherboard and completed the build using the repurposed components. The resulting system subsequently ran Windows and Plex, then Linux Mint and Plex, as documented in the migration case study.

The fault and inspection sequence are based on my firsthand recollection. Original POST codes, photographs, and component-isolation logs are not available in this documentation. I therefore do not claim an independently verified electrical diagnosis or a specific pin failure.

## Key takeaways

- Distinguish a hardware initialization failure from an operating-system or application problem.
- Physical inspection is an essential diagnostic step when a newly assembled system fails POST.
- Reusing serviceable components reduces unnecessary purchases; replacing a known damaged component is different from replacing the entire machine.
- An operational server is the result of both hardware assembly and software deployment.
- Later playback instability was a separate incident; the bent pins were on the original motherboard, **not** evidence that the replacement board was defective.

[Return to project](README.md) · [Verification matrix](verification.md) · [Windows-to-Linux migration](migration.md) · [Operational troubleshooting](incident-report.md)
