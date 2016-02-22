We are exposing three types of things that need an outwards-facing namespace: 
 - messages, these live in stan::proto
 - thin wrappers, these also live in stan::proto
 - callbacks, these implement additional logic and do not necessarily deal with protobuf types as function inputs/outputs.  Stan already has a defined structure for callback namespaces and these go in the Stan-appropriate namespace