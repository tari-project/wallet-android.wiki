Below is a proposal for Matomo event tracking and corresponding parameters for the Tari Wallet MVP.

Below is a proposal for Matomo event tracking and corresponding parameters for the Tari Wallet MVP.

| Description                                  | Title                                    | Parameters               |
|:--------------------------------------- |:---------------------------------------- |:--------------------------|
|User completes "Slide to Send" on Notes screen | Transaction Initiated                ||
|User's transaction is "stored" after discovery times out|Transaction Stored|
|User's transaction fails - Base Node issue|Transaction Failed - Node Issue||
|User's transaction fails - Tor issue|Transaction Failed - Tor Issue||
|User's transaction accepted during initial 20-second discovery period|Transaction Accepted - Syncronous||
|User's transaction accepted after 20-second discovery period expires|Transaction Accepted - Stored and Forwarded||
|User's transaction is broadcast to the mempool|Transaction Broadcast||
|User's transaction is complete (mined)|Transaction Complete||