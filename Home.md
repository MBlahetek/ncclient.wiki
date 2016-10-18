Welcome to the ncclient wiki!

This version of the ncclient was augmented to send RPC and retrieve notifications specified in RFC 5277bis.
Therefore the following changes and addition to the original ncclient (which can be found here: https://github.com/ncclient/ncclient) have been made:

- created: ncclient/ncclient/operations/subscribe_yangpush.py 
    - enables the core functionality specified in RFC 5277bis
- created: ncclient/examples/YangPushDemo.py
    - demo file with a simple GUI which shows how the new functionality can be used.
- additions: ncclient/ncclient/manager.py
    - added the new RPC to the operations of the manager to make them useable


