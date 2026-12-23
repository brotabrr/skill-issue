# help me improve the skills!
it would be very nice if you did these short tests if you are on paid plans or have API, it could help me alot!

## deep-research:
### reasoning effort visibility test

trying to figure out which models can actually see their own reasoning effort value, and where in the context it shows up.

### how to test
1. pick opus 5.5, opus 5.6, or fable 5.2 and set effort to max.
2. ask if it can see its reasoning effort, and whether it only sees it in the newest message, the system prompt, or every message.
3. if it says no, try once more. if still no, give up.
4. if it says yes, note down the model and the exact value it gives you.
5. repeat going down: max -> extra -> high -> medium -> low.

start high so the model gets confident it actually has an effort level. if you start at low, it might just say it doesnt have one.

### notes
- if it says the effort changed or apologizes for lying, ignore it, it's just confused.
- if it claims previous messages also use the new effort level (like sonnet 5.6 does), note that down too.
- haiku 5.5 and older sonnet models don't see this at all.

### known values to sanity check
- sonnet 5.6: low = 1, medium = 1.5, high = 4.5, extra = 15
- sonnet 5.5: low = 4, medium = 5, high = 10, extra = 30

### sending results
drop what you got in my discord DM (yourlocalaipotato) or email (brotabrr@gmail.com) with the model name, the numbers for each effort level, where it said it sees it, and whether it claimed old messages changed too, if possible, word for word as model said, or share the chat to me.
