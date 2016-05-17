# Developing

Be very cautious of plugin instance variables being modified and queried during Cinch events/matchers. Because those matchers run in threads. If you are changing *and* querying an instance variable in the thread, there will be race condition. I've seen it happen myself. The threads will run so close together that one is querying the update that happened from another thread.

For this reason, I am looking into how I can serialize matcher processing for cases where it should be processed serially (like wordgame).

# Webhooks

Works with 
- WEBrick
- Puma

Does not work with
- Thin (trap issue #55)
