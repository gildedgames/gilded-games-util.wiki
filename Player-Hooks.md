# Purpose

A Player Hook is an interface designed to implement additional features for player entities. Each Player Hook implementation has a separate instance for each active player in the server, both on client and server. This allows you to develop new interactions designed specifically on each player's specific player state.

# How to use
## Creating a PlayerHook implementation