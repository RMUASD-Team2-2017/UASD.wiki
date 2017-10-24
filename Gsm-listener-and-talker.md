These nodes are responsible for transmitting to and receiving from the drone via a gsm module utilizing rabbitmq. They are implemented as two separate modules to ease the implementation where e.g. receive and publish are blocking and likewise the pika library which handles the rabbitmq communication is not thread safe. They could however be implemented in the same node if appropriate care is taken (e.g. separate threads which each has a private pika connection and channel.

# Listener
The listener listens to rabbitmq on the topic `/toGcs`. The received messages are forwarded onto the rostopic `/gsm_listener/fromDrone`. The time of last heartbeat is stored. The connection state is reported once each second on the `/gsm_listener/heartbeat` with true for ok, and false for connection loss. For thread safety in pika and ros the messages are pushed to a queue from callbacks in pika and read in a loop in ros.

# Talker
The talker publishes any message received on the rostopic `/gsm_talker/toDrone` onto the rabbitmq topic `/toDrone`. For thread safety in pika and ros the messages are pushed to a queue from callbacks in ros and transmitted using a loop in pika.

The type and value fields of the ros message is translated to the same fields in the rabbitmq json message. The opposite happens when converting from rabbitmq json messages to ros messages. See OnboardControl in OES for supported commands.