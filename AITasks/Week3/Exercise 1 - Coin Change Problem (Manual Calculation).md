### How I Understood the Problem

The goal here is simple: I need to make **93p** using standard UK coins ($200\text{p}, 100\text{p}, 50\text{p}, 20\text{p}, 10\text{p}, 5\text{p}, 2\text{p}, 1\text{p}$) while using the **fewest total coins possible**.

Before jumping into code, I wanted to manually figure out how I'd do this in real life. If I was handing someone 93p at a shop counter, my natural reaction would be to grab the biggest coin I have that isn't too big, hand that over, and then repeat the process with whatever change is left over.
That natural intuition is basically what a **Greedy Algorithm** is:

- At every single step, you make the choice that looks best  right now, making the biggest coin value available without going over the target.
    
- You don't try to look ahead or plan complex combinations.
    
### Step-by-Step Manual Breakdown

- **Target:** 93p
    
- **Available denominations:** [200, 100, 50, 20, 10, 5, 2, 1]

1. **Starting with 93p:**
    
      
    - I look at my coins. 200p and 100p are too big.
        
          
        
    - The largest coin I can use is **50p**.
        
          
        
    - _Remaining amount:_ $93 - 50 = 43\text{p}$
        
          
        
2. **Now I need 43p:**
    
      
    - 50p is now too big. The largest coin that fits is **20p**.
        
          
        
    - _Remaining amount:_ $43 - 20 = 23\text{p}$
        
          
        
3. **Now I need 23p:**
    
      
    - I can fit another **20p** coin in here.
        
          
        
    - _Remaining amount:_ $23 - 20 = 3\text{p}$
        
          
        
4. **Now I need 3p:**
    
      
    - 20p, 10p, and 5p are all too big. The largest coin I can pick is **2p**.
        
          
        
    - _Remaining amount:_ $3 - 2 = 1\text{p}$
        
          
        
5. **Now I need 1p:**
    
      
    - Finally, I just pick a **1p** coin.
        
          
        
    - _Remaining amount:_ $1 - 1 = 0\text{p}$
        
          
        

### Reflection & Final Answer

- **Coins used:** `[50, 20, 20, 2, 1]`
    
- **Total number of coins:** **5**
    

**My Takeaway:** For this problem, the greedy choice worked out nicely and gave me 5 coins, which feels like the optimal result. It's a quick and efficient way to work through the problem manually.
