# Ride
This module adds a port of the bedrock `/ride` command.

## Usage
There are 3 subcommands (`summon_` have been omitted, as I deemed them pretty unnecessary with java mechanics):

## Starting riding
```
ride <targets> start_riding <ride> (teleport_ride|teleport_rider) (if_group_fits|until_full)
```
This subcommand makes `targets` ride the `ride`. If `teleport_ride` is chosen, the targets will be teleported to the ride
\- otherwise, the ride will be teleported to the target which has to be single.

`if_group_fits` will make sure *all* targets can fit on the `ride` before putting them on;
`until_full` puts as many targets as possible on the `ride`.

## Stopping riding
```
ride <targets> stop_riding
ride <targets> evict_rider
```

Both of these stop some riding - `stop_riding` makes the targets dismount; `evict_rider` dismounts the targets' passengers.