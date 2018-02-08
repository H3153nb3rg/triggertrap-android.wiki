The **SniperBox **is based on a Arduino NANO in combination with a HC-10 BLE adapter.

The protocol is designed to be highly efficient and intended to provide the box a complete sequence of commands at once which could need some millisecods to some hours to execute.
during this time there is no need for the phone to have an open connection to the **SniperBox**.

The SniperBox rejects any additional commands during processing a command sequence.
( Technically even interrupts and the BLE adapter are disabled to save power ).

