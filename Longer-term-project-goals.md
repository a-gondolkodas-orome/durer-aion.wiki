Longer term project goals

_add ideas here if they are not concrete enough for issues_

## 1. adding games to the practice set after a live competition ended should be a minimal change

The competition uses boardgame.io, the practice site has an in-house framework. They haveany similarities, but it is still non-trivial work to migrate a boardgame.io implementation to the practise site.

Possible solutions:

*  have one framework for both cases
*  keep the frameworks, but move the relevant parts closer together, e.g. have the same interface for moves, move validation, winner determination etc
*  add a migration guide/script
*  ✅ add a dedicated skill for an ai agent
