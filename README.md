# Catch checker: did the ball bounce before the catch?

A two-day team project from Human in the Loop, the Creative Computing Institute (CCI) hackathon at University of the Arts London, December 2026. The code and data stay private because they include material shared with us in confidence. Our team won.

## The problem

In cricket, a catch only counts if the ball has not touched the ground first. Low catches are hard to call, and replays from different angles can disagree.

## What we built

A checker that uses data from a smart cricket ball, which records where it is and how it moves. It checks how high the ball was at first contact, and how hard that contact was. It gives a verdict only when both agree. Otherwise, or when the data is poor, it passes the catch to the umpire with its reasons and an evidence plot.

## My role

In a team of four, I labelled the throws by hand from video, without seeing the sensor data, as an independent test. I then analysed how the checker performed against my labels, and whether the results still held when the less certain labels were left out.

## Results

On my 53 labelled throws, the checker called 30 correctly, got 1 wrong and passed 22 to the umpire.

## What we learned

Throws that bounced had mostly been thrown from lower down, so height gave away much of the answer. Our models scored only a little better than release height alone, so they had partly learned how each throw was made rather than whether the ball bounced. The score above probably looks better than it would in a real match. A fairer test needs throws that all start the same way, and a sensor that captures the impact in more detail.

## Limits

The data came from one practice session with one catcher, and there were few throws. Results may not hold for other players or pitches.

## Team

Built by Rand Odeh, Robert Vassallo, Shreyansh Jaiswal and Theo Bailey.
