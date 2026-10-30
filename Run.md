# How do I actually run this?
- First, clone my repo on the host.
- Now, make a dockerhub account with a token, as instructed in the [github actions page](link)
- Next, we can set up our secrets as needed, if we look in my compose files secrets management we see that secrets can be placed in ./secrets/postgres_user ./secrets/postgres_password
- The files should just contain the values, e.g. `psql_dev` in the user file, no newlines or anything. 
