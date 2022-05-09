## Overview

This is a new way to invite people through the onboarding contract (join.seeds)

It will serve two purposes:
- Campaign invite proposals
- Private funding of campaigns via service accounts 

There's another ticket for proposals changes for the first type here: #237

## SPEC

Join.seeds has an additional table called campaigns - they are campaign sponsors

### Table campaigns

Fields

- ID
- type = campaign or private - private is privately funded
- Originating account - origin of the funds
- Owner account - the primary account that is winner of the campaign. 
- Max. Amount to give out per invite
- Reward owner - the account that receives the reward each invite
- Reward per invite - Amount of reward that goes to reward owner!
- Amount planted (default: 5)
- List of authorized accounts - accounts that are allowed to call create invite from these funds
- Total Seeds - the total amount of Seeds in this campaign
- Remaining - the remaining Seeds in this campaign

#### Example Table

There's two example entries, each has a uniqe ID (increasing counter)

ID 0 is a campaign that was an invite campaign and paid for by the seeds community - this was voted in, and can be voted back out again

ID 1 is a private campaign created by "org1" - the org creates a campaign and can then use it, but they can also authorize a service account - for example one owned by Hypha and our backend API - which can send out Seeds on the behalf of org1

ID 1 has no reward.

id | Type | Name origin | Name owner | max_amount_per_invite | planted | Reward owner | reward | List of authorized | TOTAL SEEDS | Remaining Seeds
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
0 | campaign | gift.seeds | thealchemist | 2000 | 5 | thealchemist | 20 | Illumination, servc.seeds | 200,000 | 200,000
1 | private | org1 | org1 |   | 5 | (none) | 0 |   |   |  
  |   |   |   |   |   |   |   |   |   |  


### Actions

#### ACTION createcampg(.... all of the table entries above)

Before calling this action, send funds to join.seeds as the sponsor - the sponsor is then the same account as the “origin” account - the origin of the funds.

So the sequence of events is
1. Send seeds to join.seeds from sponsor account
2. create campaign with origin set to sponsor account

##### Example

Private sponsor "illumination" creates a campaign 100k Seeds, 1000 max per invite, 10 planted per invite, 5 reward (doesn't make sense to reward himself but whatever)

```
illumination sends 100,000 Seeds to join.seeds
illumination calls createcampg 
type: private
origin: illumination
owner: illumination
max_amount_per_invite: 1000
planted: 10
reward_owner: illumination
reward: 5
total: 100,000

```

#### ACTION campinvite

Parameters:
ID (?)
Owner account
Authorizing account (signs)
Amount planted (>= 5)
Amount liquid (< max)
checksum256 invite_hash

#### ACTION addauthorized

addauthorized ACTION
Owner (signs)
Campaign invites ID
Account

#### ACTION remauthorized
Remove authorized ACTION
Owner (signs)
ID
Account

#### ACTION returnfunds
Return funds
Origin (signs) / Owner (signs)
ID
