# 🐑 Tail & Fade System Guide

## Overview

The Tail & Fade system allows users to automatically copy or bet against other users' picks by simply reacting to their bet messages with 👍 (tail) or 👎 (fade).

---

## How It Works

### Tailing (👍)
- **What it does:** Copies the exact same bet
- **Same pick:** If they bet Chiefs -3.5, you bet Chiefs -3.5
- **Same stake:** If they bet 10 units, you bet 10 units
- **Same odds:** You get the same odds they got

### Fading (👎)
- **What it does:** Bets the opposite side
- **Opposite pick:** If they bet Chiefs -3.5, you bet Chiefs +3.5
- **Same stake:** If they bet 10 units, you bet 10 units
- **Opposite odds:** You get the opposite side's odds

---

## User Experience

### Placing a Tail/Fade

**Step 1:** Someone places a bet
```
🕓 NFL BET
@user placed a bet

🏟️ Game: Chiefs vs Bills
🎯 Pick: Chiefs -3.5
💰 Stake: 10 units
📊 Odds: -110
📈 Status: 🕓 PENDING
```

**Step 2:** React with 👍 or 👎

**Step 3:** Bot processes your reaction
- Checks your balance
- Creates your bet automatically
- Sends you a DM confirmation
- Updates the original message
- Announces in channel

### Confirmation Messages

**Tail Confirmation (DM):**
```
✅ You're now tailing @user's pick!

**Game:** Chiefs vs Bills
**Your Pick:** Chiefs -3.5
**Stake:** 10 units
**Odds:** -110

If they're wrong, you're going down with them 🚢
```

**Fade Confirmation (DM):**
```
✅ You're now fading @user's pick!

**Game:** Chiefs vs Bills
**Your Pick:** Bills +3.5
**Stake:** 10 units
**Odds:** -110

Time to prove them wrong 😤
```

### Channel Announcements

**Tail:**
```
👍 @user2 is tailing @user1's pick!
Sheep mentality activated 🐑
```

**Fade:**
```
👎 @user2 is FADING @user1's pick!
The disrespect is real 💀
@user1 better prove them wrong
```

---

## Updated Bet Embeds

After tails/fades, the original bet message updates:

```
🕓 NFL BET
@user placed a bet

🏟️ Game: Chiefs vs Bills
🎯 Pick: Chiefs -3.5
💰 Stake: 10 units
📊 Odds: -110
📈 Status: 🕓 PENDING

👥 Social
👍 3 tails | 👎 1 fade
```

---

## Rules & Restrictions

### ❌ You Cannot:
1. **Tail/fade your own bets**
   - Error: "You can't tail your own bet, genius"
   
2. **Tail/fade settled bets**
   - Error: "This bet has already been settled"
   
3. **Tail/fade without sufficient balance**
   - Error: "You're too broke to tail this bet"
   - Shows your balance vs required amount

4. **Tail/fade the same bet twice**
   - Reaction is ignored if already processed

