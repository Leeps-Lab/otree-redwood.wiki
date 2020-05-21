
Web Components
=============

https://www.webcomponents.org/introduction

Web components are bundles of HTML, JavaScript, and CSS, encapsulated in a
single spot so you can easily drop them into your page.

otree-redwood has several webcomponents focused around communicated with the
oTree server over a WebSocket.

To use a webcomponent, you first import it in your HTML page. Components are
packaged as javascript files in one of oTree's static folders.

Once imported, you can drop the component into your page like any other HTML
tag.

```django
  <head>
    <!-- Import the component -->
    <script type="module" src="/static/otree-redwood/src/redwood-period/redwood-period.js"></script>
  </head>

  <body>
    <!-- Use the component in your page -->
    <redwood-period></redwood-period>
  </body>
```

otree-constants
---------------

`<otree-constants>` binds oTree template variables to itself.
It's useful to have an easy way to access oTree template variables in JavaScript
without double-curly brackets everywhere (e.g. "{{ }}"). Also, using JavaScript
variables makes it possible to test your JavaScript in a more isolated way than
running a full experiment.
`<otree-constants>` requires you to use a special template to instantiate all of its fields.
All this means is that any template that uses otree-redwood should inherit from `otree_redwood/Page.html`.

**Path:** `/static/otree-redwood/src/otree-constants/otree-constants.js`

**Properties:**
* `group` -
Object containing info about the group this player is in.
group.pk is the group object's primary key
group.players is an array of objects with player code, role, id in group and payoff for each player in the group
* `role` - Player's role, e.g. {{ player.role }}
* `participantCode` - Participant's unique subject code, e.g. {{ player.participant.code }}
* `appName` - Current app name, e.g. {{ subsession.app_name }}
* `idInGroup` - Player's index in group. e.g. {{ player.id_in_group }}
* `role` - Player's role. e.g. {{ player.role }}
* `csrfToken` - {{ csrf_token }}
* `debug` - True if the DEBUG environment variable is set





redwood-events
--------------

`<redwood-events>` is the lowest-level component. It maintains a single
WebSocket connection to the oTree server, reconnecting if possible. The socket
is a singleton - if you put multiple `<redwood-events>` on a single page there
will still only be one socket opened.
`<redwood-events>` has some facilities for displaying connection status and
ping if the `oTree._debug` variable is set in the oTree constants.

**Path:** `/static/otree-redwood/src/redwood-events/redwood-events.js`

**Methods:**
* `send(channel, value)` - Send a message to the server.

**Events:**
* `event` - Fired when a message is received on the WebSocket. `detail` is `otree_redwood.models.Event.message`.

redwood-channel
---------------

`<redwood-channel>` lets you send and receive events on a given channel. This works
in conjunction with the groups from otree-redwood.
For example, let's say we want to let subjects send and receive orders on the
"orders" channel:
In your models.py:
```python
from otree_redwood.models import Group as RedwoodGroup
class Group(RedwoodGroup):
    def _on_orders_event(self, event=None, **kwargs):
        # probably should verify the event.participant has enough balance/units
        # to send the order
        # broadcast the order out to all subjects
        self.send("orders", event.value)
```
In your page template:
```html
<redwood-channel
    id="ordersChannel"
    channel="orders">
</redwood-channel>
<button on-click="sendOrder">Send Order</button>
```
```javascript
// some fake order we're going to send when the button is clicked
var fakeOrder = {
    'type': 'bid',
    'price': 5,
    'quantity': 2
}
var ordersChan = document.getElementbyId('ordersChannel');
// send the order out
function sendOrder() {
    ordersChan.send(fakeOrder);
}
// receive orders from the server
ordersChan.addEventListener('event', function(event) {
    console.log(event.detail.channel); // "orders"
    console.log(event.detail.timestamp);
    console.log(event.detail.payload); // fakeOrder, above
});
```

**Path:** `/static/otree-redwood/src/redwood-channel/redwood-channel.js`

**Properties:**
* `channel` - Channel to send/receive messages on.

**Methods:**
* `send(payload)` - Send a message on the channel.

**Events:**
* `event` - Fired when a message is received on the channel. `detail` is `otree_redwood.models.Event.message`.

redwood-decision
----------------

`<redwood-decision>` makes it easy to handle a single decision variable that
each player can set. The decision variable can be a number, boolean, string,
or even an Object. At any given point in time each player only has one value
for their decision forming a set of decisions for the group.

**Path:** `/static/otree-redwood/src/redwood-decision/redwood-decision.js`

**Properties:**
* `initialDecision` - Initial decision the player starts with.
* `groupDecisions` - Map from participant code to decision variable.
e.g. if there are two participants, `n282bsh4` and
`s7zznoq4` and numeric decisions, this might be:
```javascript
{
    "s7zznoq4": 10,
    "n282bsh4": 20
}
```
* `myDecision` - Your decision. When set, this will send a message to the server. Once the server sends out the `group_decisions` message, the change will be reflected in `myCurrentDecision`.
* `myCurrentDecision` - Your decision according to the server.
* `otherDecision` - A utility - if there are 2 players in the group, this is the decision value of the other player.
* `maxPerSecond` - Sets a rate-limit on the number of times you can change `myDecision` in one second.

redwood-decision-bot
--------------------

`<redwood-decision-bot>` is useful for testing - it attempts to play by updating its decision using gradient ascent on a given payoff function. It is automatically enabled when oTree is in debug mode. When enabled, it adds a small UI that allows configuration of its playing strategy.

**Path:** `/static/otree-redwood/src/redwood-decision-bot/redwood-decision-bot.js`

**Properties:**
* `payoffFunction(myDecision, otherDecision)` - The payoff function that the bot uses to make decisions.

redwood-period
--------------

`<redwood-period>` listens for period-start and period-end events on the
"state" channel. When the `period-end` event is seen, it automatically moves
players on to the next oTree page.

**Path:** `/static/otree-redwood/src/redwood-period/redwood-period.js`

**Properties:**
* `running` - true after the period_start message has been received and before the period_end message has been received.

**Events:**
* `period-start` - Fired when the `period_start` message is received.
* `period-end` - Fired when the `period_end` message is received.

redwood-debug
-------------

`<redwood-debug>` is a utility for testing - it can fetch Events from previous
sessions from the oTree server and replay these events back to the
`<redwood-events>` component.

**Path:** `/static/otree-redwood/src/redwood-debug/redwood-debug.js`