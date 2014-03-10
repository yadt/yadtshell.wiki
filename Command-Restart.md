## Warning

In contrast to other yadt commands, the 'restart' command is *not* [idempotent](http://en.wikipedia.org/wiki/Idempotent#Computer_science_meaning).
That means, if something goes wrong during restart, you *should not* retry to run the same command!

### Why that?

'restart' remembers all running services at the beginning of the command; after stopping the given service, all these services get started again. If 'restart' bails out during stopping or starting, the set of running services changes and therefore you do not get the same state as before the first try: In fact you will end up with some services not running. So do not retry 'restart', but use 'stop' and 'start' explicitly instead.
