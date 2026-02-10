Reconstruction import may be one of SWC or NMCP JSON formats.

**SWC**

SWC files must contain both the axon and dendrite nodes.  Node structure type must be identified using one of the "standard" SWC types:

`soma = 1`
`axon = 2`
`basalDendrite = 3`
`apicalDendrite = 4`

**JSON**

The NMCP JSON format for input is described by this 
[schema](https://github.com/user-attachments/files/25213911/portal-reconstruction-schema.json).

A v2 of this format is expected that will better match the current portal terminology.
