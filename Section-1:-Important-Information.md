## 1.1

**Q:** *Should I change my device/computer time to speed things up in my vault?*

**A:** Do **not** mess with your device time. The game calculates everything when you load it up based on the current device time and the time recorded from when you exited last. If you move your device time forward the game will just think a lot of time has passed, but if you **ever** move your device time back (such as resetting it to the correct time after moving it forward), the game will think a negative amount of time has passed, and that **will** break things. Do **not** mess with your device time. Known side effects of messing with device time include:

- Explorers not ever finding anything.

- Room timers being broken in the way of taking hundreds of hours to finish instead of several minutes.

- Anything else in the game involving a timer potentially being broken (training dwellers, explorer time, etc.)

If you've done this already and are looking for a way to fix it, check out **[15.4](https://github.com/therabidsquirel/The-Fallout-Shelter-FAQ/wiki/Section-15:-Save-Files-and-Editing#154)**.

Note though that you have to open a vault while a negative amount of time has passed for it to break; if you move time forward then backward without opening a vault it won't know what happened.

## 1.2

**Q:** *I haven't logged in for weeks and my dweller(s) in the wasteland have all this good gear and are still alive. Are they superhuman?*

**A:** As I said in **[1.1](#11)** the game generates everything when you load it up based on the current and last played times, and this includes wasteland encounters and loot drops. The game does not handle absences more than 24 days properly though. If you've been away for 24+ days, then it generates encounters and loot drops only from around the current time and not from when they started exploring. This can result in tonnes of legendary (junk and recipes) and rare loot drops. They may have also been killed by the encounters generated out that far, so you may have to revive them. If you don't want to wait however many days, weeks, or more it will take them to return, check out **[15.3](https://github.com/therabidsquirel/The-Fallout-Shelter-FAQ/wiki/Section-15:-Save-Files-and-Editing#153)** on how to return them quickly.

- **[Example 1](https://en.reddit.com/r/foshelter/comments/3y2bkc/not_a_bug_nope_not_at_all_finally_able_to_play/)** (Murdock07)

- **[Example 2](https://en.reddit.com/r/foshelter/comments/3zuh2q/i_quit_playing_for_30days_and_my_max_out/)** (janhyua)

- **[Example 3](https://en.reddit.com/r/foshelter/comments/48yyfq/the_update_fixed_one_of_my_vaults_these_guys_wont/)** (tsocx)

- **[Example 4](https://en.reddit.com/r/foshelter/comments/49d3tt/after_3_months_this_dweller_finally_gets_to/)** (rjrsa)

- **[Example 5](https://en.reddit.com/r/foshelter/comments/49mpcj/so_i_came_back_after_two_months_only_to_find_this/)** (Rinneeeee)

- **[Example 6](https://en.reddit.com/r/foshelter/comments/4a4ky6/soon/)** (clutchhomerun)

- **[Example 7](https://en.reddit.com/r/foshelter/comments/4cvzs9/havent_played_in_a_while_got_like_7_dwellers_in/)** (GMan129)

- **[Example 8](https://en.reddit.com/r/foshelter/comments/4db2l5/i_stopped_playing_for_a_while_and_one_dweller_got/)** (MystJake)

- **[Example 9](https://en.reddit.com/r/foshelter/comments/4esazd/i_think_my_game_bugged_out/)** (Bluescope99)

## 1.3

**Q:** *Are there other good sources of information for this game?*

**A:** That depends on what you're looking for. The **[Fallout wiki](http://fallout.wikia.com/wiki/Fallout_Shelter#See_also)** is good for lists of things, like lists of weapons, outfits, rooms, cap costs, population requirements, etc. When it comes to more specific information though, like the effects of SPECIAL or how rooms work or whatever else, it often has lots of incorrect information. It's good for a quick number check on something, but not good for learning about the game.

## 1.4

**Q:** *How do I transfer my vault between platforms?*

**A:** The format of the saves is the same between platforms, so all you have to do is transfer the save file itself. There are plenty of methods of moving files between devices, so look those up if you don't know any for your device. The Vault#.sav.bkp files are backup files for the vault. I would strongly recommend manually creating backups though, info on that in **[15.1](https://github.com/therabidsquirel/The-Fallout-Shelter-FAQ/wiki/Section-15:-Save-Files-and-Editing#151)**. Here's where the saves are located:

- *Android:* Android/data/com.bethsoft.falloutshelter/files/Vault#.sav

    (you'll need a file explorer app to access it on your device, or just plug into a computer)

- *iOS:* User App Files/Fallout Shelter/Documents/Vault#.sav

    I've got two methods here for transferring to and from thanks to two iOS users. The first, from Chelly:

    - Do a device backup via iTunes.
    - The filename will be hashed, that is, it will be some long string of letters and numbers. Using a backup explorer of your choice you can view what the hashes are for the actual filenames to find out which is the file you want.
    - Grab the save file. If you're doing this to use a save editor you'll want to rename it to `Vault1.sav`, do your stuff, then rename it back to exactly the same long string of letters and numbers.
    - Put the save you want back in the backup, with the correct hash as its filename.
    - Restore your device via iTunes.

    The other method is from an anonymous user. They've provided a detailed step-by-step, which they did on iOS version 11.4:

    - Backup your save to the cloud, just in case
    - Install the free **[iMazing](https://imazing.com/download)** for Windows or macOS
    - Temporarily disable Find My iPhone
    - Connect your iPhone to the computer
    - Unlock the phone and grant access to the computer
    - Open iMazing, but do not perform a full backup
    - Select Manage Apps
    - Click Device
    - Locate Fallout Shelter
    - Click Backup
    - Select Backup Destination
    - Click Next and let the backup complete
    - Rename the backup from iMazingapp to .zip
    - Extract the files from the backup
    - Open Documents
    - Grab any vault save file(s) and do any save editing you want at this point
    - Replace the vault save file(s), re-compress the files into a .zip, and rename it back to iMazingapp
    - Delete Fallout Shelter from your iOS device
    - Reinstall and launch the app, but don't start a new game or download any cloud saves
    - Close Fallout Shelter
    - Open iMazing
    - Select Manage Apps
    - Click Device
    - Locate Fallout Shelter
    - Restore App Data, choosing the Fallout Shelter.iMazingApp
    - Restore App
    - Open Fallout Shelter and you're good to go

- *Bethesda Launcher:* C:/Users/\<your username\>/Documents/My Games/Fallout Shelter/Vault#.sav

- *Steam:* C:/Users/\<your username\>/AppData/Local/Fallout Shelter/Vault#.sav

- *Windows 10 and Xbox One:* This one's more difficult. If you have the Play Anywhere version and are either on Windows 10 or can sync your Xbox with Windows 10, it's very deep in this path:

> C:/Users/\<your username\>/AppData/Local/Packages/BethesdaSoftworks.FalloutShelter_\<some string of numbers and letters\>/SystemAppData/wgs/\<very large hex number\>/\<very large hex number\>/

The parts in <angle brackets> will be different for each user. Here's an example of what the path might look like:

> C:/Users/Joe Smith/AppData/Local/Packages/BethesdaSoftworks.FalloutShelter_3275kfvn8vcwc/SystemAppData/wgs/0009000002967BFA_0000000000000000000000007FACC08D/21821535E3D44FCBBE5D833C6EBCFACF/

Once you're in that directory you should see three files. Two will have a size of about 1kb, while the third will be much larger (about 64kb for an early game). All you need to do is rename and swap out your vault (say "Vault1.sav") with this large file (which might be something like "BB81E4B38B64413D9D5C886B7F9B580B"). This should work both ways. Note the Play Anywhere file doesn't have an extension, so you'll have to remove or add the ".sav" extension for transferring to or from respectively.

- *PS4 and Nintendo Switch:* I know nothing about the game on these platforms, but my guess would be that you don't have access to the save files.

## 1.5

**Q:** *What are some good layout tips?*

**A:** A lot of layout is down to personal preference and what you want out of it, but there are some good general tips:

- Plan ahead for your living quarters. One 3 wide, level 3 living quarters provides room for 40 population, and the game lets you build at most five to get 200, but you will be unable to destroy a living quarters if it would drop your capacity beneath your current population. Sending dwellers exploring won't fix it as they still count towards the population, so the only way to drop population is to evict or kill off dwellers, and that's permanent of course. It's not a problem at the start of the game when you've got a small population, but if you're sitting at 200 dwellers you won't be able to move a single living quarters until you first evict 40 of them, and that would really suck. Really just make sure they're where you want them before going over 160 population.

- Plan ahead for your elevators, and try to keep them tidy. On each floor you can fit two 3 wide rooms, one 2 wide room, and two elevators. Making two elevator shafts going from top to bottom in your vault works very well then, as it makes building and reorganizing your vault considerably easier. Having elevators willy nilly all over the place makes for difficult vault planning. On that note though plan where you want your elevator shafts. If later say you want to move an elevator shaft from the middle right to the far right of your vault, you'll have to destroy the original elevator shaft as well as all of the rooms on the far right. This can obviously be both expensive and a pain with moving dwellers around.

- Remember that most rooms are most efficient as 3 wide. This includes power rooms (they used to be more efficient 2 wide, that was fixed) and storage rooms. The only rooms it doesn't include are medbays and science labs. For production both are most efficient as 2 wide, and for stimpak and RadAway storage width doesn't matter. Regardless of room size or level, each medbay/science lab cell provides storage for 10 stimpaks/RadAway. For this reason medbays and science labs are very good rooms to use as your 2 wides in your vault, while everything else is good for 3 wide. Barbershops and the overseer's office have to be 2 wide, so those of course work as well. Rooms you don't use too much could work well as 2 wides as well to save 3 wides for more important rooms. A lot of people use radio rooms just for objective grinding for example, so they make okay 2 wides as you're not using them that much. Regardless, try to avoid 1 wide rooms unless you have good reason. 1 wide rooms of any type are very inefficient. An exception to this is with objective grinding, in which having a single 1 wide, level 1 room makes rush spamming very effective (more in bullet 4 of **[11.2](https://github.com/therabidsquirel/The-Fallout-Shelter-FAQ/wiki/Section-11:-Objectives#112)**).

- If you really don't like mole rats, you might want to mole rat proof your vault. **[6.4](https://github.com/therabidsquirel/The-Fallout-Shelter-FAQ/wiki/Section-6:-Incidents#64)** covers how that works if you're interested. 1.6 added radscorpions that are definitely more annoying than mole rats, but no layout will prevent them from attacking (though some layouts will let you respond better of course).

- ShardisWolfe took the time to write out a **[very detailed and good comment](https://www.reddit.com/r/foshelter/comments/4kyne1/vault_defence/d3ivwhu)** on vault design, so feel free to give it a look as well.

All that reading's nice, but what would this actually look like in end game vaults? Check out **[1.10](#110)** for screenshots of my vaults with a long explanation of choices I've made, and check out **[1.11](#111)** for screenshots of other people's end game vaults.

## 1.6

**Q:** *Why are my dwellers dying really quickly during quests, exploration, or in the vault?*

**A:** This is a very common problem that comes from misunderstanding how health works in the game. It's a hidden mechanic that has barely any explanation (the only one being a brief loading screen tip), and so a lot of people end up screwing themselves over on it without even realizing. Check out **[4.1](https://github.com/therabidsquirel/The-Fallout-Shelter-FAQ/wiki/Section-4:-Dweller-Happiness-and-Health#41)**, it explains everything including what you can do to have dwellers with high health.

## 1.7

**Q:** *I haven't played in a while, what's been added and what have I missed?*

**A:** A good summary would be the changelogs. As of editing, **[this post](https://bethesda.net/community/topic/154/fallout-shelter-updates/5)** has the patch notes for almost every update in the game, from 1.1 to 1.12. Only 1.13 is missing, but all it really did was add a few quests.

## 1.8

**Q:** *My vault(s) disappeared from the vault list and I can't see or access them, am I screwed?*

**A:** This could mean your save is corrupted. Thanks to ShardisWolfe for this answer.

- First check to see if the .sav file(s) for your vault(s) is in the right place, see **[1.4](#14)** for the locations. There should also be a .sav.bkp file there, which is a backup file for your vault. If you don't see a .sav or a .sav.bkp then the vault is gone, so I hope you have a manual backup you can use.

- If the .sav is there, try moving it somewhere else for safety and then rename the .sav.bkp to just .sav.

- If you're on Windows, you can try opening the Bethesda launcher and clicking options then "Validate Files". If it's a problem with the game and not your save this could fix it.

- If that also doesn't work you can try completely uninstalling then reinstalling the game (backup the saves and backups first though, as the folder they're in will get removed during uninstall).

- If none of that works you can check out robot9706's **[save editor](http://robot9706.github.io/FSSE/)**, it's very reliable and has some features for fixing corrupted saves.

- If there's *still* no luck, then you can always use a JSON converter and editor (**[15.2](https://github.com/therabidsquirel/The-Fallout-Shelter-FAQ/wiki/Section-15:-Save-Files-and-Editing#152)**) to dig around in your save to try to fix it. That or you can use one or a save editor to make a new vault and rebuild it to what you remember your vault was.

## 1.9

**Q:** *Are there any video guides out there?*

**A:** There's an awesome **[Vault Log playlist](https://www.youtube.com/playlist?list=PLdIAFHqxoraLE-T7yd201UnqU_oUlmb4e)** by YouTuber **[Pressing X](https://www.youtube.com/channel/UCTaQaXG_9XfNFoOKiGTeUGg)** that's very informative, in-depth and easy to follow. It's ongoing, so you can always check back to their playlist to see if new episodes are out.

## 1.10

**Q:** *What is your vault like?*

**A:** I've got two actually, a normal vault (404) started early September 2015, and a survival vault (777) started May 16, 2016. Here are some screenshots:

- **[Vault 404 (Normal)](http://i.imgur.com/9Fgemth.jpg)**

- **[Vault 777 (Survival)](http://i.imgur.com/2eJjWKM.jpg)**

Both screenshots are as of game version 1.9. Here's my **[vault list](http://i.imgur.com/PmijnQL.jpg)** so you can see they are actually different vaults despite looking almost identical. I loved the layout I eventually settled on in my normal vault, so when I eventually started survival I stuck with it.

Both have the same operational population of 185 with extras being legendary dwellers I've gotten and am collecting (in the radio rooms), throwing out any duplicates (so eight legendaries in 404 and seven in 777). Don't think you need to have close to 200 dwellers to man an end game vault though, in fact you can easily do it with less than 100. A good chunk of those 185 I could evict without any problems. 18 are breeders (3 males and 15 females) that I used to use for pregnancy-related objective grinding, but I stopped getting those objectives a while ago and just haven't bothered to remove the dwellers even though they currently do nothing. I've got 36 crafters and could very easily cut 12, plus I've got an extra fourth questing team that never does anything (only cause I like 12 better than 9 and it means they can fill up the two rooms beneath my nuclear reactors when not questing). I'm also producing an abundance of resources and could cut back in all departments easily. Having as many dwellers as I do is absolutely excessive for my needs, but I consider having a near fully populated vault an end game goal for myself.

If you're curious about some stats, both vaults have an average level of 50 with SPECIAL averages of 10. Another end game goal for myself, having absolutely everyone max level and SPECIAL. In both vaults the legendary dwellers were leveled with 17E from the level I got them at (for the most part). For the remaining 185, in 404 124 are 15E while the other 61 are 17E, and in 777 all 185 are 17E. In 404 I'd done most of my leveling with E5 gear, and since it was before crafting I figured I'd never get the E7 outfit let alone multiples. When crafting was introduced I in no way wanted to re-level everyone, so I just did for explorers and vault guards. New dwellers after that were 17E leveled as I had the outfits anyway, though to be honest even E15 is overkill for the most part in a normal vault. Survival is a different story, and while E15 will be fine in most cases anyway, because of perma-death I've taken no chances and made everyone 17E (this is overly cautious of me, feel free to stick with 15E).

In both vaults my explorers use X-01 Mk VI Power Armor and Dragon's Maws, while my questers use Heavy Merc Gear and Vengeance. Everyone in the vault uses (or will use) +7 outfits for the stat of the room they're in, plus Dragon's Maws of course. In 404 everyone has my desired legendary outfits and I'm just missing Maws on maybe 30 more dwellers (I've been crafting for a long time now), while in 777 I've only just started equipping in-vault dwellers with legendaries. As of 1.9 all quests are done in both vaults too, leaving just dailies and weeklies. Really my only end game goal left is equipping everyone with legendaries, which I've almost done in 404 and shouldn't take too long in 777.

You've also probably noticed my stockpiled Quantums and boxes. In both vaults I'm collecting Quantums so I haven't used a single one in either, while I've also started stockpiling lunchboxes and extra Mr. Handys too (both vaults have a Handy on all 25 floors and I don't want any exploring).

## 1.11

**Q:** *Is there somewhere I can see screenshots of other people's vaults?*

**A:** You're in luck, because I've decided to host a collection of vault pictures. If you want to feature yours (or want yours updated or removed from the list) then just message me. In brackets are the game version the screenshot is in and the game mode (normal or survival). Take a look at the diverse layouts of different players:

- **[GOD-WAS-A-MUFFIN](http://i.imgur.com/8k6A0s5.jpg)** (1.5, normal) "Built for objective grinding, while the clubs are completely for aesthetics (they house my legendary dwellers)."

- **[zoozooka](http://i.imgur.com/4ZFbGX2.jpg)** (1.6, normal) "Lower half is for storage and living quarters, where I dont have to deal with it every time an incident happens."

- **[exxonic](http://imgur.com/a/CO03x)** (1.6, normal) "Except for the storage rooms behind the entrance, the design is purely cosmetic. Living quarters with diner, bar, schools and hospital separated from training area, factories and storage blocks. Also most factory workers wear overalls or clothing suitable for there job. Only armor and weapon factory workers wear special clothing."

- **Daend, [Top](http://imgur.com/XhQhXcX), [Middle](http://imgur.com/55pjDid), [Bottom](http://imgur.com/uTcp5CX)** (1.6, normal) "Slowly training up all perfect SPECIAL +7E. Breeding with a +3 stats mom in that one room but I only keep legendarys as I might just keep my max pop around 168 (allows me to rearrange living quarters if I need). Weapon rooms making the new cheap legendary melee weapon or dragon maws. Might eventually put back in 3 or 4 full radio rooms for full happiness productivity. 2 wide living quarters are pretty much as efficient as 3 wide (13/room vs 13.3/room) so I use those as the filler 2 wides. I might focus on objectives afterwards because I don't really need lunchboxes though more pets would be nice."