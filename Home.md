Welcome to the ncclient wiki!

This version of the ncclient was augmented to send RPC and retrieve notifications specified in RFC5277bis. This version also served as an test client for the server implementation of YANG-Push and RFC5277bis in OpenDaylight
Therefore the following changes and addition to the original ncclient (which can be found here: https://github.com/ncclient/ncclient) have been made:

- created: ncclient/ncclient/operations/subscribe_yangpush.py 
    - enables the core functionality specified in RFC 5277bis
- created: ncclient/ncclient/operations/subscribe.py
    - created by Alvin Heng in a previous project (https://github.com/alvinooo/ncclient). Served as basis for this further implementation.
- created: ncclient/examples/YangPushDemo.py
    - demo file with a simple GUI which shows how the new functionality can be used.
- created: ncclient/ncclient/devices/opendaylight.py
    - this was needed, because the capabilities of the default device file caused problemes. The capability "urn:ietf:params:netconf:base:1.1" had to be removed to make communication with OpenDaylight work.
- additions: ncclient/ncclient/manager.py
    - added the new RPC to the operations of the manager to make them useable


