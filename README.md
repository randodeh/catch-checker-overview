# Catch checker: did the ball bounce before the catch?

A two-day team hackathon project, UAL Creative Computing Institute, December 2026. The code and data are not public.

## The problem

In cricket, a catch only counts if the ball has not touched the ground first. Low catches are hard to call, because the ball is close to the turf and replays from different angles can disagree.

## What we built

A checker that uses data from a smart cricket ball, which records where it is and how it moves. It checks two things: how high the ball was when it was first touched, and how hard that contact was. It gives a verdict only when both agree. Otherwise, or when the data is poor, it passes the catch to the umpire with its reasons and an evidence plot.

## My role

In a team of four, I labelled the throws by hand from video, without seeing the sensor data, so they could serve as an independent test. I then analysed how the checker performed against my labels, and whether the results still held when the less certain labels were left out.

## Results

On my 53 labelled throws, the checker called 30 correctly, got 1 wrong and passed 22 to the umpire.

## Limits

All the data came from one practice session with one catcher, and there were few throws. These results may not hold for other players, pitches or match conditions.

## Team

Built by Rand Odeh, Robert Vassallo, Shreyansh Jaiswal and Theo Bailey.
