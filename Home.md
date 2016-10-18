![](https://upload.wikimedia.org/wikipedia/de/0/07/Signet_unibw.svg)


# About the project
This version of the ncclient was augmented to send RPC and retrieve notifications specified in [RFC5277bis](https://tools.ietf.org/html/draft-ietf-netconf-rfc5277bis-00). This version also serves as an test client for the server implementation of [YANG-Push](https://tools.ietf.org/html/draft-ietf-netconf-yang-push-03) and [RFC5277bis](https://tools.ietf.org/html/draft-ietf-netconf-rfc5277bis-00) in OpenDaylight. Further information about the corresponding OpenDaylight project can be found [here](https://github.com/DarioSchwarzbach/netconf).

## Getting started
Follow these steps to run the YangPushDemo.py:

1. Follow the general installation guide in the [README](https://github.com/MBlahetek/ncclient/blob/master/README.md)
2. `git clone https://github.com/MBlahetek/ncclient.git`
3. `cd ncclient/`
4. `python setup.py build`
5. `sudo python setup.py intall`
6. `python examples/YangPushDemo.py`

## Changes
The following changes and addition to the original ncclient (which can be found here: https://github.com/ncclient/ncclient) have been made:

- created: **ncclient/ncclient/operations/subscribe_yangpush.py**
    - enables the core functionality specified in RFC 5277bis
- created: **ncclient/ncclient/operations/subscribe.py**
    - created by [Alvin Heng](https://github.com/alvinooo) in a [previous project](https://github.com/alvinooo/ncclient). His project served as basis for this further implementation.
- created: **ncclient/examples/YangPushDemo.py**
    - demo file with a simple GUI which shows how the new functionality can be used.
- created: **ncclient/ncclient/devices/opendaylight.py**
    - this was needed, because the capabilities of the default device file caused problemes. The capability "urn:ietf:params:netconf:base:1.1" had to be removed to make communication with OpenDaylight work.
- additions: **ncclient/ncclient/manager.py**
    - added the new RPCs to the operations of the manager to make them useable

## Whats new?

- New RPCs:
    - establish subscription
    - modify subscription
    - delete subscription
    - get subscription
- Receiving control plane notifications:
    - notificationComplete
    - subscription-started
    - subscription-modified
    - subscription-terminated
    - subscription-suspended
    - subscription-resumed
- Receiving YANG-Push notifications:
    - push-update
    - push-change-update

## Known Issues
The NCClient gets stuck for a few seconds, when the RPCReplyListener receives a notification in the short time slot he waits for the RPC-Reply. In that case the only conesequence is that the RPC-Reply won't be processed correctly.