### ✅ You Can:
- Tail multiple different bets
- Fade multiple different bets
- Mix tailing and fading different users
- Remove your reaction (doesn't cancel the bet though)

---

## Balance Requirements

**Before tailing/fading:**
- Bot checks your current balance
- Must have at least the stake amount available
- Balance is deducted immediately when bet is created

**Example:**
```
Your balance: 50 units
Bet stake: 10 units
✅ Allowed - you have enough

Your balance: 5 units
Bet stake: 10 units
❌ Denied - insufficient funds
```

---

## Error Messages

### Insufficient Balance
```
❌ You're too broke to tail this bet

**Current balance:** 5.00 units
**Required:** 10 units

Get your money up, not your funny up 💸
```

### Self-Tail Attempt
```
❌ You can't tail your own bet, genius
That's not how this works 🤦
```

### Settled Bet
```
❌ This bet has already been settled
You can't tail completed bets
```

---

## Technical Details

### Database Tracking

**Bet Model Updates:**
```typescript
{
  tailedBy: string[]  // Array of Discord user IDs
  fadedBy: string[]   // Array of Discord user IDs
}
```

### Opposite Pick Logic

**Spreads:**
- Chiefs -3.5 → Bills +3.5
- Bills +7 → Chiefs -7

**Totals:**
- Over 47.5 → Under 47.5
- Under 52 → Over 52

**Moneylines:**
- Chiefs ML → Bills ML
- (Simplified - uses opposite team)

### Event Flow

1. User reacts to bet message
2. Bot fetches bet from database
3. Validates user can tail/fade
4. Creates new bet with opposite/same pick
5. Updates original bet's tail/fade arrays
6. Updates embed with new counts
7. Sends confirmations

---

## Best Practices

### For Bet Placers
- Your bets become public picks
- People can tail or fade you
- Build a reputation with good picks
- High tail counts = respect
- High fade counts = time to prove them wrong

### For Tailers
- Only tail users you trust
- Check their record first (`/record @user`)
- Don't blindly tail everyone
- Manage your bankroll

### For Faders
- Fade with confidence
- Be prepared for trash talk
- If you're right, you get bragging rights
- If you're wrong, you'll get roasted

---

## Social Dynamics

### Tail Culture
- Tailing = showing respect
- High tail counts = trusted picks
- "Sheep" jokes are part of the fun
- Winning together builds community

### Fade Culture
- Fading = friendly competition
- Adds spice to the betting
- Creates rivalries
- Winning fades = ultimate bragging rights

### Trash Talk
- Expected and encouraged
- Keep it playful
- Winners get to gloat
- Losers get roasted

---

## Future Enhancements

### Potential Features:
1. **Tail/Fade Limits**
   - Max number of tails per bet
   - Cooldown between tails
   
2. **Tail/Fade Leaderboards**
   - Best tailers
   - Best faders
   - Most tailed user
   
3. **Tail/Fade Notifications**
   - Get notified when someone tails you
   - See who's fading you
   
4. **Tail/Fade History**
   - Track your tail/fade record
   - See who you tail most
   
5. **Auto-Tail**
   - Automatically tail specific users
   - Set max stake for auto-tails

---

## Troubleshooting

### Reaction Not Working
- Make sure bot has reaction permissions
- Check if bet is still pending
- Verify you have sufficient balance
- Try removing and re-adding reaction

### Bet Not Created
- Check DMs for error message
- Verify your balance with `/balance`
- Make sure it's not your own bet
- Confirm bet hasn't settled yet

### Embed Not Updating
- May take a few seconds
- Bot needs message edit permissions
- Check bot is online

---

## Commands Related to Tailing/Fading

### Check Someone's Record
```
/record @user
```
See their win rate before tailing

### Check Your Balance
```
/balance
```
Make sure you can afford to tail

### View History
```
/history
```
See your recent tails/fades

---

## Tips & Tricks

1. **Research First:** Check `/record` before tailing
2. **Manage Bankroll:** Don't tail every bet
3. **Diversify:** Don't tail just one person
4. **Track Results:** Use `/history` to review
5. **Have Fun:** It's all about community

---

## Example Scenarios

### Scenario 1: Successful Tail
```
1. @user1 bets Chiefs -3.5 (10 units)
2. @user2 reacts with 👍
3. @user2 gets Chiefs -3.5 (10 units)
4. Chiefs win by 7
5. Both users win!
6. Channel: "All the sheep eating good tonight 🐑💰"
```

### Scenario 2: Successful Fade
```
1. @user1 bets Cowboys ML (15 units)
2. @user2 reacts with 👎
3. @user2 gets opposite team ML (15 units)
4. Cowboys lose
5. @user2 wins, @user1 loses
6. Channel: "@user2 was right to fade this trash"
```

### Scenario 3: Insufficient Balance
```
1. @user1 bets Lakers ML (50 units)
2. @user2 (balance: 20 units) reacts with 👍
3. Bot removes reaction
4. DM: "You're too broke to tail this bet"
5. No bet created
```

---

## FAQ

**Q: Can I cancel a tail/fade?**
A: No, once the bet is created, it's locked in. Removing the reaction doesn't cancel it.

**Q: Do I get the same odds?**
A: For tails, yes. For fades, you get the opposite side's odds (simplified to same for now).

**Q: Can I tail multiple bets?**
A: Yes, as long as you have sufficient balance for each.

**Q: What if the original bet gets cancelled?**
A: Your tail/fade bet would also need to be cancelled by an admin.

**Q: Can I see who tailed/faded me?**
A: The count is shown on the embed. Individual users aren't listed (yet).

---

## Support

Having issues? Contact an admin or use `/reportbug` to report problems with the tail/fade system.

---

**Remember:** Tailing and fading is all about community fun. Keep it friendly, competitive, and entertaining! 🎯
