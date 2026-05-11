# Sales Pipeline

Central pipeline for NAUCode enterprise deals. Lead → qualified → proposal → won → spawn engagement.

## Quick map

| Need | Path |
|---|---|
| See current deals | `deals/` (subfolders by stage) |
| Read agent definitions | `agents/{inbound-router,proposal-drafter,pipeline-tracker}/AGENTS.md` |
| Read skills | `skills/{icp-matcher,proposal-template-applier}/SKILL.md` |
| Submit inbound lead | Open issue tagged `inbound` |
| Move deal between stages | PR moving deal file between `deals/<stage>/` folders |

## State machine

```
prospecting → qualified → proposal-out → negotiation → won → spawn engagement
                                                    ↘
                                                     lost (with reason)
```

## Who moves deals

- `prospecting → qualified`: `inbound-router` auto-decides per ICP rules; Managing reviews if score ambiguous
- `qualified → proposal-out`: `proposal-drafter` generates, owner role (per deal size) signs
- `proposal-out → negotiation`: `pipeline-tracker` flags inbound response; humans take over conversation
- `negotiation → won/lost`: human decision; record in deal record with reason

## Status

Skeleton. Production-ready when ICP rules and engagement template ready.
