For IPFS issues, ie those from `cat` on a file, or other IPFS commands we return the error message directly to the user

For error with regards to things like unable to connect to rabbitmq, or other issues like that to prevent data leakage we mask the error and return "internal server error" to the user.

