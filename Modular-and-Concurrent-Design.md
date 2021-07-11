## Why?
The current design has grown organically and is not very modular. I wanted to add some new functionality to the server and client, but found the code is too coupled to effectively add the features I wanted.

Making worlds and systems concurrent is very difficult at the moment, as data is shared throughout the codebase. Although the code is split into distinct threads with set purposes, concurrently processing data or assigning workloads to worker threads is very difficult with the current design.

I also want to apply some new programming practises and principles I have recently learned.