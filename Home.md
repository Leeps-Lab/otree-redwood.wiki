Welcome to otree-redwood!
=========================

otree-redwood is a library that enables oTree experiments to use websockets.
An oTree page might collect one decision per player on the order of one minute.
With websockets, player decisions can be collected and broadcast to other
players in the group within tens of milliseconds without leaving the current
page.

otree-redwood includes two parts:

1. Server-side Python modules let the experimenter control how player input is collected and broadcast amongst a group.
2. Client-side Javascript modules to integrate websocket events into existing user interfaces.

LEEPS Lab has used otree-redwood to create several experiments:

* [General Bimatrix](./Examples#general-bimatrix)
* [Stochastic Bimatrix](./Examples#stochastic-bimatrix)
* [Imperfect Monitoring](./Examples#imperfect-monitoring)

Contents:
=========

* [Getting Started](./Getting-Started)
* [Concepts](./Concepts)
* [Examples](./Examples)
* [Groups](./Groups)
* [Webcomponents](./Webcomponents)
* [Output](./Output)