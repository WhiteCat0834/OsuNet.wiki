## General questions

### Empty Array (scores)

If you receive an empty array when requesting scores, first verify that a beatmap with those parameters exists and that scores have been set on it.  
If the beatmap exists and has scores, check the game mode set for it.  
The default is `osu!`, if the beatmap uses a different game mode, the API will not be able to find it, to resolve this issue, explicitly specify the game mode you are looking for. ([Example](https://github.com/WhiteCat0834/OsuNet/wiki/OsuNet#additional-information))

---
