# Three of Spades Game Agent Challenge

Welcome to the Three of Spades Game Agent Challenge! Your task is to create a set of rules that will tell a computer how to play the Three of Spades card game. You'll need to decide what card to play in three different situations.


# Simplified version of the game

- We will have two suites [Spades, Heart]
- Spade is always trump
- The bots will play 1 v 1 against each other for 2000 games. As bidder for 1000 games, as defender for 1000 games.
- Player starting the game alternates every game.

## The Challenge

You will need to write rules for these three situations:

1. `startRound`: Which card should you play when you're starting a new round?
2. `pickRunningSuite`: Which card should you play when you have running suite.
3. `toCutOrNotToCut`: Which card should you play when you do not have running suite.

## Example Rules (BlindGreedyAgent)

Here's how a simple set of rules works:

```
startRound:
    # Rule: Always play your highest card

pickRunningSuite:
    # Rule: Always play your highest card of the running suite

toCutOrNotToCut:
    # Rule: If you have a trump card, play your lowest trump. Otherwise, play your lowest card
```

## What You Know in Each Situation

In each situation, you can see:
- player_hand : The cards in your hand
- The current round information (`round`), which tells you:
  - running_suite
  - trump_suite
- discarded_cards : what cards were played in previous rounds.

## Helpful Tools

You can use these tools to help make decisions:

- `getHighestRankedCards(cards)`: Gets highest cards (if you have two A's, it will return both)
- `getHighestRankedCardInSuite(cards, suite)`: Shows you your highest card of a specific suit
- `getLowestRankedCardInSuite(cards, suite)`: Shows you your lowest card of a specific suit
- `getLeastValueCard(cards)`: Shows you your lowest value card
- `getRandomCard(cards)`: Picks a random card from a group of cards

## Tips for Creating Good Rules

- Think about which cards are most valuable in different situations
- Consider when it's best to use trump cards
- Look at your hand and plan your moves
- Think about your chances of winning the round
- Remember that the Three of Spades is special!

Good luck, and may the best rules win! 