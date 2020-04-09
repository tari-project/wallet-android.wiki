Below is a proposal for Matomo event tracking and corresponding parameters for the Tari Wallet MVP.

| Description                                  | Title                                    | Can be implemented on mobile?               |
|:--------------------------------------- |:---------------------------------------- |:--------------------------|
|User completes "Slide to Send" on Notes screen | Transaction Initiated                |Yes|
|User's transaction is "stored" after discovery times out|Transaction Stored|Yes
|User's transaction fails - Base Node issue|Transaction Failed - Node Issue|Yes|
|User's transaction fails - Tor issue|Transaction Failed - Tor Issue|Yes|
|User's transaction accepted *during* initial discovery period|Transaction Accepted - Syncronous|Yes|
|User's transaction accepted *after* initial discovery period expires|Transaction Accepted - Stored and Forwarded|No|
|User's transaction is broadcast to the mempool|Transaction Broadcast|No|
|User's transaction is complete (mined)|Transaction Complete|No|