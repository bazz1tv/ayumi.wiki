# Developing

Be very cautious of plugin instance variables being modified and queried during Cinch events/matchers. Because those matchers run in threads. If you are changing *and* querying an instance variable in the thread, there will be race condition. I've seen it happen myself. The threads will run so close together that one is querying the update that happened from another thread.

For this reason, I am looking into how I can serialize matcher processing for cases where it should be processed serially (like wordgame).

# WordGame

## Dictionaries

There is a notion of "reference" dictionaries and "gameplay" dictionaries (terminology subject to change). All you need to know is that reference dictionaries provide words to be understood during guessing. Gameplay dicts do this as well, but also are the only dictionaries from which a "word" can be randomly chosen.  I did this to increase the intelligence of the guessing system without causing the randomly selected words to be too difficult or too great a scope.

# Webhooks

Works with 
- WEBrick
- Puma

Does not work with
- Thin (trap issue #55)
