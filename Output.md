Output
======

When using otree-redwood, you'll probably want to generate output that isn't particularly compatible with oTree's normal output generation system. For example, if you have a chat app you'd want the output to be a table where each row is a message sent by a player. If you're using [DecisionGroup](./Groups#DecisionGroup), you'd want the output to show decisions and payoffs at each point in your game's history. This would be difficult to do with oTree's normal output generation, so redwood provides a specialized way to generate these types of output.

As of oTree 3.0, oTree now has a system for generating custom table output files. This means that there's now two ways to create output for redwood projects. The oTree system is simpler in some ways, so if you're using oTree 3.0 that's probably the route you should take. However, a description of redwood's original export system is also included below for completeness.

Redwood Event Model
-------------------

To understand exports for redwood, we first need to describe redwood's `Event` Model. `Event` is a Django [Model](https://docs.djangoproject.com/en/3.0/topics/db/models/) which represents a single message sent using redwood. Every time a message is sent by a player or by the server, one of these `Event` models is created to record that the message was sent. These `Event`s can be retrieved by querying `BaseGroup.events`, with `DecisionGroup.get_decision_events_list`, or with redwood's builtin output system.

These `Events` include several useful fields:

* **timestamp**: [datetime.datetime](https://docs.python.org/3/library/datetime.html#datetime-objects)
  * The time this message was sent
* **participant**: _otree.Participant_
  * A reference to the participant who sent this message, or `Null` if it was sent by the server
* **channel**: _str_
  * The channel this message was sent on
* **group**: _Group_
  * The group this message was sent in
* **value**: _any JSON encodable_
  * The actual message sent

Exports with oTree Custom Export
--------------------------------

As of oTree 3.0, oTree comes with a way to create custom output CSVs. You can read about this custom output system [here](https://otree.readthedocs.io/en/latest/admin.html#custom-export). In short, you just define a function called `custom_export` at the bottom of `models.py` which takes one argument `players`, a Queryset of all of the Player objects associated with your experiment.

It's generally easier to ignore this `players` argument and instead query your `Group` model directly, using that to generate your output. This is probably better explained with a simple example.

In models.py:
```python
class Group(DecisionGroup):

    ...

    def get_output(self):
        # identifying information for this group
        session_code = self.session.code
        round_number = self.round_number
        id_in_subsession = self.id_in_subsession

        # get the period start time and the two players' participant codes
        start_time = self.get_start_time()
        players = self.get_players()
        player_1_code = players[0].participant.code
        player_2_code = players[1].participant.code
        # add one row for each group_decisions event (each time someone changed their decision)
        for event in self.get_group_decisions_events():
            p1_decision = event.value[player_1_code]
            p2_decision = event.value[player_2_code]
            # adjust timestamp to be relative to period start
            relative_timestamp = (event.timestamp - start_time).total_seconds()
            yield [session_code, id_in_subsession, round_number, relative_timestamp, p1_decision, p2_decision]


def custom_export(players):
    yield ['session_code', 'id_in_subsession', 'round_number', 'timestamp', 'p1_decision', 'p2_decision']
    for group in Group.objects.all().prefetch_related('events'):
        yield from group.get_output()
```

You can see that `custom_export` yields one header row, then queries the Group model and yields from Group's `get_output` method. This method generates several rows of output for each Group object in the experiment. In this case, it simply prints both players' decisions each time one of them changes, along with the timestamp (adjusted to be relative to the start of the session). This is about the simplest possible form of redwood output and will probably need to be modified depending on your experiment's specific needs.

Exports with Redwood Export System
----------------------------------

You should probably use the above technique to make output, but redwood's original output generation system is included here as well. To use redwood's output generation tools, all you have to do is create a file called `views.py` in your experiment folder which defines two functions:

* `get_output_table_header(groups)`
* `get_output_table(events)`

`get_output_table_header` should return a list of strings defining the header for your output CSV. The argument `groups` is a list of all the group objects associated with your session.

`get_output_table` is called once per group object and should return a list of rows containing the output for that group. Each row in this list should be another list of strings or numbers. `events` is a list of all the `Event` objects associated with that group. Here's how the same example as above would be implemented with this system.

In views.py:
```python
def get_output_table_header(groups):
    return ['session_code', 'id_in_subsession', 'round_number', 'timestamp', 'p1_decision', 'p2_decision']

def get_output_table(events):
    # get the relevant group object from the first event in the list
    group = events[0].group
    rows = []

    # identifying information for this group
    session_code = group.session.code
    round_number = group.round_number
    id_in_subsession = group.id_in_subsession

    # get the period start time and the two players' participant codes
    start_time = group.get_start_time()
    players = group.get_players()
    player_1_code = players[0].participant.code
    player_2_code = players[1].participant.code

    # filter the events array down to just events sent on the 'group_decisions' channel
    group_decisions_events = [event for event in events if event.channel == 'group_decisions']
    for event in group_decisions_events:
        p1_decision = event.value[player_1_code]
        p2_decision = event.value[player_2_code]
        relative_timestamp = (event.timestamp - start_time).total_seconds()
        rows.append([session_code, id_in_subsession, round_number, relative_timestamp, p1_decision, p2_decision])

    return rows
```