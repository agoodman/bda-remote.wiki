# Abstract

Lots of new game modes are possible with the addition of non-player craft. There are logistics challenges involved, such as file storage, team affiliation, and coordinating with ongoing competition state. This will require modifications to both the API and DLL.

# Requirements

## Remote orchestration support

Web service API must be aware of NPC logistics to incorporate them into competition gameplay and scoring.

## DLL support

BDA code must be modified to support NPCs in competitions.

# Proposal: Competition phases

## Overview

Using phase-based competitions, we can achieve custom behavior as needed by implementing new phases with the desired behavior and then configuring the API accordingly. Each phase represents a discrete set of rules for things like team assignments, targeting, and stage activation. Competition organizers can choose from a set of predefined phases and configure their properties to achieve a wide variety of gameplay options.

## Options

### Free-for-All (FFA)

All players are assigned on separate teams and battle to the death. This is the Runway Project Season 1 model.

### Oddball

All players except one are assigned on the same team. Team assignment changes on hitting the oddball.

### Piñata (NPC Oddball)

All players are assigned on the same team. A NPC craft spawns on a different team.

## Implementation

### Domain Model

Competition has many Phases

### Migrations

Add Phase model. Create a default FFA phase for any existing competition to represent a single phase.

### API

DLL must fetch phases as part of the remote orchestration process.
